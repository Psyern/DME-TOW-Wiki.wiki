# Boss System

<p align="center"><img src="images/boss.png" alt="Boss System" width="820"></p>

DME_War ships timed and on-demand boss missions with guards, HP bars, loot-reward crates, and a per-player progression tree. Bosses are defined in `Boss/boss_config.json`; reward contents **and** the client tree-menu previews both come from `Boss/LootRewards.json` (schema version 2) — one file, one source of truth. The on-demand summon mechanic (call radius, spawn-point selection, validation chain) has its own page: [[Boss Call and Spawn]].

---

## Two Parallel Spawn Managers

Two independent managers run at the same time and share one spawner (`DMEBossSpawner`). Both register their squad in `DMEBossTree_ActiveRegistry`, so the kill/hit hooks issue Boss-Tree credit uniformly no matter which manager spawned the boss.

| Manager | Class | Trigger | Concurrency | Lifecycle |
|---------|-------|---------|-------------|-----------|
| **Periodic** | `DMEBossManager` | Server rotation, every `Boss_Time_Between` seconds | Exactly one mission at a time — the manager holds a single active squad | Times out (LOSE) after `Boss_Time_Limit`, with an optional `Boss_Time_Extension_Limit` while combat is active |
| **On-Demand (Boss Call)** | `DMEBossTreeCallManager` | Player summon — beacon hold action or Boss-Tree menu button | Runs beside the periodic rotation; one live instance per boss class | 10-minute despawn lock after damage (`COMBAT_LOCK_DURATION_SEC = 600`) |

- **Row-1 bosses** spawn periodically only — they are not callable.
- **Row-2+ and Final** bosses are summoned on demand once unlocked. See [[Boss Call and Spawn]].
- A third, config-gated entry point exists: an entry with `SpawnMode: "Altar"` is skipped by the periodic rotation (`DMEBossManager.FindRandomEnabledBoss`) and is summoned from a `DMEW_BossAltar` instead. The altar action spawns through the same on-demand manager (`DMEBossTreeCallManager.SpawnCalledBossAt`), so the squad joins the normal lifecycle. The altar system is built but **not** verified in-game — see [[Config Boss]].

### AI faction: Brawlers

Bosses **and their guards** run as `eAIFactionBrawlers` (previously `eAIFactionRaiders`).

The faction is a property of the eAI **group**, not of the individual AI. Guards join the
boss's group (`JoinSameGroup`), so the boss's faction decides the whole squad. The guards are
spawned with the same faction anyway, because they briefly live in their own group before the
join — and Brawlers treat Raiders as hostile, so a mismatch could make a boss and its own
guards open fire on each other in that window.

Two consequences worth knowing:

- Brawlers are friendly only towards Brawlers and Civilians. Everything else — players, EAST,
  WEST, Raiders — is a target. Hostility towards players is unchanged from Raiders.
- `eAIFactionBrawlers` carries **`m_MeleeDamageMultiplier = 10.0`** and a knockback force.
  Bosses hit far harder in melee than they did as Raiders. That is where to tune if it is too
  much.

The boss **nametag** is independent of the AI faction and still renders as EAST.

---

## Boss Config Schema (`Boss/boss_config.json`)

Auto-created with a starter template on first server start; all fields are validated and back-filled with defaults on load, and the file is re-saved **only when a value actually changed or a schema migration ran** — not on every load. Top level: `Version` (current schema **9**), `Settings` (only `Settings[0]` is used), and `Bosses[]` (one entry per boss, order irrelevant).

### Key Global Settings (`Settings[0]`)

| Field | Default | Purpose |
|-------|--------:|---------|
| `Bosses_Max_Concurrent` | 1 | Read from the file but **never evaluated** — no spawn path looks at it. The periodic manager runs one mission at a time regardless. |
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
| `Reward` | string | On/off switch only: empty = no crate, any non-empty value = crate. The old preset name is no longer evaluated — the crate contents are looked up by `BossNPCClass` in `LootRewards.json`. |
| `Difficulty` | int 1–5 | Skull rating in the tree menu: 1 = LEICHT, 2 = MITTEL, 3 = SCHWER, 4 = SEHR SCHWER, 5 = LEGENDÄR. |
| `CallRadius` | float | Boss Call radius in metres (default 350). Only relevant for callable bosses — see [[Boss Call and Spawn]]. |

