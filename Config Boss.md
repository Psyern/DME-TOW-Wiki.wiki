# Config: Boss

This page is the **beginner's setting guide** for the Boss JSON files. It explains **every field** — what it does in plain words, its type, default, allowed values, an example, and a "if you want X, do Y" tip.

This page does **not** re-explain how the boss system works (spawn managers, the kill tree, loot eligibility). For the mechanics read [[Boss System]] first, and for the on-demand summon read [[Boss Call and Spawn]]. Here we only tell you **which knob to turn**.

All three files live in one folder:

```
$profile:DeadmansEcho/War/Boss/
├─ boss_config.json         → the bosses themselves (this is the big one)
├─ LootRewards.json         → what drops in the reward crate AND the tree-menu preview
└─ BossSpawnLocation.json   → the altars: where they stand, which figure they need
```

> **Gone:** `DMEBossRewards.json` used to be a separate file holding the tree-menu preview. It is
> migrated into `LootRewards.json` and then deleted — see section 3.

They are **created automatically** on first server start with a working starter template. You edit them, save, keep a backup, and restart. See [[Editing Configs]] for the safe edit-and-restart routine and JSON rules.

> **Golden rules before you touch anything**
> - Always keep a **backup copy** of the file you edit (see [[Editing Configs]]).
> - DayZ JSON does **not** allow comments. The `// ...` notes in the examples below are for *reading only* — your real file must be plain JSON.
> - Never lower a `Version` number by hand. It is used for auto-migration (explained below).
> - Every value is validated on load. If you type something invalid, the server repairs it to the default and re-saves the file.

---

## How to read the field tables

Each field row tells you six things:

| Column | Meaning |
|--------|---------|
| **Field** | The exact JSON key (spelling and capitals must match). |
| **Type** | `int` = whole number, `float` = decimal number, `string` = text in `"quotes"`, `0/1` = off/on switch, `string[]` = list of texts. |
| **Default** | What you get if you leave it alone. |
| **Range / values** | Which values make sense. |
| **What it does & example** | Plain-language effect, with an example value. |
| **If you want… →** | A quick tuning tip. |

---

# 1. `boss_config.json`

**Path:** `$profile:DeadmansEcho/War/Boss/boss_config.json`

This is the largest config. It has three top-level keys:

```json
{
    "Version": 9,
    "Settings": [ { ...one settings block... } ],
    "Bosses":   [ { ...one entry per boss... } ]
}
```

- `Version` — schema version. **Do not edit.** The server reads it, runs any needed **auto-migration**, and bumps it. (History: v2 filled `BossNPCClass`, v3 added the 10 tree bosses + King as disabled templates, v4 added `Difficulty`, v5 added `MaxDamagePerHitPct`, v6 added `CallRadius`, v7 wrote out the `DEBUG` / `Wingman` / `AiUnlimitedReload` keys, v8 the `Summon*` keys, v9 the `Notification_SpawnCountdown*` keys. Current is **9**.) When a migration adds a new field, your file is re-saved with that field filled in — you never have to add new fields by hand after an update.

> **Note on a freshly created file:** the create path writes `"Version": 8` (`DMEBossConfig.c:229`), while the migration chain ends at 9 (`DMEBossConfigService.c:228-230`). A brand-new `boss_config.json` is therefore migrated once on the very next load and re-saved as 9. Harmless and self-terminating — but it does mean the file is rewritten a second time right after being created.
- The last three migrations only *materialize* keys: a missing key and an explicitly written `0` / empty text look identical to the loader, so one version-gated re-save writes them into the file. Afterwards the file is written **only when a value really changed** — not on every load.
- `Settings` — a **list**, but only **`Settings[0]`** (the first block) is ever used. Extra blocks are ignored.
- `Bosses` — a list of boss entries. **Order does not matter.** Add as many as you like.

> **Applying changes:** after you edit and restart, new spawns use the new values. A boss mission that is **already running keeps its old values** until it ends. See [[Editing Configs]].

---

## 1a. `Settings[0]` — global boss settings

These control the **periodic** boss rotation and the shared notifications. (The on-demand Boss Call cooldown also lives here.)

