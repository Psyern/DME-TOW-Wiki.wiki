# Secure Container

`DME_Secure_Container` is a self-contained sub-mod that gives each player a personal secure container whose contents **persist through death** — independent of vanilla and Expansion entity storage. It was rebuilt standalone by absorbing the A6 Secure Containers base (both assets and scripts), so **no A6 dependency remains**. Instead of relying on Expansion's `EntityStorage`, each player's container contents are serialized to a private per-player `.dat` file under full DME control.

---

## Containers

The mod ships **five cases** that attach to the `SecureContainer` slot, plus two optional Terje-model variants:

| Case | Cargo size | Availability |
|------|-----------|--------------|
| Alpha | 2×2 | always |
| Beta | 3×2 | always |
| Epsilon | 4×2 | always |
| Gamma | 4×3 | always |
| Kappa | 4×4 | always |
| Military | 9×5 | optional, `#ifdef TerjeRadiation` |
| Special | 6×4 | optional, `#ifdef TerjeRadiation` |

All cases derive from a common `DME_SecureContainer_Base : Container_Base`. The five standard cases reuse the original A6 case models unchanged; the Military and Special variants use Terje models and are only compiled when TerjeRadiation is present.

### Container behaviour

The base class reimplements the four A6 features directly on `DME_SecureContainer_Base` (no A6 base class):

- **Indestructible** — `EEOnDamageCalculated()` returns `false`, backed by a config `DamageSystem` block (`hitpoints = 100000000`, FragGrenade armor).
- **Item whitelist / blacklist** — `CanReceiveItemIntoCargo()` honours a configurable `ItemList` + `ItemListMode` from `$profile:DME_Secure_Container/Settings.json` (`DME_SecureSettings`; `ItemListMode` `0` = no filter, `1` = blacklist, `2` = whitelist — the shipped default is **`1`** with `["Clothing", "Weapon_Base"]`). Field-by-field reference: [[Config Sub-Mods]].
- **Access lock** — cargo display, release and attachment detach are blocked while the owner is restrained or unconscious.
- **Lifetime refresh** — `OnWasAttached` / `OnWasDetached` maintain owner assignment and lifetime.

---

## Persistence

Container contents are serialized to a **per-player `.dat`** file via `FileSerializer`:

```
$profile:DME_Secure_Container/dmee_storage/profiles/<steam64>.dat
```

- **File key** = the plaintext **Steam64 id** (`PlayerIdentity.GetPlainId()`), matching the existing `War/Players/<steam64>.json` convention so the secure-container data sits 1:1 with the rest of the DME player storage.
- The `.dat` uses an explicit **version header** (`[int DME_STORE_VERSION]`) plus 32-bit-safe begin/end integrity markers, and a **skip-with-block-length** framing per item.
- Storage lives under `$profile:` because `CopyFile` / `DeleteFile` (needed for atomic writes and corruption handling) are only guaranteed there.

> **Directory creation:** `MakeDirectory` creates exactly **one** level and does **not** create
> missing parents. The path above is two levels below `$profile:`, so it is built level by
> level. Getting this wrong is silent and total: without the directory no `.dat` can be
> written, `FileExistsFor()` is always false, every connect looks like a fresh player, and
> everyone keeps receiving a new starter container. If the RPT shows
> `InitStorage: cannot write probe at: …`, that is exactly this failure.

### Captured state

A snapshot captures the **full item tree** recursively — health, quantity, ammo, liquids, agents, and nested cargo/attachments — so a restored container is byte-for-byte equivalent, not just a list of class names.

---

## Lifecycle

The container entity itself is **non-persistent** — the `.dat` file is the **single source of truth**:

| Event | Action |
|-------|--------|
| Disconnect | snapshot written to `.dat` |
| Death | snapshot written to `.dat` (taken before `super` in `EEKilled`) |
| Autosave | dirty snapshot written on the autosave tick |
| Connect | container restored from `.dat` (`OnClientReadyEvent`) |

Fill on connect is **idempotent** (guarded by a flag) and the live container is emptied after a disconnect-save, so no second copy of the contents can exist — this is the anti-dupe guarantee. Because the container is not written to CE persistence, there is no Expansion/A6 respawn race to produce an empty starter container.

---

## Robustness

