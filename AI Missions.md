# AI Missions

**DME_AI_Mission** spawns dynamic **Expansion AI missions**: at random intervals one of your configured mission positions activates, an AI squad spawns there when players come close, and a reward object (loot crate, vehicle or helicopter) waits at the site. Kill every bot before the timer runs out and the reward is released — crates get filled with loot, vehicles get refuelled and their win-parts added. Run out of time and everything despawns. Missions are announced with Expansion notifications and map markers (Expansion Navigation or LBmaster Groups, auto-detected).

- **Version:** `2.1-DME` (namespace `DME_AIM_`) — modernized rework of *"Dynamic AI missions for Expansion AI" v2.0* by **Touchofdeath & Sid Debian**, with credits to **Chris (CBD Modding)**; maintained by **DeadmansEcho**.
- **Dependencies:** `DayZExpansion_Core_Scripts` and `DayZExpansion_AI_Scripts` (see `requiredAddons[]`). LBmaster Groups is optional — if present it is used for markers instead of Expansion Navigation.
- **Server-only.** The whole mod is a `3_Game` config layer plus a `5_Mission` manager hooked into `MissionServer.OnInit()`. Clients need nothing.

---

## Config file — `$profile:DeadmansEcho/AIMission/MainConfig.json`

Everything lives in **one JSON file** with **five top-level lists**: `Settings`, `Missions`, `Loadouts`, `RewardObjects`, `Loot`. The file is created with defaults on first start if missing. JSON keys are exactly the member names shown below.

Format notes (how `JsonFileLoader` writes the file):

- Booleans are stored as `1` / `0`.
- Positions/rotations are arrays of three numbers: `[x, y, z]`.
- `Config_Version` is a decimal (`2.0`) — it is managed by the mod, **do not edit it**.
- Only the **first entry** of `Settings`, `Loadouts` and `Loot` is used. `Missions` and `RewardObjects` may contain as many entries as you like.

For general editing rules (backup, restart, JSON pitfalls) see [[Editing Configs]].

### `Settings` (list — only entry 0 is used)