### Timing & concurrency

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `Bosses_Max_Concurrent` | int | `1` | `1`+ | **Currently has no effect.** The field is read from the file but no spawn code evaluates it — the periodic manager holds exactly one active mission by construction. Raising it does not produce a second periodic boss. | More bosses at once → not possible through this field; shorten `Boss_Time_Between` instead, or use the on-demand summon, which runs beside the rotation. |
| `Boss_Start_Delay` | int (sec) | `600` | `1`+ | Seconds after server start before the **first** periodic boss spawns. `600` = 10 min. | Faster first boss → lower to `120`. |
| `Boss_Time_Between` | int (sec) | `2700` | `1`+ (below 1 is treated as 1) | Seconds between a finished mission and the next spawn. `2700` = 45 min. | More frequent bosses → lower it. |
| `Boss_Time_Limit` | int (sec) | `2700` | `1`+; `≤ 0` = no time limit at all | How long a mission may run before it **times out and counts as LOSE**. `2700` = 45 min. | Give players more time → raise it. Never time out → set `0`. |
| `Boss_Time_Extension_Limit` | int (sec) | `900` | `0`+ (below 1 is treated as 1) | Extra seconds granted when the mission is still being fought near the time limit. `900` = 15 min grace. | No grace period → set `1`. |
| `Boss_Starting_Failed_Retry_Delay` | int (sec) | `120` | `1`+ (below 1 is treated as 1) | If a spawn attempt fails (e.g. no valid spot), wait this long and try again. `120` = 2 min. | Retry sooner after failures → lower it. |

### Radius & cleanup

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `BossMissionRadiusMax` | int (m) | `300` | min `50` (values `<50` clamp to 50; `0`/missing → 300) | The outer mission radius in metres used by the periodic mission logic. | Wider mission area → raise it. |
| `Cleanup_Radius_Startup` | int (m) | `100` | `1`+ (`0`/missing → 100) | On spawn, leftover AI/crates within this radius of the boss anchor are cleared so old junk doesn't pile up. | Clean a bigger area → raise it. |

### Boss Call cooldown (on-demand summon)

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `Boss_Call_Cooldown_Per_Player_Seconds` | int (sec) | `7200` | `1`+ | After a player successfully **calls or summons** a boss, they must wait this long before calling **that boss** again. `7200` = 2 h. The cooldown is per player *and* per boss, and it survives restarts. Full mechanic: [[Boss Call and Spawn]]. | Shorter cooldown → set a smaller positive number, e.g. `1800` for 30 min. |

> **There is no "off" value.** Both summon paths only accept a value **greater than 0**; `0` or a
> negative number makes them fall back to the built-in `7200`. `0` is additionally repaired to
> `7200` by the loader. The closest thing to "no cooldown" the code allows is `1` (one second).

### Notifications

These fill the on-screen broadcast when a boss starts / is killed / times out. `%1` is replaced by the boss's `BossName`.

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `Text_MissionTitle` | string | `"Boss"` | any text | Title label for the boss mission. | Rename → e.g. `"WARLORD"`. |
| `Notification_StartMessage` | string | `"Boss '%1' starting!"` | any text, `%1` = name | Shown when a boss spawns. | Custom text → keep `%1` where the name should appear. |
| `Notification_WinMessage` | string | `"Boss '%1' killed!"` | any text, `%1` = name | Shown when the boss is killed. | Custom win text → edit freely. |
| `Notification_LoseMessage` | string | `"Boss '%1' failed!"` | any text, `%1` = name | Shown when the mission times out. | Custom lose text → edit freely. |
| `Notification_Time` | int (sec) | `10` | `1`+ | How many seconds the message stays on screen. | Longer on-screen → raise it. |
| `Notification_Icon` | string | `"Soldier"` | icon name (empty → `"Soldier"`) | Which notification icon is shown. | Different icon → set a valid icon name. |
| `DEBUG` | 0/1 | `0` | `0` or `1` | `1` = verbose boss logging in the server log (troubleshooting only). | Diagnose a problem → set `1`, then back to `0`. |

### Summon announcements (beacon path)

Three lines broadcast when a boss is summoned from a beacon. `%1` is replaced by the boss's `BossName`. Only the beacon path uses them — see [[Boss Call and Spawn]].

| Field | Type | Default | What it does |
|-------|------|---------|--------------|
| `Summon_Notification_Local_Start` | string | `"Das Signal steht. %1 hat die Spur aufgenommen."` | Goes to everyone within `SummonBroadcastRadius` when the countdown starts. |
| `Summon_Notification_Global_Start` | string | `"Irgendwo im Sektor wurde %1 gerufen."` | Goes server-wide at the same moment — deliberately **without** a location. |
| `Summon_Notification_Local_Arrival` | string | `"%1 ist da."` | Goes to everyone within `SummonBroadcastRadius` when the boss actually spawns. |

### Spawn countdown (periodic rotation)

