# Config Reference

Every JSON config the **DME_War core mod** reads lives under `$profile:DeadmansEcho/War/`. The **sub-mods use their own profile locations**: DME_Nuke uses `$profile:DeadmansEcho/Nuke/`, Virtual Storage uses `$profile:DME_Virtual_Storage/`, the Startscreen uses `$profile:DeadmansEcho/StartScreen/` (config) plus `$profile:DME_Startscreen/Players/` (per-player state), Custom Sets uses `$profile:DeadmansEcho/CustomSets/`, and MapLink stores its config in the DME_Api storage (see the sub-mod table below). This page is a lookup index: each file, a one-line purpose, and the wiki page for the system that owns it. Most files auto-generate on first start (see [[Getting Started]]); for the raw directory layout and load order, see [[Server Setup]].

> **Never edited a config before? Start here: [[Editing Configs]]** — it teaches JSON basics, safe editing, how to apply changes, and how to avoid the mistakes that break a file. Every setting below is explained field-by-field on the detailed pages.

## Detailed setup guides (every field explained)

Beginner-friendly, field-by-field guides — each with what every setting does, its default, valid range, and a full annotated example:

| Guide | Covers |
|-------|--------|
| **[[Editing Configs]]** | **Read first** — JSON basics, safe editing routine, validating, applying changes |
| [[Config Zones and Objectives]] | `POIs.json`, `Warzone.json` / `dme_warzones.json` |
| [[Config AI]] | `AI.json`, `ai_backup.json`, `ai_ranks.json` |
| [[Config Loot and Crates]] | `Crates.json`, `LootPresets.json` |
| [[Config Boss]] | `Boss/boss_config.json`, `Boss/LootRewards.json`, `Boss/BossSpawnLocation.json` |
| [[Config UI and Notifications]] | `UI.json`, `DME_Tags.json`, `war_webhook.json`, `teleport_config.json` |
| [[Config Expansion Bridge]] | `ExpBridge/*.json` (market/quest integration) |
| [[Config Sub-Mods]] | Secure Container, Startscreen, Virtual Storage settings |
| [[Config State Files]] | Auto-managed runtime files — **do not edit** (delete-to-reset only) |

---

## File index

The tables below are a quick lookup: which file does what, and where its detailed guide is.

## Core / Zones

| File | Purpose | System |
|------|---------|--------|
| `POIState.json` | Zone ownership state (Zone1–Zone6) with timestamps | [[Zone Capture]] |
| `POIs.json` | Objective positions, per-node object types, and configurable durations/cooldown per zone | [[Zone Capture]] |
| `Warzone.json` | PvP/PvE zone rules | [[Zone Capture]] |
| `faction_points.json` | Shared EAST/WEST faction points, clamped to 250000 | [[Faction System]] |
| `dme_warzones.json` | Warzone overlay / map polygon config | [[Nametags and HUD]] |

## AI & Combat

| File | Purpose | System |
|------|---------|--------|
| `AI.json` | AI spawn settings (guards, bandits) | [[AI Backup]] |
| `ai_backup.json` | AI backup request config (costs, loadouts, spawn points) | [[AI Backup]] |
| `ai_backup_state.json` | Runtime state (cooldowns, active locks) | [[AI Backup]] |
| `ai_ranks.json` | AI stat multipliers per rank (HP, accuracy) | [[AI Backup]] |

## Loot & Economy

| File | Purpose | System |
|------|---------|--------|
| `Crates.json` | POI crate spawn config (interval, despawn, loot mapping) | [[Zone Capture]] |
| `LootPresets.json` | Loot presets referenced by `Crates.json` (POI crates only) | [[Zone Capture]] |
| `CrateState.json` | Runtime crate schedule/active-crate state — do not edit | [[Config State Files]] |

## UI & Notifications

| File | Purpose | System |
|------|---------|--------|
| `UI.json` | Client UI settings (nametag rank display) | [[Nametags and HUD]] |
| `DME_Tags.json` | Nametag config (admin IDs, feature toggles) | [[Nametags and HUD]] |
| `war_webhook.json` | Discord webhook config (URL, templates, colors) — reports zone captures/sabotage | [[Zone Capture]] |
| `teleport_config.json` | Fast travel / teleport config | [[Config UI and Notifications]] |
| `roadblock_state.json` | Roadblock system state | [[Server Setup]] |

## Per-Player State

| File | Purpose | System |
|------|---------|--------|
| `Players/<steam64>.json` | Per-player persistence: `PlayerName`, `Faction`, `Alignment`, `FactionChangeCooldownUntil`, `TeamKills` | [[Faction System]] |
| `Boss/TreeProgress/<steam64>.json` | Per-player Boss-Tree kill progress — do not edit | [[Config State Files]] |
| `Boss/PlayerCallCooldowns/<steam64>.json` | Per-player boss-call cooldowns (boss class → unix expiry); delete to reset | [[Boss Call and Spawn]] |

## Boss (`Boss/`)

