# Performance and Scaling

DME-WAR is designed to scale to 50+ concurrent players, but server-FPS is sensitive to PvP volume and zone count. This page documents the known scaling characteristics, the vanilla settings that influence them, the in-mod optimization passes, and tuning tips for high-population servers.

## Vanilla DayZ Settings That Matter

These come from `serverDZ.cfg` / `cfggameplay.json` — they are **not** mod-specific but interact with mod load.

| Setting | File | Recommendation | Why |
|---------|------|----------------|-----|
| `serverFpsLimit` (a.k.a. `-limitFPS`) | command line | unset (uncapped) or ≥ 60 | An FPS cap is a hard ceiling. Only set it if the server is CPU-bound on a shared host. |
| `ServerUpdateRateLimit` | `cfggameplay.json` | `0` (engine default) | Caps the script tick rate. Default lets the engine balance — manual values rarely help unless `-limitFPS` is also set. Minimum allowed is 40. |
| `ForceExactCEItemLifetime` | `cfggameplay.json` | `0` / `false` | When `true`, disables staggered item respawn — causes large CE bursts that hit the script thread. Leave at default. |
| `EnableInventoryCargoTidy` | `cfggameplay.json` | client cosmetic — no server-FPS effect | UI feature only. |
| `m_Version` | `cfggameplay.json` | do not edit | Internal file-version tracking. |

> **Misconception:** none of the above scale per-player. They are global ceilings and CE configuration. The "more players → less FPS" curve comes from mod-internal hot paths, not these settings.

## What Actually Scales With Player Count

The server's per-tick cost grows with:

1. **PvP damage events** — every hit walks a damage hook and (historically) up to four polygon-in-zone tests.
2. **Periodic player-iteration ticks** — POI claim ticks, snapshot service, zone-progression rep payouts.
3. **AI population** — Boss guards, AI backup spawns, HeliBackup squads, each running leash/cleanup timers.
4. **NetSync churn** — zone-state countdown updates and faction-id syncs broadcast to all clients.
5. **Disk I/O from logging** — `DMEW_Log.Info` calls in damage / kill / aggro hot paths.

## Optimization Passes (shipped)

The mod ships with several deliberate optimizations to keep these costs low:

- **Cached zone state on PlayerBase.** `m_DMEW_InPvPZone` / `m_DMEW_InPvEZone` are server-authoritative NetSync flags maintained by `DMEW_WZ_ZoneManager.RuntimeTick`. The damage hook reads these instead of recomputing the zone polygon on every hit.
- **NetSync change-guards.** `DMEW_SetZoneState` skips `SetSynchDirty()` and the explicit zone-state RPC when none of the synced values changed. The PvP-exit countdown ticks down without flooding the network.
- **Transition-only logging.** `DMEW_PlayerBase.s_DMEW_PvPLogCache` ensures damage-allow/block events log only on transition (e.g. when a player crosses a zone boundary), not on every shot.
- **Cached faction reads.** `player.DMEW_GetFaction()` reads the NetSync `m_DMEW_FactionId` directly — periodic services prefer this over `DMEW_Storage.LoadOrCreate()` to avoid the JSON-cache map lookup in hot loops.
- **DistanceSq in radius checks.** Boss leash, HeliBackup broadcast, and AI cleanup loops use `vector.DistanceSq` with a pre-squared radius rather than `vector.Distance` (no sqrt).
- **Lazy magazine refill.** Boss/guard `eAI_SetUnlimitedReload` reapply only triggers `DMEW_RefillAllMagazines` when at least one magazine is actually empty.
- **Throttled UI updates.** Client-side nametag managers (`DMEW_PlayerTagManager`, `DMEW_DMEAINameTags`) accumulate `timeslice` and run their per-player loop at a fixed ~60 Hz interval (`0.0166 s`) instead of every frame. A distance pre-filter skips raycasts for players beyond ~80 m.
- **Global AI spawn budget.** `DMEW_AISpawnService.Tick` runs every 10 s and walks **every** POI. Previously the only limit was per POI (`MaxAIAlivePerPOI`), so `nPOIs × (guards + bandits)` eAI — each with a full Expansion loadout — could be created in a single frame. Guards and bandits now share one per-tick budget (`DMEW_MAX_SPAWNS_PER_TICK`). A wave cut short by the budget keeps its old `LastSpawnTime`, so the next tick continues the same wave instead of parking the POI for `RespawnSeconds`.