Advance warnings before the **next periodic** boss spawn. No boss name is announced on purpose: which boss comes is only decided at the moment of the spawn, so a name announced early would often be wrong.

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `Notification_SpawnCountdown` | 0/1 | `1` | `0` or `1` | `1` = announce the countdown to the next periodic boss. | Silence it → set `0`. |
| `Notification_SpawnCountdownMessage` | string | `""` (empty) | any text, `%1` = minutes left | **Leave empty** and every player sees the built-in message in their own language. Write your own text here and *all* players see that one text, untranslated. A `#STR_...` key also works, but then `%1` is not substituted. | Own wording → write it here and keep `%1` where the minutes belong. |

---

## 1b. `Bosses[]` — one entry per boss

Each object in the `Bosses` list is one boss. The fields are grouped below by topic. **`BossNPCClass` is important**: it is both the NPC that spawns *and* the internal key the kill-tree uses to track this boss.

### Identity & on/off

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `Enable` | 0/1 | `1` (starter templates ship as `0`) | `0` or `1` | `1` = this boss can spawn / be called. `0` = completely ignored. | Turn a boss on → set `1` (after you've filled its waypoints/loadouts). |
| `BossName` | string | `""` | any text | Display name in notifications, HP bar, nametag, and as a tree prerequisite name. Example `"Knight"`. | Rename the boss → change this (also update any `TreeRequiresBosses` that referenced the old name). |
| `BossNPCClass` | string | `""` → falls back to `eAI_SurvivorM_Mirek` | a class defined in `config.cpp` | The actual NPC entity that spawns, **and the kill-tracking key** for the tree. The 16 built-in bosses use `eAI_SurvivorM_<Name>` (e.g. `eAI_SurvivorM_Knight`). | Use a specific boss model → set its exact class. Leave empty only for a plain test dummy. |
| `BossLoadout` | string | `""` | an Expansion AI loadout name | The gear/weapon loadout applied to the boss. Example `"Knight"`. | Change the boss's weapons/clothes → point to a different Expansion loadout. |
| `ShowHPBar` | 0/1 | `1` | `0` or `1` | `1` = show the boss HP bar to players. `0` = hidden. (Invalid values repair to `1`.) | Hide the HP bar → set `0`. |

### Health, accuracy & the per-hit cap

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `BossHealth` | float (HP) | `3500` | `1`+ | The boss's maximum health. Example `24500` for a tanky tree boss. | Tankier boss → raise HP (and/or lower `Boss_Damage_Taken_Multiplier`). |
| `BossAccuracyMin` | float | `0.25` | `0.0`–`1.0` | Lower bound of AI aim accuracy. `0.0` = misses a lot, `1.0` = near-perfect. | Easier aim → lower both accuracy values. |
| `BossAccuracyMax` | float | `0.45` | `0.0`–`1.0` (≥ Min) | Upper bound of AI aim accuracy. The game picks a value between Min and Max. | Deadlier boss → raise both. |
| `EndlessAmmo` | 0/1 | `0` | `0` or `1` | Legacy "endless ammo" flag recorded for the boss squad and written to the log. The **actual** never-run-out behaviour is provided by `AiUnlimitedReload` below — set that one for infinite ammo. | Match the built-in tree templates → they use `1`, but rely on `AiUnlimitedReload=1` for the real effect. |
| `AiUnlimitedReload` | 0/1 | `1` | `0` or `1` (invalid → 1) | `1` = Expansion "unlimited reload": the boss never runs out of magazines and keeps refilling — it won't stop fighting to scavenge ammo. `0` = normal ammo. | A boss that can run dry → set `0`. |
| `MaxDamagePerHitPct` | float (%) | `10.0` | `0`–`100` (`0` = cap **off**) | Caps how much a **single hit** can take off, as a percent of max HP. Stops one-shot headshots/snipers from instantly killing a boss (and bypassing the half-HP full-heal — see [[Boss System]]). `10.0` = at most 10 % of HP per hit. Auto-filled by tier: Row 1 = 10, Row 2 = 8, Row 3 = 6, Final = 4; non-tree = 10. | Allow one-shot kills → set `0`. Tougher against snipers → lower it (e.g. `4`). |

### Damage multipliers

All four default to `1.0` (no change). Any value `≤ 0` is repaired to `1.0`.

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `Boss_Damage_Done_Multiplier` | float | `1.0` | `> 0` | Multiplies damage the **boss deals**. `2.0` = double, `0.5` = half. | Boss hits harder → raise it. |
| `Boss_Damage_Taken_Multiplier` | float | `1.0` | `> 0` | Multiplies damage the **boss receives**. Low values make a bullet-sponge; e.g. `0.025` = takes 2.5 % of incoming damage. | Very tanky boss → lower it (e.g. `0.025`). |
| `Guards_Damage_Done_Multiplier` | float | `1.0` | `> 0` | Multiplies damage the **guards deal**. | Deadlier guards → raise it. |
| `Guards_Damage_Taken_Multiplier` | float | `1.0` | `> 0` | Multiplies damage the **guards receive**. | Tankier guards → lower it. |

### Guards & wingman

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `BossGuardsCount` | int | `0` | `0`–`20` (higher values are capped at 20) | Number of guard AI spawned around the boss, in a 3–7 m ring. Example `5`. | Add bodyguards → raise it. `0` = lone boss. |
| `BossGuardsLoadout` | string | `""` | an Expansion AI loadout name | Loadout applied to each guard. Example `"KnightGuard"`. | Change guard gear → point to another loadout. |
| `Wingman` | 0/1 | `0` | `0` or `1` (invalid → 0) | `1` = promote the first guard into a named **wingman** with its own HP bar (a mini-boss that also drops a protected crate). `0` = no wingman. | Add a second named target → set `1` (needs at least 1 guard). |

### Movement, area & respawn

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `BossBehaviour` | string | `"ROAMING"` | `"ROAMING"`, `"LOOP"`, `"ALTERNATE"` (case-insensitive; anything else → ROAMING) | How the boss group moves along its waypoints. `ROAMING` = wander around them; `LOOP` = 1→2→3→1…; `ALTERNATE` = 1→2→3→2→1… back and forth. | Predictable patrol path → use `LOOP`. Free wandering → `ROAMING`. |
| `BossRadiusMax` | float (m) | `120.0` | minimum `20` (lower values clamp to 20) | The leash radius **of the boss only**: drift further than this from the spawn anchor and the boss is put back on its patrol route. It does **not** place the guards — guards always spawn 3–7 m around the boss and get a catch-up waypoint once they fall more than 40 m behind. Both of those are fixed code constants, not config. | Boss ranges wider → raise it. Keep it pinned tight → lower toward `20`. |
| `BossWaypointsPoints` | string[] | `[]` | list of `"x y z"` strings | Patrol waypoints **and** the possible spawn locations. Each is a map coordinate as text: `"7500.0 0.0 8500.0"` (the middle number is height; the game snaps it to the ground). | Set where a boss appears/patrols → add one or more `"x y z"` lines. A callable boss needs at least one (see [[Boss Call and Spawn]]). |
| `BossSpawnCooldown` | int (sec) | `1800` | `0`+ | Per-boss cooldown used by the spawn logic. Example `1800` = 30 min. | Let this specific boss return sooner → lower it. |

### Reward link

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `Reward` | string | `""` | empty = no crate; **any** non-empty text = crate | A pure **on/off switch**. On a WIN a reward crate spawns if this is not empty. The text itself is no longer read — the crate contents are looked up by this boss's `BossNPCClass` in `LootRewards.json` (section 2). Old preset names left in here are harmless; they simply mean "on". | Give this boss loot → put any non-empty text here **and** add a `LootRewards.json` entry for its `BossNPCClass`. No loot → leave `""`. |

> Two things must be true for a crate to appear: `Reward` is not empty **and** an entry for this boss's `BossNPCClass` exists in `LootRewards.json`. Miss either one and there is simply no crate — a line goes to the log, nothing breaks.

> Note: the crate class is decided in code, not configured anywhere. The server builds the list of players allowed to loot; as long as that list is not empty the crate is the protected **`DME_BossTreeChest`**, which only those players can open. `ExpansionQuestSeaChest` is used only when the list is empty. For a non-tree boss the list contains *every* damage contributor, so its crate is a protected chest as well — just one that everybody who fought may open. Details in [[Boss System]].

### Boss-Tree placement

These decide where the boss sits in the progression tree and how it's unlocked. A boss with `TreeRow = 0` and `IsFinalBoss = 0` is a **normal, non-tree boss** (periodic only, everyone can loot). See [[Boss System]] for how unlocking works.

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `TreeRow` | int | `0` | `0`, `1`, `2`, `3` | Tier row. `0` = not in the tree. `1`/`2`/`3` = tier. **Row ≥ 2 (or Final) bosses are callable on demand**; Row 1 spawns periodically only. | Put a boss in tier 2 → set `2` (and give it waypoints + `CallRadius`). |
| `TreeColumn` | int | `0` | `1`–`5` | Left-to-right slot within the row (client menu layout). | Position in the row → set `1`–`5`. |
| `IsFinalBoss` | 0/1 | `0` | `0` or `1` | `1` = the single final boss ("The King"); unlocked only when all rows are complete. | Make a boss the final boss → set `1` (only one should have this). |
| `TreeKillsRequired` | int | `1` | `1`+ | How many kills of **this** node a player needs before it counts as complete. | Require multiple kills → raise it. |
| `TreeRequiresBosses` | string | `""` | comma-separated `BossName`s (empty = auto) | Explicit prerequisite bosses. Empty = automatic rule: all non-final bosses in the previous row must be done. Example `"Grimlock,Havoc"`. | Custom unlock path → list the exact `BossName`s. Standard tier gating → leave `""`. |
| `Difficulty` | int | `3` (constructor) | `1`–`5` | Cosmetic difficulty rating shown as red skulls in the tree menu: 1 = LEICHT, 2 = MITTEL, 3 = SCHWER, 4 = SEHR SCHWER, 5 = LEGENDÄR. Auto-seeded templates use Row 1 = 2, Row 2 = 3, Row 3 = 4, Final = 5. | Change the skull rating → set `1`–`5`. Always set this on hand-added bosses (a missing value shows as 0 skulls). |
| `CallRadius` | float (m) | `350.0` | `> 0` | How close a player must be to one of this boss's spawn points to **call** it from the menu. Only matters for callable bosses (Row ≥ 2 or Final). Full mechanic: [[Boss Call and Spawn]]. | Bigger call zone → raise it. (Note: the menu button falls back to 500 m only if `CallRadius ≤ 0`; keep a positive value to control it.) |

### Beacon summon (per boss)

Four fields turn a callable boss into a **beacon** boss: the server then places a physical object on every one of its `BossWaypointsPoints` and players summon it there with an 8-second hold action instead of the menu button. Leave `SummonObjectClass` empty and nothing changes — the menu button stays the way in. Full mechanic: [[Boss Call and Spawn]].

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `SummonObjectClass` | string | `""` | `"DMEW_BossBeacon"` or empty | The object placed at every waypoint of this boss. **Empty = no beacon**, menu button applies. A class that is not a `DMEW_BossBeacon` is created and then discarded with a warning — no action would appear on it. | Beacon summoning → set `"DMEW_BossBeacon"`. |
| `SummonWarningSeconds` | int (sec) | `90` | `5`–`600` (outside → repaired to 90) | Warning countdown between the hold action finishing and the boss appearing. | Longer head start for defenders → raise it. |
| `SummonApproachDistance` | float (m) | `250.0` | `50`–`1000` (outside → repaired to 250) | How far from the beacon the boss spawns before marching in. | Longer march → raise it. |
| `SummonBroadcastRadius` | float (m) | `600.0` | `0`+ (negative → repaired to 600); `0` = server-wide | Range of the two **local** announcements (start + arrival). The third, location-free announcement is always server-wide. | Only the immediate area learns of it → lower it. |

### Spawn mode and altar link (new 2026-08-24)

Two fields decide **how** a boss enters the world. They are additive: an entry without them
behaves exactly as before.

| Field | Type | Default | Range / values | What it does & example | If you want... |
|-------|------|--------:|----------------|------------------------|----------------|
| `SpawnMode` | string | `""` | `"Timed"`, `"Altar"` | `Timed` = the periodic rotation may pick this boss. `Altar` = the rotation skips it; it can only be summoned from its altar. **Empty counts as `Timed`**, so old configs keep working. | Move a boss behind an altar -> set `"Altar"` and give it a `SpawnLocationID`. |
| `SpawnLocationID` | int | `0` | `0`, or a `SpawnID` from `BossSpawnLocation.json` | Links this boss to one altar location. `0` = no link. Must match the `SpawnID` on the other side, otherwise the pair is rejected on load with `[DME Boss ERROR] SpawnLocationID mismatch`. | Bind a boss to altar 3 -> set `3` and make sure `SpawnID: 3` names the same boss. |

### `BossSpawnLocation.json`

**Location:** `$profile:DeadmansEcho/War/Boss/BossSpawnLocation.json`

The guiding rule is a split of responsibility:

- `boss_config.json` defines **what a boss is** — health, loadout, guards, damage, difficulty.
- `BossSpawnLocation.json` defines **where and by what** an altar boss is summoned.

The file has a `Version` and a `Locations` list — one entry per altar, `SpawnID` 1 to 11:

```json
{
  "Version": 1,
  "Locations": [
    {
      "SpawnID": 1,
      "BossName": "Grimlock",
      "Altar": {
        "ClassName": "DMEW_BossAltar",
        "Position": [0.0, 0.0, 0.0],
        "Orientation": [0.0, 0.0, 0.0]
      },
      "RequiredFigure": {
        "ClassName": "DME_Collection_Figur_01",
        "HealthCostPerUse": 20.0,
        "DestroyAtZeroHealth": true
      },
      "BossSpawnArea": {
        "Position": [0.0, 0.0, 0.0],
        "Radius": 100.0
      }
    }
  ]
}
```

`BossName` must match a `BossName` in `boss_config.json` **exactly**, capitals included. `Position` and `Orientation` are `[x, y, z]` arrays. The generated template leaves every position at `0 0 0` on purpose — where an altar stands is a map decision, and the loader reports every entry still at `0 0 0` as unusable.

A figure starts at 100 durability and loses `HealthCostPerUse` per successful summon, so the
default of 20 gives five uses. The scale is a **percentage**, not raw DayZ hitpoints, so a cost
of 20 gives five uses no matter what `hitpoints` the figure class carries in its config. The
cost is deducted **only after the boss actually spawned**. Allowed range is `0.1`–`100.0`.

Which figure belongs to which boss: [[Boss Figures]].

The King altar (`SpawnID: 11`) is special. It uses the class `DMEW_BossAltar_King`, is the only
altar with a cargo inventory, costs `100.0` per use (exactly one summon), and carries an extra
`FigureCombination` block: five end-of-chain figures placed in its cargo are consumed to create
the King figure. All other altars have no such block, which counts as `Enabled: false`.
The combination **logic** is written, but nothing triggers it yet — `DMEW_KingAltarService.TryCombine()`
has no caller, so there is currently no in-game action that performs the combination.

**A broken file is never overwritten.** Unlike `boss_config.json`, a `BossSpawnLocation.json`
that exists but does not parse is left untouched and logged as an error — the server then runs
without altars until you fix it, but your entries are safe.

> **Do not treat this as finished.** The altar system was built on 2026-08-24 and is not
> verified in-game. Several parts are not wired up yet, three altars have no figure assets
> (SpawnID 3 Overseer, 8 Phantom, 11 TheKing — and 11 additionally needs Phantom's figure as
> an ingredient), nothing hands figures out to players in the first place, and all eleven altar
> bosses are still `Enable = 0` in the live config. The current state is
> listed in `DME_War_Docs/BOSS_ALTAR_RESTSTAND_2026-08-24.md`; the field reference is
> `DME_War_Docs/BOSS_ALTAR_SCHEMA.md`.

---

## 1c. Complete example — `boss_config.json`

Below is a full `Settings` block plus **one complete boss entry** with every field. This example is a simple **non-tree periodic boss** (`TreeRow = 0`).

> **Remove the `// comments` before saving — DayZ cannot parse them.** They are here only to explain each line. Copy the *values*, not the notes.

```jsonc
{
    "Version": 9,                                  // do NOT edit — auto-managed
    "Settings": [
        {
            "Bosses_Max_Concurrent": 1,            // one boss at a time
            "Boss_Start_Delay": 600,               // first boss 10 min after start
            "Boss_Starting_Failed_Retry_Delay": 120, // retry a failed spawn after 2 min
            "Boss_Time_Between": 2700,             // 45 min between bosses
            "Boss_Time_Limit": 2700,              // mission times out after 45 min
            "Boss_Time_Extension_Limit": 900,      // +15 min grace if still fought
            "BossMissionRadiusMax": 300,           // mission radius (min 50)
            "DEBUG": 0,                            // 1 = verbose boss logs
            "Cleanup_Radius_Startup": 100,         // clear old junk within 100 m
            "Boss_Call_Cooldown_Per_Player_Seconds": 7200, // 2 h per-player call cooldown
            "Text_MissionTitle": "Boss",
            "Notification_StartMessage": "Boss '%1' starting!",  // %1 = BossName
            "Notification_WinMessage": "Boss '%1' killed!",
            "Notification_LoseMessage": "Boss '%1' failed!",
            "Notification_Time": 10,               // message on screen for 10 s
            "Notification_Icon": "Soldier"
        }
    ],
    "Bosses": [
        {
            "Enable": 1,                           // 1 = active
            "BossName": "Knight",                  // shown in HUD / notifications
            "BossLoadout": "Knight",               // Expansion loadout for the boss
            "ShowHPBar": 1,                        // show the HP bar
            "BossHealth": 3500.0,                  // max HP
            "BossAccuracyMin": 0.25,               // aim accuracy lower bound (0..1)
            "BossAccuracyMax": 0.45,               // aim accuracy upper bound (0..1)
            "EndlessAmmo": 0,                      // legacy flag; use AiUnlimitedReload
            "AiUnlimitedReload": 1,                // 1 = never runs out of ammo
            "BossBehaviour": "ROAMING",            // ROAMING | LOOP | ALTERNATE
            "BossGuardsLoadout": "KnightGuard",    // loadout per guard
            "BossGuardsCount": 5,                  // 5 guards
            "Wingman": 0,                          // 0 = no named wingman
            "BossRadiusMax": 120.0,                // leash radius in metres (min 20)
            "Boss_Damage_Done_Multiplier": 1.0,    // boss damage dealt x1
            "Boss_Damage_Taken_Multiplier": 1.0,   // boss damage taken x1
            "Guards_Damage_Done_Multiplier": 1.0,  // guards damage dealt x1
            "Guards_Damage_Taken_Multiplier": 1.0, // guards damage taken x1
            "Reward": "on",                        // on/off switch only: "" = no crate, any text = crate
            "BossWaypointsPoints": [               // spawn + patrol points "x y z"
                "7500.0 0.0 8500.0",
                "8200.0 0.0 9100.0",
                "6900.0 0.0 7800.0"
            ],
            "BossSpawnCooldown": 1800,             // per-boss cooldown (sec)
            "BossNPCClass": "eAI_SurvivorM_Knight",// NPC class + kill-tracking key
            "Difficulty": 3,                       // 1..5 skulls (cosmetic)
            "MaxDamagePerHitPct": 10.0,            // max 10% HP per single hit (0 = off)
            "TreeRow": 0,                          // 0 = not in the tree
            "TreeColumn": 0,                       // slot in the row (1..5)
            "IsFinalBoss": 0,                      // 1 = the final King
            "TreeKillsRequired": 1,                // kills to complete this node
            "TreeRequiresBosses": "",              // "" = auto (previous row)
            "CallRadius": 350.0                    // call distance (only for Row>=2/Final)
        }
    ]
}
```

> **To make this a callable tier-2 tree boss instead:** set `"TreeRow": 2`, give it a `"TreeColumn"` (1–5), keep good `"BossWaypointsPoints"` (players call it from near those points), set a sensible `"CallRadius"`, and add an entry for its `BossNPCClass` to `LootRewards.json` (section 2) — that one entry is both its crate contents and its loot preview in the menu. For beacon summoning, also set `"SummonObjectClass": "DMEW_BossBeacon"`.

---

# 2. `LootRewards.json`

**Path:** `$profile:DeadmansEcho/War/Boss/LootRewards.json`

This file decides **what a boss drops** — and it is the very same file the tree menu reads for its loot preview. One entry per boss, keyed by the boss's `BossNPCClass`. Preview and crate can no longer drift apart, because there is only one list.

Top level:

```json
{
    "Version": 2,
    "Rewards": [
        { ...one entry per boss... }
    ]
}
```

- `Version` — schema version, **do not edit**. Current is **2**.
- `Rewards` — a **list**, one object per boss. A boss with no entry gets no crate, no preview and no error message.

> **The old `Presets { }` structure is gone.** A boss no longer points at a preset by name: the `Reward` field is only an on/off switch and the contents are found by `BossClass`. If your `LootRewards.json` still holds `Presets{}`, the server moves it aside to `LootRewards.json.presets.bak` on the next start and writes an empty `Rewards[]` template in its place. Preset contents are **not** converted — presets are keyed by name, the new schema by boss, and there is no reliable way to guess which preset belonged to which boss.

### How a crate is filled

1. **Guaranteed items first.** Every class in `GuaranteedItems` spawns unconditionally. They do **not** count against `MinDrops`/`MaxDrops`.
2. **Then the weighted pool.** A number is drawn from `[MinDrops, MaxDrops]` (both ends included), and that many items are picked from `Items[]` by weighted random.
3. With `AllowDuplicates: false` each picked item leaves the pool, and `MaxDrops` is clamped down to the pool size so the draw can always be satisfied.
4. Every item spawns **once**. There is no per-item stack count in this schema — to hand out three magazines, list the magazine three times or use an ammo box class.

### Entry fields

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `BossClass` | string | `""` | must match a boss's `BossNPCClass` | Which boss this reward belongs to. Example `"eAI_SurvivorM_Knight"`. | Loot for a specific boss → use its exact `BossNPCClass` from `boss_config.json`. |
| `MinDrops` | int | `0` | `0`+ | Lower bound of the random draw. | At least three random items → set `3`. |
| `MaxDrops` | int | `0` | `≥ MinDrops` | Upper bound of the random draw. Both `0` means the crate holds only the guaranteed items. | A fixed count → set `MinDrops` and `MaxDrops` to the same number. |
| `AllowDuplicates` | bool | `false` | `true` / `false` (real JSON booleans, **not** `0`/`1`) | `false` = each item at most once per crate. `true` = the same item can be drawn again. | Ammo crates where doubles are fine → `true`. |
| `GuaranteedItems` | string[] | `[]` | list of item class names | Always spawn, on top of the draw. Listed first in the menu preview. | A consolation prize in every crate → put it here. |
| `Items` | list | `[]` | list of item objects (below) | The weighted random pool. | Add loot → add item objects. |

### Item fields (inside `Items`)

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `ClassName` | string | `""` | a valid DayZ / mod item class | The item that can spawn. Example `"Mosin9130"`. | Add any weapon, magazine or gear → use its exact class name. |
| `Weight` | int | `10` | `1`+; `≤ 0` removes the item from the pool | **Relative** weight, not a percentage. Higher = drawn more often. | Make something rare → give it a small weight next to the others. |

**Weights are relative — the sum never has to reach 100.** With 5 / 20 / 40 the total is 65, so the chances per draw are 7.7 % / 30.8 % / 61.5 %. `Common 100`, `Rare 20`, `Very Rare 5`, `Legendary 1` is a perfectly valid table and stays easy to re-tune later.

Suggested weight bands: consumable 50, ammo/magazine 30, attachment/gear 20, weapon 10, rare item 5.

Every class name is checked against `CfgVehicles` / `CfgMagazines` / `CfgWeapons` on load. Unknown ones are written to the log but **kept** — a typo simply spawns nothing, it does not crash the server. Guaranteed items are checked too, and reported separately, because a typo there would otherwise only show up as a missing item when the boss dies.

## Complete example — `LootRewards.json`

> **Remove the `// comments` before saving.**

```jsonc
{
    "Version": 2,                                     // do NOT edit
    "Rewards": [
        {
            "BossClass": "eAI_SurvivorM_Knight",      // must match BossNPCClass in boss_config.json
            "MinDrops": 2,                            // draw 2..3 items from Items[]
            "MaxDrops": 3,
            "AllowDuplicates": false,                 // real boolean, no quotes, not 0/1
            "GuaranteedItems": [                      // always in the crate, on top of the draw
                "BandageDressing"
            ],
            "Items": [
                {"ClassName": "Mosin9130",             "Weight": 10},  // rarest of the three
                {"ClassName": "AmmoBox_762x54_20Rnd",  "Weight": 30},
                {"ClassName": "TacticalBaconCan",      "Weight": 50}   // most common
            ]
        }
    ]
}
```

Result: every Knight crate holds **1 BandageDressing** plus **2 or 3** items drawn from the pool, favouring the ones with the higher weight, and never the same item twice.

> A balanced ready-made file covering **all 16 bosses** ships as `DME_War/ExampleConfigs/LootRewards.json` (drop ranges 2–3 for Row 1 up to 5–6 for The King, one guaranteed item each). Copy it in with the server stopped if you would rather start from tuned values.

For the wider loot/crate picture across the server, see [[Config Loot and Crates]].

---

# 3. `DMEBossRewards.json` (legacy — migrated away)

**Path:** `$profile:DeadmansEcho/War/Boss/DMEBossRewards.json`

This file used to hold the tree menu's loot preview, separately from the real drops. **It is no longer a live config.** Preview and crate contents now both come from the same `LootRewards.json` entry.

You only meet it when updating a server that still has one. On the first start after the update:

1. Its entries are converted to the v2 schema: each name becomes a pool item with weight `10`, and the entry gets a `2`–`4` drop range (clamped down to the pool size). `GuaranteedItems` stays empty and `AllowDuplicates` is `false` — a sensible weight spread is a balancing decision and is deliberately left to you, not guessed.
2. The result is written to `LootRewards.json`.
3. The source file is copied to `DMEBossRewards.json.migrated` and then deleted. If that copy fails, the original is left in place and a warning goes to the log.

Nothing ever re-creates the file. Do not add it back — edits there have no effect. To replace the uniform weight-10 values the migration produces, copy in `DME_War/ExampleConfigs/LootRewards.json` with the server stopped.

---

**Related:** [[Boss System]], [[Boss Call and Spawn]], [[Editing Configs]], [[Config Reference]]
