# Virtual Storage

`DME_Virtual_Storage` (prefix **DMEVS**) is a server-side container-virtualization system. When a whitelisted world container is **closed**, its entire inventory tree — attachments and cargo, recursively — is serialized into a binary `.dat` file in the server profile and the real entities are deleted from the world. When the container is **opened** again, the contents are restored in throttled, staged batches. This takes the container's items off the Central Economy, network replication and the server tick while it sits closed, without players losing items or item state.

Design priorities, in order: **data integrity** (no item loss, no dupes, even on a crash mid-step) → **foreign-mod preservation** (ModStorage data from Terje, Expansion and any CF mod survives the round-trip) → **performance** (no per-frame code, batched I/O, staged spawning, gated logs).

> **Out of scope by design:** no external database (the "database" is binary files under `$profile:DME_Virtual_Storage\`), no client UI, no decay simulation while virtualized (items are frozen), and player inventories are never touched — world containers only.

---

## What it does

- **Close → virtualize:** snapshot the inventory tree in memory, write it atomically to `.dat` (with `.bak` rotation and a header read-back check), and only **then** delete the real entities. If any write step fails, the transaction aborts and the items stay physical — nothing is deleted before the file is verified.
- **Open → restore:** validate the file header (magic / version / storage ID), then spawn a bounded number of root subtrees per tick, re-apply engine-side state (health per zone, quantity, ammo, wetness, temperature, food stage, lifetime…) and replay each item's native `OnStoreSave` stream, before releasing the lock.
- **Auto-close:** containers without an open/close API (e.g. SeaChest, WoodenCrate) virtualize on a configurable idle timer and are re-materialized on demand through a "restore contents" action; barrels and A6/Psyern furniture hook their real Open()/Close().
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

| Whitelist base | Covers | Provided by |
|----------------|--------|-------------|
| `Barrel_ColorBase` | Barrel Blue/Green/Red/Yellow | Core PBO |
| `SeaChest` | SeaChest (idle-timer path) | Core PBO |
| `WoodenCrate` | WoodenCrate (idle-timer path) | Core PBO |
| `A6_Openable_Base` | A6 safes, lockers, cabinets, vaults, refrigerator, rifle safes | A6 compat PBO |
| `A6_Openable_Placeable_Base` | A6 Military Storage Crate | A6 compat PBO |
| `Psyern_Object_metal_shelf_1/2/3` | Psyern metal shelves | Psyern compat PBO |

An **item blacklist** keeps whole item subtrees physical if they contain a `Container_Base`, an `ExpansionEntityStoragePlaceholder`, or a live EnergyManager wiring connection — so nested containers and powered/plugged items are never torn apart or lost.

---

## The three PBOs

Virtual Storage ships as one standalone core plus two optional compatibility PBOs. The core is fully vanilla-capable; the compat PBOs add nothing but the hooks and whitelist entries for their target furniture mod, and are simply not installed if that mod is absent.

### 1. `DME_Virtual_Storage` (core)

The complete engine: 3_Game config/constants/logging, the manager state-machine, the `.dat` store, `modded class Container_Base` + `modded class Barrel_ColorBase`, the restore action, and the mission-server bootstrap. Vanilla-standalone.

```cpp
requiredAddons[] = { "DZ_Data" };
```

### 2. `DME_Virtual_Storage_A6` (optional)

Adds `modded class A6_Openable_Base` (Open/Close hooks with a store-load guard) plus the A6 whitelist defaults. World layer only.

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
