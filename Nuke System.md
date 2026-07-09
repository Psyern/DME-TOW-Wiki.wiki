# Nuke System

<p align="center"><img src="images/nuke.png" alt="Nuke System" width="820"></p>

`DME_Nuke` is a sub-mod of the DME family that delivers a scripted nuclear-strike event: a control center armed with keycards launches a bomber that flies in, drops a bomb, and detonates a full audiovisual explosion with a fallout zone and radioactive cleanup loot. The event is **server-authoritative** — all object spawning and flow control run on the server, while particles, post-processing, camera shake and sound are played (or triggered) client-side.

---

## Event Flow

1. **Arm the control center.** Three keycards are inserted into the control center. Once all three are in place the strike is triggered (a dedicated nuke launch menu / HUD element drives the arming — see [[Nametags and HUD]]).
2. **Bomber flyover.** The server spawns a bomber 3000 m from the target and flies it in on a straight heading, broadcasting its engine loop as it approaches.
3. **Bomb drop and fall.** Over the target the bomber releases the bomb, which falls with an audible whistle.
4. **Detonation.** On impact the bomb spawns the explosion entity: expanding shockwave, fire column and mushroom-cloud particles, a bright post-process flash, camera shake, tree destruction, an optional radioactive fallout area, and radioactive junk to clean up.
5. **Persistent state.** The event state persists across server restarts.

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

- Radius **600 m** (`InnerRadius = OuterRadius = 600`)
- Power **5**
- Height **-500 to +500** (cylinder)

The area is only created at explosion time, not on bomb spawn.

### Radioactive junk

The detonation spawns **20x `psyerns_radioactive_junk`** around the impact. Each is removed with a **shovel** (`FieldShovel` / `Shovel`) via a continuous action of **45 s per object**; on completion the junk object is deleted.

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
    4_World/Entities/NukeBomb/       DMENukeBomber.c, DMENukeBomb.c, DMENukeBombEffect.c
```

Setup requirements:

- **`config.cpp`** defines `CfgPatches` / `CfgMods` (loading the three script layers), `CfgVehicles` for the entity classes, and `CfgSoundShaders` / `CfgSoundSets` for the four SoundSets.
- **`ParticleList`** is extended (`modded class ParticleList`) to register `RING`, `CHEMINE` and `NUKEBOMB` from `DME_Nuke/particles/` before they are played.
- **Client / server split:** object spawning and deletion (bomber, bomb, effect, junk, fallout area) run on the server only; particles, post-process and camera shake run on the client.
- **Path style:** config paths use single backslashes (e.g. `DME_Nuke\sounds\bomberplane`), `requiredVersion = 0.1`.
- The core timings (23 s fall, 5.2 s mushroom delay, 90 s cleanup) are fixed in code.

---

## Persistence

The event state persists across server restarts, so an in-progress or completed strike (and its fallout footprint) survives a reboot rather than resetting on load.

---

**Related:** [[Getting Started]] · [[Server Setup]] · [[Anomalies]] · [[Config Reference]] · [[Troubleshooting]] · [[Home]]
