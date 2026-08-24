# CreepV2

`DME-CreepV2` (prefix **DMECV2**) is a standalone ambient/creep **sound system** — a ground-up rewrite of the original DME-Creep sound mod. It plays configurable sounds around players based on **eight subsystems**, each driven by its own JSON config in the server profile:

| # | Subsystem | Driven by | Config file |
|---|-----------|-----------|-------------|
| 1 | **Trigger zones** (enter / stay / leave, sphere or cylinder) | `DMECV2_CoreModule` (client, 0.5 s tick) | `dme_creep.json` |
| 2 | **Time triggers** (clock time + weekday schedule) | `DMECV2_CoreModule` (server, 1.0 s tick) | `dme_creep.json` |
| 3 | **Action sounds** (vanilla actions + `DME_*` virtual events) | `DMECV2_ActionManager` | `dme_creep_actions.json` |
| 4 | **Building sounds** (church bells, hospital ambience, …) | `DMECV2_BuildingManager` | `dme_creep_buildings.json` |
| 5 | **Proximity sounds** (entities near the player) | `DMECV2_ProximityManager` | `dme_creep_proximity.json` |
| 6 | **Random player sounds** (weighted, per-player cooldown) | `DMECV2_RandomPlayerManager` | `dme_creep_rndplayer.json` |
| 7 | **Time-of-day ambience** (dawn / day / dusk / night buckets) | `DMECV2_TimeOfDayManager` | `dme_creep_timeofday.json` |
| 8 | **Weather warnings** (rain / fog / overcast / wind forecast) | `DMECV2_WeatherManager` | `dme_weather_warning.json` |

All JSON files are **save-compatible with V1** (DME-Creep) — key names, enum values and file names are identical, so an existing V1 profile is picked up as-is and migrated in place (version bumps only, no data loss).

---

## Architecture

