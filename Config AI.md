# Config: AI

This page explains **every setting** in the three AI config files, in plain language, for someone who has never edited a config before. Take it slowly, change one thing at a time, and keep a backup.

The three files are:

| File | Controls | Full path |
|------|----------|-----------|
| `AI.json` | The guards and bandits that live at zones/POIs | `$profile:DeadmansEcho/War/AI.json` |
| `ai_backup.json` | The "Request backup" radio call (a General drops a squad in a zone) | `$profile:DeadmansEcho/War/ai_backup.json` |
| `ai_ranks.json` | Stat boosts (health + aim) given to AI by rank | `$profile:DeadmansEcho/War/ai_ranks.json` |

`ai_backup.json` is only the **settings** for the backup system. How the system actually plays (who can call it, cooldowns, feedback messages) is described on the [[AI Backup]] page. For the master list of every config file the mod uses, see [[Config Reference]].

---

## Before you start (read this once)

**Where the files are.** All three live in the folder `$profile:DeadmansEcho/War/`. On your server that is inside the *profile* folder you point the server at when it launches. If you are not sure where that is, see [[Server Setup]].

**You do not create them by hand.** The first time the server runs with DME-WAR loaded, all three files are written automatically with the safe default values shown on this page. So if a file is missing, just start the server once and it appears.

**How to edit safely — always the same routine.** Make a backup copy first, stop the server (or use the admin hot-reload command), edit the file, save it, then restart/reload. The exact steps, the reload command, and how to check the file still loads are all on the **[[Editing Configs]]** page. Read that page before your first edit.

**Can I edit while the server runs?** Yes — each of these three files can be *hot-reloaded* live by an admin without a full restart. (The cooldown/timer file `ai_backup_state.json` is a **separate** file and is *not* touched by a reload — leave it alone.) Details on [[Editing Configs]].

**JSON rules you must not break.** JSON is picky. One mistake and the whole file fails to load (the mod then falls back to defaults):

- Text values go in `"double quotes"`. Numbers do **not**: `"Count": 4`, not `"Count": "4"`.
- Put a comma between items, but **never** after the last item in a list or block.
- Decimals use a dot: `120.0`, never `120,0`.
- **No comments are allowed in a real JSON file.** The example files at the end of each section below use `//` notes only to teach you — you must delete those notes (or just copy the plain values) before saving.

**About "loadout" names (all three files use them).** A *loadout* is an **Expansion AI gear preset** — a small file that lists the clothes, weapon and items an AI spawns with. These presets live in `$profile:ExpansionMod/Loadouts/`. In DME configs you refer to a preset **by its file name without the `.json`**. Example: the name `"EastLoadout"` means the file `$profile:ExpansionMod/Loadouts/EastLoadout.json`. You build and edit these presets with **Expansion**, not here — DME only chooses which preset to use. If the named preset file does not exist, the AI will not spawn (a backup call reports `Loadout not found`).

---

## File 1 — `AI.json`

Controls the AI that automatically populate your zones/POIs: the two faction **guards** (EAST and WEST) and the neutral **bandits**. It also sets how many can be alive at once and how fast they come back.

> This system only runs if Expansion is installed. If `Enabled` is `0`, or Expansion is missing, no DME AI spawn at all.

### Top-level settings

| Field | Type | Default | Range / Example | What it does (plain language) |
|-------|------|---------|-----------------|-------------------------------|
| `Enabled` | Number (0/1) | `1` | `0` or `1` | Master switch for the whole guard+bandit system. `0` = no DME AI anywhere. |
| `EnableFactionGuards` | Number (0/1) | `1` | `0` or `1` | Turns the EAST/WEST guards on or off. |
| `EnableBandits` | Number (0/1) | `1` | `0` or `1` | Turns the neutral bandits on or off. |
| `BanditsHostileToNeutral` | Number (0/1) | `1` | `0` or `1` | `1` = bandits also attack neutral (factionless) players. `0` = bandits ignore neutrals. |
| `MaxAIAlivePerPOI` | Number | `6` | e.g. `4`–`12` | Hard cap on how many DME AI may be alive at one POI at the same time. Spawning stops here even if `Count` is higher. |
| `RespawnSeconds` | Number (seconds) | `600` | e.g. `300`, `900` | How long a POI waits before topping its guards back up after some are killed. `600` = 10 minutes. |
| `DebugMode` | Number (0/1) | `0` | `0` or `1` | `1` = extra log messages for troubleshooting. Keep `0` on a live server. |
| `AiUnlimitedReload` | Number (0/1) | `1` | `0` or `1` | `1` = DME-spawned AI never run out of ammo/reloads (where supported, e.g. heli reinforcements). `0` = normal ammo. |
| `Guards` | Block | — | see below | Holds the `EAST` and `WEST` guard settings. |
| `Bandits` | Block | — | see below | Holds the bandit settings. |
| `RepRewards` | Block | — | see below | Faction points you earn (or lose) for killing AI. |

