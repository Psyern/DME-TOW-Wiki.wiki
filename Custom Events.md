# Custom Events

**DME_Custom_Events** is a standalone sub-mod that adds four server-side PvE events, all sharing one config folder and one loot-reward system:

| Event | Started by | Config file(s) |
|-------|------------|----------------|
| **Zombie Waves** (ZedWave) | "System starten" action on a `psyerns_computer` → difficulty select UI | `zombie_wave_config.json`, `zeds.json` |
| **Overload Countdown** | "Overload Countdown starten" action on a `psyerns_computer_oc` → difficulty select UI | `overload_config.json`, `overload_difficulties.json` |
| **CodeBreaker** | "CodeBreaker starten" action on a `psyerns_codebreaker_module` | `codebreaker.json` |
| **Heli Event** | "Helicopter anfordern" action on a `DME_HeliCallStation` radio; optionally automatic (server tick, spawn-chance roll per POI) when `AutoSpawn = 1` | `heli_config.json` |

All rewards for all four events come from the shared **`EventLootRewards.json`** preset pool.

All event logic is **server-authoritative**: managers, spawning, timers, PIN evaluation and reward crates run only on the dedicated server (gated by `IsDedicatedServer()`). The client side is limited to UI menus (difficulty select, code input, CodeBreaker board, Overload timer HUD, heli HP bar) and audio/particle effects, driven over the CF RPC channel `"DMECE"`.

**Config folder:** `$profile:DeadmansEcho/PsysEvents/`

**Load / reload behavior (applies to every file below):**
- All configs are loaded **once at server start** (`MissionServer.OnInit`). There is **no hot-reload** — restart the server after editing.
- Missing files are **auto-created with defaults** on first start. Never create them by hand; start the server once and edit the generated file.
- Every loader runs a **repair pass**: invalid or missing values (zero/negative timers, empty `RewardID`, missing difficulty tiers, short position arrays) are silently reset to defaults and the repaired file is **written back to disk**. If your edit "disappears" after a restart, the repair pass rejected it.
- Positions are JSON arrays `[X, Y, Z]` (Y = height). A position of `[0, 0, 0]` means "not placed" — the event entity is skipped/not spawned there.

The Heli Event uses the Expansion MH6 model, so **DayZ Expansion vehicles must be loaded** for it.

---

## Event Flow

### Zombie Waves
A player interacts with the zone's start computer, picks **Easy / Normal / Hard**, and the zone runs through phases `IDLE → ARMED → WAVE_ACTIVE/WAVE_COMPLETE (×5) → MISSION_COMPLETE`. Five zombie waves spawn around the four objective terminals (`psyerns_radiation_terminal`, activated in sequence); wave 1 starts after a 30 s intermission and each wave has a 240 s time limit. After the waves, a **code phase** (150 s) plays a 4-digit audio code from the alert terminal (`psyerns_alert_terminal`); players submit it via the terminal's code-input UI or the chat command `/code 1234` (3 attempts). Success spawns a reward crate at `RewardCratePos`. All objective/terminal entities are found **or spawned** at the configured positions on server start.

### Overload Countdown
Registered at startup only if `Enabled = 1`; the starter computer (`psyerns_computer_oc`) is spawned at `Positions.CorePos`. On start the selected difficulty tier (from `overload_difficulties.json`) overrides the base timing/spawn values. Players must insert fuses into fuseboxes (`psyerns_fusebox_1/2`, action "Sicherung einsetzen") before the countdown expires; each fuse adds `TimeBonusPerFuseSeconds`. Zombies spawn continuously in rising intensity (spawn multiplier ramps from `SpawnMultiplierMin` to `Max` over the countdown, elite chance likewise). Success spawns a reward crate at `Positions.RewardPos`; failure triggers an explosion (`FailExplosionRadius`) and an optional **artillery barrage**. Fog/ash particles and an alarm dress the area while active.

