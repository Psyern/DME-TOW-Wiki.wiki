# Config: Zones and Objectives

This page is a **complete beginner's guide** to the two JSON files that control **where zones are, how they are captured, and where PvP is allowed** on your server. You do **not** need any programming experience. Read it top to bottom the first time; after that, use the field tables as a lookup.

The two files are:

| File | Full path | What it controls |
|------|-----------|------------------|
| `POIs.json` | `$profile:DeadmansEcho/War/POIs.json` | The capturable **objectives** (zones): where the power switch, three antennas and the main radio stand, how long each step takes, the capture cooldown, and optional helicopter / AI options. |
| `dme_warzones.json` | `$profile:DeadmansEcho/War/dme_warzones.json` | The **PvP / PvE zones** drawn on the map: which areas allow player-vs-player combat (`WAR`), which are safe (`PVE`), their shapes, and how long the PvP state lingers after you leave a war zone. |

> `$profile:` is the server's **profile folder** — the same folder your server logs are in. Your host's file browser or FTP will show it as something like `.../profiles/DeadmansEcho/War/`. See [[Server Setup]] for the exact location on your host.

An older file named `Warzone.json` also exists (shipped in the example configs). It is a **legacy** version of the zone system and is **no longer the file the server uses for PvP** — the live server uses `dme_warzones.json`. `Warzone.json` is documented at the end of this page for completeness.

---

## Before you touch anything (read this first)

1. **Make a backup.** Copy the file (e.g. `POIs.json` → `POIs_BACKUP.json`) before editing. If you break the JSON, you can restore it in seconds. Full backup and safe-editing steps are in [[Editing Configs]].
2. **The files are created automatically.** If a file does not exist yet, start the server once — DME-WAR writes a default version you can then edit. You never have to create these files by hand.
3. **Use a JSON-aware editor.** Notepad++ or VS Code will highlight a missing comma or bracket. A single typo (a missing `,` or `}`) makes the whole file fail to load.
4. **Changes do not apply instantly.** After you save, either:
   - **Restart the server** (always works), **or**
   - **Hot-reload** in-game: an admin using **Community Online Tools (COT)** can trigger the DME-WAR config reload for the "POI" category. Hot-reload does **not** wipe live zone ownership or capture progress (that lives in `POIState.json`, which is left untouched). See [[Editing Configs]].
   > **Important limit of the hot-reload:** the "POI" category reloads `dme_warzones.json`, `Warzone.json` and the *legacy* `POIs` list — it does **not** re-read the `Objectives` list. Nothing calls `DMEW_ObjectiveConfig.Reload()`, and the objective objects are spawned (with their synced hold durations) once at server start. **Every change to `Objectives` — positions, object classes, durations, cooldown — needs a server restart.**
5. **Never edit `POIState.json` to change durations or positions.** That file only stores *who currently owns each zone*. All settings live in `POIs.json`.

---

## Understanding coordinates (the "x y z" numbers)

Every position in DayZ is three numbers: **X, Y, Z**.

| Axis | Meaning | Typical value |
|------|---------|---------------|
| **X** | East ↔ West position on the map. | e.g. `4815` |
| **Y** | **Height / altitude** above sea level. | e.g. `340` |
| **Z** | North ↔ South position on the map. | e.g. `9645` |

So a point like `4815, 340, 9645` means "X = 4815, height = 340 m, Z = 9645".

**How to find a coordinate in-game:** stand exactly where you want the point, then use an admin tool (such as **Community Online Tools**) to read your current position — it shows the same three numbers. Copy them into the config. Detailed steps are in [[Editing Configs]].

**Two different ways the numbers are written** — this trips up beginners, so note it carefully:

- **`POIs.json` uses a text string:** `"4815, 340, 9645"` (in quotes, separated by commas).
- **`dme_warzones.json` uses a JSON array:** `[4815.0, 340.0, 9645.0]` (in square brackets, separated by commas).

They mean the same thing, but you must use the format the file expects, or it will not load.

**Tip about height (Y):**
- For **objects** in `POIs.json` (antennas, the radio, the power switch), Y must be the **real ground height** at that spot (e.g. `340`) so the object sits on the ground and not floating or buried.
- For **zones** in `dme_warzones.json`, Y is usually just `0` because zones ignore height by default (they are infinitely tall). See the `ignoreHeightCheck` field below.

