# Boss System

<p align="center"><img src="images/boss.png" alt="Boss System" width="820"></p>

DME_War ships timed and on-demand boss missions with guards, HP bars, loot-reward crates, and a per-player progression tree. Bosses are defined in `Boss/boss_config.json`, reward contents come from `Boss/LootRewards.json`, and the client tree-menu previews come from `Boss/DMEBossRewards.json`. The on-demand summon mechanic (call radius, spawn-point selection, validation chain) has its own page: [[Boss Call and Spawn]].

---

## Two Parallel Spawn Managers

Two independent managers run at the same time and share one spawner (`DMEBossSpawner`). Both register their squad in `DMEBossTree_ActiveRegistry`, so the kill/hit hooks issue Boss-Tree credit uniformly no matter which manager spawned the boss.

| Manager | Class | Trigger | Concurrency | Lifecycle |
|---------|-------|---------|-------------|-----------|
| **Periodic** | `DMEBossManager` | Server rotation, every `Boss_Time_Between` seconds | Capped by `Bosses_Max_Concurrent` (default 1) | Times out (LOSE) after `Boss_Time_Limit`, with an optional `Boss_Time_Extension_Limit` while combat is active |
| **On-Demand (Boss Call)** | `DMEBossTreeCallManager` | Player summon from the Boss-Tree menu | Bypasses `Bosses_Max_Concurrent`; one instance per boss class | 10-minute despawn lock after damage (`COMBAT_LOCK_DURATION_SEC = 600`) |

- **Row-1 bosses** spawn periodically only — they are not callable.
- **Row-2+ and Final** bosses are summoned on demand once unlocked. See [[Boss Call and Spawn]].

---

## Boss Config Schema (`Boss/boss_config.json`)

Auto-created with a starter template on first server start; all fields are validated and back-filled with defaults on load, then the file is resaved. Top level: `Version`, `Settings` (only `Settings[0]` is used), and `Bosses[]` (one entry per boss, order irrelevant).

### Key Global Settings (`Settings[0]`)

| Field | Default | Purpose |
|-------|--------:|---------|
| `Bosses_Max_Concurrent` | 1 | Maximum active periodic boss missions at once. |
| `Boss_Start_Delay` | 600 | Seconds between server start and first periodic spawn. |
| `Boss_Time_Between` | 2700 | Seconds between a successful kill and the next spawn. |
| `Boss_Time_Limit` | 2700 | Seconds after which a mission times out (LOSE). |
| `Boss_Time_Extension_Limit` | 900 | Extra seconds granted when the mission is still active near timeout. |
| `BossMissionRadiusMax` | 300 | Max mission radius in metres (min 50). |
| `Cleanup_Radius_Startup` | 100 | Radius cleaned of leftover AI/crates around each boss anchor on start. |
| `Boss_Call_Cooldown_Per_Player_Seconds` | 7200 | Per-player cooldown after a successful Boss Call (2 h). |
| `DEBUG` | 0 | Verbose log output for the boss subsystem. |

Notification strings (`Text_MissionTitle`, `Notification_StartMessage`, `Notification_WinMessage`, `Notification_LoseMessage`, `Notification_Time`, `Notification_Icon`) control the broadcast on start/win/lose.

### Key Per-Boss Fields (`Bosses[]`)

| Field | Type | Purpose |
|-------|------|---------|
| `Enable` | 0/1 | 1 = eligible for rotation/summon; 0 = skipped entirely. |
| `BossName` | string | Display name (notifications, HP bar, nametags). |
| `BossNPCClass` | string | NPC classname spawned; **also the internal kill-tracking key** for the tree. Empty → `eAI_SurvivorM_Mirek`. |
| `BossLoadout` | string | Expansion AI loadout preset applied to the boss. |
| `BossHealth` | float | Max HP. |
| `BossAccuracyMin` / `BossAccuracyMax` | float | AI aim-accuracy bounds (0.0–1.0). |
| `Boss_Damage_Done_Multiplier` | float | Outgoing damage × factor. |
| `Boss_Damage_Taken_Multiplier` | float | Incoming damage × factor. Low values (e.g. `0.025`) make tanky bosses. |
| `MaxDamagePerHitPct` | float 0–100 | Per-hit damage cap as a % of max HP; prevents one-shot kills that would bypass the half-HP full-heal. `0` = disabled. Tier defaults: Row 1 = 10, Row 2 = 8, Row 3 = 6, Final = 4. |
| `BossBehaviour` | string | Waypoint behaviour: `ROAMING`, `LOOP`, or `ALTERNATE` (unknown → `ROAMING`). |
| `BossGuardsCount` | int | Guards spawned around the boss. |
| `BossGuardsLoadout` | string | Expansion loadout applied to each guard. |
| `Wingman` | 0/1 | 1 = promote one guard to a named wingman with its own HP bar. |
| `BossRadiusMax` | float | Anchor/leash radius in metres (min 20). |
| `BossWaypointsPoints` | `"x y z"[]` | Patrol waypoints; **also the set of possible spawn locations** for the Boss Call. |
| `Reward` | string | Preset name from `LootRewards.json`; empty = no crate. |
| `Difficulty` | int 1–5 | Skull rating in the tree menu: 1 = LEICHT, 2 = MITTEL, 3 = SCHWER, 4 = SEHR SCHWER, 5 = LEGENDÄR. |
| `CallRadius` | float | Boss Call radius in metres (default 350). Only relevant for callable bosses — see [[Boss Call and Spawn]]. |