### CodeBreaker
A Mastermind-style PIN minigame on up to two placed modules (`Modul1` / `Modul2`). The server generates a 4-digit PIN with unique digits; each guess returns GREEN / WHITE / BLACK markers. `MaxAttempts` guesses per session; solving spawns a reward crate at the module's `RewardPos` (the crate persists until the next session starts on that module). Per-player cooldown (`Cooldown`, default 24 h) is persisted to `codebreaker_cooldowns.json`.

### Heli Event
Two ways to start it, controlled by the root `AutoSpawn` flag:

- **Player call (default, `AutoSpawn = 0`).** At startup the manager spawns one `DME_HeliCallStation` radio per `HeliSpawns` entry that has a non-zero `CallPos` (reusing an existing station within 3 m). Players channel the 3 s hold action **"Helicopter anfordern"** on it; the server then re-checks the POI cooldown, whether a heli is already active, and the personal cooldown in `DME_HeliEvent_Manager.TryTriggerEvent`. `SpawnChance` is **not** rolled on this path. Two entries whose `CallPos` are closer than 3 m share a station — the second POI is skipped with an error in the log.
- **Automatic (`AutoSpawn = 1`).** The manager ticks every 60 s and, for each entry whose POI cooldown has expired, rolls `SpawnChance`.

If `AutoSpawn` is `0` **and** no `CallPos` is configured, the event can never start — the manager logs a warning at startup.

Once started, an AI-controlled MH6 patrols the POI (radius 325 m, altitude 50–90 m), engages players (gatling, explosion attacks, bombing-run phase) and must be shot down. The crash spawns a wreck and a reward crate (crate persists until the next heli spawns at that POI; wreck despawns after 600 s). `Difficulty` maps to a loot tier: 1 → Easy, 2 → Normal, 3/4 → Hard.

---

## `$profile:DeadmansEcho/PsysEvents/zombie_wave_config.json`

Root object:

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `Version` | int | `5` | Config schema version. Managed by the mod — do not lower it (V3→V4 migration copies zone-level `RewardCrate` into the tiers). |
| `ZedWaveConfig` | map | 1 zone `"Zone1"` | Map of zone name → zone object. Add more zones by adding more keys. |

Per zone (`DMEZedWaveZoneConfig`):

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `Objective1`–`Objective4` | float[3] | `[0,0,0]` | Positions of the four objective terminals (`psyerns_radiation_terminal`). |
| `Objective1Rotation`–`Objective4Rotation` | float[3] | `[0,0,0]` | Yaw/pitch/roll of each objective. |
| `ZedCountWave1`–`ZedCountWave5` | int | `20,20,20,20,5` | **Legacy V1 baseline** wave sizes. Only used to *generate* the `Difficulties` tiers when they are missing; live gameplay reads `Difficulties.*.ZedCounts`. |
| `MainObjectivePos` / `MainObjectiveRotation` | float[3] | `[0,0,0]` | Position/rotation of the alert terminal (`psyerns_alert_terminal`) used for the code phase. |
| `ZedSpawnRadius` | float | `50.0` | Legacy V1 baseline spawn radius (same rule as the wave counts). |
| `Cooldown` | int | `0` | Legacy V1 baseline zone cooldown seconds; tiers carry their own `Cooldown`. |
| `PlayerCooldown` | int | `3600` | Per-player re-start lock in seconds (repaired to 3600 if ≤ 0). |
| `RewardCratePos` / `RewardCrateRotation` | float[3] | `[0,0,0]` | Where the reward crate spawns on mission success. |
| `SystemStartItemPos` / `SystemStartItemRotation` | float[3] | `[0,0,0]` | Position of the start computer (`psyerns_computer`; the class is fixed, only the placement is configurable). |
| `DefaultDifficulty` | string | `"Normal"` | Tier used when none is chosen. |
| `Difficulties` | map | Easy/Normal/Hard | Difficulty tiers, auto-generated from the legacy fields if missing (Easy = 70 % counts, Hard = 160 % counts). |

Per difficulty tier (`DMEZedWaveDifficultyTier`):

