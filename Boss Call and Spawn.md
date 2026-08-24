# Boss Call and Spawn

The **Boss Call** lets a player summon an unlocked boss on demand instead of waiting for the periodic rotation. It applies only to callable tree bosses — `TreeRow >= 2` or `IsFinalBoss == 1`. Row-1 bosses spawn periodically and are **not** callable. For the wider boss system (config schema, tree, loot), see [[Boss System]].

There are three ways a boss can be summoned. The first two are decided per boss by a single config field; the third is a separate, config-gated system:

| Path | Active when | How |
|------|-------------|-----|
| **Summoning beacon** (standard) | `SummonObjectClass` is set | A physical object stands at each of the boss's spawn locations. Hold the interact action on it. |
| **Menu button** (fallback) | `SummonObjectClass` is empty | The "Boss rufen" button on the Boss-Tree detail page. |
| **Altar** | `SpawnMode: "Altar"` | A `DMEW_BossAltar` object with a hold action. The boss is skipped by the periodic rotation entirely. Built but **not** verified in-game — see [[Boss System]] and [[Config Boss]]. |

All three end up in the same place: `DMEBossTreeCallManager.SpawnCalledBossAt`, so the squad joins the normal on-demand lifecycle regardless of how it was summoned. This page describes the beacon and menu paths; the altar has its own requirements (collectible figures) documented in [[Boss Figures]].

---

## The Beacon Path

1. At **server start** the beacon service places one object of the class named in `SummonObjectClass` on **every** entry in the boss's `BossWaypointsPoints`. Only bosses that are `Enable = 1`, callable (`TreeRow >= 2` or `IsFinalBoss == 1`) and carry a non-empty `SummonObjectClass` get beacons. A class that is not a `DMEW_BossBeacon` is created but then discarded with a warning — no action would appear on it.
2. A player who has completed the previous tree row walks up to any of them and holds the **"Boss rufen"** action for 8 seconds.
3. Everything is re-validated server-side. There is no distance check — standing at the beacon *is* the proximity requirement the old `CallRadius` stood in for.
4. On success the per-player cooldown arms immediately and a **warning countdown** starts (`SummonWarningSeconds`, default 90 s).
5. Two announcements go out at once: a **local** one to everyone within `SummonBroadcastRadius`, and a **server-wide** one that deliberately carries **no location**. The server learns that something is happening; finding out where is the players' problem.
6. When the countdown ends the boss spawns `SummonApproachDistance` away (default 250 m, random bearing) and **marches toward the beacon**, guards in tow. A third, local announcement marks the arrival.

The approach point avoids water by re-rolling the bearing up to **8** times; if all eight candidates land in the sea it falls back to the beacon position itself, so a summon is never lost to bad terrain.

If the caller dies or disconnects during the countdown, the boss comes anyway — the cooldown is already spent. A server restart during the countdown cancels the summon; the cooldown survives, because it is stored per player on disk.

---

## The Menu Path (fallback)

1. The player opens the Boss-Tree menu, selects an unlocked boss (Row 2+ or the King), and presses **"Boss rufen"** (Call).
2. The server checks whether the player is standing within the **Boss Call radius** of at least one of the boss's configured spawn locations.
3. On success, the boss spawns at a **randomly chosen** one of its possible spawn locations — with no countdown and no approach.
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
| 5 | Boss not already active — checked in **both** managers (called squads *and* the periodic rotation) | `ALREADY_ACTIVE` | Boss ist bereits aktiv. |
| 6 | Waypoints present | `DISABLED` | Boss-Eintrag deaktiviert/ungültig. |
| 7 | **Player within a waypoint's call radius** | `TOO_FAR` | **Kein Boss gefunden!** |
| 8 | Boss unlocked in the tree | `NOT_UNLOCKED` | Boss noch nicht freigeschaltet. |
| 9 | Per-player cooldown elapsed | `ON_COOLDOWN` | Noch X Minuten warten. |
| 10 | (King only) final-boss eligibility | `FINAL_NOT_ELIGIBLE` | Final-Boss noch nicht freigegeben. |

On success → **"Boss naehert sich. Gebe acht!"**

