# HeliBackup

Server-authoritative helicopter reinforcement system (`DMEW_HB`). When a faction captures a zone, or an authorised officer pops red smoke, a helicopter flies in, drops an AI squad at a landing zone, and departs. All decision logic runs on the dedicated server (`g_Game.IsDedicatedServer()` gates every entry point); clients only receive the visual entity and positional audio via replication.

Source: `DME_War/scripts/4_World/DMEW_HeliBackup/` and `DME_War/scripts/5_Mission/DMEW_HeliBackup/`. All configuration values are **hardcoded** in `DMEW_HB_Config.c` — there is no JSON config file yet (see below).

## Triggers

Two independent entry points, each with its own cooldown so they never block one another.

### 1. Auto — zone capture
- `DMEW_HB_Manager.OnZoneCaptured(zoneId, factionSide, pos)` fires when a zone flips.
- Gated by `AutoHeliOnZoneCaptureEnabled` (default on).
- A 60 s per-zone lock prevents double spawns from repeated capture events.
- After `AutoHeliMessageDelayMs` (default 5000 ms) the inbound starts with `AutoHeliAiCount` (default 4) units.
- The auto path **never** starts or consumes the manual smoke cooldown.

### 2. Manual — M18 red smoke
- `SmokeClass = "M18SmokeGrenade_Red"`. A passive `DMEW_HB_SmokeScanner` / smoke hook detects the grenade and resolves the nearest player within ~40 m as the caller.
- The rank gate is checked **first**; the shared cooldown (`CooldownSeconds`, default 1800 s / 30 min) is only checked *after* permission passes, so an unauthorised throw cannot grief the cooldown.
- After `MessageDelayMs` (default 6000 ms) the inbound starts with `AiCount` (default 4) units.

Only one event may be active at a time (`m_Active`).

## Rank / faction gate (manual call)
`DMEW_HB_RankChecks.CanPlayerManuallyCallHeli()`:
- Player must be **EAST** or **WEST** (neutral / unknown rejected).
- Faction rank must fall within `MinFactionRankForManualCall`–`MaxFactionRankForManualCall` (default **5–6**, i.e. **Officer or General**). Rank is derived from the player's own-faction points via `DMEW_Ranks.GetRankIndex()`.
- Denied players get yellow feedback ("Du benötigst Fraktionsrang 5 oder 6 …") and no cooldown is armed.

## Landing zone
`FindLandingSpotHybrid(pos)` scores a spot around the target (`LZSearchRadius` 80 m, `LZSearchAttempts` 50, `LZClearRadius` 20 m; slope limits `MaxSlopeLand` 12° / `MaxSlopeHover` 25°):
- Over water → abort with "Kein sicherer Landeplatz …". This is the only condition that actually cancels an inbound.
- Exact target free → used as-is. Otherwise up to `LZSearchAttempts` random candidates inside `LZSearchRadius` are scored (free > distance to nearest blocker > flatness > closeness to the target) and the best is taken.
- Slope between `MaxSlopeLand` and `MaxSlopeHover` → the heli hovers instead of touching down.
- **No free spot anywhere** → `FindLandingSpotHybrid` falls back to the **original target position**, forces `isFreeEnough`, and sets a forced hover at **20 m AGL** (`forceExactHover` / `forcedHoverHeightAGL`). This happens inside the finder, so it applies to the manual *and* the auto path — the extra `!landing.isFreeEnough` fallback in `StartInboundAuto` never fires.

## The helicopter (House-based FakeHeli)
`HeliClass` defaults to `"ExpansionUh1h"`, but `UseFakeHeliForSmokeTrigger` is **true**: the runtime spawns a `DMEW_HB_FakeHeli` via `DMEW_HB_FakeHeliSpawner.Spawn()` — a `House` entity that reuses the Expansion UH1H `p3d` model — **not** a real driveable vehicle.

**Why a House instead of the real `ExpansionUh1h`:** Expansion's helicopter simulation (`ExpansionVehicleHelicopter_OLD`) runs an `Animate()` loop every frame that resets the rotor animation whenever no pilot is aboard, and its `Simulate()` forces `m_RotorSpeedTarget = 0`. Any externally scripted `SetAnimationPhase()` or `SetPosition()` is overwritten on the next frame, and Expansion's disable-simulation branch is commented out, so the loop never stops. A `House` entity has no simulation module, so scripted movement and forced rotor animation are final. Full analysis: `DME_War_Docs/important_heli_info.md`.

**Movement is teleport-based:** a movement timer drives the entity through the flight states `INBOUND → DESCENDING → WAITING → ASCENDING → EXITING`, with client-side rotor spool, dust and downwash particles and a forward pitch tilt. `m_Active` is released after an estimated ~60 s flight window.

## AI squad
`DMEW_HB_AISpawner` (Expansion AI, `#ifdef EXPANSIONMODAI`):
- `factionSide` 1 = EAST, 2 = WEST, else neutral **GUARDS**.
- Units are distributed on a ring around the LZ (radius ≥ 3 m) so they don't stack under the heli; a ranked heli-drop plan (`DMEW_HB_AIRankPlan`) sets the count (default 4–5) and per-unit rank.
- Loadouts are rolled per unit via `DMEW_AIConfig.PickGuardLoadoutName()` and validated against `$profile:ExpansionMod/Loadouts/`.
- Each unit is registered with `DMEW_AIRelationships`, given unlimited reload + full magazines, tagged with faction/rank name-tag data, marked NoLoot, and set to **ROAM + WALK** around the drop zone (walking pace, single roaming waypoint) to minimise server load.
- Timed despawn after `AiDespawnSeconds` (default 1800 s; hard floor 60 s).