| Field | Type | Default (Normal) | Meaning |
|-------|------|------------------|---------|
| `ZedCounts` | int[5] | `[20,20,20,20,5]` | Zombies per wave (5 waves). |
| `SpawnRadius` | float | `50.0` | Spawn ring radius around the active objective. |
| `Cooldown` | int | `1800` | Zone cooldown in seconds after a run on this tier. |
| `RewardID` | string | `"Knight"` | Preset name in `EventLootRewards.json`. |
| `RewardCrate` | string | `"WoodenCrate"` | Classname of the spawned reward container. |
| `ZedHealthMult` / `ZedDamageMult` / `ZedSpeedMult` | float | `1.0` | Multipliers applied to spawned zombies. |
| `SpecialInfectedChance` | float | `0.04` | Chance per spawn to pick from `zeds.json` → `SpecialClassNames`. |

---

## `$profile:DeadmansEcho/PsysEvents/zeds.json`

Zombie class pool shared by the ZedWave and Overload spawners.

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `Version` | int | `1` | Schema version. |
| `ZedConfig.ClassNames` | string[] | 109 vanilla `ZmbM_`/`ZmbF_` classes | Pool for normal spawns. Repaired to the full default list if empty. |
| `ZedConfig.ExcludedClassNames` | string[] | `[]` | Blacklist — classes listed here are skipped even if present in `ClassNames`. |
| `ZedConfig.SpecialClassNames` | string[] | 11 military/NBC/firefighter classes | Pool for "special infected" / elite rolls. Repaired to defaults if empty. |

If the whole pool filters down to nothing, the spawner falls back to `ZmbM_CitizenASkinny_Brown`.

---

## `$profile:DeadmansEcho/PsysEvents/EventLootRewards.json`

Shared loot presets for **all four events** (loaded once via `DME_EventLootRewardsService`). Events reference a preset by its `RewardID` string.

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `Version` | int | `3` | Schema version. A legacy flat format (preset-level `RewardAmount`/`Items`) is auto-migrated into a `"Normal"` tier. |
| `Presets` | map | 1 preset `"Knight"` | Preset name → preset object. |

Per preset:

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `RewardCrate` | string | `"WoodenCrate"` | Fallback crate classname (ZedWave tiers can override it). |
| `Difficulties` | map | Easy/Normal/Hard | Loot tier per difficulty. Missing tiers are auto-derived from Normal (Easy: fewer rolls, ×0.85 chances; Hard: more rolls, ×1.10 chances). |

Per loot tier:

| Field | Type | Default (Normal) | Meaning |
|-------|------|------------------|---------|
| `RewardAmount` | int | `-4` | Number of successful item rolls placed in the crate. **Negative = random count** between 1 and \|value\| (so `-4` → 1–4 items); positive = exact count. |
| `ChanceMult` | float | `1.0` | Multiplier applied to every item's `Chance` (clamped to 0–1). |
| `Items` | array | PunchedCard, CJ_Key200, ShippingContainerKeys_Orange | Weighted item list, iterated round-robin until `RewardAmount` rolls succeed. |
| `Items[].ClassName` | string | — | Item classname. |
| `Items[].Count` | int | `1` | Quantity per successful roll (stackables spawn as one stack, capped at max stack). |
| `Items[].Chance` | float | — | Per-roll success chance 0–1. |

Reward crates from ZedWave/Overload/Heli are cleaned up after **600 s** (`ScheduleRewardCrateCleanup`); CodeBreaker crates persist until the module's next session.

> **Important:** a `RewardID` that has no matching preset yields **no loot**. Check every `RewardID` used in the other files exists here (see *Live-config notes* below).

---

## `$profile:DeadmansEcho/PsysEvents/overload_config.json`