Tree fields (`TreeRow`, `TreeColumn`, `IsFinalBoss`, `TreeKillsRequired`, `TreeRequiresBosses`) are covered in the next section.

---

## Boss-Tree Progression

Per-player kill progress is stored under `Boss/TreeProgress/<steam64>.json`. All damage contributors to a kill receive credit; **guards do not count** — only direct damage to the boss or its wingman is tracked.

| Field | Type | Purpose |
|-------|------|---------|
| `TreeRow` | int | 0 = not in the tree; 1/2/3 = tier row. |
| `TreeColumn` | int 1–5 | Position within the row (client UI). |
| `IsFinalBoss` | 0/1 | 1 = the final boss (the King). |
| `TreeKillsRequired` | int | Kills on **this** node to count it complete (default 1). |
| `TreeRequiresBosses` | string | Comma-separated `BossName` prerequisites; empty = all row N-1 entries. |

**Rules:**
- Row 1 is always accessible; Row-1 bosses spawn periodically only (not callable).
- Row N+1 unlocks for a player once every non-final entry in row N has reached its `TreeKillsRequired`.
- The final boss becomes eligible once all rows are complete. `DMEBossTree_Manager.IsFinalBossEligible()` gates the spawn — at least one online player must have the final boss unlocked.
- Credit is deduplicated: the direct `EEKilled` hook fires first, and `DMEBossManager.FinishMission` skips the credit if it was already applied.

---

## Loot Rewards (`Boss/LootRewards.json`)

Each preset is referenced by a boss's `Reward` field. On a WIN a crate spawns at the kill location.

**Spawn algorithm:**
1. **Phase A — Guaranteed items.** Every item with `Guaranteed: 1` is spawned unconditionally, ignoring `RewardAmount`.
2. **Phase B — Weighted random pool.** Items with `Guaranteed: 0` enter a pool. `Chance` is the relative weight (any positive float; `Chance: 0` excludes the item).
3. The spawner draws **exactly `RewardAmount` unique items** from the pool by weighted random — so each crate gets a different combination.

| Field | Purpose |
|-------|---------|
| `RewardCrate` | Crate class to spawn. Boss-Tree presets force `DME_BossTreeChest` (protected loot). |
| `RewardAmount` | Items drawn from the random pool. `>= 1` = exact count; `<= 0` = legacy per-item roll against `Chance`. |
| `Items[].ClassName` / `Count` | DayZ class and stack size. |
| `Items[].Chance` | Relative weight when not guaranteed; ignored when guaranteed. |
| `Items[].Guaranteed` | 1 = always spawned; 0 = enters the weighted pool. |

### Loot Eligibility

| Boss type | Who may loot |
|-----------|--------------|
| Non-tree (`TreeRow = 0`, `IsFinalBoss = 0`) | All damage contributors. |
| Tree boss (`TreeRow > 0`) | Only contributors who **already had that row unlocked before the kill**. |
| Final boss | Only contributors who already had the final boss unlocked. |

Eligibility is decided **before** the kill credit is applied, so a fresh unlock does not retroactively grant crate access.

---

## Boss-Tree Menu (Client UI)

A full-screen progression menu opened with the **`UADMEBossTreeToggle`** keybind (`MissionGameplay.DMEW_UpdateBossTreeToggleInput`; menu id `11200` = `DMEW_BOSS_TREE_MENU`).

- **Tree overview** — 3 rows × 5 bosses plus the final King. Each node shows its lock / progress / complete state, along with row unlock status and a total progress bar. The King's counter shows Row-3 unlock progress (`x / 5`) until unlocked.
- **Boss detail page** — clicking a node opens a full-page view with portrait, difficulty skulls, description, and a 6-tile **loot preview** rendered with real 3D `ItemPreviewWidget`s, fed from `Boss/DMEBossRewards.json`. Prev/next buttons page through all 16 bosses. This preview file is **separate** from the actual crate loot in `LootRewards.json`; it ships with empty item lists and needs 6 class names per boss to populate.
- **"Boss rufen" (Call) button** — shown on Row-2+/Final detail pages. It sends `DMEW_RPC_BOSS_CALL_REQUEST` to the server, which re-validates everything and answers with a notification. Full mechanic: [[Boss Call and Spawn]].

> The Boss Call replaced an earlier PersonalRadio scroll-action approach (the DME radio item was never obtainable, so the action never appeared). Summoning is now entirely menu-driven. The separate [[AI Backup]] request still uses the PersonalRadio.

---

**Related:** [[Boss Call and Spawn]] · [[AI Backup]] · [[Config Reference]] · [[Performance and Scaling]] · [[Troubleshooting]] · [[Home]]