### `Guards` → `EAST` and `WEST`

`Guards` contains two blocks, `EAST` and `WEST`, with **identical fields**. Set each faction's defenders separately.

| Field | Type | Default | Range / Example | What it does (plain language) |
|-------|------|---------|-----------------|-------------------------------|
| `LoadoutName` | Text | `"EastLoadout"` / `"WestLoadout"` | any preset name | The guard's gear preset (see the loadout explainer above). **This is the preset the POI guards actually spawn with.** |
| `LoadoutName1` … `LoadoutName4` | Text | `""` | preset name | Optional weighted gear **pool**. See the note below — this pool does **not** apply to the POI guards. |
| `LoadoutName1Chance` … `LoadoutName4Chance` | Decimal | `0.0` | `0.0`–`1.0` (weights) | The weight/chance of the matching slot. These are **relative weights** — they do not have to add up to 1. A slot with an empty name or `0` chance is skipped. Example: slot1 `0.7` + slot2 `0.3` = slot1 picked ~70% of the time. |
| `Count` | Number | `4` | e.g. `2`–`8` | How many guards this faction keeps at each of its POIs (never more than `MaxAIAlivePerPOI`). |
| `Radius` | Decimal (meters) | `120.0` | e.g. `60`–`200` | How far from the POI center guards spawn and patrol (their patrol range is about 60% of this). |

> **Good to know:** the very first time the file loads, the mod copies `LoadoutName` into `LoadoutName1` (with chance `1.0`) and writes out all four slots. So do not be alarmed when extra `LoadoutNameX` keys appear in the file — that is normal.

> **Important — where the weighted pool is actually used.** The POI guard spawner passes `LoadoutName` straight to the spawn call and never rolls the weighted slots. The `LoadoutName1..4` / `…Chance` pool is only read through `PickGuardLoadoutName()`, which is used by the **[[HeliBackup]] reinforcement squads** and as the **[[AI Backup]] fallback** when `ai_backup.json` has no loadout of its own. If you want your zone/POI guards to wear a different preset, change `LoadoutName` — filling only the numbered slots will not change them.

### `Bandits`

| Field | Type | Default | Range / Example | What it does (plain language) |
|-------|------|---------|-----------------|-------------------------------|
| `LoadoutName` | Text | `"BanditLoadout"` | preset name | The bandits' gear preset. |
| `Count` | Number | `4` | e.g. `2`–`8` | How many bandits per POI. |
| `Radius` | Decimal (meters) | `160.0` | e.g. `60`–`250` | How far from the POI center bandits spawn and patrol. |

### `RepRewards`

Faction points given to the **killer** when they kill an AI.

| Field | Type | Default | Range / Example | What it does (plain language) |
|-------|------|---------|-----------------|-------------------------------|
| `KillBandit` | Number | `5` | any whole number | Points gained for killing a bandit. |
| `KillEnemyFactionAI` | Number | `8` | any whole number | Points gained for killing the **enemy** faction's guard. |
| `KillFriendlyFactionAI` | Number | `-25` | any whole number (usually negative) | Points **lost** for killing your **own** faction's guard — a team-kill deterrent. |

### If you want… (AI.json)

- **Harder zones** → raise `Count` and `MaxAIAlivePerPOI` together.
- **Fewer AI for performance** → lower `Count` / `MaxAIAlivePerPOI`, and raise `RespawnSeconds`.
- **No bandits** → set `EnableBandits` to `0`.
- **Bandits that leave neutral players alone** → set `BanditsHostileToNeutral` to `0`.
- **Change what your POI guards wear** → change `LoadoutName` (the numbered slots do not affect POI guards).
- **Varied gear for HeliBackup drops / AI-Backup fallback** → fill `LoadoutName1`–`LoadoutName4` and give each a chance value.
- **Turn the whole guard/bandit system off** → set `Enabled` to `0`.
- **Punish team-killing harder** → make `KillFriendlyFactionAI` more negative (e.g. `-50`).

### Complete example — `AI.json`