Base event definition. Note that `TotalTimeSeconds`, `FuseCount`, `TimeBonusPerFuseSeconds` and the `Spawn` block act as **fallbacks only** — when a difficulty is selected, the tier values from `overload_difficulties.json` take precedence.

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `Version` | int | `4` | Schema version (V1→V2 and V2→V3 `RewardPool`→`RewardID` migrations are automatic). |
| `Enabled` | int | `1` | `0` disables the event entirely — it is not registered and the starter computer is not spawned. |
| `EventName` | string | `"Overload Countdown"` | Display name used in messages. |
| `TotalTimeSeconds` | int | `180` | Base countdown length (overridden per tier). |
| `FuseCount` | int | `3` | Base number of fuses required (overridden per tier; clamped to the size of `Positions.Fuses`). |
| `TimeBonusPerFuseSeconds` | int | `20` | Seconds added per inserted fuse (overridden per tier). |
| `ActivationRadius` | float | `30.0` | Radius around the core within which players count as participating. |
| `FailExplosionRadius` | float | `35.0` | Damage radius of the failure explosion. |
| `PlayerCooldown` | int | `3600` | Per-player start lock in seconds (persisted in `overload_cooldowns.json`). |
| `Spawn.BaseZedsPerTick` | int | `4` | Zombies spawned per tick at intensity 1.0 (fallback). |
| `Spawn.TickSeconds` | int | `10` | Spawn tick interval. |
| `Spawn.MaxAliveZeds` | int | `40` | Alive cap (fallback). |
| `Spawn.SpawnRadius` | float | `55.0` | Spawn ring radius around the core. |
| `Spawn.SpawnMultiplierMin` / `Max` | float | `1.0` / `2.5` | Intensity ramp over the countdown (fallback). |
| `Spawn.EliteChanceMin` / `Max` | float | `0.02` / `0.10` | Elite (special zed) chance ramp (fallback). |
| `Rewards_Easy.RewardID` / `Rewards_Normal.RewardID` / `Rewards_Hard.RewardID` | string | `"Knight"` | Loot preset per difficulty (empty values are repaired back to `"Knight"`). |
| `Visuals.EnableSmoke` | int | `1` | Smoke effects at the core. |
| `Visuals.EnableAlarm` | int | `1` | Alarm sound loop. |
| `FogSettings.Enabled` | int | `1` | Client fog field while the event runs. |
| `FogSettings.ParticleId` | string | `"FOGNEW"` | Particle preset (`DME_Overload_ParticleList`). |
| `FogSettings.GridSpacing` / `GridSpacingMin` | float | `20.0` / `10.0` | Fog emitter grid density (max/min spacing). |
| `FogSettings.HeightOffset` | float | `1.5` | Emitter height above ground. |
| `FogSettings.AshEnabled` | int | `1` | Ash particle overlay. |
| `FogSettings.AshSpacing` | float | `120.0` | Ash emitter spacing. |
| `Positions.CorePos` / `CoreRotation` | float[3] | `[0,0,0]` | Core / starter computer (`psyerns_computer_oc`) placement. Event does not spawn while `[0,0,0]`. |
| `Positions.Fuses[]` | array | 3 entries | Fusebox pool; each entry has `Pos` and `Rotation` (float[3]). The active tier picks `FuseCount` boxes from this pool — provide at least 5 entries for the default Hard tier. |
| `Positions.RewardPos` | float[3] | `[0,0,0]` | Reward crate position on success. |
| `Positions.CoreFogRadius` | float | `200.0` | Fog field radius around the core. |
| `Artillery.Enabled` | int | `1` | Artillery barrage on failure. |
| `Artillery.RadiusMeters` | float | `50.0` | Impact scatter radius. |
| `Artillery.ImpactCount` | int | `120` | Number of impacts. |
| `Artillery.DurationMs` | int | `20000` | Barrage duration. |
| `Artillery.ProjectileClassName` | string | `"RGD5Grenade_Ammo"` | Ammo class detonated per impact. |

---

## `$profile:DeadmansEcho/PsysEvents/overload_difficulties.json`

Difficulty tiers for the Overload Countdown. The keys `Easy` / `Normal` / `Hard` are fixed (missing tiers are re-created; an unknown selection falls back to `Normal`). These values **override** the base values in `overload_config.json` for the chosen run.