**Server-authoritative configs, client-side playback.** The server loads every config from `$profile:DeadmansEcho\` at mission start and pushes them to clients over the CF RPC channel `"DMECV2"` (distinct from V1's `"DME_Creep"` channel — both mods can run side by side without RPC cross-talk). Clients never read server config files; a connect-sync (`InvokeOnConnect`) sends zones, actions, proximity, buildings and weather configs to every joining client, plus the admin flag. The **Random** and **TimeOfDay** configs are synced **to admins only** (they are evaluated server-side; non-admin clients don't need them).

All scheduling runs through one central `CF_ModuleWorld` (`DMECV2_CoreModule`). It is deliberately **not** registered in CF's per-frame dispatch — every manager is driven by two `CallLater` ticks instead (server 1 Hz / `SERVER_TICK_MS = 1000`, client 2 Hz / `CLIENT_TICK_MS = 500`); each manager throttles further via its own `checkInterval`. There are no per-tick allocations and no `GetObjectsAtPosition` calls (bounded registries/index instead).

**Volume pipeline:** final volume = `clamp(configVolume × globalVolume × clientMasterVolume) ^ 3` (cubic curve, `VOLUME_CURVE_EXP = 3.0`). The weather config is the one exception — its `volume` is on a **0–100** scale and normalized later in the pipeline.

### PBO structure (Core + Child)

| PBO | Role | `requiredAddons[]` |
|-----|------|--------------------|
| `DME-CreepV2` | Core: all 8 subsystems, sound registry (IDs **1–166**), admin GUI, CfgSoundShaders/SoundSets | `DZ_Data`, `DZ_Scripts`, `JM_CF_Scripts`, `DZ_Sounds_Effects` |
| `DME-CreepV2-Child` | Optional **custom-sounds extension**: server hosters add their own `.ogg` files without touching the core. Child sound IDs start at **1000** (core reserves 1–166). Ships `GenerateConfig.ps1` + `sounds.json.example` to regenerate `config.cpp` and the registry from a sound list. | `DZ_Data`, `DZ_Scripts`, `DZ_Sounds_Effects`, `DME_CreepV2` |

The core requires **Community Framework** (`JM_CF_Scripts`) — RPC and module lifecycle run through CF. Sound resolution goes through one central `DMECV2_SoundRegistry` (id → SoundSet class / file / display name / duration); IDs ≥ 1000 delegate to the Child registry hook (`g_DMECV2_ChildSoundRegistry`), so a `soundID: 1000+` in any config transparently resolves to a Child sound.

### Admin menu & hotkeys

Admins (whitelisted in `dme_creep_admins.json`) get an in-game GUI with one tab per subsystem plus Sounds, Global and UI-Colors tabs. Keybinds (`Data/Inputs.xml`, rebindable in the vanilla controls menu under "DME Creep"):

| Input | Default | Action |
|-------|---------|--------|
| `UADMECreepAdminMenu` | Numpad 7 | Open the admin menu (only when the server flagged you as admin) |
| `UADMECreepReload` | Numpad 9 | Reload all configs from disk + re-sync every client |

The client-side admin flag is a UX gate only — the server re-checks the GUID whitelist on **every** save/reload RPC.

---

## Config files

All server configs live in `$profile:DeadmansEcho\`. Every file is **created with defaults on first start** if missing, recreated if it fails to parse, and version-migrated in place when a `version` field is below the current schema version. **Reload:** edit the file, then either press the reload hotkey in-game (admin) or restart the server — configs are read from disk once at mission start and on explicit reload, never per tick.

### `dme_creep.json` — Zones & time triggers (version 7)

Top level:

| Key | Type | Default | Meaning |
|-----|------|---------|---------|
| `version` | int | `7` | Config schema version — leave as is. |
| `debugMode` | bool | `1` in the shipped default file | Verbose `[DMECV2][DEBUG]` logging for the zone core. **The auto-created file ships with `1` — set to `0` for production.** |
| `globalVolume` | float | `1.0` | Global multiplier applied to every zone/time-trigger sound. |
| `triggerZones` | array | 5 example zones | The trigger list (see below). |

Each `triggerZones` element:

| Key | Type | Default | Meaning |
|-----|------|---------|---------|
| `entryVersion` | int | `2` | Per-entry schema version (migration marker) — leave as is. |
| `name` | string | `"Unnamed Zone"` | Display/log name. |
| `enabled` | bool | `1` | Trigger active? |
| `category` | string | `"Ambient"` | `Ambient` / `Warning` / `Event` / `Announcement` (case-insensitive). |
| `triggerType` | string | `"Zone"` | `Zone` (position-based) or `Time` (clock-based). |
| `soundSet` | string | `""` | SoundSet class name. Empty = resolved from `soundID` via the registry on load. |
| `sendGlobal` | bool | `0` | `1` broadcasts the sound to all online players (time triggers). |
| `cooldown` | float | `300.0` | Seconds before the same zone can fire again for the same player. |
| `repeatCount` | int | `0` | Extra repeats after the first play (`0` = play once). |
| `repeatDelay` | float | `0.0` | Seconds between repeats. |
| `triggerChance` | float | `1.0` | Fire probability `0.0–1.0` per evaluation. |
| `zoneName` | string | = `name` | Zone label (backfilled from `name` when empty). |
| `zoneEventType` | string | `"OnStay"` | `OnEnter` / `OnStay` / `OnLeave`. |
| `triggerTime` | string | `"12:00"` | Fire time (`HH:MM`) for `Time` triggers. |
| `days` | array&lt;int&gt; | `[1..7]` | Weekdays the time trigger may fire (1 = Monday). Empty = all days (backfilled). |
| `useActiveTimeWindow` | bool | `0` | Restrict a zone trigger to a daily time window. |
| `activeFrom` / `activeTo` | string | `"00:00"` | Window bounds (`HH:MM`) when `useActiveTimeWindow` is on. |
| `minimumPlayersOnline` | int | `0` | Time trigger fires only at/above this player count. |
| `lastTriggeredKey` | string | `""` | Runtime dedupe key (persisted) — do not edit. |
| `position` | vector | `[0,0,0]` | Zone center (world coordinates). |
| `radius` | float | `10.0` | Sphere radius in meters. |
| `cylinderRadius` / `cylinderHeight` | float | `0.0` | When **both** > 0 the zone is a cylinder instead of a sphere. |
| `soundID` | int | `1` | Sound ID from the registry (1–166 core, ≥ 1000 Child). |
| `volume` | float | `1.0` | Per-trigger volume multiplier `0.0–1.0`. |
| `soundRange` | float | `50.0` | Hearing range in meters (`<= 0` is reset to 50). |
| `randomSounds` | array | `[]` | Optional weighted sound pool (`{name, soundID, weight, enabled}`). Non-empty = a sound is rolled per trigger instead of using the fixed `soundID`; volume/range/cooldown stay zone-level. |
| `loopCount` / `loopDelay` / `chance` / `privateSound` | — | mirror | **Legacy V1 mirror fields** of `repeatCount` / `repeatDelay` / `triggerChance` / `sendGlobal`. Read once for migration of old files, then kept equal to the canonical fields on save. Edit the canonical fields, not these. |

### `dme_creep_actions.json` — Action sounds (version 1)

Top level: `version` (int, `1`), `enabled` (bool, `1`), `debugMode` (bool, `0`), `actionTriggers` (array, 5 disabled examples).

Each `actionTriggers` element:

| Key | Type | Default | Meaning |
|-----|------|---------|---------|
| `actionName` | string | `""` | Vanilla action class (e.g. `ActionBandageSelf`, `ActionOpenDoors`) **or** a `DME_*` virtual event: damage (`DME_OnPlayerHit`, `…Melee/Bullet/Explosion/Fall`, `DME_OnPlayerUnconscious`, `DME_OnPlayerDeath`), player state (`DME_OnPlayerSpawn/Connect/Disconnect`), `DME_TerjeSkills_LevelUp`, `DME_ExpansionQuestAccepted/Completed/Failed` (compat hooks fire only when the respective mod is loaded). |
| `soundID` | int | `1` | Sound ID from the registry. |
| `volume` | float | `1.0` | Volume multiplier `0.0–1.0`. |
| `soundRange` | float | `50.0` | Hearing range in meters. |
| `privateSound` | bool | `0` | `1` = only the acting player hears it. |
| `enabled` | bool | `1` | Trigger active? (all shipped examples are `0`.) |
| `category` | int | `0` | UI grouping: `0` Single Use, `1` Continuous, `2` Interact, `3` Vehicle, `4` Weapon, `5` Damage Events, `6` Player State, `7` TerjeSkills, `8` Expansion Quests. |
| `cooldown` | float | `0.0` | Seconds between fires (`0` = none). |
| `chance` | float | `1.0` | Fire probability `0.0–1.0`. |

### `dme_creep_buildings.json` — Building sounds (version 1)

Top level: `version` (int, `1`), `enabled` (bool, `1`), `debugMode` (bool, `0`), `checkInterval` (float, `5.0` s — `<= 0` is reset to 5), `sounds` (array; default: church bells enabled + 2 disabled examples).

Each `sounds` element:

| Key | Type | Default | Meaning |
|-----|------|---------|---------|
| `soundID` | int | `1` | Sound ID from the registry. |
| `volume` | float | `1.0` | Volume multiplier. |
| `soundRange` | float | `200.0` | Hearing range in meters. |
| `enabled` | bool | `1` | Entry active? |
| `buildingCategory` | int | `0` | `0` Church, `1` Hospital, `2` Military, `3` Police, `4` Industrial, `5` Residential, `6` School, `7` Store, `8` Fuelstation, `9` Firestation, `10` Castle, `11` Underground, `12` Prison, `13` Farm. |
| `buildingName` | string | `""` | Optional exact building class filter instead of the category. |
| `triggerRadius` | float | `100.0` | Player-to-building distance for enter/exit logic. |
| `useInterval` | bool | `1` | Play on a repeating timer. |
| `intervalMinutes` | float | `30.0` | Timer interval in minutes. |
| `syncToGameTime` | bool | `1` | Align the interval to the in-game clock (e.g. bells on the half hour). |
| `playOnEnter` / `playOnExit` | bool | `0` | Fire when a player enters/leaves `triggerRadius`. |
| `enterCooldown` | float | `300.0` | Seconds between enter/exit fires per building. |
| `restrictToTime` | bool | `0` | Limit to an hour window. |
| `startHour` / `endHour` | int | `0` / `24` | Hour window (wraps past midnight, e.g. `22` → `6`). |
| `chance` | float | `1.0` | Fire probability `0.0–1.0`. |

### `dme_creep_proximity.json` — Proximity sounds (version 1)

Top level: `version` (int, `1`), `enabled` (bool, `1`), `debugMode` (bool, `0`), `checkInterval` (float, `1.0` s), `rules` (array, 2 disabled examples). `detectionRadius` is capped at 500 m and the scan is bounded to 200 objects (`DMECV2_Constants`).

Each `rules` element:

| Key | Type | Default | Meaning |
|-----|------|---------|---------|
| `name` | string | `"New Proximity Rule"` | Display/log name. |
| `targetType` | int | `1` | `0` Player, `1` Animal, `2` Infected, `3` Item, `4` Vehicle, `5` Any Object. |
| `classFilter` | string | `""` | Optional class-name filter (substring match; see `exactClassMatch`). |
| `detectionRadius` | float | `30.0` | Detection range in meters (max 500). |
| `soundID` | int | `1` | Sound ID from the registry. |
| `volume` | float | `1.0` | Volume multiplier. |
| `soundRange` | float | `50.0` | Hearing range in meters. |
| `privateSound` | bool | `0` | `1` = only the detecting player hears it. |
| `enabled` | bool | `1` | Rule active? |
| `playMode` | int | `0` | `0` = once per detection, `1` = loop while the target stays in range. |
| `cooldown` | float | `10.0` | Seconds before the rule can re-fire. |
| `chance` | float | `1.0` | Fire probability `0.0–1.0`. |
| `stopWhenOutOfRange` | bool | `1` | Stop a looping sound when the target leaves the radius. |
| `onlyOnEnter` | bool | `0` | Fire only on the transition into range, not while inside. |
| `exactClassMatch` | bool | `0` | `1` = `classFilter` must match the class name exactly. |
| `stopOnTargetDeath` | bool | `1` | Stop a looping sound when the target dies. |

### `dme_creep_rndplayer.json` — Random player sounds (version 1)

| Key | Type | Default | Meaning |
|-----|------|---------|---------|
| `version` | int | `1` | Config schema version. |
| `enabled` | bool | `1` | Subsystem master switch. |
| `debugMode` | bool | `0` | Debug logging (serialized in V2 so it survives RPC sync — V1 bugfix). |
| `playerCooldown` | float | `1200.0` | Minimum seconds between random sounds per player (20 min). |
| `playerCooldownMax` | float | `2400.0` | Maximum per-player cooldown — actual value is rolled between min and max (40 min). |
| `globalCooldown` | float | `60.0` | Seconds between **any** two random sounds server-wide. |
| `checkInterval` | float | `30.0` | Seconds between system checks. |
| `triggerChance` | float | `0.3` | Probability a sound plays when a check occurs. |
| `sounds` | array | 8 enabled examples | Weighted pool (see below). |

Each `sounds` element:

| Key | Type | Default | Meaning |
|-----|------|---------|---------|
| `name` | string | `""` | Optional label for logging. |
| `soundID` | int | `1` | Sound ID from the registry. |
| `volume` | float | `1.0` | Volume multiplier. |
| `weight` | int | `1` | Selection weight — higher = picked more often. |
| `enabled` | bool | `1` | Entry active? |

### `dme_creep_timeofday.json` — Time-of-day ambience (version 1)

Top level:

| Key | Type | Default | Meaning |
|-----|------|---------|---------|
| `version` | int | `1` | Config schema version. |
| `enabled` | bool | `1` | Subsystem master switch. |
| `debugMode` | bool | `0` | Debug logging. |
| `dawnStartHour` | int | `5` | In-game hour dawn begins. |
| `dayStartHour` | int | `7` | In-game hour day begins. |
| `duskStartHour` | int | `18` | In-game hour dusk begins. |
| `nightStartHour` | int | `21` | In-game hour night begins. |
| `daySounds` / `nightSounds` / `dawnSounds` / `duskSounds` | array | disabled examples | One sound list per period bucket. |

Each sound element (identical shape in all four buckets):

| Key | Type | Default | Meaning |
|-----|------|---------|---------|
| `soundID` | int | `1` | Sound ID from the registry. |
| `volume` | float | `1.0` | Volume multiplier. |
| `soundRange` | float | `100.0` | Hearing range in meters. |
| `privateSound` | bool | `0` | `1` = only the triggering player hears it. |
| `enabled` | bool | `1` | Entry active? (all shipped examples are `0`.) |
| `intervalMin` / `intervalMax` | float | `60.0` / `180.0` | Random re-play interval bounds in seconds. |
| `chance` | float | `1.0` | Fire probability per interval. |
| `playAtDawn` / `playAtDay` / `playAtDusk` / `playAtNight` | bool | bucket-dependent | Period flags — an entry can span multiple periods regardless of which bucket array it sits in. |
| `startHour` / `endHour` | int | `-1` | Optional precise hour window; `-1` = use the period flags. |

### `dme_weather_warning.json` — Weather warnings (version 1)

Plays a private warning sound *before* a weather change hits, based on the engine forecast. **Disabled by default.**

| Key | Type | Default | Meaning |
|-----|------|---------|---------|
| `version` | int | `1` | New in V2 — old V1 files (no `version` key) load as `0` and are migrated to `1` in place, all other fields untouched. |
| `enabled` | bool | `0` | Subsystem master switch. |
| `debugMode` | bool | `0` | Debug logging. |
| `volume` | float | `80.0` | Volume on a **0–100 scale** (unlike every other config — normalized by the playback pipeline). |
| `warningTimeSeconds` | float | `60.0` | Lead time before the weather change to play the warning. |
| `checkIntervalSeconds` | float | `10.0` | Forecast poll interval. |
| `privateSound` | bool | `1` | `1` = each player hears their own warning locally. |
| `warnOnRain` | bool | `1` | Warn on incoming rain. |
| `rainSoundID` | int | `1` | Sound ID for the rain warning. |
| `rainThreshold` | float | `0.3` | Trigger when the rain forecast exceeds this (`0.0–1.0`). |
| `warnOnFog` | bool | `1` | Warn on incoming fog. |
| `fogSoundID` | int | `1` | Sound ID for the fog warning. |
| `fogThreshold` | float | `0.3` | Fog forecast threshold (`0.0–1.0`). |
| `warnOnOvercast` | bool | `0` | Warn on incoming overcast. |
| `overcastSoundID` | int | `1` | Sound ID for the overcast warning. |
| `overcastThreshold` | float | `0.7` | Overcast forecast threshold (`0.0–1.0`). |
| `warnOnWind` | bool | `0` | Warn on incoming wind/storm. |
| `windSoundID` | int | `1` | Sound ID for the wind warning. |
| `windThreshold` | float | `10.0` | Wind speed threshold in m/s (typical storm > 10). |

### `dme_creep_admins.json` — Admin whitelist

| Key | Type | Default | Meaning |
|-----|------|---------|---------|
| `AdminGUIDs` | array&lt;string&gt; | `["REPLACE_WITH_YOUR_GUID"]` | Steam64-derived DayZ GUIDs allowed to open the admin menu and save/reload configs. **No `version` field** (V1 shape, key is PascalCase). Replace the placeholder — until you do, nobody can use the admin menu. |

The server re-validates this list on every save/reload RPC; the client admin flag is cosmetic.

### Client-local files (created on each player's machine, not on the server)

| File | Keys | Meaning |
|------|------|---------|
| `dme_creep_client_settings.json` | `enableSounds` (bool, `1`), `masterVolume` (float, `1.0`), `showNotifications` (bool, `1`), `debugMode` (bool, `0`) | Per-player playback settings. `enableSounds: 0` mutes the whole mod locally; `masterVolume` multiplies into the volume pipeline. No version field — missing keys backfill from defaults. |
| `dme_creepv2_ui_presets.json` (version 2) | `version` (int, `2`), `activePreset` (string, `"Default"`), `presets` (array of `{name, green, yellow, red, pink}` ARGB ints) | Admin-menu color presets. Seed presets `Default` / `Neon` / `Muted` / `Military` / `Fallout` are re-created if deleted and refreshed on version bumps; user-created presets are never touched; `Default` cannot be removed. |

**Live-file check (test server, 2026-07):** every key the server actually wrote matches the config classes above 1:1 — no drift between code and JSON output.

---

## Troubleshooting

All log lines are prefixed `[DMECV2]` (plus `[ERROR]` / `[WARN]` / `[DEBUG]`). Debug lines only appear when the respective config's `debugMode` is on.

| Log message | Meaning |
|-------------|---------|
| `Zones config not found, creating default: …` (analogous for every file) | First start or deleted file — defaults were written. Expected once. |
| `… config load returned null, recreating default` / `failed to parse, recreating default` | **Broken JSON** — the file was replaced with defaults. Fix your edit in a copy first; the broken original is overwritten. |
| `Migrating … config from version X to Y` | Old V1/older-V2 file upgraded in place — informational. |
| `MissionServer: player <name> is NOT authorized` | A client sent a save/reload RPC without being on `AdminGUIDs`. The client sees "Not authorized!". |
| `MissionServer: connect-sync sent to <name> (admin=…)` | Per-join config sync — one line per connect is normal. |
| `MissionServer: configs reloaded by <name>` | Admin hotkey/menu reload succeeded — all files re-read from disk and re-synced to all clients. |
| `MissionClient: some keybinds not found - check Inputs.xml` | The mod's `Data/Inputs.xml` was not loaded (broken PBO / missing `inputs=` entry) — admin hotkeys are dead. |

Common gotchas:

- **Admin menu won't open:** your GUID is not in `dme_creep_admins.json`, or the file still contains `REPLACE_WITH_YOUR_GUID`.
- **Everything is silent:** check the per-file `enabled` flag, the per-entry `enabled` flags (most shipped examples are `0` on purpose), and the client's own `enableSounds` / `masterVolume`.
- **Sound ID resolves to nothing:** core IDs are 1–166; IDs ≥ 1000 require `DME-CreepV2-Child` to be loaded on **both** server and clients.
- **Log spam from the zone core:** the auto-created `dme_creep.json` ships with `debugMode: 1` — turn it off for production.

---

**Related:** [[Home]] · [[Config Reference]] · [[Editing Configs]]
