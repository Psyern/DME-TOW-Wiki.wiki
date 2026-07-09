# Anomalies

<p align="center"><img src="images/anomalies.png" alt="Anomalies" width="820"></p>

`DME_Anomaly` is the umbrella for two standalone environmental-hazard mods: **DME_ElectroBall**, a roaming electro-orb that patrols a waypoint route, and **DME_ToxicWaste**, a static toxic puddle. Both are server-authoritative client/server mods that damage players inside a radius, respawn on a cooldown, and are configured entirely through JSON. Neither has any external mod dependency — they need only vanilla `DZ_Data`, and each ships as its own PBO (`@DME_ElectroBall`, `@DME_ToxicWaste`) installed on **both server and client**.

Under the hood both are an invisible `HouseNoDestruct` entity (`emptysphere2.p3d`) that runs a spawn/respawn manager, applies damage on a tick interval, and pushes client-side particles, sound, light and a hit screen-flash (vignette + blur). Configs are created automatically on first boot.

---

## DME_ElectroBall

A floating electro-orb that moves along configurable waypoints with lerp interpolation, optionally hovering (sine bob) and following terrain height. It deals shock, stamina drain and bleeding scaled by distance and intensity; after reaching the final waypoint it is deleted and respawns after a cooldown.

**Config:** `$profile:DeadmansEcho/ElectroBall/electro_ball_config.json`

### Global fields

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `VersionID` | int | `2` | Config version (auto-migrated) |
| `Speed` | float | `3.0` | Travel speed (m/s) along the waypoints |
| `DamageRadius` | float | `5.0` | Radius (m) in which players take damage |
| `DamageTickInterval` | float | `1.0` | Seconds between damage ticks |
| `RespawnCooldown` | float | `600` | Seconds to respawn after deactivation (`0` = no respawn) |
| `HoverOffset` | float | `0` | Base height above ground / waypoint (m) |
| `HoverAmplitude` | float | `0` | Sine bob amplitude (m) |
| `HoverSpeed` | float | `0` | Sine bob speed (rad/s) |
| `TerrainFollow` | bool | `false` | `1` = Y follows terrain height, `0` = Y from waypoint |

### Per-anomaly fields

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `AnomalyName` | string | `"Default"` | **Unique** name — the respawn system keys on this |
| `Waypoints` | array | `[]` | List of `[x, y, z]` vectors — **at least 2 required** |
| `Chance` | float | `0.5` | Spawn probability 0.0–1.0 (`1.0` = always) |
| `Intensity` | int | `3` | Damage intensity 1–5 |

### Damage model

- **Shock** (intensity 1–5): `10 / 20 / 35 / 50 / 70` × distance factor
- **Stamina:** exhaustion via `MELEE_HEAVY` depletion (1–3 calls by intensity/proximity)
- **Bleeding:** chemical burns on random body zones; chance and count scale with intensity + proximity
- **Client FX:** active particles + flash sound on player contact, blue-white flickering light, vignette + blur on hit

### Sounds

| Class | File | Range |
|-------|------|-------|
| `dme_electra_idle` | `electra_idle1.ogg` | 37 m |
| `dme_electra_active` | `electra_blast1.ogg` | 62 m |
| `dme_teleport_incoming` | `teleport_incoming.ogg` | 30 m |

> Because a `HouseNoDestruct` entity does not replicate `SetPosition` automatically, ElectroBall syncs its movement to clients over a dedicated `SYNC_POSITION` RPC. Keep waypoints 30–100 m apart with `Speed` 1.0–4.0, and give every anomaly a unique `AnomalyName` or the respawn scheduler will misbehave.

---

## DME_ToxicWaste

A static toxic puddle (no movement, no waypoints). It uses a horizontal 2D distance check plus a strict height check — only players within **±0.4 m** vertical of the puddle take damage, so anyone on a roof, upper floor or bridge above it is safe. Damage covers health, shock, stamina and bleeding, plus poisoning agents.

**Config:** `$profile:DeadmansEcho/ToxicWaste/toxic_waste_config.json`

### Global fields

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `VersionID` | int | `1` | Config version |
| `DamageRadius` | float | `10.0` | Default radius (m) for the damage area |
| `DamageTickInterval` | float | `1.5` | Seconds between damage ticks |
| `RespawnCooldown` | float | `600` | Seconds to respawn after deactivation (`0` = no respawn) |

### Per-anomaly fields

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `AnomalyName` | string | `"Default"` | **Unique** name (respawn + logging) |
| `Position` | vector | `[0,0,0]` | Spawn position `[x, y, z]` |
| `Chance` | float | `0.5` | Spawn probability 0.0–1.0 |
| `Intensity` | int | `3` | Damage intensity 1–5 |
| `Radius` | float | `0` | Per-entry radius override (`0` = use global `DamageRadius`) |

### Damage model

- **Health** (intensity 1–5): `3 / 6 / 10 / 15 / 22` × distance factor
- **Shock** (intensity 1–5): `5 / 10 / 15 / 20 / 30` × distance factor
- **Poisoning:** `FOOD_POISON` (chance = distance × 0.3 × intensity, all levels) and `CHEMICAL_POISON` (chance = distance × 0.2, intensity 3+)
- **Stamina:** exhaustion via `MELEE_HEAVY` depletion (1–3 calls)
- **Bleeding:** chemical etching on legs/arms/pelvis, from intensity 3+
- **Client FX:** active particles + bright green light on player contact, vignette + blur on hit

### Sounds

| Class | File | Range |
|-------|------|-------|
| `dme_toxic_idle` | `buzz_idle.ogg` | 15 m |

> There is only an idle sound — no active burst sound exists. If a nearby player takes no damage, check the **height** rule first (±0.4 m).

---

## ElectroBall vs ToxicWaste

| Property | ElectroBall | ToxicWaste |
|----------|-------------|------------|
| Movement | Waypoint-based | Static (none) |
| Distance check | 3D | 2D (horizontal) + height check |
| Height check | No | Yes (±0.4 m) |
| Primary damage | Shock | Health + Shock |
| Poisoning | No | Yes (`FOOD_POISON` + `CHEMICAL_POISON`) |
| Bleeding threshold | From intensity 2 | From intensity 3 |
| Position sync (RPC) | Yes (`SYNC_POSITION`) | Not needed (static) |
| Light colour | Blue-white | Green |

---

**Related:** [[Config Reference]] · [[Server Setup]] · [[Performance and Scaling]] · [[Troubleshooting]]