**What is a polygon?** A polygon is just a shape drawn by listing its **corner points** in order. Four corners = a rectangle; more corners = any custom shape. You list each corner as an `x y z` point, going around the edge (all corners in one direction — either clockwise or counter-clockwise, do not zig-zag).

---

# File 1 — `POIs.json` (the capturable objectives)

**Path:** `$profile:DeadmansEcho/War/POIs.json`

This file defines each **objective** — what players call a "zone". Each objective is a chain of interaction points that a faction must complete **in order** to capture it: power switch → antenna 1 → antenna 2 → antenna 3 → main radio. The full capture mechanic (order, validation, ownership flip) is explained in [[Zone Capture]]; this page only covers **how to configure it**.

## Top-level fields

These sit at the very top of the file, outside the list of objectives.

| Field | What it does | Type | Default | Allowed values |
|-------|--------------|------|---------|----------------|
| `Enabled` | Master on/off switch for the whole objective system. `0` disables all zone capturing. | Integer | `1` | `1` = on, `0` = off |
| `Objectives` | The **list** of objectives (zones). Each entry in the list is one objective, described by the fields below. | List | *(empty)* | One or more objective blocks |

**Tip:** To temporarily turn the whole war off without deleting your setup, set `"Enabled": 0`. Set it back to `1` to re-enable.

## Fields inside each objective

Every objective in the `Objectives` list has the following fields. Defaults are the values the game uses if you leave a field out.

### Identity and timing

| Field | What it does | Type | Default | Allowed / range | Example |
|-------|--------------|------|---------|-----------------|---------|
| `ObjectiveName` | The unique name/key of this zone. Shown in logs and used to track ownership. **Must not be empty.** | Text | `""` | Any short unique name; convention is `Zone1`, `Zone2`, … | `"Zone1"` |
| `TriangulationDurationSeconds` | How many seconds a player must hold each of the **three antennas** to activate it. | Integer | `15` | Must be **1 or higher** | `15` |
| `MainActivationDurationSeconds` | How many seconds a player must hold the **main radio** to finish the capture. | Integer | `25` | Must be **1 or higher** | `25` |
| `Cooldown` | Nominally: after a faction captures this zone, how many seconds before **that same faction** may capture it again. **In practice this value changes nothing** — see the note below. | Integer (seconds) | `900` | **0 or higher** (`900` = 15 minutes) | `900` |

> **These two durations are the real hold times.** The manager also contains a scaling formula that would stretch them for a faction that already owns many zones, but nothing calls it — every faction holds for exactly the number of seconds you type here. See [[Zone Capture]]. If you want faster captures, lower the numbers; for longer, tense fights, raise them. Changes need a **server restart** (the value is synced to clients when the objects spawn).

> **About `Cooldown`:** the owning faction can never re-take a zone it already holds (that is blocked outright, independent of any timer), and the check behind `Cooldown` only ever looks at the owning faction. The cooldown that actually gates a zone after a capture is a **hard-coded global 1200s (20 min)** that blocks *every* faction — including the power switch. Raising or lowering `Cooldown` has no visible effect.

### Power switch (activated first)

The power switch must be turned on before any antenna can be used.

| Field | What it does | Type | Default | Example |
|-------|--------------|------|---------|---------|
| `PowerSwitch` | Position of the power-switch object. | Text `"x, y, z"` | `"0, 0, 0"` | `"4817.56, 339.16, 9635.17"` |
| `PowerSwitchObject` | The object (class name) that is spawned as the power switch. | Text (class name) | `"psyerns_electronical_control_panel"` | `"psyerns_electronical_control_panel"` |
| `PowerSwitchRotation` | Which way the object faces. Three numbers; the **first** turns it left/right (yaw), in degrees. Leave `"0, 0, 0"` for no rotation. | Text `"x, y, z"` | `"0, 0, 0"` | `"90, 0, 0"` |

### The three triangulation antennas

These three blocks are identical in structure. They must be captured **in order** (1, then 2, then 3).

