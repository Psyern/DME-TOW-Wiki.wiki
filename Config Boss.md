# Config: Boss

This page is the **beginner's setting guide** for the three Boss JSON files. It explains **every field** — what it does in plain words, its type, default, allowed values, an example, and a "if you want X, do Y" tip.

This page does **not** re-explain how the boss system works (spawn managers, the kill tree, loot eligibility). For the mechanics read [[Boss System]] first, and for the on-demand summon read [[Boss Call and Spawn]]. Here we only tell you **which knob to turn**.

All three files live in one folder:

```
$profile:DeadmansEcho/War/Boss/
├─ boss_config.json      → the bosses themselves (this is the big one)
├─ LootRewards.json      → what drops in the reward crate
└─ DMEBossRewards.json   → the pictures shown in the tree menu (preview only)
```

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
    "Version": 6,
    "Settings": [ { ...one settings block... } ],
    "Bosses":   [ { ...one entry per boss... } ]
}
```

- `Version` — schema version. **Do not edit.** The server reads it, runs any needed **auto-migration**, and bumps it. (History: v2 filled `BossNPCClass`, v3 added the 10 tree bosses + King as disabled templates, v4 added `Difficulty`, v5 added `MaxDamagePerHitPct`, v6 added `CallRadius`. Current is **6**.) When a migration adds a new field, your file is re-saved with that field filled in — you never have to add new fields by hand after an update.
- `Settings` — a **list**, but only **`Settings[0]`** (the first block) is ever used. Extra blocks are ignored.
- `Bosses` — a list of boss entries. **Order does not matter.** Add as many as you like.

> **Applying changes:** after you edit and restart, new spawns use the new values. A boss mission that is **already running keeps its old values** until it ends. See [[Editing Configs]].

---

## 1a. `Settings[0]` — global boss settings

These control the **periodic** boss rotation and the shared notifications. (The on-demand Boss Call cooldown also lives here.)

### Timing & concurrency

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `Bosses_Max_Concurrent` | int | `1` | `1`+ | How many periodic boss missions may be active at the same time. Example `1` = one boss at a time. | More simultaneous bosses → raise to `2`/`3`. |
| `Boss_Start_Delay` | int (sec) | `600` | `1`+ | Seconds after server start before the **first** periodic boss spawns. `600` = 10 min. | Faster first boss → lower to `120`. |
| `Boss_Time_Between` | int (sec) | `2700` | `1`+ (below 1 is treated as 1) | Seconds between a finished mission and the next spawn. `2700` = 45 min. | More frequent bosses → lower it. |
| `Boss_Time_Limit` | int (sec) | `2700` | `1`+ | How long a mission may run before it **times out and counts as LOSE**. `2700` = 45 min. | Give players more time → raise it. |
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
| `Boss_Call_Cooldown_Per_Player_Seconds` | int (sec) | `7200` | `1`+ = cooldown; **negative** = no cooldown | After a player successfully **calls** a boss from the tree menu, they must wait this long before calling again. `7200` = 2 h. Full mechanic: [[Boss Call and Spawn]]. | **No cooldown** → set a **negative** number like `-1`. (Do **not** use `0` — the loader treats `0` as "missing" and resets it back to `7200`.) |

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
| `BossGuardsCount` | int | `0` | `0`+ | Number of guard AI spawned around the boss. Example `5`. | Add bodyguards → raise it. `0` = lone boss. |
| `BossGuardsLoadout` | string | `""` | an Expansion AI loadout name | Loadout applied to each guard. Example `"KnightGuard"`. | Change guard gear → point to another loadout. |
| `Wingman` | 0/1 | `0` | `0` or `1` (invalid → 0) | `1` = promote the first guard into a named **wingman** with its own HP bar (a mini-boss that also drops a protected crate). `0` = no wingman. | Add a second named target → set `1` (needs at least 1 guard). |

### Movement, area & respawn

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `BossBehaviour` | string | `"ROAMING"` | `"ROAMING"`, `"LOOP"`, `"ALTERNATE"` (case-insensitive; anything else → ROAMING) | How the boss group moves along its waypoints. `ROAMING` = wander around them; `LOOP` = 1→2→3→1…; `ALTERNATE` = 1→2→3→2→1… back and forth. | Predictable patrol path → use `LOOP`. Free wandering → `ROAMING`. |
| `BossRadiusMax` | float (m) | `120.0` | minimum `20` (lower values clamp to 20) | The leash/anchor radius. The boss stays within this distance of its spawn anchor, and guards spread in a ring up to this radius. | Boss ranges wider → raise it. Keep it pinned tight → lower toward `20`. |
| `BossWaypointsPoints` | string[] | `[]` | list of `"x y z"` strings | Patrol waypoints **and** the possible spawn locations. Each is a map coordinate as text: `"7500.0 0.0 8500.0"` (the middle number is height; the game snaps it to the ground). | Set where a boss appears/patrols → add one or more `"x y z"` lines. A callable boss needs at least one (see [[Boss Call and Spawn]]). |
| `BossSpawnCooldown` | int (sec) | `1800` | `0`+ | Per-boss cooldown used by the spawn logic. Example `1800` = 30 min. | Let this specific boss return sooner → lower it. |

### Reward link

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `Reward` | string | `""` | a preset name from `LootRewards.json` (empty = no crate) | On a WIN, spawns a reward crate using the named preset. Example `"RewardPresetXYZ"`. Empty = boss drops no crate. **The preset name must exist in `LootRewards.json`** (see section 2). | Give this boss loot → create a preset in `LootRewards.json` and put its name here. No loot → leave `""`. |

> Note: for **tree bosses** (see below), the crate class is automatically the protected **`DME_BossTreeChest`** (only eligible players can open it) — the preset's own `RewardCrate` is used only for non-tree bosses. This is decided in code; you don't configure it. Details in [[Boss System]].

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

One entry per altar:

```json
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
```

A figure starts at 100 durability and loses `HealthCostPerUse` per successful summon, so the
default of 20 gives five uses. The cost is deducted **only after the boss actually spawned**.

Which figure belongs to which boss: [[Boss Figures]].

> **Do not treat this as finished.** The altar system was built on 2026-08-24 and is not
> verified in-game. Several parts are not wired up yet, three altars have no figure assets,
> and all eleven altar bosses are still `Enable = 0` in the live config. The current state is
> listed in `DME_War_Docs/BOSS_ALTAR_RESTSTAND_2026-08-24.md`; the field reference is
> `DME_War_Docs/BOSS_ALTAR_SCHEMA.md`.

---

## 1c. Complete example — `boss_config.json`

Below is a full `Settings` block plus **one complete boss entry** with every field. This example is a simple **non-tree periodic boss** (`TreeRow = 0`).

> **Remove the `// comments` before saving — DayZ cannot parse them.** They are here only to explain each line. Copy the *values*, not the notes.

