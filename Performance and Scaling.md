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
| `version` | `cfggameplay.json` | do not edit | Internal file-version tracking. The key is `version` (vanilla `CfgGameplayJson.version`, `3_Game/DayZ/CfgGameplayDataJson.c`) — not `m_Version`. |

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
- **Squared-distance radius checks.** The hot radius loops compare squared distances against a pre-squared radius instead of calling `vector.Distance` (no sqrt): boss leash `DMEBossSpawner.EnforceRadius`, the boss manager's player scans (`DMEBossManager.c:1105`, `:1274`), the boss-tree call scan (`DMEBossTreeCallManager.c:193`), and the HeliBackup announcement broadcast (`DMEW_HB_Manager.SendNear`) all use an inline `dx*dx + dz*dz`; the capture actions use the native `vector.DistanceSq` (`ActionDMEW_CapturePoint.c:312`).
- **Lazy magazine refill.** The boss/guard leash tick reapplies `eAI_SetUnlimitedReload` and calls `DMEW_RefillAllMagazines` every time, but the helper itself is the lazy part: it only calls `ServerSetAmmoMax()` + `SetSynchDirty()` on magazines whose `GetAmmoCount() < GetAmmoMax()`. A squad that is already topped up therefore costs a walk of the inventory but **zero** network syncs.
- **Throttled UI updates.** `MissionGameplay.OnUpdate` accumulates `timeslice` and only drives the client-side HUD/nametag managers (`DMEW_DMENameTags`, `DMEW_DMEAINameTags`, `DMEW_PvPIconHud`) once per `DMEW_TAG_UPDATE_INTERVAL_SEC` = `0.0166 s` (~60 Hz) instead of every frame. `DMEW_DMENameTags` additionally pre-filters by `DME_NameTagsConfig.MaxDistance` (default `50.0` m, live value `25.0`) before doing any per-player work; party members bypass that filter and are always tagged.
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
- **Throttle AI backup** in `ai_backup.json` — the backup-spawn path is the heaviest single AI burst the server can take. There is no "max concurrent" field; the levers are `SpawnCount` (hard-capped at 4 anyway), `GlobalCooldown` (server-wide gap between successful calls) and `DespawnAfter` (how long each squad stays alive and keeps its zone locked). Concurrency is already limited by design: a 10 s active lock plus the global cooldown mean only one request is processed at a time.
- **Audit your `types.xml` nominal/min values** before blaming the mod — CE pressure (large nominals on rare items, very low min on commons) is usually the bigger FPS sink at >40 players than the warzone code.
- **Watch `script.log` size.** If logging exceeds ~50 MB during a 4-hour session, the disk-write path is the bottleneck. Reduce log volume by avoiding test/debug builds.

## Known Hotspots (identified 2026-07-01, report-only)

The 2026-07-01 optimization/compliance pass (119 fixes across 56 files — mostly crash-prevention: `GetCallQueue()` null-guards, `g_Game` guards, and `ref` on the boss manager's owned entry members so a config reload no longer nulls the active mission) also flagged the following per-frame / per-tick allocation hotspots. They are **report-only** — deferred pending a design decision, not yet applied:

| Location | Issue |
|---|---|
| `DME_ElectroBall.c:354` | ~30 Hz `OnTick` (`TICK_INTERVAL_MS = 33`) allocates a new `Param1<vector>` + broadcast RPC to all clients every tick — cache the Param and/or decouple the send interval ([[Anomalies]]). |
| `DMEW_PlayerTagManager.c:218` | `UpdateTags()` is called from `Update()` on every frame and allocates a new `array<Man>` each time; the `m_UpdateAccum` field is declared and reset but never used to throttle. **In practice this costs nothing today:** the class has no call site anywhere in the mod — nothing constructs it and nothing calls `Update()`, so it is dead code. Decide whether to wire it up (with the accumulator) or delete it ([[Nametags and HUD]]). |
| `DMEW_DMENameTags.c:101` | Per-frame allocation of the player array (`new array<PlayerBase>` inside the ~60 Hz update) ([[Nametags and HUD]]). |
| `DMEW_MapZoneDrawer.c:211` | `new array<vector>` per offset iteration in `DrawStrikeOverlayPolygon` (function starts at `:149`; a second `new array<vector>` sits at `:160`) ([[Nametags and HUD]]). |
| `DMEW_LagProfiler.c:268` | `GetPlayersCount()` (defined at `:356`) allocates an `array<Man>` per call. **Already mitigated:** it is now sampled once per `FLUSH_INTERVAL_MS` (30 s) in `Flush()` instead of per counted event. |

> The single biggest remaining TPS lever among these is the ElectroBall RPC — caching the Param and decoupling the send interval would remove the most frequent per-tick allocation. The nametag entries are far cheaper than the original note assumed: the live path is already throttled to ~60 Hz and distance-filtered, and `DMEW_PlayerTagManager` never runs at all.

**Related:** [[Server Setup]], [[Boss System]], [[AI Backup]], [[Config Reference]], [[Troubleshooting]]