## Audio
**What actually plays.** The FakeHeli carries its own client-side sound: `DMEW_HB_FakeHeli` attaches the mod's own soundsets to the entity via `SEffectManager.PlaySoundOnObject()` — a looping `DMEW_HB_HeliLoop_SoundSet` plus a one-shot `DMEW_HB_HeliStart_SoundSet` when the rotors spool. Both are declared in `DME_War/config.cpp` (`CfgSoundSets`). Because the sound is attached to the entity, it moves and attenuates with the helicopter automatically; a retry loop (`EnsureSoundStarted`, 250 ms, 15 s window) covers clients that stream the entity in late.

**The generic RPC sound helper (currently unused by HeliBackup).** `DMEW_HB_Sound.PlayWorldSoundNear(pos, radius, soundSet)` is server-only, iterates players, filters by the radius it is *given*, and sends the CF RPC `"DMEW" / "PlayWorldSound"` (`Param3<vector, string, float>`) to each in-range client, which plays it through `SEffectManager.PlaySound()` at the world position — true 3D audio even without Expansion Chat. The client handler lives in `5_Mission/DMEW_WorldSoundRPCClient.c`. **This helper has no call site in the current code**, and the three related config fields — `HeliSoundRadius`, `HeliEngineExtSoundSet`, `HeliRotorExtSoundSet` — are only set in the constructor and printed in `DebugSummary()`; nothing reads them for playback. Changing them has no audible effect today.

**Text announcements** ("Signal empfangen…", "Der Helicopter ist unterwegs!") go out separately via the native announcement RPC to players within 350–800 m (`SendNear`).

## Configuration — hardcoded defaults (no JSON yet)
**There is no `heli_backup.json`.** `DMEW_HB_Config` carries a `TODO: Implement config schema + JsonFileLoader integration` and has no load/save code — every value below is a code constant set in the class constructor. A JSON config is planned but not implemented. **Admin note:** changing any of these values currently requires editing `DMEW_HB_Config.c` and rebuilding the mod; there is nothing to edit in `$profile:`.

Current hardcoded defaults:

| Field | Default | Purpose |
|---|---|---|
| `Enabled` | true | Master switch |
| `SmokeClass` | `M18SmokeGrenade_Red` | Trigger grenade |
| `HeliClass` | `ExpansionUh1h` | Reference heli class / model source |
| `UseFakeHeliForSmokeTrigger` | true | Use the House-based FakeHeli |
| `CooldownSeconds` | 1800 | Manual-call cooldown |
| `MessageDelayMs` / `AutoHeliMessageDelayMs` | 6000 / 5000 | Delay before inbound |
| `ApproachDistance` | 1200 | Spawn offset (m) of the inbound heli from the LZ |
| `ExitDistance` | 1600 | Exit-point offset (m) the departing heli flies to |
| `OrbitHeight` | 120 | Cruise/orbit altitude (m) above ground |
| `HeliSpeed` | 45 | Cruise flight speed |
| `GroundWaitMs` | 10000 | Wait time (ms) on the ground before ascending |
| `MinFactionRankForManualCall` / `Max…` | 5 / 6 | Officer–General gate |
| `AutoHeliOnZoneCaptureEnabled` | true | Enable capture auto-trigger |
| `AiCount` / `AutoHeliAiCount` | 4 / 4 | Squad size |
| `AiSpawnRadius` | 5 | Ring radius around the LZ |
| `AiDespawnSeconds` | 1800 | 0 = disabled |
| `LZSearchRadius` / `Attempts` / `ClearRadius` | 80 / 50 / 20 | LZ search |
| `MaxSlopeLand` / `MaxSlopeHover` | 12 / 25 | Slope limits (deg) |
| `HeliSoundRadius` | 900 | Audio broadcast radius — **currently unread** (see Audio) |
| `HeliEngineExtSoundSet` / `HeliRotorExtSoundSet` | UH1H ext sets | Positional soundsets — **currently unread** (see Audio) |

## Reference helicopters
The Expansion helicopters analysed for this system (`DME_War_Docs/infos_uh1h.md`, `infos_mh6.md`):
- **UH1H "Huey"** — entity `ExpansionUh1h : ExpansionHelicopterScript` (newer framework path: `Vehicle_ExpansionUh1h : ExpansionVehicleHelicopterBase`). `fuelCapacity 119`, 4 doors, vital attachments Battery / IgniterPlug / HydraulicHoses, rotor anim sources `rotor` / `rearrotor` / `hiderotor` / `hiderotorblur`. This is the model the FakeHeli renders.
- **MH6 "Little Bird"** — entity `ExpansionMh6`, `fuelCapacity 192`, `SimulationModule.maxSpeed 220`, 4 seats, GlobalHealth 5000, same rotor anim sources. Available as an alternative `HeliClass` if configured.

Both share the `ExpansionVehicleHelicopterBase` framework and register `m_Simulation.m_RotorSpeed` as a NetSync float — the exact variable that makes the real vehicle unsuitable for scripted flight and drives the FakeHeli approach above.

**Related:** [[Zone Capture]] · [[AI Backup]] · [[Faction System]] · [[Config Reference]] · [[Performance and Scaling]] · [[Troubleshooting]]
