# Server Setup

DME-WAR keeps all runtime state and configuration as JSON files under `$profile:DeadmansEcho/War/`. This page inventories every persistent file by category, documents the sub-directory layout, and gives mod load-order and signing guidance. For a one-line-per-file lookup with links to the owning system page, see [[Config Reference]]. All files are created automatically on first start — see [[Getting Started]].

## Persistent Files (`$profile:DeadmansEcho/War/`)

### Core Files

| File | Purpose |
|------|---------|
| `POIState.json` | Zone ownership state (Zone1–Zone6) with timestamps |
| `faction_points.json` | Shared faction points (EAST/WEST), clamped to 250000 |
| `POIs.json` | Objective positions, durations, object types per zone |
| `dme_warzones.json` | Warzone overlay / map polygon config |
| `Warzone.json` | PvP/PvE zone rules |

### AI & Combat

| File | Purpose |
|------|---------|
| `AI.json` | AI spawn settings (guards, bandits) |
| `ai_backup.json` | AI backup request config (costs, loadouts, spawn points) |
| `ai_backup_state.json` | Runtime state (cooldowns, active locks) |
| `ai_ranks.json` | AI stat multipliers per rank (HP, accuracy) |

### Loot & Economy

| File | Purpose |
|------|---------|
| `Crates.json` | POI crate spawn config (interval, despawn, loot mapping) |
| `LootPresets.json` | Loot presets referenced by `Crates.json` (POI crates only — boss loot uses `Boss/LootRewards.json`) |
| `CrateState.json` | Runtime crate schedule / active-crate state |

### UI & Notifications

| File | Purpose |
|------|---------|
| `UI.json` | Client UI settings (nametag rank display) |
| `DME_Tags.json` | Nametag config (admin IDs, feature toggles) |
| `war_webhook.json` | Discord webhook config (URL, templates, colors) |
| `teleport_config.json` | Fast travel / teleport config |
| `roadblock_state.json` | Roadblock system state |

### Subdirectories

| Path | Purpose |
|------|---------|
| `Players/<steam64>.json` | Per-player persistence (alignment, faction, rank) |
| `Boss/boss_config.json` | Boss mission definitions |
| `Boss/BossSpawnLocation.json` | Altar summon points — per `SpawnID`: `BossName`, `Altar` (class/position/orientation), `RequiredFigure`, `BossSpawnArea`. Auto-created as an 11-entry template with all positions at `0 0 0` |
| `Boss/LootRewards.json` | Boss rewards, schema Version 2: `Rewards[]` per `BossClass` with `MinDrops`/`MaxDrops`/`AllowDuplicates`/`GuaranteedItems`/weighted `Items[]`. Single source for crate loot **and** the Boss-Tree menu preview |
| `Boss/boss_cooldown.json` | Boss cooldown state |
| `Boss/boss_live.json` | Live boss status sidecar for external tools |
| `Boss/TreeProgress/<steam64>.json` | Per-player Boss-Tree kill progress |
| `Boss/PlayerCallCooldowns/<steam64>.json` | Per-player boss-call cooldowns |
| `ExpBridge/*.json` | Expansion market/quest integration configs |

> All state files are JSON. Faction points can be rebuilt from `Players/*.json` if manually edited, and zone ownership carries `LastCapturedAt` and `LastChangeAt` timestamps that drive the auto-neutral and cooldown logic (see [[Zone Capture]]).

## Secure Container Storage (separate path)

The standalone [[Secure Container]] sub-mod does **not** use the `War/` tree. It serializes each player's container contents to a per-player `.dat` at `$profile:DME_Secure_Container/dmee_storage/profiles/<steam64>.dat` via `FileSerializer`, using the plaintext Steam64 id as the key (matching the `War/Players/<steam64>.json` convention). Writes are atomic (`.temp` → copy + `.bak`); corrupt files are renamed, not deleted.

## Mod Load Order & Signatures

> The items below marked *(recommendation)* are general server best-practice, not values hard-enforced by the mod's `config.cpp`. Enforce them through your launch parameters / mod order.

- **CF first.** Community Framework is a hard requirement (RPC compatibility) and must load before DME-WAR.
- **Expansion before DME-WAR** *(recommendation).* If you run Expansion, load it ahead of DME-WAR so Expansion classes (AI, market, vehicles) are available. Note that DME_War's `config.cpp` does **not** list a `DayZExpansion` addon in `requiredAddons[]`, so Expansion load order is **not** engine-guaranteed — the HeliBackup `DMEW_HB_FakeHeli` references an Expansion vehicle model (`DayZExpansion\Vehicles\Air\Uh1h\Uh1h.p3d`) with no real vanilla fallback, so you must guarantee the order yourself.
- **Recommended order** *(recommendation):* `CF` → `Expansion` (optional) → `DME_Collection` (optional, altar model) → `DME_War` and its sub-mods.
- **Sub-mods are separate PBOs.** DME_Secure_Container, DME_Virtual_Storage, DME_Anomaly, DME_Nuke, DME_Custom_Sets, and DME_Startscreen ship as their own PBOs; load them alongside the main `DME_War` PBO. The Secure Container ships **two** PBOs (assets `A6_SecureContainers` + code `DME_Secure_Container`).
- **Terje is optional and pack-time gated.** DME_Secure_Container's Military/Special container variants are guarded by `#ifdef TerjeRadiation`, which is evaluated at **PBO pack time**; `TerjeRadiation` is not listed in `requiredAddons[]`.
- **`DME_Collection` before `DME_War`** *(recommendation, asset dependency).* The boss altars (`DMEW_BossAltar`, `DMEW_BossAltar_King`) use `dme_collection\models\altar.p3d`, the only altar model that carries the figure proxy. `DME_Collection` is deliberately **not** in `requiredAddons[]` so DME_War still loads without it — but then the altars have no model.
- **Do not load the original `A6_SecureContainers` mod.** The Secure Container asset PBO replaces it (same `CfgPatches` class, same prefix). Loading both gives the player two secure container slots and a second, competing starter-container spawner — see [[Secure Container]].

### Ninjins PvP/PvE — V3 required

DME-WAR's optional Ninjins integration targets **V3 only**. V1 (`NinjinsPvPPvE`) is no longer
supported by the current build.

| Requirement | Why |
|-------------|-----|
| Load `Ninjins_Core` + `Ninjins_PvP_PvE_Upgraded_Zones` | V3 split the old single mod; the integration hooks live in `Ninjins_Core` |
| **`Ninjins_Core` must load before `DME_War`** | The integration is an `override` of a virtual `PlayerBase` method. Wrong order = hard compile abort |
| Same for `Ninjins_LeaderBoard` | Also migrated to V3 and uses the same `PlayerBase` hooks |

Running V1 with a V3 build is the dangerous case: there is **no compile error**, the guarded
code is simply removed by the preprocessor and the integration is silently gone. If Ninjins is
not installed at all, the blocks drop out cleanly and DME-WAR runs unaffected.

Two behaviour notes for V3:

- The **raid zone** type no longer exists (`SafeZone` / `PvPZone` / `PvEZone` / `Visual`). Any
  leaderboard rule referring to `"raid"` stops matching.
- `SafeZone` is new and is deliberately not mapped onto PvE in the tracking cache.
- **Signatures** *(recommendation):* sign all server mods per your normal DayZ deployment workflow. Signing specifics are deployment-dependent and are not defined by the mod.

**Related:** [[Getting Started]], [[Config Reference]], [[Performance and Scaling]], [[Troubleshooting]], [[Secure Container]]