| File | Purpose | System |
|------|---------|--------|
| `Boss/boss_config.json` | Boss mission definitions (HP, loadouts, accuracy, damage multipliers, per-hit cap, waypoints, tree position, `CallRadius`, `Boss_Call_Cooldown_Per_Player_Seconds`, and the beacon fields `SummonObjectClass` / `SummonWarningSeconds` / `SummonApproachDistance` / `SummonBroadcastRadius`) | [[Boss System]] |
| `Boss/BossSpawnLocation.json` | Altar summon points — per `SpawnID`: the `BossName`, the `Altar` block (class name, position, orientation), the `RequiredFigure` and the `BossSpawnArea`. Auto-created as an 11-entry template with all positions at `0 0 0`, so it is **not** usable until you fill them in | [[Boss Figures]] |
| `Boss/LootRewards.json` | Boss rewards, schema **Version 2**: one `Rewards[]` entry per `BossClass` with `MinDrops`, `MaxDrops`, `AllowDuplicates`, `GuaranteedItems` and a weighted `Items[{ClassName, Weight}]` pool. Single source for both the reward crate and the Boss-Tree menu preview | [[Boss System]] |
| `Boss/boss_cooldown.json` | Boss cooldown state | [[Boss Call and Spawn]] |
| `Boss/boss_live.json` | Live boss status sidecar for external tools — do not edit | [[Config State Files]] |

> Boss Call radius and cooldown fields (`CallRadius`, `BossWaypointsPoints`, `Boss_Call_Cooldown_Per_Player_Seconds`) live inside `boss_config.json` — the on-demand summon mechanic is documented in [[Boss Call and Spawn]]. The beacon variant (a world object with a hold action, a pre-warning delay and the boss walking in) is configured per boss through the `Summon*` fields of the same file.

## Expansion Integration

| File | Purpose | System |
|------|---------|--------|
| `ExpBridge/*.json` | Expansion market/quest integration configs (faction/rank-gated trading, quest → faction point rewards) | [[Faction System]] |

## Sub-mod configs (outside `War/`)

| File | Purpose | System |
|------|---------|--------|
| `DeadmansEcho/Nuke/nuke_config.json` | Nuke targets + ControlCenter position. **Read by two consumers:** the DME_Nuke effect mod and the DME_War mission service (`DMEW_NukeMissionConfigService`). The War service does **not** auto-create it — without the file (or with `ControlCenterPos` unset) the server logs "ControlCenter spawn skipped" and no control center spawns. | [[Nuke System]] |
| `DeadmansEcho/Nuke/nuke_state.json` | Persistent nuke fallout state | [[Nuke System]] |
| `DeadmansEcho/CustomSets/dme_custom_sets.json` | Custom Sets definitions | [[Custom Sets]] |
| `DeadmansEcho/StartScreen/config.json` (+ `Loadouts.xml`, `Respawns.xml`) | Startscreen config | [[Startscreen]] |
| `DME_Startscreen/Players/<steam64>.json` | Startscreen per-player state (faction/spawn choices) | [[Startscreen]] |
| `DME_Virtual_Storage/Settings.json` (+ `Containers/`) | Virtual Storage admin settings and binary container data | [[Virtual Storage]] |
| MapLink config | Not a profile file — lives as the Globals document `"MapLink"` in the DME_Api storage (schema `Schema/MapLink.json`) | [[MapLink Configuration]] |

## Standalone server mods (own config roots)

| File(s) | Purpose | System |
|---------|---------|--------|
| `DeadmansEcho/AIMission/MainConfig.json` | Dynamic AI missions — settings, missions, loadouts, rewards, loot (auto-migrates from legacy `$profile:/AIMissions/`) | [[AI Missions]] |
| `DeadmansEcho/dme_creep*.json` (7 files) + `dme_weather_warning.json` | CreepV2 sound system — zones, actions, buildings, proximity, random-player, time-of-day, weather, admins | [[CreepV2]] |
| `DeadmansEcho/PsysEvents/*.json` (7 files + 3 cooldown states) | Custom Events — Zombie Waves, Overload, CodeBreaker, Heli Event | [[Custom Events]] |
| `DeadmansEcho/TeleportOverhaul/*.json` (4 files) | F2 teleport menu, world teleports, preload, prohibited zones — **not** the same file as `War/teleport_config.json`! | [[Teleport Overhaul]] |
| `PsysVoteSystem/Config.json` + `DeadmansEcho/Votes/` (state) | Vote reward system | [[Companion Mods]] |
| `DeadmansEcho/PsyernsRadioShow/*.json` (2 files) | Radio stations + track lists | [[Companion Mods]] |
| `DeadmansEcho/PsyernsFramework/*.json` (2 files) | Psyerns Framework endpoints/alerts + AuctionHouse | [[Companion Mods]] |

## Notes

- The boss config files are **schema-versioned and auto-migrated** on load — never lower a `Version` field manually, and keep a backup before editing (see [[Boss System]] for the version history).
- `LootPresets.json` is used **only for POI crates** (`Crates.json` maps POI types to its presets). Boss loot comes exclusively from `Boss/LootRewards.json`.
- **`Boss/DMEBossRewards.json` no longer exists.** It was the old menu-preview file and is now only read once as a migration source: its entries are converted into the `Rewards[]` structure of `LootRewards.json`, the original is copied to `DMEBossRewards.json.migrated` and then deleted. An old preset-style `LootRewards.json` (with `Presets{}` instead of `Rewards[]`) is likewise set aside as `LootRewards.json.presets.bak`.
- `teleport_config.json` is documented field-by-field in [[Config UI and Notifications]]. `roadblock_state.json` backs an auxiliary system without a dedicated wiki page; manage it from [[Server Setup]].
- The [[Secure Container]] sub-mod uses a per-player `.dat` outside this tree — it is **not** JSON and is not listed here (path: `$profile:DME_Secure_Container/dmee_storage/profiles/<steam64>.dat`).

**Related:** [[Server Setup]], [[Boss System]], [[Zone Capture]], [[AI Backup]], [[Faction System]], [[Nametags and HUD]]
