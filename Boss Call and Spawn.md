# Boss Call and Spawn

The **Boss Call** lets a player summon an unlocked boss on demand from the Boss-Tree menu instead of waiting for the periodic rotation. It applies only to callable tree bosses — `TreeRow >= 2` or `IsFinalBoss == 1`. Row-1 bosses spawn periodically and are **not** callable. For the wider boss system (config schema, tree, loot), see [[Boss System]].

---

## How It Works

1. The player opens the Boss-Tree menu, selects an unlocked boss (Row 2+ or the King), and presses **"Boss rufen"** (Call).
2. The server checks whether the player is standing within the **Boss Call radius** of at least one of the boss's configured spawn locations.
3. On success, the boss spawns at a **randomly chosen** one of its possible spawn locations.
4. Feedback to the player: **"Boss naehert sich. Gebe acht!"** on success, or **"Kein Boss gefunden!"** when outside the radius.

---

## The Radius Model

| Element | Meaning | In code |
|---------|---------|---------|
| **Boss Call point** | Player position when the button is pressed | `player.GetPosition()` |
| **Boss Call radius** | Circle around each spawn location within which the call works | `CallRadius` (per boss) |
| **Possible spawn locations** | Configured waypoints where the boss may appear | `BossWaypointsPoints[]` |
| **Real spawn area (Radius X)** | Scatter zone around the chosen location | ⚠️ not yet implemented (see below) |

> The call radius is tested against **each individual waypoint**, not a shared centre point. If the player is close enough to *any one* spawn location, the call succeeds. The infographic simplifies this as one large circle around the call point; technically it is one radius per location.

---

## Validation Chain

The menu button sends the RPC `DMEW_RPC_BOSS_CALL_REQUEST` → server handler `DMEW_HandleBossCallRequest` (`DMEW_PlayerBase.c`) → `DMEBossTreeCallManager.RequestPlayerCallSpawn`. Every check is server-authoritative, in order:

| # | Check | Reject code | Player text |
|--:|-------|-------------|-------------|
| 1 | Server + valid player/identity | `INVALID` | Anfrage ungültig. |
| 2 | Boss entry exists | `INVALID` | Anfrage ungültig. |
| 3 | Boss is `Enable=1` | `DISABLED` | Boss-Eintrag deaktiviert/ungültig. |
| 4 | Boss is callable (`TreeRow>=2` or Final) | `DISABLED` | Boss-Eintrag deaktiviert/ungültig. |
| 5 | Boss not already active | `ALREADY_ACTIVE` | Boss ist bereits aktiv. |
| 6 | Waypoints present | `DISABLED` | Boss-Eintrag deaktiviert/ungültig. |
| 7 | **Player within a waypoint's call radius** | `TOO_FAR` | **Kein Boss gefunden!** |
| 8 | Boss unlocked in the tree | `NOT_UNLOCKED` | Boss noch nicht freigeschaltet. |
| 9 | Per-player cooldown elapsed | `ON_COOLDOWN` | Noch X Minuten warten. |
| 10 | (King only) final-boss eligibility | `FINAL_NOT_ELIGIBLE` | Final-Boss noch nicht freigegeben. |

On success → **"Boss naehert sich. Gebe acht!"**

---

## Spawn-Location Selection

After validation passes (`RequestPlayerCallSpawn`):

1. A **random** entry is picked from `BossWaypointsPoints[]` (up to 8 parse attempts if a waypoint is malformed).
2. Its height is snapped to the ground via `g_Game.SurfaceY()`.
3. `DMEBossSpawner.SpawnBossWithGuards(entry, spawnPos)` spawns the boss (plus guards and an optional wingman) with a random facing.
4. The per-player cooldown is armed (default **7200 s = 2 h**, `Boss_Call_Cooldown_Per_Player_Seconds`).

The guards spread in a ring around the boss (`BossRadiusMax`, default 120 m) — that is guard scatter, not boss scatter.

**Cooldown persistence:** call cooldowns survive restarts — `DMEBossPlayerCallCooldownService` writes one JSON file per player to `$profile:DeadmansEcho/War/Boss/PlayerCallCooldowns/<steam64>.json` with the shape `{ "PlayerSteam64": "...", "Cooldowns": { "<bossNPCClass>": <unix expiry timestamp> } }`. Expired entries are pruned automatically on first load. Deleting a player's file resets all of that player's call cooldowns.

---

## Planned: "Radius X" Spawn Scatter

The infographic shows a **Real spawn area (Radius X)** — the boss appearing *somewhere within* a zone around the location, with a radius that varies per boss.

**Current behaviour:** the boss spawns **exactly on** the chosen waypoint; there is no scatter around the point.

**For a 1:1 implementation of the graphic (small addition):**
1. A new per-boss field `SpawnScatterRadius` (= Radius X, default `0.0` = today's behaviour).
2. After the waypoint pick: pick a random angle + distance `0..SpawnScatterRadius`, offset the position, and re-resolve `SurfaceY` (plus a water check).

This makes Radius X vary "per boss" as the graphic's footnote implies. It is **not yet implemented**.

---

## Configuration

Live config: `$profile:DeadmansEcho/War/Boss/boss_config.json`. Relevant per-boss fields:

| Field | Type | Default | Meaning |
|-------|------|--------:|---------|
| `CallRadius` | float | `350.0` | Boss Call radius in metres (per location). |
| `BossWaypointsPoints` | string[] | `[]` | Possible spawn locations, `"x y z"`. |
| `TreeRow` | int | `0` | Callable from `2`. `0`/`1` = periodic only. |
| `IsFinalBoss` | int | `0` | `1` = King (always callable, own eligibility). |
| `Boss_Call_Cooldown_Per_Player_Seconds` | int | `7200` | Global per-player cooldown (Settings level). |

> **CallRadius 350 vs 500:** the `CallRadius` default is **350 m** (config and auto-resolve path), but the direct menu-button path falls back to **500 m** *only* when `CallRadius <= 0`. As long as `CallRadius` is set (default 350), 350 m applies. To use the 500 m shown in the infographic, write `CallRadius: 500` into the boss entries.

---

**Related:** [[Boss System]] · [[Config Reference]] · [[Troubleshooting]] · [[Home]]