| Field | Type | Default | What it does |
|-------|------|---------|--------------|
| `Config_Version` | Decimal | `2.0` | Internal config version, used for auto-upgrades (see below). Do not change. |
| `Minimum_Players` | Number | `0` | Minimum players online before a mission may start. |
| `Bots_Timeout_Radius` | Number (m) | `150` | Distance from the mission center beyond which a bot counts as "wandered off". |
| `Bots_Timeout_Time` | Number (s) | `300` | After this long outside the timeout radius, the bot is de-aggroed and sent back to the mission center. |
| `Cleanup_Radius_Startup` | Number (m) | `50` | Radius around **every** mission position swept once on server startup — leftover reward objects from before the restart are deleted (see Lifecycle). |
| `Cleanup_Radius_Running` | Number (m) | `100` | End-of-mission cleanup radius. A reward moved outside this radius is treated as "taken" (not deleted, but also not released/filled if the win happens afterwards). |
| `Cleanup_Time_Running` | Number (s) | `300` | Grace period after a mission ends: cleanup normally waits until no player is inside `Mission_Inner_Radius`, but happens at the latest after this many extra seconds. |
| `Missions_Max_Concurrent` | Number | `1` | How many missions may run at the same time. |
| `Mission_Start_Delay` | Number (s) | `600` | Delay after server start before the startup cleanup and the first mission attempt; also the countdown between simultaneous mission starts. |
| `Mission_Starting_Failed_Retry_Delay` | Number (s) | `120` | Retry delay when a start attempt fails (player in area, too few players, low server FPS, ...). |
| `Mission_Time_Between` | Number (s) | `2700` | Pause between the end of one mission and the next start attempt. |
| `Mission_Time_Limit` | Number (s) | `2700` | Mission time limit. |
| `Mission_Time_Extension_Limit` | Number (s) | `900` | If the timer expires while players are still inside the spawn radius, the mission is extended by this amount (once — total extension is capped at this value). |
| `Mission_Inner_Radius` | Number (m) | `500` | Players inside this radius delay the post-mission cleanup (so they can loot in peace). |
| `Mission_AI_Spawn_Radius` | Number (m) | `1200` | Bots only spawn while at least one player is inside this radius around the mission; when it empties, bots despawn again. |
| `Reward_Loot_Weapons_Minimum` | Number | `1` | Minimum weapons rolled into the reward container on win. |
| `Reward_Loot_Weapons_Maximum` | Number | `2` | Maximum weapons in the reward container. |
| `Reward_Loot_Weapons_Multiplier` | Decimal | `0.75` | Weapon count = `round(total bots × multiplier)`, clamped between min and max. |
| `Reward_Loot_Armour_Minimum` | Number | `1` | Same as above, for the `Armour` loot list. |
| `Reward_Loot_Armour_Maximum` | Number | `2` | |
| `Reward_Loot_Armour_Multiplier` | Decimal | `0.5` | |
| `Reward_Loot_Misc_Minimum` | Number | `1` | Same as above, for the `Misc` loot list. |
| `Reward_Loot_Misc_Maximum` | Number | `4` | |
| `Reward_Loot_Misc_Multiplier` | Decimal | `0.5` | |
| `Text_MissionTitle` | Text | `"AI Mission"` | Title used for notifications **and** as the map marker name. |
| `Notification_StartMessage` | Text | `"Mission '%1' starting! ..."` | Start notification. `%1` is replaced with the mission `Name`. |
| `Notification_WinMessage` | Text | `"Mission '%1' completed! ..."` | Win notification (`%1` = mission name). |
| `Notification_LoseMessage` | Text | `"Mission '%1' failed! ..."` | Timeout/lose notification (`%1` = mission name). |
| `Notification_Time` | Number (s) | `10` | How long notifications stay on screen. |
| `Notification_Icon` | Text | `"Soldier"` | Expansion notification icon name. Empty falls back to `"Soldier"`. |
| `Marker3D_LB_Path` | Text | `"LBmaster_Groups\\gui\\icons\\player.paa"` | Marker icon file path — **only used with LBmaster Groups**. |
| `Markers_Icon` | Text | `""` | Marker icon name — **Expansion Navigation only** (empty = `"Soldier"`). The LBmaster branch takes its icon from `Marker3D_LB_Path` and ignores this field. |
| `Markers_Show2D` | Bool (0/1) | `1` | Show the marker on the map. |
| `Markers_Show3D` | Bool (0/1) | `0` | Show the marker in the 3D world. |
| `Markers_ColourAlpha` | Number | `255` | Marker colour (ARGB). Each channel is clamped to `0`–`255` at runtime. |
| `Markers_ColourRed` | Number | `255` | |
| `Markers_ColourGreen` | Number | `0` | |
| `Markers_ColourBlue` | Number | `0` | |
| `Markers_CircleRadius` | Number (m) | `350` | Radius circle drawn around the marker — **LBmaster Groups only**. |
| `Debug_Logging_Enabled` | Bool (0/1) | `1` | Verbose `[DME_AIM]` debug lines in the server log. |
| `Debug_Disable_Notifications` | Bool (0/1) | `0` | Suppress all notifications. |
| `Debug_Disable_Markers` | Bool (0/1) | `0` | Suppress all markers. |
| `Debug_Force_Win` | Bool (0/1) | `0` | Test mode: bots are blind and harmless, missions auto-complete when the timer expires. |
| `Debug_QuickMode` | Bool (0/1) | `0` | Test mode: forces short timers at runtime (15 s between/limit, 5 s extension, 30 s start delay) and implies `Debug_Force_Win`. The JSON file itself is not changed. |
| `Debug_Ignore_Player_Radius` | Bool (0/1) | `0` | Test mode: bots spawn regardless of player proximity, and close players never block despawn. |

### `Missions` (list — one entry per mission site)

| Field | Type | Default (example) | What it does |
|-------|------|-------------------|--------------|
| `Name` | Text | `"NWAF Runway"` | Mission name — shown in notifications via `%1`. **Must not be empty**, otherwise the mission can never start. |
| `Position` | `[x, y, z]` | — | Mission center: AI spawn point (±5 m jitter) and reward spawn position. |
| `Bots_Count_Minimum` | Number | `5` | Squad size is rolled once at mission start. |
| `Bots_Count_Maximum` | Number | `8` | **Exclusive upper bound.** The roll is `Math.RandomInt(min, max)`, and DayZ's `RandomInt` excludes `max` — `5` / `8` yields 5, 6 or 7 bots, never 8. Add 1 if you want the maximum to be reachable. |
| `Bots_Expansion_Loadout` | Text | `""` | Name of an **Expansion AI loadout** (`$profile:ExpansionMod/Loadouts/<name>.json`). If set and successfully applied, it **replaces** the built-in `Loadouts` dressing below. |
| `Bots_Loadout_ID` | Number | `1` | Which built-in loadout pool to use — matched against `Loadout_ID` in the `Loadouts` `Weapons`/`Armour`/`Headgear` entries. |
| `Bots_Range` | Number (m) | `800` | AI threat/engagement distance and sniper-prone threshold. Also used for the start check: no player may be within `Bots_Range + 200` m. |
| `Bots_Accuracy` | Decimal | `0.5` | AI accuracy (min value; max is `+0.2` on top). `0.0`–`1.0`. |
| `Bots_Damage_Done_Multiplier` | Decimal | `1.0` | Multiplier on damage the bots deal. |
| `Bots_Damage_Taken_Multiplier` | Decimal | `1.0` | Multiplier on damage the bots receive. |
| `Bots_Drop_Loot` | Bool (0/1) | `1` | `0` = killed bots are despawned immediately, so their corpse/gear cannot be looted. |
| `Bots_Drop_Weapon` | Bool (0/1) | `1` | Reserved — currently **not functional** (marked "Not working" in the source). |
| `Is_NBC_Mission` | Bool (0/1) | `0` | `1` = bots wear the `NBC_Loadout` set (with NVG headstrap variant) instead of random clothing. |
| `Allow_Crate_Reward` | Bool (0/1) | `1` | Whether reward objects of type `1` (crates) may be picked for this mission. |
| `Allow_Vehicle_Reward` | Bool (0/1) | `1` | Whether type `2` (vehicles) may be picked. |
| `Allow_Helicopter_Reward` | Bool (0/1) | `1` | Whether type `3` (helicopters) may be picked. |
| `Static_Objects` | List | `[]` | Decorative objects spawned with the mission and deleted at cleanup (e.g. a heli wreck). |