Both paths run this same chain — it lives in `DMEBossTreeCallManager.ValidateSummonRequest`. The beacon path passes `skipRadiusCheck = true` and therefore skips **step 7 only**: the player is standing at the beacon, which is exactly the proximity that `CallRadius` was approximating. Every other check is identical, and all of them are server-authoritative. The hold action itself has **no** client-side gating: `ActionCondition` only proves the target is a `DMEW_BossBeacon` and then returns true, so the action is offered to everyone standing at a beacon. It has to be that way — the beacon's boss class is set server-side only and is not net-synced, so testing it on the client would hide the action from every player. Rejections are therefore only visible after the 8-second hold, as a yellow message.

---

## Spawn-Location Selection

After validation passes (`RequestPlayerCallSpawn`):

1. A **random** entry is picked from `BossWaypointsPoints[]` (up to 8 parse attempts if a waypoint is malformed).
2. Its height is snapped to the ground via `g_Game.SurfaceY()`.
3. `DMEBossSpawner.SpawnBossWithGuards(entry, spawnPos)` spawns the boss (plus guards and an optional wingman) with a random facing.
4. The per-player cooldown is armed (default **7200 s = 2 h**, `Boss_Call_Cooldown_Per_Player_Seconds`).

Guards spawn in a tight ring **3–7 m** around the boss — a fixed code constant, not a config value. `BossRadiusMax` is something else entirely: it is the boss's leash radius to its spawn anchor. Guards that fall more than 40 m behind the boss get a catch-up waypoint, also a fixed constant.

**Cooldown persistence:** call cooldowns survive restarts — `DMEBossPlayerCallCooldownService` writes one JSON file per player to `$profile:DeadmansEcho/War/Boss/PlayerCallCooldowns/<steam64>.json` with the shape `{ "PlayerSteam64": "...", "Cooldowns": { "<bossNPCClass>": <unix expiry timestamp> } }`. Expired entries are pruned automatically on first load. Deleting a player's file resets all of that player's call cooldowns.

---

## What Happened to "Radius X"

Earlier revisions of this page listed a planned **Real spawn area (Radius X)** — the boss appearing somewhere *within* a zone around the location instead of exactly on the waypoint.

It was never built, and it is no longer needed. On the beacon path the boss does not spawn on the waypoint at all: it spawns `SummonApproachDistance` away on a random bearing and walks in. That achieves what the scatter was meant to achieve — an unpredictable arrival — and adds the approach on top. `SpawnScatterRadius` is **not** a config field and will not become one.

The menu fallback path still spawns exactly on a waypoint.

---

## Configuration

Live config: `$profile:DeadmansEcho/War/Boss/boss_config.json`. Relevant per-boss fields:

| Field | Type | Default | Meaning |
|-------|------|--------:|---------|
| `SummonObjectClass` | string | `""` | Beacon class to place at every waypoint. **Empty = no beacon**, menu fallback applies. Use `DMEW_BossBeacon`. |
| `SummonWarningSeconds` | int | `90` | Countdown between activation and spawn. Clamped to `5…600`. |
| `SummonApproachDistance` | float | `250.0` | How far from the beacon the boss appears. Clamped to `50…1000`. |
| `SummonBroadcastRadius` | float | `600.0` | Range of the local announcements. `0` = server-wide. |
| `CallRadius` | float | `350.0` | Boss Call radius in metres (per location). **Menu path only** — the beacon path ignores it. |
| `BossWaypointsPoints` | string[] | `[]` | Possible spawn locations, `"x y z"` — and the set of beacon positions. |
| `TreeRow` | int | `0` | Callable from `2`. `0`/`1` = periodic only. |
| `IsFinalBoss` | int | `0` | `1` = King (always callable, own eligibility). |
| `Boss_Call_Cooldown_Per_Player_Seconds` | int | `7200` | Global per-player cooldown (Settings level). |

The three announcement texts live on `Settings[0]`: `Summon_Notification_Local_Start`, `Summon_Notification_Local_Arrival` and `Summon_Notification_Global_Start`. Each supports `%1` for the boss name.

> The hold duration is a fixed 8 s constant, not a config field. `CreateActionComponent` runs client-side as well and the client has no access to `boss_config.json` — a per-boss value would either mean file I/O in the client profile or a client/server mismatch on the hold itself.

> **CallRadius 350 vs 500:** the `CallRadius` default is **350 m** (config and auto-resolve path), but the direct menu-button path falls back to **500 m** *only* when `CallRadius <= 0`. As long as `CallRadius` is set (default 350), 350 m applies. To use the 500 m shown in the infographic, write `CallRadius: 500` into the boss entries.

---

**Related:** [[Boss System]] · [[Config Reference]] · [[Troubleshooting]] · [[Home]]
