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
- **Item whitelist / blacklist** — `CanReceiveItemIntoCargo()` honours a configurable `ItemList` + `ItemListMode`.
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

The mod ships as **two PBOs**:

| PBO | `$PBOPREFIX$` | Contents |
|-----|---------------|----------|
| Assets | `A6_SecureContainers` | the five case models, reused **unchanged** |
| Code | `DME_Secure_Container` | `config.cpp` + all scripts (`3_Game` / `4_World` / `5_Mission`) |

> The asset PBO keeps the `A6_SecureContainers` prefix on purpose: the binarized `.p3d` files reference their materials and textures by absolute virtual path (`A6_SecureContainers\Assets\...`) and cannot be edited, so the assets must ship under that exact prefix. Everything else — scripts, config classes, the slot, `CfgPatches` / `CfgMods` — is DME-owned.

**TerjeRadiation** is an **optional** dependency, required only for the Military/Special variants and the radiation-decontamination patch (`#ifdef TerjeRadiation`).

---

## Status

**Code-complete.** Requires a DayZ Tools compile, PBO packing, and in-game verification before live use. The full design and migration specification lives in `DME_Secure_Container/DME_SecureContainer_Storage_Plan.md`.

---

**Related:** [[Getting Started]] · [[Server Setup]] · [[Virtual Storage]] · [[Config Reference]] · [[Troubleshooting]] · [[Home]]