### Freeze diagnosis: the `SLOW SCOPE` watchdog

`DMEW_LagProfiler.Begin()/End()` only measure while `DMEW_PERF_ENABLED` is on — i.e. in a
dedicated measurement build. A freeze during normal operation therefore left **no trace at
all**, which is why an earlier measurement round missed the AI spawn path entirely.

`BeginAlways()/EndAlways()` close that gap. They cost one `GetTickTime()` per scope, are used
only on coarse, low-frequency paths, and always write a line when a scope blocks longer than
`SLOW_SCOPE_WARN_SEC` (1 s):

```
SLOW SCOPE: AISpawn.Tick blocked the server for 4.812 s
```

Instrumented: `AISpawn.Tick`, `WZ.RuntimeTick`, `SnapshotService.Update`. So the next freeze
names its own cause in the RPT — `grep "SLOW SCOPE"` — without a special build. Set
`DMEW_PERF_ENABLED = true` only when you additionally want count/avg/max per scope.

## Tuning Tips for High-Population Servers

- **Reduce zone count** if you don't need all 5–6 — every active zone adds polygon checks to the runtime tick.
- **Lower boss `BossGuardsCount`** when running 2+ concurrent boss missions; each guard costs a leash check + a magazine probe per leash tick.
- **Cap concurrent AI backup requests** in `ai_backup.json` — the backup-spawn path is the heaviest single AI burst the server can take.
- **Audit your `types.xml` nominal/min values** before blaming the mod — CE pressure (large nominals on rare items, very low min on commons) is usually the bigger FPS sink at >40 players than the warzone code.
- **Watch `script.log` size.** If logging exceeds ~50 MB during a 4-hour session, the disk-write path is the bottleneck. Reduce log volume by avoiding test/debug builds.

## Known Hotspots (identified 2026-07-01, report-only)

The 2026-07-01 optimization/compliance pass (119 fixes across 56 files — mostly crash-prevention: `GetCallQueue()` null-guards, `g_Game` guards, and `ref` on the boss manager's owned entry members so a config reload no longer nulls the active mission) also flagged the following per-frame / per-tick allocation hotspots. They are **report-only** — deferred pending a design decision, not yet applied:

| Location | Issue |
|---|---|
| `DME_ElectroBall.c:354` | 30 Hz `OnTick` allocates a new `Param1<vector>` + broadcast RPC to all clients every tick — cache the Param and/or decouple the send interval ([[Anomalies]]). |
| `DMEW_PlayerTagManager.c:235` | `UpdateTags()` runs unthrottled per frame and allocates a new `array<Man>` each time (an `m_UpdateAccum` field exists but is unused) ([[Nametags and HUD]]). |
| `DMEW_DMENameTags.c:101` | Per-frame allocation of the player array ([[Nametags and HUD]]). |
| `DMEW_MapZoneDrawer.c:205` | `new array<vector>` per offset iteration in `DrawStrikeOverlayPolygon` ([[Nametags and HUD]]). |
| `DMEW_LagProfiler.c:217` | `GetPlayersCount()` allocates per call — skews the profiler's own measurement. |

> The single biggest TPS lever among these is the `DMEW_PlayerTagManager` throttle and the ElectroBall RPC. Enabling the existing (unused) accumulator and caching the RPC Param would remove the most frequent client-side allocations.

**Related:** [[Server Setup]], [[Boss System]], [[AI Backup]], [[Config Reference]], [[Troubleshooting]]