- **Atomic-ish write** — data is written to a `.temp` file, then copied into place with a `.bak` kept as a fallback (always at least one valid state on disk).
- **Corrupt files are renamed, not deleted** — a bad `.dat` is moved aside (e.g. `.corrupt.<ts>`) rather than destroyed, so a valuable container is never silently wiped.
- **Removed item classes are skipped** — if an item's class no longer exists after a mod update, the skip-with-block-length framing steps over it without corrupting the rest of the stream.

---

## Packaging

The mod ships as **one** PBO with `$PBOPREFIX$ = DME_Secure_Container`.

This changed on 2026-08-21 (commit `c4b82fe`). Before that there were two PBOs, and the
asset PBO had to keep the prefix `A6_SecureContainers` because the binarized `.p3d` files
reference their textures by absolute virtual path. Those paths were then **binary-patched**
length-preserving — `a6_securecontainers\assets\` and `dme_secure_container\asset\` are both
exactly 27 bytes — so the models now point into the DME prefix and `A6_SecureContainers` is
no longer loaded at all.

> **The asset folder is called `Asset` with a capital A on purpose.** Written lowercase, the
> config path `...\asset` starts with `\a`, which is a C escape sequence and becomes byte
> `0x07` when packing. That corrupts every model path in the PBO. This has already happened
> once.

**TerjeRadiation** stays an **optional** dependency, required only for the Military/Special
variants and the radiation-decontamination patch (`#ifdef TerjeRadiation`).

### Two defects found on 2026-08-24

Both were caused by the standalone rebuild and are fixed in code, **not yet verified in-game**.

**Nothing could be put into a container.** The port took A6's item list
`{Clothing, Weapon_Base}` but set `ItemListMode` to `2` (whitelist) where A6 ships `1`
(blacklist). Instead of *everything except clothing and weapons*, only clothing and weapons
were allowed — and almost nothing of that fits a 2x2 Alpha case. `Load()` now detects this
exact fingerprint and corrects it; an unknown mode means *no filter* instead of *everything
forbidden*.

**The container was missing after every respawn.** `ShouldPreserveLoadoutItem()` in
DME_Startscreen sat entirely inside `#ifdef A6_SecureContainers`. That define came from the
**CfgPatches class name** of the A6 mod — the same auto-define mechanism that produces
`#ifdef TerjeRadiation`. Renaming the class removed the define, the function always returned
`false`, and the startscreen wiped the container on every spawn. Detection now works through
the slot name plus `IsKindOf`, without a compile-time dependency.

> `#ifdef <ModName>` fails **silently** when the other mod is renamed or removed — no compile
> error, no warning, the block simply disappears. Where such a block controls behaviour
> rather than merely wrapping optional code, use a runtime check instead.

### The original A6 mod must not be loaded alongside

The mod no longer carries the A6 identity: its `CfgPatches` class and `$PBOPREFIX$` are both
`DME_Secure_Container`, and the only thing left of A6 are the five alias classes
`A6_SecureContainer_Alpha … _Kappa`, which inherit 1:1 from the `DME_SecureContainer_*` classes so
already-persisted A6 items keep resolving. It is therefore **not** a name-level drop-in — loading the
original mod alongside is not blocked by the engine, and two things break if you do:

1. Both declare `SurvivorBase { attachments[] += {"SecureContainer"} }`. Config merging appends
   without deduplication, so the player gets **two secure container slots**, one of which can
   never be filled.
2. The original A6 scripts (`RetrieveSecureContainer`, …) keep running and spawn **their own**
   starter container into the same slot.

This cannot be fixed from script — config merging is finished before the first line of script
runs. `DME_ContainerStorageManager.DME_CheckSlotConflict()` therefore reports it at startup:

```
SLOT CONFLICT: 'SecureContainer' is declared 2x on SurvivorBase.
  -> The player gets 2 secure container slots; all but one stay empty and useless.
  -> Remove the original 'A6_SecureContainers' mod from -mod: the DME assets PBO replaces it.
```

A count of `0` is reported as well (`SLOT MISSING: 'SecureContainer' not declared on SurvivorBase`)
— that means the mod's PBO is not loaded at all.

---

## Status

**Code-complete.** Requires a DayZ Tools compile, PBO packing, and in-game verification before live use. The full design and migration specification lives in `DME_Secure_Container_Docs/DME_SecureContainer_Storage_Plan.md`.

---

**Related:** [[Getting Started]] · [[Server Setup]] · [[Virtual Storage]] · [[Config Reference]] · [[Troubleshooting]] · [[Home]]
