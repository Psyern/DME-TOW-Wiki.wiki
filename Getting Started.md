# Getting Started

DME-WAR is a server-authoritative faction warfare system for DayZ (Enfusion / Enforce Script). Players join **EAST** or **WEST** — or go outlaw as **BANDIT** — capture objective zones, earn faction points, climb ranks, and fight boss missions with a per-player progression tree. This page covers what the mod is, what it needs, and what happens on first boot.

## What Is DME-WAR

DME-WAR adds competitive territory control to DayZ servers. Players join EAST or WEST, capture zones through a multi-step objective flow, earn faction points, and unlock rank-based features. All gameplay logic is server-authoritative with CAS-style concurrency protection.

**Core capture loop per zone:**

1. **Power Switch** — activate the control panel (5s hold)
2. **Triangulation 1 → 2 → 3** — activate antennas in sequence (15s each, configurable)
3. **Main Objective** — activate the radio station to capture (25s, configurable)

After a successful capture the zone flips ownership and triggers announcements, sounds, AI reinforcements, and Discord webhooks. The full capture mechanics live in [[Zone Capture]]; faction alignment, ranks, and the BANDIT outlaw rules are in [[Faction System]].

## Prerequisites

| Requirement | Needed | Notes |
|---|---|---|
| DayZ Dedicated Server | Required | 1.28+ minimum; 1.29+ recommended (the codebase targets the 1.29 script API) |
| Community Framework (CF) | Required | For RPC compatibility — must load before DME-WAR |
| DayZ Expansion | Optional | Enables chat, AI, market, and quest integrations |

Without Expansion the core warfare loop still runs; the Expansion-backed features listed under **Integrations** below are simply skipped.

## First Boot

DME-WAR is config-driven and self-provisioning — you do not need to hand-author configs to boot the server. On the first server start:

- All state and config files are created as JSON under `$profile:DeadmansEcho/War/`.
- `Boss/boss_config.json` is auto-created with a starter template if missing. All fields are validated/normalized on load; missing fields are filled with defaults and the file is resaved.
- `Boss/LootRewards.json` is auto-created as an empty schema-Version-2 template (`Rewards[]`). Add one entry per boss class to define its loot — the same entries drive both the reward crate and the 3D loot preview in the Boss Tree menu. An older `Boss/DMEBossRewards.json` is migrated into it automatically and then removed.
- `Boss/BossSpawnLocation.json` is auto-created with 11 altar entries, but **all positions are `0 0 0`** — the altars stay unusable until you enter real coordinates.
- Zone ownership, shared faction points, and per-player state initialize empty and populate as players connect and play.

Recommended flow: start the server once, stop it, then tune the generated files. The full file inventory and directory layout is documented in [[Server Setup]], and every JSON config is indexed with its owning system in [[Config Reference]].

## Integrations

DME-WAR integrates with several external systems when they are present:

| Integration | Purpose |
|---|---|
| **Expansion Chat** | Yellow feedback messages |
| **Expansion AI** | AI spawning, faction assignment, backup system |
| **Expansion Market** | Faction/rank-gated trading via ExpBridge |
| **Expansion Quests** | Quest completion → faction point rewards |
| **Discord Webhooks** | Zone capture (and BANDIT sabotage) notifications |
| **COT (Community Online Tools)** | Admin module for faction/point management |

## Next Steps

- Install and order your mods, then review every persistent file: [[Server Setup]]
- Learn the faction model that every other system plugs into: [[Faction System]]
- Understand the capture loop in detail: [[Zone Capture]]
- Look up any config file and its owning system: [[Config Reference]]

**Related:** [[Server Setup]], [[Faction System]], [[Zone Capture]], [[Config Reference]], [[Home]]