> The `//` notes are explanations only. **Delete them before saving** — real JSON has no comments. `WEST` uses the exact same fields as `EAST`.

```jsonc
{
    "Enabled": 1,                    // 1 = system on, 0 = off
    "EnableFactionGuards": 1,        // EAST/WEST guards on
    "EnableBandits": 1,              // bandits on
    "BanditsHostileToNeutral": 1,    // 1 = bandits attack neutrals too
    "MaxAIAlivePerPOI": 6,           // hard cap of alive AI per POI
    "RespawnSeconds": 600,           // wait 10 min before refilling guards
    "DebugMode": 0,                  // keep 0 on live servers
    "AiUnlimitedReload": 1,          // 1 = DME AI never run out of ammo (where supported)
    "Guards": {
        "EAST": {
            "LoadoutName": "EastLoadout",   // fallback preset ($profile:ExpansionMod/Loadouts/EastLoadout.json)
            "LoadoutName1": "EastLoadout",  // gear pool slot 1
            "LoadoutName1Chance": 1.0,      // weight for slot 1
            "LoadoutName2": "",             // empty slot = ignored
            "LoadoutName2Chance": 0.0,
            "LoadoutName3": "",
            "LoadoutName3Chance": 0.0,
            "LoadoutName4": "",
            "LoadoutName4Chance": 0.0,
            "Count": 4,                     // 4 guards per POI
            "Radius": 120.0                 // spawn within 120 m of the POI
        },
        "WEST": {
            "LoadoutName": "WestLoadout",
            "LoadoutName1": "WestLoadout",
            "LoadoutName1Chance": 1.0,
            "LoadoutName2": "",
            "LoadoutName2Chance": 0.0,
            "LoadoutName3": "",
            "LoadoutName3Chance": 0.0,
            "LoadoutName4": "",
            "LoadoutName4Chance": 0.0,
            "Count": 4,
            "Radius": 120.0
        }
    },
    "Bandits": {
        "LoadoutName": "BanditLoadout",
        "Count": 4,
        "Radius": 160.0
    },
    "RepRewards": {
        "KillBandit": 5,                // +5 points for a bandit kill
        "KillEnemyFactionAI": 8,        // +8 for an enemy guard
        "KillFriendlyFactionAI": -25    // -25 for killing your own side
    }
}
```

---

## File 2 — `ai_backup.json`

Settings for the **Request backup** radio call. A player holds a **PersonalRadio**, and if they qualify, a squad of up to four Expansion AI drops into their zone. The full gameplay rules live on the [[AI Backup]] page — this section only explains the settings you edit.

### Who can call backup — the rank gate (General)

The caller must be **rank General** — the highest faction rank. There is **no config field** for this; it is fixed in the mod. The rank ladder (see [[Faction System]]) is:

`Neutral → Neuling → Rekrut → Gefreiter → Veteran → Offizier → General`

"General" means the player has reached the top of their faction's rank track (the maximum personal faction points). The caller must also be in an **EAST or WEST** faction (bandits and neutral players are blocked), standing in a **WAR zone their faction owns**. Note: [[HeliBackup]]'s manual call allows Officer *or* General, but this AI Backup call needs the **full General** rank.

### What it costs

Set by `CostMode`:

- **`"FACTION_POINTS"`** (the only supported mode): each call subtracts `CostFactionPoints` from the **shared team pool** (your faction's points in `faction_points.json`) — **not** from the caller's personal rank points. If the team pool cannot afford it, the call is denied.
- **Any other value** (e.g. the old `"BITCOIN"`): **falls back to FACTION_POINTS.** There is no bitcoin-spending backend, so any non-`FACTION_POINTS` value is treated as faction points (a note is written to the server log). Just leave `CostMode` on `"FACTION_POINTS"`.

### Settings

| Field | Type | Default | Range / Example | What it does (plain language) |
|-------|------|---------|-----------------|-------------------------------|
| `Enable` | Number (0/1) | `1` | `0` or `1` | Master switch for the whole backup system. `0` = the radio call does nothing. |
| `GlobalCooldown` | Number (seconds) | `1800` | e.g. `600`–`3600` | Minimum time between **any** two successful backup calls, server-wide. `1800` = 30 minutes. |
| `CostMode` | Text | `"FACTION_POINTS"` | `"FACTION_POINTS"` | Which currency to charge. Only `FACTION_POINTS` is supported; any other value falls back to it. |
| `CostFactionPoints` | Number | `200` | `0` or more (`0` = free) | Points removed from the team pool per call. |
| `SpawnCount` | Number | `4` | `1`–`4` | How many AI drop per call. Anything above `4` is forced down to `4`. |
| `DespawnAfter` | Number (seconds) | `900` | e.g. `300`–`1800` | How long the squad lives before it disappears. This is **also** how long that zone stays locked before it can be called again. `900` = 15 minutes. |
| `LoadoutWest` / `LoadoutEast` | Text | `""` | preset name | Generic gear preset per faction. It is put into the **same** random pool as the numbered slots, so it only behaves as a fallback while those four are empty. |
| `LoadoutWest1`…`LoadoutWest4`<br>`LoadoutEast1`…`LoadoutEast4` | Text | `""` | preset name | Gear **pool** per faction; every non-empty name (including the generic one above) is one equally likely option, drawn per AI. If the whole pool is empty, the mod falls back to the guard loadout from `AI.json`. |
| `ZoneBackUp` | Block of lists | `Zone1`–`Zone5` → `[]` | see below | The spawn points for each zone's squad. |

### `ZoneBackUp` — the spawn points (important)

`ZoneBackUp` is a block with five fixed keys: `Zone1`, `Zone2`, `Zone3`, `Zone4`, `Zone5`. Each key holds a **list of world positions**. The field is typed as a list of `vector`, and DayZ's JSON writer stores a `vector` as an **array of three numbers** `[X, Y, Z]` — X and Z are the map position, Y is the height. Do **not** write them as `"X Y Z"` text strings.

When a General calls backup for a zone, the squad spawns at **random points chosen from that zone's list**. An **empty list `[]` means "no spawn points"** and the call fails. So you must add at least one coordinate to every zone you want to be usable. For how to read coordinates in-game and paste them in, see [[Editing Configs]].

Example of a filled zone:

```json
"Zone1": [
    [4800.0, 340.0, 9630.0],
    [4810.0, 342.0, 9640.0],
    [4825.0, 341.0, 9655.0]
]
```

### If you want… (ai_backup.json)

- **Turn backup off entirely** → set `Enable` to `0`.
- **Make it cheaper or free** → lower `CostFactionPoints` (`0` = free).
- **Let it be called more often** → lower `GlobalCooldown` and/or `DespawnAfter`.
- **Smaller squads** → lower `SpawnCount` (the ceiling is `4`).
- **Give backup its own gear** → fill `LoadoutWest1..4` / `LoadoutEast1..4`; otherwise it reuses the guard gear from `AI.json`.
- **Make a zone actually callable** → add at least one `[X, Y, Z]` point to that zone under `ZoneBackUp`.
- **Charge for calls** → keep `CostMode` on `"FACTION_POINTS"` and set `CostFactionPoints` (this is the only supported currency).

### Complete example — `ai_backup.json`

> The `//` notes are explanations only. **Delete them before saving** — real JSON has no comments.

```jsonc
{
    "Enable": 1,                       // backup system on
    "GlobalCooldown": 1800,            // 30 min between calls, server-wide
    "CostMode": "FACTION_POINTS",      // only supported mode
    "CostFactionPoints": 200,          // 200 team points per call
    "SpawnCount": 4,                   // 4 AI per call (max 4)
    "DespawnAfter": 900,               // squad lives 15 min; zone locked that long
    "LoadoutWest": "",                 // fallback preset for WEST
    "LoadoutEast": "",                 // fallback preset for EAST
    "LoadoutWest1": "",                // WEST gear pool (random pick per AI)
    "LoadoutWest2": "",
    "LoadoutWest3": "",
    "LoadoutWest4": "",
    "LoadoutEast1": "",                // EAST gear pool
    "LoadoutEast2": "",
    "LoadoutEast3": "",
    "LoadoutEast4": "",
    "ZoneBackUp": {                    // spawn points per zone ([X, Y, Z] number arrays)
        "Zone1": [[4800.0, 340.0, 9630.0], [4810.0, 342.0, 9640.0]],
        "Zone2": [],                   // empty = this zone cannot be called
        "Zone3": [],
        "Zone4": [],
        "Zone5": []
    }
}
```

---

## File 3 — `ai_ranks.json`

Gives spawned AI **stat boosts based on a rank number from 1 to 6** (6 = toughest). DME AI spawners that assign a rank to their units — for example [[HeliBackup]] reinforcement waves — look up the matching entry here and apply a **health multiplier** and an **aim-accuracy range**. If `enable` is `0`, this file is ignored and AI keep their normal (vanilla/Expansion) stats.

### How it works

- `ranks` is a table keyed by rank number `"1"` through `"6"`. A unit's rank is always clamped to the `1`–`6` range.
- If a needed rank is somehow missing from `ranks`, the `defaults` entry is used instead.
- Each entry has the same three fields: a health multiplier and a min/max accuracy pair.

### Entry fields (`defaults` and every rank use these)

| Field | Type | Default (in `defaults`) | Range / Example | What it does (plain language) |
|-------|------|-------------------------|-----------------|-------------------------------|
| `hitpointsMult` | Decimal | `1.0` | e.g. `0.5`–`3.0` | Multiplies the AI's health when it spawns. `1.0` = normal, `2.0` = double health (tankier), `0.5` = half. A value of `0` or less is treated as `1.0`. |
| `accuracyMin` | Decimal | `0.3` | `0.0`–`1.0` | The **low** end of the AI's aim accuracy. **Higher = more accurate.** (Applies to Expansion AI.) |
| `accuracyMax` | Decimal | `0.6` | `0.0`–`1.0` | The **high** end of the aim accuracy. Each AI rolls between min and max; higher = deadlier. (Applies to Expansion AI.) |

> Keep `accuracyMin` **≤** `accuracyMax`. As a feel guide: `1.0 / 1.0` is near-perfect aim (very hard), `0.4 / 0.6` is moderate, `0.1 / 0.2` is poor aim (easy).

### The other two settings

| Field | Type | Default | Range / Example | What it does (plain language) |
|-------|------|---------|-----------------|-------------------------------|
| `enable` | Number (0/1) | `1` | `0` or `1` | `1` = apply these rank boosts; `0` = ignore this whole file. |
| `version` | Number | `1` | leave as is | Internal schema version. Do not change it. |

### Default rank table (what you get out of the box)

| Rank | `hitpointsMult` | `accuracyMin` | `accuracyMax` |
|------|-----------------|---------------|---------------|
| 1 | 1.00 | 0.25 | 0.45 |
| 2 | 1.05 | 0.30 | 0.50 |
| 3 | 1.10 | 0.35 | 0.55 |
| 4 | 1.15 | 0.40 | 0.60 |
| 5 | 1.20 | 0.45 | 0.65 |
| 6 | 1.25 | 0.50 | 0.70 |
| `defaults` | 1.00 | 0.30 | 0.60 |

> **Why do my numbers look like `0.30000001`?** When the game saves the file it can write `0.3` as a long decimal like `0.30000001192092898`. That is just how decimals are stored — it means exactly the same thing. Type clean values like `0.3`; ignore the extra digits if they appear.

### If you want… (ai_ranks.json)

- **Tougher AI overall** → raise `hitpointsMult` across the ranks (e.g. bump every value by `+0.5`).
- **Deadlier aim** → raise `accuracyMin` and `accuracyMax` toward `1.0`.
- **Easier AI** → lower accuracy (e.g. `0.15` / `0.30`) and set `hitpointsMult` below `1.0`.
- **A bigger gap between weak and elite AI** → keep rank 1 low and push rank 6 high.
- **Turn all scaling off** → set `enable` to `0`.

### Complete example — `ai_ranks.json`

> The `//` notes are explanations only. **Delete them before saving** — real JSON has no comments.

```jsonc
{
    "enable": 1,                 // 1 = apply rank boosts, 0 = ignore file
    "version": 1,                // leave as is
    "defaults": {                // fallback if a rank 1-6 is missing
        "hitpointsMult": 1.0,
        "accuracyMin": 0.3,
        "accuracyMax": 0.6
    },
    "ranks": {
        "1": { "hitpointsMult": 1.0,  "accuracyMin": 0.25, "accuracyMax": 0.45 },
        "2": { "hitpointsMult": 1.05, "accuracyMin": 0.30, "accuracyMax": 0.50 },
        "3": { "hitpointsMult": 1.10, "accuracyMin": 0.35, "accuracyMax": 0.55 },
        "4": { "hitpointsMult": 1.15, "accuracyMin": 0.40, "accuracyMax": 0.60 },
        "5": { "hitpointsMult": 1.20, "accuracyMin": 0.45, "accuracyMax": 0.65 },
        "6": { "hitpointsMult": 1.25, "accuracyMin": 0.50, "accuracyMax": 0.70 }
    }
}
```

---

**Related:** [[AI Backup]], [[Editing Configs]], [[Config Reference]]