```jsonc
{
    "Version": 6,                                  // do NOT edit — auto-managed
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
            "Reward": "RewardPresetXYZ",           // preset name in LootRewards.json ("" = none)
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

> **To make this a callable tier-2 tree boss instead:** set `"TreeRow": 2`, give it a `"TreeColumn"` (1–5), keep good `"BossWaypointsPoints"` (players call it from near those points), set a sensible `"CallRadius"`, and add its `BossNPCClass` to `DMEBossRewards.json` (section 3) so the menu shows a loot preview.

---

# 2. `LootRewards.json`

**Path:** `$profile:DeadmansEcho/War/Boss/LootRewards.json`

This file holds **reward-crate presets**. A boss points at a preset by name via its `Reward` field. On a WIN, the crate spawns at the kill location and is filled from the preset.

Top level:

```json
{
    "Version": 2,
    "Presets": {
        "RewardPresetXYZ": { ...one preset... },
        "AnotherPreset":   { ...another preset... }
    }
}
```

- `Version` — schema version, **do not edit** (v1 → v2 added the per-item `Guaranteed` flag). Current is **2**.
- `Presets` — a **map**: the **key** (e.g. `"RewardPresetXYZ"`) is the name you type into a boss's `Reward` field. Add as many named presets as you like.

### How a crate is filled

1. **Guaranteed items first.** Every item with `"Guaranteed": 1` is always spawned, ignoring `RewardAmount` and `Chance`.
2. **Then the weighted pool.** Items with `"Guaranteed": 0` go into a random pool where `Chance` is the **relative weight** (a bigger number = more likely; `0` = never).
3. The crate draws **exactly `RewardAmount` unique items** from that pool by weighted random — so each crate is a different mix. (If `RewardAmount ≤ 0` it uses the old behaviour: roll each pool item independently against its `Chance`.)

### Preset fields

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `RewardCrate` | string | `"ExpansionQuestSeaChest"` | a crate class name | The container spawned for a **non-tree** boss. (Tree bosses always use the protected `DME_BossTreeChest` instead — set in code.) | Different crate → set another valid class. |
| `RewardAmount` | int | `-1` | `≥ 1` = draw exactly N from the pool; `≤ 0` = legacy per-item roll | How many pool items land in each crate. Example `3` = three random items per crate. | Fixed number of random drops → set `3`. Old "roll each item" behaviour → set `-1`. |
| `Items` | list | `[]` | list of item objects (below) | The candidate items. | Add loot → add item objects. |

### Item fields (inside `Items`)

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `ClassName` | string | `""` | a valid DayZ item class | The item to spawn. Example `"M4A1"`. | Add any weapon/mag/gear → use its exact class name. |
| `Count` | int | `1` | `1`+ | Stack size / how many. Example `3` magazines. | More per drop → raise it. |
| `Chance` | float | `1.0` | `> 0` = weight; `0` = never | Relative weight in the random pool (ignored if `Guaranteed = 1`). `0.8` is simply "more likely" than `0.4`. | Make an item rarer → lower its `Chance` relative to the others. |
| `Guaranteed` | 0/1 | `0` | `0` or `1` | `1` = **always** in every crate. `0` = enters the weighted pool. | An item that must always drop → set `1`. |

## Complete example — `LootRewards.json`

> **Remove the `// comments` before saving.**