| Field | Type | Easy | Normal | Hard | Meaning |
|-------|------|------|--------|------|---------|
| `TotalTimeSeconds` | int | `240` | `165` | `140` | Countdown length. |
| `FuseCount` | int | `3` | `3` | `5` | Fuses required (Hard needs ≥ 5 entries in `Positions.Fuses`, otherwise clamped). |
| `TimeBonusPerFuseSeconds` | int | `30` | `15` | `12` | Time added per fuse. |
| `BaseZedsPerTick` | int | `4` | `7` | `11` | Zombies per spawn tick at intensity 1.0. |
| `MaxAliveZeds` | int | `30` | `55` | `95` | Alive cap. |
| `SpawnMultiplierMin` / `Max` | float | `0.8`/`1.6` | `1.1`/`2.8` | `1.5`/`4.0` | Intensity ramp. |
| `EliteChanceMin` / `Max` | float | `0.01`/`0.06` | `0.04`/`0.15` | `0.10`/`0.32` | Elite chance ramp. |
| `ZedHealthMult` / `ZedDamageMult` / `ZedSpeedMult` | float | `0.85`/`0.8`/`1.0` | `1.15`/`1.15`/`1.05` | `1.6`/`1.5`/`1.2` | Zombie stat multipliers. |
| `Cooldown` | int | `300` | `300` | `300` | Event cooldown seconds after a run on this tier (repaired to 300 if ≤ 0). |

Root `Version` is `4`; setting it lower triggers the one-time V4 **re-tune migration that overwrites all three tiers** with the defaults above — leave it alone.

---

## `$profile:DeadmansEcho/PsysEvents/codebreaker.json`

Configuration **and live session state** in one file — the server writes `CurrentPIN`, `AttemptsUsed`, `History` and `LastSolvedAt` back into it during play. Only edit it while the server is stopped, and only the fields marked *admin* below.

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `Version` | int | `1` | Schema version. |
| `Cooldown` | int | `86400` | *(admin)* Per-player cooldown in seconds (default 24 h). Persisted per SteamID in `codebreaker_cooldowns.json`. |
| `MaxAttempts` | int | `10` | *(admin)* Guesses per session. |
| `Modul1` / `Modul2` | object | zeroed | The two module slots. A slot with `ModulePos = [0,0,0]` is not spawned. |

Per module:

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `ModulePos` / `ModuleRotation` | float[3] | `[0,0,0]` | *(admin)* Placement of the `psyerns_codebreaker_module` terminal. |
| `RewardPos` | float[3] | `[0,0,0]` | *(admin)* Reward crate position on solve. |
| `RewardID` | string | `""` | *(admin)* Loot preset in `EventLootRewards.json` (e.g. `"Knight"`). |
| `IsActive` | int | `0` | *(state)* Session currently running. |
| `CurrentPIN` | string | `""` | *(state)* The active 4-digit PIN (unique digits, server-generated). |
| `AttemptsUsed` | int | `0` | *(state)* Guesses consumed this session. |
| `History` | array | `[]` | *(state)* Past guesses with `Guess` + `Markers` (`GREEN`/`WHITE`/`BLACK`). |
| `LastSolvedAt` | string | `""` | *(state)* Timestamp of the last solve. |

---

## `$profile:DeadmansEcho/PsysEvents/heli_config.json`

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `ConfigVersion` | int | `4` | Schema version (anything below 4 is repaired up to 4). |
| `DebugMode` | int | `0` | `1` enables verbose heli debug behavior; anything else is reset to 0. |
| `AutoSpawn` | int | `0` | `1` = the manager keeps rolling `SpawnChance` on its 60 s tick. `0` = the event only starts when a player calls it in at a radio station. Any other value is repaired to `0`. |
| `HeliSpawns` | array | 2 example entries | One entry per patrol POI. |