| Field (repeat for 1, 2, 3) | What it does | Type | Default | Example |
|-----------------------------|--------------|------|---------|---------|
| `Triangulation1` / `Triangulation2` / `Triangulation3` | Position of that antenna. | Text `"x, y, z"` | `"0, 0, 0"` | `"4800, 340, 9630"` |
| `Triangulation1Object` (etc.) | The object (class name) spawned as that antenna. Only the classes listed further below carry the action — the default is **not** one of them. | Text (class name) | `"Land_Radio_PanelPAS"` (unusable, see below) | `"psyerns_radio_antenna"` |
| `Triangulation1Rotation` (etc.) | Facing direction (first number = yaw, in degrees). | Text `"x, y, z"` | `"0, 0, 0"` | `"90, 0, 0"` |

### The main objective (final capture point)

| Field | What it does | Type | Default | Example |
|-------|--------------|------|---------|---------|
| `MainObjective` | Position of the main radio station — capturing this flips the zone's owner. | Text `"x, y, z"` | `"0, 0, 0"` | `"4815, 340, 9645"` |
| `MainObjectiveObject` | The object (class name) spawned as the main objective. Only the classes listed further below carry the action — the default is **not** one of them. | Text (class name) | `"Land_Radio_PanelPAS"` (unusable, see below) | `"Psyerns_RadioStation"` |
| `MainObjectiveRotation` | Facing direction (first number = yaw, in degrees). | Text `"x, y, z"` | `"0, 0, 0"` | `"0, 0, 0"` |

### Optional: helicopter landing and AI

These control reinforcement helicopters and the AI that guard/retake the zone. All are optional — leave them at their defaults if you do not use them.

| Field | What it does | Type | Default | Allowed values |
|-------|--------------|------|---------|----------------|
| `HelicopterLandingEnabled` | Whether a reinforcement helicopter is allowed to land at this objective. | true/false | `false` | `true` or `false` (the game may re-save this as `1`/`0` — both are accepted) |
| `HelicopterLandingCoordinate` | Where the helicopter lands. If left empty (or invalid), it falls back to the `MainObjective` position. | Text `"x, y, z"` | `""` | Any `"x, y, z"`; empty = use main objective |
| `PatrolCenter` | The point where helicopter-dropped AI regroup and patrol. If empty, falls back to the helicopter landing point, then to the main objective. | Text `"x, y, z"` | `""` | Any `"x, y, z"`; empty = auto |
| `ContaminatedArea` | If `1`, AI dropped here spawn with **NBC / gas-protection** gear (for toxic zones). | Integer | `0` | `1` = NBC loadout, `0` = normal |

**Practical tips:**
- *"I want a longer grace period before a zone can be taken again"* → not configurable: the 1200s global zone cooldown is hard-coded (`Cooldown` in this file has no effect, see above).
- *"I want AI to defend from a specific spot"* → set `PatrolCenter` to that position.
- *"This objective is in a gas/toxic area"* → set `"ContaminatedArea": 1`.
- *"I don't use reinforcement helis"* → leave `HelicopterLandingEnabled` at `false`.

### What object (class name) should I use?