Tree fields (`TreeRow`, `TreeColumn`, `IsFinalBoss`, `TreeKillsRequired`, `TreeRequiresBosses`) are covered in the next section.

---

## Boss-Tree Progression

> **Known defect, 2026-08-24 — the tree currently cannot progress at all.**
>
> `DMEBossTree_Manager.OnBossKilled()` returns early when `TreeRow <= 0` and the entry is
> not the final boss. In the live
> configuration all five row-1 bosses (Knight, Tagilla, Shturman, Glukhar, Birdeye) carry
> `TreeRow = 0`, so their kills are never credited. Row 1 stays at 0/5, rows 2 and 3 never
> unlock and the final boss is unreachable. Every server whose `boss_config.json` was created
> before the v3 migration carries this value, so check yours.
>
> The menu still looks correct because the UI never reads `TreeRow` — it arranges the tiles
> from a fixed position list. Display and scoring use two different sources.
>
> Cause: the v2 -> v3 migration only sets `TreeRow` on the eleven entries it **creates**; the
> five pre-existing row-1 entries keep their original `0`. Not fixed yet — details and the
> two possible remedies in `DME_War_Docs/BEFUND_BossTree_Reihe1_2026-08-24.md`.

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

One entry **per boss**, keyed by the boss's `BossNPCClass`. On a WIN a crate spawns at the kill location and is filled from that entry. The same file feeds the loot preview in the tree menu — what the menu shows is what the crate can contain.

```json
{
    "Version": 2,
    "Rewards": [
        {
            "BossClass": "eAI_SurvivorM_Knight",
            "MinDrops": 2,
            "MaxDrops": 3,
            "AllowDuplicates": false,
            "GuaranteedItems": ["BandageDressing"],
            "Items": [
                {"ClassName": "Mosin9130", "Weight": 10},
                {"ClassName": "AmmoBox_762x54_20Rnd", "Weight": 30},
                {"ClassName": "TacticalBaconCan", "Weight": 50}
            ]
        }
    ]
}
```

**Spawn algorithm:**
1. **Guaranteed items.** Every entry in `GuaranteedItems` is spawned unconditionally. They do **not** count against `MinDrops`/`MaxDrops`.
2. **Weighted random pool.** A count is drawn from `[MinDrops, MaxDrops]` (inclusive), then that many items are picked from `Items[]` by weighted random. With `AllowDuplicates: false` no item is picked twice; the count is clamped to the pool size.
3. Every item spawns **once** — there is no per-item stack size in this schema.

| Field | Purpose |
|-------|---------|
| `BossClass` | Must match the boss's `BossNPCClass` in `boss_config.json` (e.g. `eAI_SurvivorM_Knight`). No entry = no crate, no preview, no error. |
| `MinDrops` / `MaxDrops` | Inclusive range of random items per crate. Guaranteed items are extra. |
| `AllowDuplicates` | Real boolean (`true`/`false`). `false` = each item at most once per crate. |
| `GuaranteedItems` | Class names that always spawn. Shown first in the menu preview. |
| `Items[].ClassName` | DayZ class name entering the weighted pool. |
| `Items[].Weight` | **Relative** weight, not a percentage. Higher = more frequent; `<= 0` removes the item from the pool. |

**Weights are relative — the sum never has to reach 100.** With 5 / 20 / 40 the total is 65, so the per-draw chances are 7.7 % / 30.8 % / 61.5 %. `Common 100`, `Rare 20`, `Very Rare 5`, `Legendary 1` is a perfectly valid configuration and stays easy to re-tune.

Suggested weight bands: consumable 50, ammo/magazine 30, attachment/gear 20, weapon 10, rare item 5.