```jsonc
{
    "Version": 2,                                  // do NOT edit
    "Presets": {
        "RewardPresetXYZ": {                       // <- this name goes in a boss's "Reward"
            "RewardCrate": "ExpansionQuestSeaChest", // crate for non-tree bosses
            "RewardAmount": 3,                     // draw 3 random pool items per crate
            "Items": [
                {
                    "ClassName": "NBCJacketGray",  // an armor piece...
                    "Count": 1,
                    "Chance": 1.0,
                    "Guaranteed": 1                // ...that ALWAYS drops
                },
                {
                    "ClassName": "M4A1",           // pool item (weight 0.4)
                    "Count": 1,
                    "Chance": 0.4,
                    "Guaranteed": 0
                },
                {
                    "ClassName": "AK74",           // pool item (weight 0.4)
                    "Count": 1,
                    "Chance": 0.4,
                    "Guaranteed": 0
                },
                {
                    "ClassName": "Mag_STANAG_30Rnd", // pool item, 3 mags (weight 0.8 = common)
                    "Count": 3,
                    "Chance": 0.8,
                    "Guaranteed": 0
                },
                {
                    "ClassName": "BallisticHelmet_Black", // pool item (weight 0.5)
                    "Count": 1,
                    "Chance": 0.5,
                    "Guaranteed": 0
                }
            ]
        }
    }
}
```

Result of the above: every crate contains **1 NBCJacketGray** (guaranteed) plus **3 random items** chosen from {M4A1, AK74, Mag_STANAG_30Rnd, BallisticHelmet_Black}, favouring the ones with higher `Chance`.

For the wider loot/crate picture across the server, see [[Config Loot and Crates]].

---

# 3. `DMEBossRewards.json`

**Path:** `$profile:DeadmansEcho/War/Boss/DMEBossRewards.json`

This file is **only for the tree menu's loot preview** — the 6 little 3D item tiles shown on a boss's detail page. It is **separate** from `LootRewards.json`: editing it does **not** change what actually drops. It just changes the pictures players see.

- Auto-created when the tree menu first needs it, seeded with **all 16 tree boss classes** and **empty item lists** — so previews start blank until you fill them.
- Each item class is checked against the game's item configs on load; unknown classes are logged but kept (a typo just shows nothing, it won't crash).

Top level:

```json
{
    "Version": 1,
    "Rewards": [
        { "BossClass": "eAI_SurvivorM_Knight", "Items": [ ...up to 6 class names... ] },
        ...15 more...
    ]
}
```

- `Version` — schema version, **do not edit** (new file stamps `1`).
- `Rewards` — a list, one object per boss.

### Fields

| Field | Type | Default | Range / values | What it does & example | If you want… → |
|-------|------|--------:|----------------|------------------------|----------------|
| `BossClass` | string | `""` | must match a boss's `BossNPCClass` | Which boss this preview belongs to. Example `"eAI_SurvivorM_Knight"`. | Preview a specific boss → use its exact `BossNPCClass`. |
| `Items` | string[] | `[]` | list of item class names (use ~6 for the 6 tiles) | The class names shown as 3D previews on that boss's detail page. Example 6 weapons/armour. | Fill the 6 preview tiles → list 6 class names. Show fewer → list fewer. |

> The 16 default `BossClass` values are: `eAI_SurvivorM_Knight`, `_Tagilla`, `_Glukhar`, `_Birdeye`, `_Shturman` (Row 1); `_Grimlock`, `_Havoc`, `_Overseer`, `_Reaper`, `_Scarecrow` (Row 2); `_Deadeye`, `_Executioner`, `_Phantom`, `_Viper`, `_Warhound` (Row 3); and `_TheKing` (Final). To match your `boss_config.json`, keep these in sync with each boss's `BossNPCClass`.

## Complete example — `DMEBossRewards.json`

Two boss entries filled with 6 preview items each; the other 14 follow the same shape.

> **Remove the `// comments` before saving.**

```jsonc
{
    "Version": 1,                                  // do NOT edit
    "Rewards": [
        {
            "BossClass": "eAI_SurvivorM_Knight",   // must match BossNPCClass in boss_config.json
            "Items": [                             // 6 class names -> 6 preview tiles
                "M4A1",
                "Mag_STANAG_30Rnd",
                "BallisticHelmet_Black",
                "PlateCarrierVest",
                "TacticalBaconCan",
                "Rangefinder"
            ]
        },
        {
            "BossClass": "eAI_SurvivorM_TheKing",  // the final boss
            "Items": [
                "AKM",
                "Mag_AKM_30Rnd",
                "GhillieSuit_Woodland",
                "NVGoggles",
                "M67Grenade",
                "Roubles"
            ]
        }
        // ...the remaining 14 boss entries have the same shape (BossClass + Items[]).
        // The file auto-generates all 16 with empty Items[]; just fill each list.
    ]
}
```

---

**Related:** [[Boss System]], [[Boss Call and Spawn]], [[Editing Configs]], [[Config Reference]]
