# Virtual Storage

`DME_Virtual_Storage` (prefix **DMEVS**) is a server-side container-virtualization system. When a whitelisted world container is **closed**, its entire inventory tree — attachments and cargo, recursively — is serialized into a binary `.dat` file in the server profile and the real entities are deleted from the world. When the container is **opened** again, the contents are restored in throttled, staged batches. This takes the container's items off the Central Economy, network replication and the server tick while it sits closed, without players losing items or item state.

Design priorities, in order: **data integrity** (no item loss, no dupes, even on a crash mid-step) → **foreign-mod preservation** (ModStorage data from Terje, Expansion and any CF mod survives the round-trip) → **performance** (no per-frame code, batched I/O, staged spawning, gated logs).

> **Out of scope by design:** no external database (the "database" is binary files under `$profile:DME_Virtual_Storage\`), no client UI, no decay simulation while virtualized (items are frozen), and player inventories are never touched — world containers only.

---

## Real-world effect

Live server monitoring from a test run (same session, ~36 minutes apart) while virtualization swept the map's containers:

**Start of the sweep** — entity count **67,003**, server FPS ~**3,482**:

![Monitoring at start of virtualization](images/dmevs-monitor-start.png)

**Late in the sweep** — entity count down to **49,010** (≈ −18,000 entities), server FPS up to ~**15,774**:

![Monitoring late in virtualization](images/dmevs-monitor-late.png)

The steadily descending line is the entity count as closed containers are serialized to `.dat` and their contents removed from the world — with zero players online, the entire difference is virtualized storage.

---

## What it does

- **Close → virtualize:** snapshot the inventory tree in memory, write it atomically to `.dat` (with `.bak` rotation and a header read-back check), and only **then** delete the real entities. If any write step fails, the transaction aborts and the items stay physical — nothing is deleted before the file is verified.
- **Open → restore:** validate the file header (magic / version / storage ID), then spawn a bounded number of root subtrees per tick, re-apply engine-side state (health per zone, quantity, ammo, wetness, temperature, food stage, lifetime…) and replay each item's native `OnStoreSave` stream, before releasing the lock.
- **Auto-close:** containers without an open/close API (e.g. SeaChest, WoodenCrate) virtualize on a configurable idle timer and are re-materialized on demand through the *Inhalt auspacken* ("unpack contents") action; barrels and A6/Psyern furniture hook their real Open()/Close().
- **Crash safety:** the format uses `FileSerializer` binary I/O with per-`Write`/`Read` return checks, sentinels around every node and native stream, atomic tmp→primary→bak rotation, and corrupt/orphan files are **rotated, never deleted**.

Storage layout:

```
$profile:DME_Virtual_Storage\
    Settings.json                  (admin config — JSON only here)
    Containers\
        <StorageID-Hex>.dat        (primary) + .bak / .tmp / .old.<ts> / .corrupt.<ts> ...
```

---

## Containers covered (whitelist)

Matching is by `IsKindOf` against the config inheritance tree, so colour/variant subclasses are caught automatically. A whitelist entry whose class does not exist on the server (e.g. an A6 class on a vanilla server) is harmless — `IsKindOf` simply never matches it.

All six entries below are part of the **core**'s default `ContainerWhitelist`; the "Leaf hook" column says which PBO supplies the matching script-side hook (without it the class is whitelisted but never virtualizes).

| Whitelist base | Covers | Leaf hook from |
|----------------|--------|----------------|
| `Barrel_ColorBase` | Barrel Blue/Green/Red/Yellow | Core PBO |
| `SeaChest` | SeaChest (idle-timer path) | Core PBO |
| `WoodenCrate` | WoodenCrate (idle-timer path) | Core PBO |
| `A6_Openable_Base` | A6 safes, lockers, cabinets, vaults, refrigerator, rifle safes | A6 compat PBO |
| `A6_Openable_Placeable_Base` | A6 Military Storage Crate | A6 compat PBO (via script inheritance from `A6_Openable_Base`) |
| `Psyern_Object_metal_shelf_1/2/3` | Psyern metal shelves | Psyern compat PBO |

An **item blacklist** keeps whole item subtrees physical if they contain a `Container_Base`, an `ExpansionEntityStoragePlaceholder`, or a live EnergyManager wiring connection — so nested containers and powered/plugged items are never torn apart or lost.

---

## The three PBOs

Virtual Storage ships as one standalone core plus two optional compatibility PBOs. The core is fully vanilla-capable and already carries the **complete** default whitelist (A6 and Psyern classes included); the compat PBOs add nothing but the script hooks for their target furniture mod, and are simply not installed if that mod is absent.

### 1. `DME_Virtual_Storage` (core)

The complete engine: 3_Game config/constants/logging, the manager state-machine, the `.dat` store, `modded class Container_Base` plus the vanilla leaf hooks (`Barrel_ColorBase`, `SeaChest`, `WoodenCrate`), the restore action, and the mission-server bootstrap. Vanilla-standalone.

```cpp
requiredAddons[] = { "DZ_Data" };
```

### 2. `DME_Virtual_Storage_A6` (optional)

Adds `modded class A6_Openable_Base` (Open/Close hooks, leaf `OnStoreSave`/`OnStoreLoad` and a store-load guard). Script inheritance carries it to `A6_Coverable_Base` and `A6_Openable_Placeable_Base`. World layer only — the whitelist entries themselves already ship in the core.

```cpp
requiredAddons[] = { "DZ_Data", "A6_Base_Storage", "A6_BaseClasses", "DME_Virtual_Storage" };
```

### 3. `DME_Virtual_Storage_Psyern` (optional)

Adds `modded class Psyern_Object_Furniture_Base` — the shared script base of `Psyern_Object_metal_shelf_1/2/3` — so one hook covers all three shelves (and future Psyern furniture). Structurally identical to the A6 hook (own Open/Close, store-load guard). World layer only.

```cpp
requiredAddons[] = { "DZ_Data", "Psyern_Object", "Psyern_Object_metal_shelf", "DME_Virtual_Storage" };
```

Each compat PBO hard-requires the core (`DME_Virtual_Storage`) plus its target mod's addons, so the engine enforces load order automatically.

---

## Configuration (`Settings.json`)

All configuration lives in **one server-side file**: `$profile:DME_Virtual_Storage\Settings.json`. It is created with defaults on first start, validated on every load (out-of-range values are clamped, `0/1` flags normalized — a typo like `"Enabled": 2` cannot silently disable the mod), and is **never synced to clients** (server-only, no RPCs). Edit it while the server is down; it is read once at mission start.

### Core switches

| Key | Default | Meaning |
|-----|---------|---------|
| `Version` | `1` | Config schema version — leave as is. |
| `Enabled` | `1` | Master switch. `0` disables all virtualization (existing `.dat` files stay untouched and restore on open). |
| `DebugLog` | `0` | `1` enables verbose `[DMEVS]` debug logging (gated — zero cost when off). |

### Timing

| Key | Default | Meaning |
|-----|---------|---------|
| `AutoCloseMinutes` | `10` | Containers with a real open/close API (barrels, A6, shelves) are force-closed (and thereby virtualized) after this many minutes without interaction. `0` = off. |
| `IdleVirtualizeMinutes` | `15` | Containers **without** an open/close API (SeaChest, WoodenCrate) virtualize after this idle time. `0` = off. |
| `ColdVirtualizeEnabled` | `0` | **Opt-in.** `1` also virtualizes containers nobody has touched since server start (registry-driven, no world scan) — takes long-parked storage off the CE without any player interaction. |
| `ColdVirtualizeMinutes` | `30` | Idle grace period for cold virtualization. |
| `SchedulerTickSeconds` | `10` | Interval of the maintenance scheduler (timers, queues). |
| `ResyncDebounceSeconds` | `5` | Debounce window before a re-opened container's state is re-persisted. |

### Throughput & safety limits

| Key | Default | Meaning |
|-----|---------|---------|
| `RestoreRootNodesPerTick` | `10` | Root item subtrees spawned per restore tick (staged restore). `0` = restore everything synchronously in one step. |
| `RestorePumpIntervalMs` | `250` | Delay between restore ticks (clamped to ≥ 50 ms). |
| `VirtualizePerTick` | `2` | Max containers virtualized per scheduler tick (spreads I/O load). |
| `MaxItemsPerContainer` | `512` | Per-container item cap; hard-clamped to ≤ 512 — larger values are reduced. Containers over the cap stay physical. |
| `MaxRecursionDepth` | `8` | Inventory-tree depth cap; hard-clamped to ≤ 8. |
| `VirtualizedLifetimeSeconds` | `3888000` | CE lifetime (45 days) applied to the closed container shell while its contents are virtualized. `0` = leave lifetime untouched. |

### Behavior & compatibility

| Key | Default | Meaning |
|-----|---------|---------|
| `UseNativeStoreStream` | `1` | `1` replays each item's native `OnStoreSave` stream on restore — **required** for foreign-mod data (Terje, Expansion skins…) to survive. `0` = explicit model only (engine-side state, no foreign-mod extras). |
| `OnContainerDestroyed` | `"drop"` | What happens to virtualized contents when the container is destroyed: `"drop"` restores them onto the ground, `"delete"` discards them. Any other value falls back to `"drop"`. |
| `ContainerWhitelist` | see [whitelist](#containers-covered-whitelist) | Class names matched via `IsKindOf` — subclasses are covered automatically. Entries for absent mods are harmless. **New container types also need a script-side leaf hook** — a whitelist entry alone produces a one-time warning and no virtualization. |
| `ItemBlacklist` | `Container_Base`, `ExpansionEntityStoragePlaceholder` | Items whose subtree must stay physical (nested containers, storage placeholders). Powered/plugged items are additionally kept physical by a built-in EnergyManager check. |
| `SlotBlacklist` | *(empty)* | **Extra** attachment slots to keep physical, by slot name. Lock slots are **not** listed here — they are hard-coded and always protected, see [Code locks](#code-locks-are-never-virtualized). |

> **Careful with `ContainerWhitelist` and `ItemBlacklist`:** `Container_Base` and
> `ExpansionEntityStoragePlaceholder` belong in **`ItemBlacklist`**, not in the whitelist.
> Swapping them whitelists every container class in the game (`IsKindOf` matches all
> descendants) and removes the protection for nested containers. The leaf-hook check keeps
> most of them from actually virtualizing, but the log fills with
> `Whitelisted class without leaf store hook: …` and the nesting guard is gone.

### One-shot admin triggers

| Key | Default | Meaning |
|-----|---------|---------|
| `RunSelfTestOnStart` | `0` | `1` runs the M0 self-test suite at mission start (serializer round-trip, corruption handling) and logs the results. |
| `RunMaterializeAllOnStart` | `0` | **Graceful-uninstall trigger.** `1` re-materializes every virtualized container at start, then auto-resets to `0`. First stage of the documented two-stage uninstall — never remove the mod with `.dat` files still virtualized. |

---

## Which containers actually get virtualized

A container only becomes virtual once it has an **idle stamp**, and it only gets one when it
is interacted with — opened, restored, or marked dirty. A container that was placed and never
opened is invisible to the system: no stamp, no idle sweep, no virtualization, and therefore
no *Inhalt auspacken* action on it.

That is why six identical shelves can behave differently: only the one you opened and filled
is affected. Empty containers are skipped as well.

The only mechanism that would also catch never-opened containers is the **cold sweep** over
the whole registry (`ColdVirtualizeEnabled`). It is off by default. Turning it on makes
untouched containers eligible after `ColdVirtualizeMinutes`.

## Unpacking a closed container (fixed 2026-08-23)

Using *Inhalt auspacken* on a **closed** A6 Military Crate or barrel used to dump the entire
contents on the ground while the crate stayed shut.

A closed container accepts no cargo:

```
Barrel_ColorBase.CanReceiveItemIntoCargo()  -> only when IsOpen()
A6_Openable_Base.CanReceiveItemIntoCargo()  -> return IsOpen();
A6_Openable_Base.Close()                    -> LockInventory(HIDE_INV_FROM_SCRIPT)
```

Every insert failed and the ground fallback fired for each item individually. Opening the
container by hand never showed the problem, because `Open()` calls `super.Open()` first and
only then triggers the restore — by that point the container is already open. The manual
action called the restore directly on a closed container.

`RequestRestore()` now opens the container itself. The order matters: the state is set to
`RESTORING` **before** opening, because all three open hooks call `OnContainerOpened()` and
would otherwise recurse into a second job.

> If something still lands on the ground, the server log now says
> `RESTORE FALLBACK: '<class>' could not be restored into its cargo`. That points at a
> different cause, for example a full or too small container.

## Code locks are never virtualized

A locked container **is** virtualized — its contents still move into the `.dat`. What is never
touched is the **lock itself**.

This matters because the lock *is* the access control. The CodeLock mod defines the locked
state purely by the attachment's existence:

```c
bool IsCodeLocked() {
    if (GetCodeLock()) return true;
    return false;
}
```

If virtualization deleted that attachment, the chest would not merely lose its lock — it would
be **unlocked for every player**. So any attachment sitting in a lock slot is skipped by both
the snapshot and the container-emptying step, and stays physically attached while the contents
are virtualized. `IsCodeLocked()` keeps returning `true`.

Protected slots (hard-coded, **not** configurable):

| Slot | Covers |
|------|--------|
| `Att_CombinationLock` | vanilla `CombinationLock` / `CombinationLock4`, the CodeLock mod, `ExpansionCodeLock`, A6 storages |
| `CodeLock` | secondary slot used by some A6 storage objects |

The list is deliberately **not** driven by `SlotBlacklist`: whether a chest stays locked is an
access-control invariant, not a preference. A typo in `Settings.json` must not be able to
unlock every secured container on the server. Matching is by **slot**, not by class, because
the lock implementations share no common base class — `ExpansionCodeLock` extends `ItemBase`,
not `CombinationLock`.

Affected in practice are the A6 openable storages (`A6_Openable_Base`,
`A6_Openable_Placeable_Base`), which accept code locks and are whitelisted. Locks on **fences
and tents** were never affected: `TentBase` extends `ItemBase`, not `Container_Base`, so
virtualization cannot reach them.

---

## Log lines worth knowing

All of these go to the server RPT.

| Line | Meaning | What to do |
|------|---------|------------|
| `RESTORE FALLBACK: '<class>' could not be restored into its <slot/cargo> - dropped on the GROUND at <pos> (hexId …)` | An item could not be put back where it came from and was placed on the ground instead. | Check whether the target container still exists and has room. Repeated hits on the same class point at a config or mod-set change. |
| `RESTORE LOST: '<class>' … and the ground fallback also failed` | Item could be neither restored nor dropped. | The class is probably gone from the mod set. Check `hexId` against the `.dat`. |
| `BUG: lock '<class>' in slot '<slot>' … reached the snapshot despite the unconditional slot guard` | Should be impossible. A lock is about to be virtualized, which would unlock the container. | Report it — this is a code bug, not a config issue. |
| `Whitelisted class without leaf store hook: <class> — virtualization rejected` | Class is whitelisted but has no script-side leaf hook, so it is not virtualized. | Either remove it from the whitelist or add the three leaf overrides. Mass occurrences usually mean `Container_Base` ended up in the whitelist. |
| `Load matrix E4 (flag set, no file, no .bak) for <hexId> — container stays empty+flagged` | The container is flagged as virtualized but its data file is missing. **Contents are lost.** | Investigate the `Containers/` directory; check for wipes or manual deletions between restarts. |

Until this logging existed, a failed restore fell through to the ground **silently** — which is
exactly how "the code locks just vanish" could happen without a single line in the log.

---

## Standalone guarantee

The core loads and runs on a pure vanilla server:

| Environment | If absent | If present |
|-------------|-----------|-----------|
| **Vanilla only** | — | Full function for Barrel / SeaChest / WoodenCrate |
| **CF** | No effect — the core calls no CF API | CF mod-item data (Terje, Expansion skins…) rides inside each item's native store stream and round-trips losslessly |
| **Expansion** | No effect — blacklist entry is a soft string match that never resolves | Blacklist blocks double-virtualization |
| **A6 / Psyern** | Core runs; those whitelist entries never match; compat PBO simply not installed | Install the matching compat PBO for open/close hooks + whitelist defaults |

Because the core avoids CF ModStorage, its virtualization flag + storage ID live in the vanilla entity store stream (uninstall handling is a documented two-stage exit). Naming follows the project rules: classes `DMEVS_`, enums `EDMEVS_`, modded members `m_DMEVS_`, RPC IDs ≥ 10000.

---

**Related:** [[Secure Container]] · [[Server Setup]] · [[Performance and Scaling]] · [[Config Reference]] · [[Troubleshooting]]