Each `Static_Objects` entry:

| Field | Type | Default | What it does |
|-------|------|---------|--------------|
| `ClassName` | Text | — | Object class to spawn (e.g. `StaticObj_Wreck_Mi8_Crashed`). |
| `Scale` | Decimal | `1.0` | Object scale. |
| `Position` | `[x, y, z]` | — | World position. |
| `Rotation` | `[yaw, pitch, roll]` | — | Orientation. Objects also update the AI pathgraph where applicable. |

### `Loadouts` (list — only entry 0 is used)

Built-in random dressing for the bots, used whenever `Bots_Expansion_Loadout` is empty or fails to apply. Clothing pieces are picked randomly from each list.

| Field | Type | Default | What it does |
|-------|------|---------|--------------|
| `AI_Loot_Misc_Max` | Number | `2` | Each bot carries `0`–this many random items from `AI_Loot_Misc`. |
| `AI_Loot_Special_Max` | Number | `1` | Each bot carries `0`–this many random items from `AI_Loot_Special`. |
| `Shirts` | Text list | 4 Gorka jackets | Random torso clothing (non-NBC missions). |
| `Pants` | Text list | 4 Gorka pants | Random pants. |
| `Shoes` | Text list | 5 boots | Random footwear. |
| `BackPacks` | Text list | 5 bags | Random backpack (also on NBC missions). |
| `Gloves` | Text list | 4 gloves | Random gloves. |
| `Belts` | Text list | 2 belts | Random belt (also on NBC missions). |
| `NBC_Loadout` | Text list | full gray NBC set + `GasMask` | Fixed clothing set for `Is_NBC_Mission` bots. |
| `AI_Loot_Misc` | Text list | food/tools | Pocket-loot pool. |
| `AI_Loot_Special` | Text list | `NailBox`, `Hatchet`, `RGD5Grenade` | Rare pocket-loot pool. |
| `Weapons` | List | 3 entries (ID 0–2) | Weapon pool, filtered by `Loadout_ID` (below). |
| `Armour` | List | 5 entries | Vest pool, filtered by `Loadout_ID`. |
| `Headgear` | List | 3 entries | Helmet pool, filtered by `Loadout_ID`. |