The crate class is **not** configured here — the server derives it from the loot-eligibility list. As soon as that list holds at least one player the crate is the protected `DME_BossTreeChest`; `ExpansionQuestSeaChest` is only used when the list is empty (no damage contributor was tracked at all). A non-tree boss puts *every* contributor on the list, so its crate is a protected chest too — just one that everyone who fought may open.

**Automatic migration.** The old preview file `Boss/DMEBossRewards.json` (version 1, plain name lists) is converted to the v2 schema on the first server start: all entries are carried over with a uniform weight of 10 and a `2–4` drop range, the result is written to `LootRewards.json`, and the source file is kept as `DMEBossRewards.json.migrated`. If `LootRewards.json` still holds the old `Presets{}` structure it is backed up to `LootRewards.json.presets.bak` — preset contents are **not** converted, because presets are keyed by name and the new schema is keyed by boss. A balanced ready-made file for all 16 bosses ships as `DME_War/ExampleConfigs/LootRewards.json`; copy it in with the server stopped to replace the uniform migration values.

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
- **Boss detail page** — clicking a node opens a full-page view with portrait, difficulty skulls, description, and a **loot preview** built from reward **cards** (see below), fed from `Boss/LootRewards.json` — the **same** file the crate is filled from, so the preview cannot drift apart from the real loot. Guaranteed items come first, followed by the weighted pool, both in config order. Prev/next buttons page through all 16 bosses. A boss without an entry simply shows no preview.
- **"Boss rufen" (Call) button** — shown on Row-2+/Final detail pages. It sends `DMEW_RPC_BOSS_CALL_REQUEST` to the server, which re-validates everything and answers with a notification. Full mechanic: [[Boss Call and Spawn]].

> The Boss Call replaced an earlier PersonalRadio scroll-action approach (the DME radio item was never obtainable, so the action never appeared). The menu button is no longer the only way in: where a boss carries a `SummonObjectClass`, players summon it with a hold action on a `DMEW_BossBeacon` placed in the world, and the menu button is the fallback for bosses without one — see [[Boss Call and Spawn]]. The separate [[AI Backup]] request still uses the PersonalRadio.

### Reward Cards

A preview slot is no longer a bare 3D widget on a grey panel — it is a self-contained card of
a fixed 150 × 170 px, drawn entirely from panel colours (no texture files, so the
power-of-two rule for `.edds` never applies here):

| Part | Content |
|------|---------|
| Border + background | 1 px accent frame around a dark body |
| Name field | The item's display name, centred, wrapping to a second line if needed |
| Preview | The real 3D model in an `ItemPreviewWidget`, with `force flip enable` so the model faces the right way |
| Data row | Reserved for the quantity (left) and a guarantee marker (right) — **currently always empty**, see below |

The boss page shows **six** cards in one row; the **detail column only three**, because the
column is not tall enough for a second row of 170 px cards. Anything beyond that is reported
by the overflow line underneath the row (`+N weitere`), so nothing drops silently. An item
class the client does not know leaves its card hidden and is counted as hidden, not as shown.

**Why the data row is empty.** The card can display both values, but the data never reaches
the client:

- The **guarantee marker** would come from `GuaranteedItems`, and for pool items the relative
  `Items[].Weight` would be shown instead. The preview is pushed to the client in a compact
  payload that carries **class names only** — guaranteed items and pool items arrive in one
  flat list without a separator, and weights are not transmitted at all. The client therefore
  cannot tell the two apart, even though the order (guaranteed first) is preserved.
- A **per-item quantity** has no source in the first place: the v2 schema has no stack size,
  every item spawns exactly once, and `MinDrops`/`MaxDrops` apply to the crate as a whole.

Showing either one means extending the preview payload format — a change to the reward config
and the client-side receiver, not to the card. Until then the card shows frame, name and 3D
model, which is already the information the old six-tile preview was missing.

---

**Related:** [[Boss Call and Spawn]] · [[AI Backup]] · [[Config Reference]] · [[Performance and Scaling]] · [[Troubleshooting]] · [[Home]]
