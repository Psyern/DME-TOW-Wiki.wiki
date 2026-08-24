# AI Backup

On-demand AI reinforcement summoned with a **PersonalRadio** held in hand. A General-rank faction player standing in a zone their faction owns can spend faction points to drop a squad of up to four Expansion AI at that zone's pre-configured spawn points. This is a **separate system** from the boss on-demand summon — for that, see [[Boss Call and Spawn]].

Source: `DME_War/scripts/4_World/Actions/ActionDMEW_RequestBackupBase.c`, `DMEW_AiBackupService.c`, `DMEW_AiBackupConfig.c` (3_Game), `DMEW_AiBackupState.c`. Config: `ai_backup.json`; runtime state: `ai_backup_state.json`.

## The action
`ActionDMEW_RequestBackupBase` — a continuous hold action:
- **Item:** vanilla `PersonalRadio` in hands (`item.IsKindOf("PersonalRadio")`, `CCINonRuined`); no world target.
- **Hold time:** 3.0 s (`CAContinuousTime(3.0)`); full-body, erect or crouch stance.
- **Five scroll-menu entries:** five concrete subclasses give five separate menu actions — `ActionDMEW_RequestBackupZone1` … `Zone5`, each fixed to one `m_ZoneId` with text `"Zone N: Request backup"`.

## Requirements (server-validated)
`ActionCondition` runs a light client check; `OnFinishProgressServer` re-validates everything authoritatively:
1. Backup system enabled (`ai_backup.json` `Enable == 1`).
2. Faction is **EAST** or **WEST**.
3. Rank is **General** (rank index 6) — `DMEW_Ranks.GetRankIndex()` on the player's own-faction points.
4. Target is a WAR zone (`DMEW_WarzoneIdMap.IsWarZoneId`).
5. Zone is **owned by the player's faction** (`DMEW_POIStateManager.GetOwner`).
6. Not locked / off cooldown (see below).
7. Cost affordable (see below).

**BANDIT and NEUTRAL are blocked.** BANDIT is rejected explicitly ("Bandits haben keinen Backup-Zugriff.") both in the action and in `DMEW_AiBackupService.TrySpendCost`; NEUTRAL fails the EAST/WEST check. Note the distinction from [[HeliBackup]]'s manual smoke call, which allows rank 5–6 (Officer *or* General) — **AI Backup requires the full General rank (6).**

## Cooldowns & locks
Managed by `DMEW_AiBackupStateManager`, persisted to `ai_backup_state.json`:
- **Active lock** — a short global lock (10 s) armed on request (`StartRequestLocks`) so two requests can't overlap.
- **Global cooldown** — `GlobalCooldown` (default 1800 s) between any two successful requests.
- **Per-zone lock** — the zone is locked for the squad's whole lifetime (`DespawnAfter`) so one zone can't be spammed.

Each failed check returns specific yellow feedback ("Cooldown: Ns.", "Zone backup already active (Ns).", "Backup system busy (Ns).").

## Cost
`DMEW_AiBackupService.TrySpendCost`:
- `CostMode = "FACTION_POINTS"` (the only supported mode): costs `CostFactionPoints` (default 200), deducted from the shared faction pool via `DMEW_FactionPoints.AddPoints(faction, -cost)`. Denied if the pool is short.
- Any other `CostMode` value falls back to `FACTION_POINTS` (a log note is written). The former `BITCOIN` mode and its `CostBitcoin`/`LeashRadius` fields were removed — there was no spending backend and the leash was never read.

## Squad spawn
`DMEW_AiBackupService.SpawnSquad`:
- Server-only. Reads the zone's spawn points from the `ZoneBackUp` map (keys `Zone1`–`Zone5`); aborts if none configured.
- Count `SpawnCount` (default 4, clamped to a **maximum of 4**).
- Loadout rolled per unit from one flat candidate pool (`DMEW_PickRandomBackupLoadout`): `LoadoutWest1..4` / `LoadoutEast1..4` **and** the generic `LoadoutWest`/`LoadoutEast` are all inserted into the same list, and one entry is drawn uniformly. The generic name is therefore only a true *fallback* when the four numbered slots are empty — if they are filled it is simply a fifth equally likely option. An empty pool falls through to the AI.json guard loadout. Each loadout is validated against `$profile:ExpansionMod/Loadouts/` before spawn; a missing file aborts the whole request with `Loadout not found: <name>`.
- Each unit spawns at a random configured point with random yaw via `DMEW_ExpansionBridge.SpawnAIWithLoadout`, is registered with `DMEW_AIRelationships`, tagged with faction name-tag data, and given an `ALTERNATE` waypoint patrol around its spawn point.
- Auto-despawn after `DespawnAfter` (default 900 s), which also unlocks the zone.

## Configuration — `ai_backup.json`
`$profile:DeadmansEcho/War/ai_backup.json` (`DMEW_AiBackupConfig`), auto-created with defaults and hot-reloadable via `DMEW_AiBackupConfigManager.Reload()`:

| Field | Default | Purpose |
|---|---|---|
| `Enable` | 1 | Master switch |
| `GlobalCooldown` | 1800 | Seconds between requests |
| `CostMode` | `FACTION_POINTS` | Only valid mode; any other value falls back to `FACTION_POINTS` |
| `CostFactionPoints` | 200 | Point cost |
| `SpawnCount` | 4 | Squad size (max 4) |
| `DespawnAfter` | 900 | Squad lifetime / zone lock |
| `LoadoutWest` / `LoadoutEast` | "" | Generic per-faction loadout — joins the same random pool as the numbered slots |
| `LoadoutWest1..4` / `LoadoutEast1..4` | "" | Per-faction loadout pool (uniform pick) |
| `ZoneBackUp` | Zone1–5 → [] | Per-zone spawn-point arrays |

`ai_backup_state.json` is a **separate** persistence layer (cooldowns, active locks, per-zone timers) and is **not** touched by config reloads.

**Related:** [[Faction System]] · [[Zone Capture]] · [[HeliBackup]] · [[Boss Call and Spawn]] · [[Config Reference]] · [[Troubleshooting]]