`...Object` fields take a DayZ object **class name**, but **you cannot use an arbitrary class here.** The capture actions are attached to a fixed list of entity classes (in each class's `SetActions()`); an object of any other class spawns fine but offers **no interaction at all**, which silently breaks that node.

| Node | Class names that carry the action |
|------|-----------------------------------|
| `PowerSwitchObject` | `psyerns_electronical_control_panel` |
| `Triangulation1/2/3Object` | `psyerns_radio_antenna`, `Psyerns_MobileRadio`, `Psyerns_MilitaryLaptop` |
| `MainObjectiveObject` | `Psyerns_RadioStation`, `Psyerns_MobileRadio`, `Psyerns_MilitaryLaptop` |

> ⚠️ **The built-in default `Land_Radio_PanelPAS` is not usable.** The config class still falls back to that vanilla panel for the antennas and the main objective when a field is missing, and the action's own type check still lists it — but no mod attaches a DME action to `Land_Radio_PanelPAS`, so a node spawned with it cannot be activated. Use `psyerns_radio_antenna` for the antennas and `Psyerns_RadioStation` for the main objective (this is what the live server does).

Getting the loot **crates** that appear when a zone is captured is a separate file; see [[Config Loot and Crates]].

### Advanced note: the legacy "capture point" schema (`POIs` list)

For completeness: the **same file** `POIs.json` is parsed by **two independent loaders** with different schemas — there is no conversion between them:

- **Objectives loader** (`DMEW_ObjectiveConfig`) reads the top-level `Enabled` + `Objectives` list documented above. This is what drives **zone capture** (power switch → antennas → main radio). The legacy claim-capture loop (`DMEW_POIService.Init()/Start()`) is **never started** by the server — capture runs exclusively on the Objectives system.
- **Legacy POI loader** (`DMEW_POIConfig`) reads the same file expecting the top-level fields `Enabled`, `TickSeconds` (int, default `5` — legacy claim-tick interval in seconds) and `DefaultClaimSeconds` (int, class default `3600`; an auto-created empty file writes `120`), plus a `POIs` list where each entry has `Name`, `POIType`, `ZoneType`, `Points`, `Radius`, `ClaimSeconds` and `Faction` (`"EAST"` / `"WEST"`).

The legacy `POIs` list is **not dead code**: `DMEW_CrateService` (timed loot-crate drops at owned POIs) and `DMEW_AISpawnService` (static faction guards and bandits at POIs) iterate `DMEW_POIConfig`'s `POIs` entries directly, and `DMEW_POIService.GetPOIPlayerIsIn()` (used by the admin crate commands) matches the player position against them. **With an Objectives-only file, the legacy loader sees an empty `POIs` list, so these services run but do nothing** — no timed crates and no static POI guards/bandits from this path.

**Caution — mixed files do not survive:** the Objectives loader re-saves `POIs.json` in its own shape on load (to materialise newly added schema fields), which **strips** any `POIs`, `TickSeconds` and `DefaultClaimSeconds` keys from the file. Adding a `POIs` list next to `Objectives` in the same file is therefore not stable. Unless you were specifically told to use the legacy schema, **stick with the `Objectives` format** and match the live file (see the full example below).

## Full example `POIs.json` (annotated)

> ⚠️ **The `//` comments below are only to explain the fields. Real JSON cannot contain comments — delete every `// ...` before saving, or the file will fail to load.** A clean copy without comments is the safest starting point (copy the live file).

```jsonc
{
    "Enabled": 1,                       // 1 = objective system on, 0 = off
    "Objectives": [
        {
            "ObjectiveName": "Zone1",                   // unique zone name
            "TriangulationDurationSeconds": 15,         // hold each antenna 15s
            "MainActivationDurationSeconds": 25,        // hold main radio 25s
            "Cooldown": 900,                            // kept for schema completeness - no effect

            "PowerSwitch": "4817.56, 339.16, 9635.17",  // power switch position (x, y, z)
            "PowerSwitchObject": "psyerns_electronical_control_panel",
            "PowerSwitchRotation": "0, 0, 0",           // facing (first number = yaw)

            "Triangulation1": "4800, 340, 9630",        // antenna 1 position
            "Triangulation1Object": "psyerns_radio_antenna",
            "Triangulation1Rotation": "0, 0, 0",

            "Triangulation2": "4810, 340, 9640",        // antenna 2 position
            "Triangulation2Object": "psyerns_radio_antenna",
            "Triangulation2Rotation": "0, 0, 0",

            "Triangulation3": "4820, 340, 9650",        // antenna 3 position
            "Triangulation3Object": "psyerns_radio_antenna",
            "Triangulation3Rotation": "0, 0, 0",

            "MainObjective": "4815, 340, 9645",         // main radio (final capture point)
            "MainObjectiveObject": "Psyerns_RadioStation",
            "MainObjectiveRotation": "0, 0, 0",

            "HelicopterLandingEnabled": false,          // no reinforcement heli here
            "HelicopterLandingCoordinate": "",          // empty = use MainObjective if enabled
            "PatrolCenter": "",                         // empty = auto (heli LZ, then main)
            "ContaminatedArea": 0                       // 0 = normal AI, 1 = NBC/gas AI
        },
        {
            "ObjectiveName": "Zone2",                   // a second zone
            "TriangulationDurationSeconds": 20,
            "MainActivationDurationSeconds": 30,
            "Cooldown": 900,

            "PowerSwitch": "4500, 340, 10195",
            "PowerSwitchObject": "psyerns_electronical_control_panel",
            "PowerSwitchRotation": "0, 0, 0",

            "Triangulation1": "4500, 340, 10200",
            "Triangulation1Object": "psyerns_radio_antenna",
            "Triangulation1Rotation": "0, 0, 0",

            "Triangulation2": "4520, 340, 10220",
            "Triangulation2Object": "psyerns_radio_antenna",
            "Triangulation2Rotation": "0, 0, 0",

            "Triangulation3": "4540, 340, 10240",
            "Triangulation3Object": "psyerns_radio_antenna",
            "Triangulation3Rotation": "0, 0, 0",

            "MainObjective": "4530, 340, 10230",
            "MainObjectiveObject": "Psyerns_RadioStation",
            "MainObjectiveRotation": "0, 0, 0",

            "HelicopterLandingEnabled": true,           // this zone gets a reinforcement heli
            "HelicopterLandingCoordinate": "4560, 340, 10260",
            "PatrolCenter": "4530, 340, 10230",         // AI regroup on the main radio
            "ContaminatedArea": 0
        }
    ]
}
```

---

# File 2 — `dme_warzones.json` (PvP / PvE zones and map polygons)

**Path:** `$profile:DeadmansEcho/War/dme_warzones.json`

This is the **active** file that decides where players can fight each other. It also supplies the shapes drawn on the in-game map. (An older file, `Warzone.json`, is covered at the very end — the live server uses **this** file, `dme_warzones.json`.)

Each **zone** has a **behavior** (`WAR` = PvP allowed, or `PVE` = safe) and a **shape** (a circle or a polygon).

### How PvP behavior works (short version)

- **`WAR` zone** → PvP is allowed here, but only between **opposing factions** (or bandit vs bandit) when **both** players are inside a `WAR` zone. Same-faction friendly fire is still blocked.
- **`PVE` zone** → a safe zone; player-vs-player damage is blocked.
- **Anywhere else** (no zone) → no PvP either. The damage check re-tests both players' **live positions** on every hit, so damage stops the moment one of them steps out of the `WAR` zone. `PvPExitCountdown` keeps the *PvP state flag* (and the WAR icon in the HUD) alive a little longer, but it does not extend the damage permission.
- **NEUTRAL** players never take part in PvP anywhere.

The full rules (factions, bandits, neutral) are in [[Faction System]]; the capture side is in [[Zone Capture]].

## Top-level fields

| Field | What it does | Type | Default |
|-------|--------------|------|---------|
| `Settings` | A small block of global options (see the settings table below). | Block | Auto-filled if missing |
| `zones` | The **list** of zones. Each entry is one zone, described by the per-zone fields below. | List | *(empty)* |

### `Settings` options

| Setting | What it does | Type | Default | Example |
|---------|--------------|------|---------|---------|
| `PvPExitCountdown` | After a player **leaves** a `WAR` zone, how many seconds their **PvP state** stays active — this is the flag that drives the WAR icon in the HUD and the client-side rules. Entering a `PVE` zone cancels it immediately. It does **not** keep the player shootable: the damage gate re-checks live positions on every hit. | Number (seconds) | `60.0` | `60.0` |

**Tip:** *"I want the WAR icon to disappear immediately when leaving"* → set `PvPExitCountdown` to `0`; a smaller value (e.g. `15.0`) shortens the lingering indicator.

## Fields inside each zone

| Field | What it does | Type | Default | Allowed values | Example |
|-------|--------------|------|---------|----------------|---------|
| `name` | A label for the zone (shown in logs). | Text | `""` | Any short name | `"CENTRAL_WAR"` |
| `type` | The zone's **behavior**. | Text | `""` | **`"WAR"`** or **`"PVE"`** (not case-sensitive). Anything else = no rule. | `"WAR"` |
| `priority` | When two zones **overlap**, the one with the **higher** priority wins. | Integer | `0` | Any whole number (higher = wins) | `10` |
| `shape` | The zone's **shape**. | Text | `"CIRCLE"` | `"CIRCLE"` or `"POLYGON"` (not case-sensitive) | `"CIRCLE"` |
| `center` | Center point (used only when `shape` is `CIRCLE`). | Array `[x, y, z]` | `[0,0,0]` | Any point | `[7500.0, 0.0, 7500.0]` |
| `radius` | Circle radius in **meters** (used only when `shape` is `CIRCLE`). | Number | `0.0` | `0` or higher | `800.0` |
| `vertices` | The corner points of the polygon (used only when `shape` is `POLYGON`). List them in order around the edge. | Array of `[x, y, z]` | *(empty)* | **3 or more** corner points | see example |
| `ignoreHeightCheck` | If `1`, the zone is **infinitely tall** (height is ignored). If `0`, the zone only applies between `minHeight` and `maxHeight`. | Integer | `1` | `1` = ignore height, `0` = use min/max | `1` |
| `minHeight` | Lowest altitude (Y) the zone applies at. Only used when `ignoreHeightCheck` is `0`. | Number | `0.0` | Any height | `0.0` |
| `maxHeight` | Highest altitude (Y) the zone applies at. Only used when `ignoreHeightCheck` is `0`. | Number | `0.0` | Any height | `500.0` |
| `POI_ID` | Optional: link this zone to an objective name for dynamic map coloring (so the zone recolors based on who owns that objective). Leave empty if unused. | Text | `""` | An objective name, or `""` *(see live file)* | `""` |
| `POI_ID_active` | Optional: turns the `POI_ID` link on (`1`) or off (`0`). | Integer | `0` | `1` or `0` *(see live file)* | `0` |
| `drawStrikeLines` | Optional map-overlay style flag: draw "strike" lines across the zone on the client map. | Integer | `0` | `1` = draw, `0` = off | `0` |

> **Tip — `WAR` vs `WARZONE`:** the preferred keyword in **this** file is **`"WAR"`**. For convenience the loader now also accepts **`"WARZONE"`** here as an alias (so a value carried over from the old `Warzone.json` still works). Both map to the same PvP behavior; `"PVE"` is the safe-zone keyword.

**Practical tips:**
- *"I want a simple round battle area"* → use `shape: "CIRCLE"`, set `center` and `radius`.
- *"I want a custom-shaped area"* → use `shape: "POLYGON"` and list the corner `vertices` in order.
- *"My safe zone overlaps the war zone and I want safe to win"* → give the PVE zone a **higher** `priority` than the WAR zone.
- *"I want the war zone only at ground level, not for aircraft"* → set `ignoreHeightCheck: 0` and set `minHeight` / `maxHeight`.
- *"How big is my circle?"* → `radius` is in meters. `800.0` = an 800 m radius (1.6 km across).

## Full example `dme_warzones.json` (annotated)

> ⚠️ **The `//` comments are explanation only — delete them before saving. Real JSON cannot contain comments.**

```jsonc
{
    "Settings": {
        "PvPExitCountdown": 60.0     // WAR state/icon lingers 60s after leaving a WAR zone
    },
    "zones": [
        {
            "name": "CENTRAL_WAR",   // a circular PvP battle area
            "type": "WAR",           // WAR = PvP allowed (not "WARZONE"!)
            "priority": 10,          // higher than the safe zone below
            "shape": "CIRCLE",
            "center": [7500.0, 0.0, 7500.0],   // circle center (Y can stay 0)
            "radius": 800.0,         // 800 m radius
            "vertices": [],          // not used for circles
            "ignoreHeightCheck": 1,  // 1 = zone is infinitely tall
            "minHeight": 0.0,        // ignored while ignoreHeightCheck = 1
            "maxHeight": 0.0,        // ignored while ignoreHeightCheck = 1
            "POI_ID": "",            // no objective link
            "POI_ID_active": 0,
            "drawStrikeLines": 0
        },
        {
            "name": "TRADER_SAFE",   // a 4-corner safe zone
            "type": "PVE",           // PVE = no PvP (safe)
            "priority": 5,
            "shape": "POLYGON",
            "center": [0.0, 0.0, 0.0],   // not used for polygons
            "radius": 0.0,               // not used for polygons
            "vertices": [                // 4 corners, listed around the edge
                [7200.0, 0.0, 7200.0],
                [7800.0, 0.0, 7200.0],
                [7800.0, 0.0, 7800.0],
                [7200.0, 0.0, 7800.0]
            ],
            "ignoreHeightCheck": 1,
            "minHeight": 0.0,
            "maxHeight": 0.0,
            "POI_ID": "",
            "POI_ID_active": 0,
            "drawStrikeLines": 0
        }
    ]
}
```

---

# Legacy file — `Warzone.json` (older zone format)

**Path:** `$profile:DeadmansEcho/War/Warzone.json`

This is an **older** zone file kept for backward compatibility. The live server enforces PvP from `dme_warzones.json` (above), **not** from this file.

In the current build **nothing reads its values at all**: the loader is only invoked by the "POI" hot-reload (which also auto-creates the file with the example zones below if it is missing), and no gameplay system asks it for zones, `CheckIntervalSeconds` or `NotifyOnEnterExit`. It is documented here only so you recognise the file if you find it in your profile folder. For new setups use `dme_warzones.json`. Its fields:

### Top-level

| Field | What it does | Type | Default |
|-------|--------------|------|---------|
| `Enabled` | On/off switch for this file's zone system. | Integer | `1` |
| `CheckIntervalSeconds` | How often (seconds) the system checks which zone a player is in. | Integer | `2` |
| `NotifyOnEnterExit` | If `1`, notify players when they enter/leave a zone. | Integer | `1` |
| `Zones` | The list of zones. | List | *(empty)* |

### Inside each zone

| Field | What it does | Type | Default | Allowed values |
|-------|--------------|------|---------|----------------|
| `Name` | Zone label. | Text | `""` | Any name |
| `Type` | **Shape** of the zone. | Text | `"POLYGON"` | `"POLYGON"` or `"CIRCLE"` |
| `ZoneType` | **Behavior** of the zone. Note this file uses **`"WARZONE"`**, not `"WAR"`. | Text | `"WARZONE"` | `"PVE"` or `"WARZONE"` |
| `Points` | Corner points (polygon) or the single center point (circle). | Array of `[x, y, z]` | *(empty)* | Points |
| `Radius` | Circle radius in meters (for `CIRCLE` type). | Number | `0` | `0` or higher |
| `Color` | Map color as a single **signed ARGB integer** (alpha, red, green, blue packed into one number). | Integer | Hot pink `ARGB(140,255,105,180)` | Any 32-bit ARGB int — use an online "ARGB to int" converter to make your own |

### Full example `Warzone.json` (annotated)

> ⚠️ **Delete the `//` comments before saving — real JSON cannot contain comments.**

```jsonc
{
    "Enabled": 1,
    "CheckIntervalSeconds": 2,          // check player zone every 2s
    "NotifyOnEnterExit": 1,             // 1 = tell players on enter/exit
    "Zones": [
        {
            "Name": "CENTRAL_WARZONE",
            "Type": "POLYGON",          // shape
            "ZoneType": "WARZONE",      // behavior (note: "WARZONE", not "WAR")
            "Points": [                 // 4 corners around the edge
                [4500.0, 0.0, 4500.0],
                [10500.0, 0.0, 4500.0],
                [10500.0, 0.0, 6500.0],
                [4500.0, 0.0, 6500.0]
            ],
            "Radius": 0,                // 0 for polygons
            "Color": -1006632961        // map color (signed ARGB integer)
        },
        {
            "Name": "EAST_SAFEZONE",
            "Type": "CIRCLE",           // circular zone
            "ZoneType": "PVE",          // safe
            "Points": [
                [3000.0, 0.0, 5500.0]   // single point = circle center
            ],
            "Radius": 500.0,            // 500 m radius
            "Color": -1023410127
        }
    ]
}
```

---

## Quick troubleshooting

| Symptom | Likely cause |
|---------|--------------|
| The whole file "does nothing" / reverts | Invalid JSON (missing comma, bracket, or a leftover `//` comment). Restore your backup and re-edit carefully. See [[Editing Configs]]. |
| PvP still blocked inside your war zone | In `dme_warzones.json` the zone `type` is neither `"WAR"` nor `"WARZONE"` (anything else = no rule), the two players are the same (non-bandit) faction, one of them is NEUTRAL, or one of them is not actually inside the polygon/circle. |
| Objects float or sink into the ground | The **Y** (height) value is wrong for that spot — set it to the real ground height. |
| A safe zone doesn't override the war zone where they overlap | Give the PVE zone a **higher `priority`** number. |
| Changes didn't take effect | You didn't restart or hot-reload. See [[Editing Configs]]. |
| Zone ownership reset unexpectedly | Ownership lives in `POIState.json`, not here — do not edit it by hand. See [[Zone Capture]]. |

**Related:** [[Zone Capture]], [[Editing Configs]], [[Config Reference]]