`Weapons` entry: `Loadout_ID` (Number — pool key matched against the mission's `Bots_Loadout_ID`), `Weapon_ClassName` (Text), `Magazine_ClassName` (Text — the weapon spawns loaded, plus two spare mags in inventory), `Attach` (Text list of attachments).

`Armour` entry: `Loadout_ID`, `Armour_ClassName`, `Attach` (attachments), `Contents` (items placed inside).

`Headgear` entry: `Loadout_ID`, `Helmet_ClassName`, `Give_NVG` (Bool — attaches `NVGoggles` with a `Battery9V`; falls back to / NBC missions use an `NVGHeadstrap`).

### `RewardObjects` (list — global reward pool)

One reward is picked at random per mission from the entries whose type the mission allows.

| Field | Type | Default (example) | What it does |
|-------|------|-------------------|--------------|
| `Reward_Type` | Number | `1` | `0` = special/scripted object (spawned as-is, never filled with loot), `1` = loot crate, `2` = vehicle, `3` = helicopter. Type `0` is always allowed; `1`/`2`/`3` require the mission's matching `Allow_*_Reward` flag. |
| `ClassName` | Text | `"SeaChest"` | Object spawned at the mission position when the mission starts. |
| `Replace_ClassName` | Text | `""` | If set, the object is **swapped** to this class on win (same position/orientation). |
| `Loot_Initial` | Text list | `[]` | Items put into the object at **mission start** — e.g. wheels/doors so a vehicle reward is visibly repairable. |
| `Loot_Win` | Text list | `[]` | Items added on **win**, before the random loot fill (e.g. battery + spark plug). |

Vehicle rewards (`Reward_Type` `2`): all fuel is drained at spawn (so it cannot simply be driven off) and a lifetime of `Mission_Time_Limit + Mission_Time_Extension_Limit` is set. On win, fuel, oil, coolant and brake fluid are refilled. On lose — or if the untaken vehicle is still inside `Cleanup_Radius_Running` at cleanup — its health is set to `0` so it despawns.

### `Loot` (list — only entry 0 is used)

The random loot tables for the **reward container** on win (counts controlled by the `Reward_Loot_*` settings). Three sub-lists:

- `Weapons` — entry: `ClassName`, `Magazine_ClassName` (weapon spawns loaded; empty = default ammo), `Attach` (Text list of attachments), `Loot` (Text list of extra items placed **next to the weapon** in the reward container, e.g. spare magazines).
- `Armour` — entry: `ClassName`, `Attach`, `Contents` (items placed **inside** the spawned piece).
- `Misc` — entry: same fields as `Armour`.

Any energy-managed attachment (optics, NVG) automatically gets a `Battery9V`.

---

## Auto-migration and config versions

**Legacy path migration.** The original mod stored its config at `$profile:/AIMissions/MainConfig.json`. On startup, if the new file does not exist but the legacy file does, the legacy config is loaded and written to the new path (`$profile:DeadmansEcho/AIMission/MainConfig.json`). The **legacy file is left in place** — you can delete it manually once you have verified the migration (log line: `[DME_AIM] Migrated legacy config from $profile:/AIMissions/`). A live migration was verified: all keys and values in the migrated file match the config classes 1:1 (booleans as `0`/`1`, vectors as arrays).

**Version upgrades.** After loading, the config is upgraded in place and re-saved:

- `Config_Version < 1` → adds to every mission: `Bots_Damage_Done_Multiplier = 1.0`, `Bots_Damage_Taken_Multiplier = 1.0`, `Bots_Drop_Loot = 1`, `Bots_Drop_Weapon = 1`.
- `Config_Version < 2` → adds the notification/marker settings block (`Text_MissionTitle`, `Notification_*`, `Marker3D_LB_Path`, `Markers_*`), `Cleanup_Time_Running = 300` and `Missions_Max_Concurrent = 1`; adds to every mission `Bots_Expansion_Loadout = ""` and `Allow_Helicopter_Reward = 0` (conservative — enable helicopters explicitly per mission). Fresh default configs get helicopters enabled where appropriate.

---

## Lifecycle (what runs when)

1. **Init** — a global `DME_AIM_Manager` is created and hooked via `modded class MissionServer.OnInit()` (server-only). Debug/QuickMode flags are applied.
2. **First startup** — after `Mission_Start_Delay` seconds, a one-time **startup cleanup** sweeps `Cleanup_Radius_Startup` around every mission position and deletes any object matching a reward `ClassName`/`Replace_ClassName` (leftovers from before the restart). Owned vehicles are protected when MuchCarKey or TraderPlus CarLock is loaded. Then the first start attempt runs.
3. **Start conditions** — a random mission is proposed and must pass all checks: below `Missions_Max_Concurrent`; that mission not already running; `Name` not empty; **server frame time ≤ 2 s** (the engine's `GetFps()` actually returns average frame time — a heavily lagging server will not start missions); at least `Minimum_Players` online; no player within `Bots_Range + 200` m. On failure the attempt is retried after `Mission_Starting_Failed_Retry_Delay`.
4. **Running** — an **update loop runs once per second** (`CallLater`, repeating). It spawns missing bots while players are inside `Mission_AI_Spawn_Radius` (and despawns them when the radius empties), tracks kills, and enforces the wander timeout (`Bots_Timeout_Radius`/`Bots_Timeout_Time` — stray bots are de-aggroed and walked back).
5. **End** — all bots dead = **win**: reward is released (class swap, `Loot_Win`, random loot fill, vehicle refuel). Timer expired with players still in the spawn radius = one-time **extension** (`Mission_Time_Extension_Limit`). Timer expired otherwise = **lose**: bots despawn, vehicle rewards are destroyed.
6. **Cleanup** — once no player is inside `Mission_Inner_Radius` (or at the latest `Cleanup_Time_Running` seconds after the end), markers are removed, untaken rewards and static objects inside `Cleanup_Radius_Running` are deleted, and the next mission is scheduled after `Mission_Time_Between`.

---

**Related:** [[Home]] · [[Config Reference]] · [[Config AI]] · [[Editing Configs]]
