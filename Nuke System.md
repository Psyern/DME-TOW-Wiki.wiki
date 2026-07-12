# Nuke System

<p align="center"><img src="images/nuke.png" alt="Nuke System" width="820"></p>

`DME_Nuke` is a sub-mod of the DME family that delivers a scripted nuclear-strike event: a control center armed with keycards launches a bomber that flies in, drops a bomb, and detonates a full audiovisual explosion with a fallout zone and radioactive cleanup loot. The event is **server-authoritative** — all object spawning and flow control run on the server, while particles, post-processing, camera shake and sound are played (or triggered) client-side.

---

## Event Flow

1. **Arm the control center.** Three keycards are inserted into the control center. Once all three are in place the launch menu unlocks (a dedicated nuke launch menu / HUD element drives the arming — see [[Nametags and HUD]]).
2. **Pick a target.** The launch menu lists up to **five configurable strike targets** (name + picture icon), synced from the server config — see [Configuration](#configuration--nuke_configjson) below. The server validates the request (player within 4 m of the control center, all 3 keycards, target name exists in config) and broadcasts a launch announcement naming the player and the target.
3. **Bomber flyover.** The server spawns a bomber 3000 m from the target and flies it in on a straight heading, broadcasting its engine loop as it approaches.
4. **Bomb drop and fall.** Over the target the bomber releases the bomb, which falls with an audible whistle.
5. **Detonation.** On impact the bomb spawns the explosion entity: expanding shockwave, fire column and mushroom-cloud particles, a bright post-process flash, camera shake, tree destruction, an optional radioactive fallout area, and radioactive junk to clean up.
6. **Persistent state.** The fallout state persists across server restarts (see [Persistence](#persistence--nuke_statejson)).

Internally the effect is built from **three entities spawned in sequence**:

```
DMENukeBomber   -->   DMENukeBomb   -->   DMENukeBombEffect
   (C130J plane)      (falling bomb)      (explosion + effects)
```

---

## Phase 1 — Bomber (`DMENukeBomber`)

Model: **C130J** (Expansion Vehicles). Inherits `HouseNoDestruct`.

| Property | Value |
|----------|-------|
| Spawn distance | 3000 m from target, random 360 degree bearing |
| Spawn height | `SurfaceY + 400 m` |
| Flight tick | `OnFlyTick()` every **50 ms** (20 Hz), server |
| Speed | `25 * 2.5 = 62.5 m/s` (~225 km/h) |
| Cruise height | constant `SurfaceY + 500 m` (follows terrain) |
| Heading | straight line to target, fixed angle (no turns) |
| Flight time | ~48 s (3000 m / 62.5 m/s) |

**Drop logic (server):** each tick checks `distance to target <= RandomFloat(0, 5 m)`; on match it spawns `DMENukeBomb` 10 m below the bomber. The bomber then persists 20 s and is deleted. If the bomber leaves the map bounds (outside `0–15470`) it is deleted immediately.

**Sound (client):** `dme_nuke_Bomberplane_SoundSet` (`bomberplane.ogg`) — looping engine sound attached to the object, started 500 ms after spawn via `PlaySoundSetLoop()`. Range 1200 m, volume 4.

---

## Phase 2 — Bomb (`DMENukeBomb`)

Spawned by the bomber at `Bomber.Position - 10 m Y`. Inherits `House` (no visible model — audible only).

| Property | Value |
|----------|-------|
| Fall tick | `NukeFall()` / `EOnFall()` every **10 ms**, server |
| Velocity | `SetVelocity(0, -20, 0)` — 20 m/s downward |
| Physics | dynamic physics enabled (`CreateDynamicPhysics`) |
| Orientation | `-90 degree pitch` (straight down) |
| Landing | `EOnLand()` fires after a fixed **23 s** timer (not ground contact) |

**On landing:** the position is snapped to ground height `SurfaceY(x, z)`, `DMENukeBombEffect` is spawned there, all trees and bushes within a **250 m** radius are destroyed (`SetHealth(0)`), and the bomb deletes itself.

**Sound (client):** `dme_nuke_Whistle_SoundSet` (`bombwhistle.ogg`) — one-shot whistle started 8 s after the bomb spawns via `PlaySoundSet()`. Range 1500 m, volume 20.

---

## Phase 3 — Explosion (`DMENukeBombEffect`)

Spawned at ground height on the target. Inherits `HouseNoDestruct`. **Lifetime 90 s**, then deleted server-side.

### Particles

Three particle effects fire in sequence at the explosion centre:

| Order | Particle | File | Start | Behaviour |
|-------|----------|------|-------|-----------|
| 1 | `DME_RING` | `particles/ring.ptc` | immediate | shockwave ring, expands horizontally outward |
| 2 | `DME_CHEMINE` | `particles/chemine.ptc` | immediate | fire / smoke column, rises vertically |
| 3 | `DME_NUKEBOMB` | `particles/nukebomb.ptc` | **+5.2 s** | mushroom cloud, rises and expands |

### Fallout — Terje Radiation (optional)

When **TerjeRadiation** is loaded, the detonation creates a `TerjeRadioactiveScriptableArea` at the impact point:

- Radius **600 m** (`InnerRadius = 200`, `OuterRadius = 600` — full power inside 200 m, fading to 0 at 600 m)
- Power **5**
- Height **-500 to +500** (cylinder)

The area is only created at explosion time, not on bomb spawn.

### Radioactive junk

The detonation spawns **`JunkAmount` × `psyerns_waste_pile`** objects (configurable, default **20** — see [Configuration](#configuration--nuke_configjson)) scattered 2–25 m around the impact with a minimum 4 m separation between piles. Each is removed with a **shovel** (`FieldShovel` / `Shovel`) via a continuous action of **45 s per object**; on completion the junk object is deleted.

### Post-processing (client)

**Colorization** runs in two phases, updated every 500 ms, tinted orange RGB `(0.70, 0.23, 0.0)`:

| Phase | Duration | EV | Effect |
|-------|----------|----|--------|
| Flash | 0–5 s | 2.0 | extreme bright flash, orange tint |
| Glow | 5–80 s | 1.0 | fading afterglow |
| Reset | after 80 s | 0.0 | all PP effects cleared |

**Camera shake:** 60 shakes over 6 s (every 100 ms), effective intensity 1.0 — `SpawnCameraShake(1.0, 1.75, 4, 4)`.

---

## Sound Reference

| Phase | SoundSet | File | Start | Range | Vol | Type |
|-------|----------|------|-------|------:|----:|------|
| Bomber | `dme_nuke_Bomberplane_SoundSet` | `bomberplane.ogg` | spawn +0.5 s | 1200 m | 4 | loop |
| Bomb | `dme_nuke_Whistle_SoundSet` | `bombwhistle.ogg` | spawn +8 s | 1500 m | 20 | one-shot |
| Explosion | `dme_nuke_NukeBomb_SoundSet` | `nukeexplosion.ogg` | immediate | 3500 m | 20 | loop* |
| Siren | `dme_nuke_Siren_SoundSet` | `sirenloopmono.ogg` | — | 2500 m | 0.6 | (defined, currently unused) |

> \* The explosion uses `PlaySoundSetLoop` with `SetSoundLoop(false)` — it plays once and stops. The `Siren` SoundSet is defined in config but is not currently wired into the sequence; the audible warning during the strike is the bomber engine loop followed by the bomb whistle.

---

## Full Timeline

```
t = 0 s      Bomber spawns 3000 m out, flies toward target   (engine loop)
t ~ 48 s     Bomber reaches target, drops bomb               (bomb falls -20 m/s)
t ~ 56 s     Bomb whistle starts (8 s after bomb spawn)
t ~ 71 s     Bomb "lands" (23 s timer) -> DMENukeBombEffect spawns
             Ring + Chemine particles, explosion sound,
             camera shake (6 s), PP flash phase (5 s)
t ~ 76 s     Mushroom cloud starts (5.2 s after detonation), PP glow phase
t ~ 151 s    PP effects reset (80 s after detonation)
t ~ 161 s    All particles stopped, effect entity deleted (90 s after detonation)
```

---

## Build & Setup

The mod follows standard DayZ layering (`3_Game` / `4_World` / `5_Mission`) and packs particles and sounds alongside the scripts:

```
DME_Nuke/
  config.cpp                        CfgVehicles, CfgSoundShaders, CfgSoundSets
  particles/                        ring.ptc, chemine.ptc, nukebomb.ptc, ...
  sounds/                           bomberplane.ogg, bombwhistle.ogg, nukeexplosion.ogg, sirenloopmono.ogg
  scripts/
    3_Game/DME_Nuke_ParticleList.c  particle registration (RING, CHEMINE, NUKEBOMB)
    4_World/Config/DMENukeConfig.c   nuke_config.json loader (targets, JunkAmount, control center)
    4_World/Entities/NukeBomb/       DMENukeBomber.c, DMENukeBomb.c, DMENukeBombEffect.c
    5_Mission/Persistence/           DMENukeState.c, DMENukePersistenceSpawner.c (nuke_state.json)
```

Setup requirements:

- **`config.cpp`** defines `CfgPatches` / `CfgMods` (loading the three script layers), `CfgVehicles` for the entity classes, and `CfgSoundShaders` / `CfgSoundSets` for the four SoundSets.
- **`ParticleList`** is extended (`modded class ParticleList`) to register `RING`, `CHEMINE` and `NUKEBOMB` from `DME_Nuke/particles/` before they are played.
- **Client / server split:** object spawning and deletion (bomber, bomb, effect, junk, fallout area) run on the server only; particles, post-process and camera shake run on the client.
- **Path style:** config paths use single backslashes (e.g. `DME_Nuke\sounds\bomberplane`), `requiredVersion = 0.1`.
- The core timings (23 s fall, 5.2 s mushroom delay, 90 s cleanup) are fixed in code.

---

## Configuration — `nuke_config.json`

**Location:** `$profile:DeadmansEcho/Nuke/nuke_config.json`
**Class in code:** `DMENukeConfig` (`DME_Nuke/scripts/4_World/Config/DMENukeConfig.c`), loaded server-side by `DMENukeConfigService`. Created automatically with the defaults below on first boot. The same file is re-read by DME_War (`DMEW_NukeMissionConfig`) to spawn the control center and to serve the launch-menu target list.

| Key | Type | Default | Meaning |
|-----|------|---------|---------|
| `Version` | int | `2` | Config format version. Leave as is. |
| `JunkAmount` | int | `20` | How many `psyerns_waste_pile` cleanup objects spawn per detonation. |
| `ControlCenterPos` | vector `"x y z"` | `4603.71 353.048 9566.65` | Where `Psyern_Object_ControlCenter` is spawned (5 s after mission start, placed on surface). `"0 0 0"` skips the spawn. |
| `ControlCenterRot` | vector `"yaw pitch roll"` | `0 0 0` | Control-center orientation. |
| `TargetID1` … `TargetID5` | object | see below | The five selectable strike targets. |

Each `TargetID<n>` entry:

| Key | Type | Default (TargetID1) | Meaning |
|-----|------|---------------------|---------|
| `TargetName` | string | `"NWAF"` | Display name in the launch menu. **Empty string disables the slot** — it is filtered out server-side and never sent to clients. |
| `TargetPos` | vector `"x y z"` | `4500 0 10200` | Impact point. The Y component is ignored — the server snaps the strike to `SurfaceY(x, z)`. |
| `Picture` | int | `1` | Icon shown next to the target in the launch menu (see ID table below). |

Default targets (Chernarus): `NWAF` (4500, 10200, pic 1), `Elektro` (10500, 2300, pic 4), `Cherno` (6700, 2500, pic 4), `Zeleno` (2500, 5200, pic 6), `Tisy` (1700, 13800, pic 12).

### Target-selection flow

1. On opening the launch menu the client requests the target list (`RequestNukeTargets`, CF RPC); the server collects all `TargetID1–5` entries with a non-empty `TargetName` and sends `Name|X|Y|Z|Picture` tuples back.
2. The menu renders one entry per target with its `Picture` icon.
3. On launch (`RequestNukeLaunch`) the server re-validates proximity (≤ 4 m to the control center), the 3 keycards and the target name against the config, then spawns the bomber 3000 m out on a random in-bounds bearing plus a `DMENukeSiren` at the target, and broadcasts who launched at what.

### Picture IDs

Icons are mapped in DME_War (`DMEW_NukePictures`, `DME_War/assets/*.edds`):

| ID | Icon | ID | Icon | ID | Icon |
|----|------|----|------|----|------|
| 0 | (none) | 5 | fishing | 10 | landside |
| 1 | airport | 6 | forest | 11 | mountains |
| 2 | airport2 | 7 | forest2 | 12 | tisy |
| 3 | baloon | 8 | galaxy | | |
| 4 | city | 9 | landhouse | | |

Out-of-range IDs fall back to no image.

---

## Persistence — `nuke_state.json`

Fallout state is stored in `$profile:DeadmansEcho/Nuke/nuke_state.json` (`DMENukeState`, `DME_Nuke/scripts/5_Mission/Persistence/DMENukeState.c`):

```json
{
    "Zones": [
        { "Center": [4500.0, 0.0, 10200.0], "JunkPositions": [ [4507.2, 0.0, 10195.1], ... ] }
    ]
}
```

- A zone entry (`Center` + all junk positions) is written when a detonation spawns its junk.
- Each shoveled junk pile removes its position from the file; a zone whose `JunkPositions` list is empty is removed entirely.
- On server start `DMENukePersistenceSpawner` rebuilds every stored zone: a controller-only `DMENukeBombEffect`, the Terje radiation area (InnerRadius 200 / OuterRadius 600 / Power 5) and the remaining `psyerns_waste_pile` objects.

So an active fallout footprint survives a reboot rather than resetting on load — cleaning up all junk in a zone removes both the radiation area and the state entry.

---

**Related:** [[Getting Started]] · [[Server Setup]] · [[Anomalies]] · [[Config Reference]] · [[Troubleshooting]] · [[Home]]
