<p align="center">
  <img src="images/banner.png" alt="DME-WAR" width="820">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/DayZ-1.29+-0074D9?style=for-the-badge&logo=steam&logoColor=white" alt="DayZ 1.29+">
  <img src="https://img.shields.io/badge/Enforce_Script-Enfusion-FF851B?style=for-the-badge" alt="Enforce Script">
  <img src="https://img.shields.io/badge/Mod_Family-13_Mods-B22222?style=for-the-badge" alt="Mod Family">
</p>

# DME-WAR Wiki

Welcome to the documentation hub for the **DME mod family** — a server-authoritative faction-warfare ecosystem for DayZ built by **Psyern** for the **Deadmans Echo** community.

The suite started as a single warzone mod and grew into a family of interlocking systems: territory control, boss progression, a nuclear strike event, secure storage, custom gear bonuses, environmental anomalies, and travel. This wiki documents each one.

> **New here?** Start with **[[Getting Started]]** for installation and dependencies, then read **[[Faction System]]** — it is the backbone every other system plugs into.

---

## The Mod Family

| Mod | What it does | Page |
|-----|--------------|------|
| **DME_War** | Core warzone: EAST/WEST/BANDIT factions, zone capture, ranks, bosses, reinforcements | [[Faction System]], [[Zone Capture]], [[Boss System]] |
| **DME_Nuke** | Nuclear strike event — keycards, control center, bomber flyover, fallout | [[Nuke System]] |
| **DME_Secure_Container** | Personal secure containers that survive death (per-player `.dat`) | [[Secure Container]] |
| **DME_Startscreen** | Faction selection + spawn/loadout screen | [[Startscreen]] |
| **DME_Custom_Sets** | Gear/armor set bonuses — the "Boon & Bane" modifier system | [[Custom Sets]] |
| **DME_Anomaly** | Environmental anomalies: ElectroBall & ToxicWaste | [[Anomalies]] |
| **DME_Virtual_Storage** | Virtual item storage (+ optional A6 & Psyern furniture compatibility PBOs) | [[Virtual Storage]] |
| **DME_Map-Link** | Fast travel / server transfer with ticket economy — plus 3 optional compatibility PBOs in `DME_Map-Link_com` (DayZ Dog, Expansion Heli Terminal, Terje) | [[Map-Link]] |

### Standalone server mods (own repos, deployed alongside)

| Mod | What it does | Page |
|-----|--------------|------|
| **DME_AI_Mission** | Dynamic Expansion-AI missions with squads, markers and crate/vehicle/heli rewards (v2.1-DME rework) | [[AI Missions]] |
| **DME-CreepV2** | Ambient/creep sound system — 8 trigger subsystems, client UI presets | [[CreepV2]] |
| **DME_Custom_Events** | Server events: Zombie Waves, Overload Countdown, CodeBreaker, Heli Event | [[Custom Events]] |
| **DME_Teleport_Overhaul** | F2 teleport menu, world teleports, preload, prohibited zones | [[Teleport Overhaul]] |
| **DME-VoteSystemV2 / PsyernsRadioShowV2 / Psyerns_Framework** | Vote rewards, radio stations, server framework | [[Companion Mods]] |

*(DME_Weapons and StartScreenV2 are empty placeholder folders / work-in-progress. `DME_Currency` (cigarette currency items) and `DME_Zombies` (Diver and Psycho infected) are pure asset PBOs with no page yet; `DME_Collection` — the boss figures and altar — is covered by [[Boss Figures]]. `duration_help/` is a reference dump of the third-party "MerkZone KOTH" mod by Touchofdeath — not part of the DME mod family.)*

---

## Core Systems (DME_War)

DME_War is the largest mod and splits into several subsystems:

- **[[Faction System]]** — EAST vs WEST vs BANDIT, alignment, ranks, faction points, PvP rules
- **[[Zone Capture]]** — the multi-step objective flow (Power → Triangulation → Main Objective)
- **[[Boss System]]** — timed & on-demand boss missions, guards, loot, the progression tree
- **[[Boss Call and Spawn]]** — on-demand summoning: the world summoning beacon (hold action, warning countdown, approach march) and the Boss-Tree menu fallback
- **[[Boss Figures]]** — the collectible figures and which boss each one belongs to
- **[[HeliBackup]]** — helicopter reinforcement system
- **[[AI Backup]]** — PersonalRadio AI reinforcement requests
- **[[Nametags and HUD]]** — faction nametags, zone indicator, map overlays
- **[[Vehicle Hijack Gate]]** — faction-gated vehicle lockpicking

---

## Reference

- **[[Getting Started]]** — installation, dependencies, first boot
- **[[Server Setup]]** — persistent files, mod load order, signatures
- **[[Editing Configs]]** — how to edit the JSON configs safely
- **[[Config Reference]]** — every JSON config, field by field
- **[[Performance and Scaling]]** — high-population tuning
- **[[Troubleshooting]]** — common issues and fixes

---

<p align="center">
  <a href="https://deadmans-echo.de"><img src="https://img.shields.io/badge/Community-Deadmans_Echo-F0C040?style=for-the-badge" alt="Deadmans Echo"></a>
</p>