Per spawn entry:

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `POI_Pos` | float[3] | example coords | Patrol center. The heli orbits this point (radius 325 m, altitude 50–90 m). |
| `CallPos` | float[3] | `[0,0,0]` | Where the `DME_HeliCallStation` radio for this POI is placed. `[0,0,0]` = no station for this POI. Keep stations at least 3 m apart. |
| `CallRotation` | float[3] | `[0,0,0]` | Orientation of that radio station. |
| `RewardID` | string | `"Knight"` | Loot preset in `EventLootRewards.json` (empty is repaired to `"Knight"`). |
| `Difficulty` | int | `1` | `1` Easy, `2` Middle, `3` Hard, `4` Very Hard (out-of-range repaired to 1). Loot tier mapping: 1→Easy, 2→Normal, 3/4→Hard. |
| `SpawnChance` | float | `0.5` | Roll per manager tick (60 s) once the POI is off cooldown — **only evaluated when `AutoSpawn = 1`**; out of 0–1 repaired to 0.5. |
| `Cooldown` | int | `1800` | Seconds after a heli is destroyed before this POI may roll again. |
| `PlayerCooldown` | int | `3600` | Per-player reward lock in seconds. |
| `Lifetime` | float | `14400.0` | Max patrol lifetime in seconds before the heli despawns (4 h). |
| `CombatDespawnGrace` | float | `600.0` | Extra time granted while the heli is in combat so it does not despawn mid-fight. |

---

## State Files (do not edit)

Written automatically next to the configs; safe to delete only if you want to reset the corresponding cooldowns:

| File | Content |
|------|---------|
| `codebreaker_cooldowns.json` | Per-player CodeBreaker cooldowns (SteamID + expiry in minutes-since-2000, restart-safe). |
| `overload_cooldowns.json` | Per-player Overload Countdown cooldowns (same format). |

---

## Admin Notes

- **There are no admin chat commands** to force-start events. All four are started in-world through their actions — ZedWave, Overload and CodeBreaker at their terminals, the Heli Event at its radio station (or by the `AutoSpawn` timer). The only chat command is the player-facing `/code <digits>` used to submit the ZedWave code (equivalent to the alert-terminal UI).
- **Disable an event:** Overload has a real switch (`Enabled: 0` in `overload_config.json`). The others are disabled implicitly: ZedWave — remove all zones (note the repair pass re-creates a default `Zone1` with `[0,0,0]` positions, which stays inert); CodeBreaker — leave both `ModulePos` at `[0,0,0]`; Heli Event — empty the `HeliSpawns` array, or leave `AutoSpawn` at `0` and every `CallPos` at `[0,0,0]` (setting `SpawnChance: 0.0` alone no longer disables it, because the radio-station path ignores `SpawnChance`).
- **Reset a player cooldown:** stop the server and remove the player's entry from the corresponding `*_cooldowns.json`.
- Server messages and action prompts are currently **German** ("System starten", "Sicherung einsetzen", "/code", mission chat messages).

## Live-config notes (test server, 2026-08)

Snapshot of the files actually on the test server under `$profile:DeadmansEcho/PsysEvents/`. They are no longer the auto-generated defaults:

- `EventLootRewards.json` is at `Version 3` and defines **seven** presets: `zombie_wave_easy`, `zombie_wave_normal`, `zombie_wave_hard`, `overload_easy`, `overload_normal`, `overload_hard`, `Codebreaker`. The code's built-in default preset `"Knight"` is **not** present — so any `RewardID` still pointing at `"Knight"` (which is what the repair pass writes into an empty field) would yield **no loot**. Check every `RewardID` against this list.
- Placements are set: ZedWave `Zone1` (objectives, alert terminal, reward crate, start computer), Overload `CorePos`/`RewardPos` with 8 fuse entries, and CodeBreaker `Modul1` (`RewardID: "Codebreaker"`). `Modul2` is still `[0,0,0]` and therefore not spawned.
- `overload_config.json` has `Enabled: 0` — the Overload Countdown is currently switched off.
- `heli_config.json` is still at `ConfigVersion 3` (pre-`AutoSpawn` schema) with three POIs, all at `SpawnChance: 0.0`, using `RewardID`s `zombie_wave_easy` / `zombie_wave_hard` / `overload_normal`. On the next server start it will be repaired up to version 4 and gain the `AutoSpawn` / `CallPos` / `CallRotation` keys — with `AutoSpawn` defaulting to `0` and no `CallPos` set, the Heli Event cannot start until at least one `CallPos` is filled in (or `AutoSpawn` is set to `1` together with a non-zero `SpawnChance`).

**Related:** [[Home]] · [[Config Reference]] · [[Editing Configs]]
