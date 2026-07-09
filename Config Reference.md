# Config Reference

Every JSON config DME-WAR reads lives under `$profile:DeadmansEcho/War/`. This page is a lookup index: each file, a one-line purpose, and the wiki page for the system that owns it. All files auto-generate on first start (see [[Getting Started]]); for the raw directory layout and load order, see [[Server Setup]].

> **Never edited a config before? Start here: [[Editing Configs]]** — it teaches JSON basics, safe editing, how to apply changes, and how to avoid the mistakes that break a file. Every setting below is explained field-by-field on the detailed pages.

## Detailed setup guides (every field explained)

Beginner-friendly, field-by-field guides — each with what every setting does, its default, valid range, and a full annotated example:

| Guide | Covers |
|-------|--------|
| **[[Editing Configs]]** | **Read first** — JSON basics, safe editing routine, validating, applying changes |
| [[Config Zones and Objectives]] | `POIs.json`, `Warzone.json` / `dme_warzones.json` |
| [[Config AI]] | `AI.json`, `ai_backup.json`, `ai_ranks.json` |
| [[Config Loot and Crates]] | `Crates.json`, `LootPresets.json` |
| [[Config Boss]] | `Boss/boss_config.json`, `Boss/LootRewards.json`, `Boss/DMEBossRewards.json` |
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
| `LootPresets.json` | Loot presets referenced by `Crates.json` and Boss rewards | [[Zone Capture]] |

## UI & Notifications

| File | Purpose | System |
|------|---------|--------|
| `UI.json` | Client UI settings (nametag rank display) | [[Nametags and HUD]] |
| `DME_Tags.json` | Nametag config (admin IDs, feature toggles) | [[Nametags and HUD]] |
| `war_webhook.json` | Discord webhook config (URL, templates, colors) — reports zone captures/sabotage | [[Zone Capture]] |
| `teleport_config.json` | Fast travel / teleport config | [[Map-Link]] |
| `roadblock_state.json` | Roadblock system state | [[Server Setup]] |

## Per-Player State

| File | Purpose | System |
|------|---------|--------|
| `Players/<steam64>.json` | Per-player persistence: `PlayerName`, `Faction`, `Alignment`, `FactionChangeCooldownUntil`, `TeamKills` | [[Faction System]] |
| `Boss/TreeProgress/<steam64>.json` | Per-player Boss-Tree kill progress | [[Boss System]] |

## Boss (`Boss/`)

| File | Purpose | System |
|------|---------|--------|
| `Boss/boss_config.json` | Boss mission definitions (HP, loadouts, accuracy, damage multipliers, per-hit cap, waypoints, tree position, `CallRadius`, `Boss_Call_Cooldown_Per_Player_Seconds`) | [[Boss System]] |
| `Boss/LootRewards.json` | Boss reward-crate presets (weighted-random / guaranteed loot) | [[Boss System]] |
| `Boss/DMEBossRewards.json` | Boss-Tree menu loot **preview** items (6 class names per boss, shown as 3D previews) | [[Boss System]] |
| `Boss/boss_cooldown.json` | Boss cooldown state | [[Boss Call and Spawn]] |

> Boss Call radius and cooldown fields (`CallRadius`, `BossWaypointsPoints`, `Boss_Call_Cooldown_Per_Player_Seconds`) live inside `boss_config.json` — the on-demand summon mechanic is documented in [[Boss Call and Spawn]].

## Expansion Integration

| File | Purpose | System |
|------|---------|--------|
| `ExpBridge/*.json` | Expansion market/quest integration configs (faction/rank-gated trading, quest → faction point rewards) | [[Faction System]] |

## Notes

- Both boss config files and both boss loot files are **schema-versioned and auto-migrated** on load — never lower a `Version` field manually, and keep a backup before editing (see [[Boss System]] for the version history).
- `LootPresets.json` is shared between POI crates and boss rewards; `DMEBossRewards.json` (menu previews) is separate from `LootRewards.json` (actual crate loot).
- `roadblock_state.json` and `teleport_config.json` back auxiliary systems that do not yet have a dedicated wiki page; manage them from [[Server Setup]] / [[Map-Link]].
- The [[Secure Container]] sub-mod uses a per-player `.dat` outside this tree — it is **not** JSON and is not listed here (path: `$profile:DME_Secure_Container/dmee_storage/profiles/<steam64>.dat`).

**Related:** [[Server Setup]], [[Boss System]], [[Zone Capture]], [[AI Backup]], [[Faction System]], [[Nametags and HUD]]
