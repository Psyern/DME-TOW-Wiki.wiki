# Config: Loot and Crates

This page explains the two files that control the **loot crates** that appear at captured zones (POIs):

| File | What it does |
|------|--------------|
| `Crates.json` | **When, where, and how often** crates spawn — plus which loot preset each zone type uses. |
| `LootPresets.json` | **What goes inside** the crates — named lists of items with counts and drop chances. |

Both files live in the same folder:

```
$profile:DeadmansEcho/War/Crates.json
$profile:DeadmansEcho/War/LootPresets.json
```

`$profile` is your server's profile folder (the `-profiles=` path). See [[Server Setup]] for where that is on disk. If either file is missing, the mod **creates it automatically** with default values on the next server start. A ready-made copy also ships with the mod under `DME_War/ExampleConfigs/` if you ever need to reset to a known-good starting point. Note that the shipped `Crates.json` carries **testing** values, not the defaults — `IntervalSeconds: 60`, `TickSeconds: 10`, `DespawnAfterSeconds: 600`. Raise them before using it on a live server.

> **Before editing anything:** make a backup, keep the JSON valid (no comments, no trailing commas), and restart the server so changes take effect. Full step-by-step in [[Editing Configs]].

---

## How the two files work together

This is the most important idea on the page. **`Crates.json` does not contain any items.** It only contains the *names* of loot lists. The actual items live in `LootPresets.json`. The two are linked by a name that must match **exactly** (it is case-sensitive).

The chain of events, in plain language:

1. A zone (POI) gets **captured** by EAST or WEST (see [[Zone Capture]]). Crates never spawn at neutral zones.
2. Every `TickSeconds`, the mod checks each owned zone. When a zone's timer is due, it spawns a crate.
3. The zone has a **type** (for example `MILITARY`). The mod looks up that type in the `Loot` block of `Crates.json`.
4. That gives it a **preset name** (for example `Loot_Military_Default`).
5. The mod finds that preset in `LootPresets.json` and rolls each item's `Chance` to decide what to place inside the crate.

```
Zone captured ──► Zone type "MILITARY"
                      │
   Crates.json  ──► Loot["MILITARY"] = "Loot_Military_Default"   (a NAME, not items)
                      │
 LootPresets.json ──► Presets["Loot_Military_Default"].Items      (the actual items)
                      │
                      ▼
              Crate filled with rolled loot
```

**Golden rule:** every preset name used in `Crates.json` must exist as a key in `LootPresets.json`. If it does not, the crate spawns **empty** and a warning is written to the server log (`Loot preset not found: <name>`).

---

## File 1: `Crates.json`

Controls the crate spawn schedule and points each zone type at a loot preset. Read once at startup (and on hot-reload). Crates only spawn at zones owned by a faction — capturing zones is what starts the timers.

### Field-by-field

| Field | What it does (plain language) | Type | Default | Range / valid values | Example |
|-------|-------------------------------|------|---------|----------------------|---------|
| `Enabled` | Master on/off switch for the whole crate system. `0` means no crates ever spawn (the service does not even start). | int | `1` | `1` = on, `0` = off | `1` |
| `IntervalSeconds` | How long to wait between crate spawns **at one zone**. After a zone is captured, the first crate is scheduled this many seconds later; after each spawn the next one is scheduled the same way. | int (seconds) | `21600` (6 h) | any positive number of seconds | `21600` |
| `TickSeconds` | How often the mod **checks** all zones to see if a crate is due (the heartbeat). This is **not** the spawn interval. Lower = faster reaction after a capture, slightly more CPU. | int (seconds) | `30` | `5` or higher. Values below `5` are automatically forced up to `30`. | `30` |
| `DespawnAfterSeconds` | How long a spawned crate stays in the world before it is deleted (whether looted or not). | int (seconds) | `14400` (4 h) | any positive number of seconds | `14400` |
| `MaxActiveCratesPerPOI` | The most crates allowed to exist **at the same zone at once**. While this many are already active, new spawns are skipped until some despawn. | int | `1` | `1` or higher | `1` |
| `CrateClassName` | The container object that spawns. Must be a valid DayZ (or mod) object class name. | string | `"WoodenCrate"` | any valid object class | `"WoodenCrate"` |
| `AdditionalCrates` | Extra containers spawned **alongside** the main one in the same drop, each nudged ~1.5 m apart. Leave empty for a single crate. | array of strings | `[]` (empty) | list of valid object classes | `["Barrel_Red", "Barrel_Blue"]` |
| `CrateYOffset` | Height above the ground (in meters) the crate spawns at. Prevents it sinking into or floating over the terrain. | float | `0.15` | small positive number (meters) | `0.15` |
| `CrateOffset` | A `[X, Y, Z]` nudge from the zone's center point. `X`/`Z` move it sideways; `Y` adds extra height. Must be exactly 3 numbers. | array of 3 floats | `[0.0, 0.0, 0.0]` | three numbers (meters) | `[0.0, 0.0, 0.0]` |
| `Loot` | The mapping block that links each **zone type** to a **preset name**. Explained in detail below. | object | 5 keys | see below | see below |

**Notes for beginners:**

- **`TickSeconds` vs `IntervalSeconds` — do not confuse them.** `TickSeconds` (~30 s) is how often the mod *looks*. `IntervalSeconds` (hours) is how long a single zone *waits between crates*. Setting `IntervalSeconds` low does not help if you are testing — but it is the correct knob for "crates more/less often."
- Counting active crates: **one spawn event can create several crate objects** (the main `CrateClassName` plus everything in `AdditionalCrates`). All of them count toward `MaxActiveCratesPerPOI`. So with 3 containers per drop and `MaxActiveCratesPerPOI: 1`, the mod spawns all 3 once, then waits until they despawn before the next drop.
- Floats like `CrateYOffset` may be saved back by the game with long decimals (e.g. `0.15000000596`). That is normal JSON float noise and is harmless.

### The `Loot` mapping block (important)

`Loot` connects a **zone type** to a **preset name**. The five keys are the zone types the mod recognizes:

| Key (zone type) | Meaning | Value = preset name to use |
|-----------------|---------|----------------------------|
| `MILITARY` | Military zones | `"Loot_Military_Default"` |
| `MEDICAL` | Medical zones | `"Loot_Medical_Default"` |
| `AMMO` | Ammo zones | `"Loot_Ammo_Default"` |
| `VEHICLE` | Vehicle zones | `"Loot_Vehicle_Default"` |
| `UTILITY` | Utility zones | `"Loot_Utility_Default"` |

- A zone's type comes from its definition in the zone config (see [[Zone Capture]]).
- **The value on the right is just a name.** It must match a preset key in `LootPresets.json` exactly (case-sensitive).
- **Fallback:** if a zone's type is not one of these five (for example the default type `GENERIC`), the mod uses the `MILITARY` preset. If you want `GENERIC`/other zones to drop something specific, point their type at the loot you want or set the zone's type to one of the five above.
- You may rename a preset (e.g. `"Loot_Military_Hardcore"`) as long as you change **both** files to agree.

### Common changes ("if you want X → do Y")

| If you want... | Change |
|----------------|--------|
| To turn crates off completely | `Enabled` → `0` |
| Crates to appear **more often** at each zone | Lower `IntervalSeconds` (e.g. `3600` = every hour) |
| Crates to appear **less often** | Raise `IntervalSeconds` |
| Faster reaction after a zone is captured (or testing) | Lower `TickSeconds` (minimum `5`) |
| Less server work from the crate check | Raise `TickSeconds` (e.g. `60`) |
| Crates to stay in the world longer | Raise `DespawnAfterSeconds` |
| Crates to clean up sooner | Lower `DespawnAfterSeconds` |
| Several crates to pile up at a zone | Raise `MaxActiveCratesPerPOI` |
| A different container (barrel, sea chest, etc.) | Change `CrateClassName` to that object class |
| Multiple containers per drop | Add classes to `AdditionalCrates`; use `[]` for just one |
| The crate not to sink into / float over the ground | Adjust `CrateYOffset` up or down slightly |
| The crate to spawn away from a wall / bad spot | Nudge `CrateOffset` `X` and `Z` |
| A zone type to drop different loot | Change that key's value in `Loot` to another preset name |

### Complete commented example — `Crates.json`

> ⚠️ **JSON does not allow comments.** The `//` notes below are for **learning only**. Copy the structure, then **delete every `//` comment** before you save, or the file will fail to load.

```jsonc
{
    "Enabled": 1,                     // 1 = crates on, 0 = off
    "IntervalSeconds": 21600,         // wait 6 hours between crates at each zone
    "TickSeconds": 30,                // check zones every 30 seconds (min 5)
    "DespawnAfterSeconds": 14400,     // delete crates after 4 hours
    "MaxActiveCratesPerPOI": 1,       // at most 1 crate alive per zone at a time
    "CrateClassName": "WoodenCrate",  // the container that spawns
    "AdditionalCrates": [             // extra containers in the same drop (empty = just one)
        "Barrel_Red",
        "Barrel_Blue"
    ],
    "CrateYOffset": 0.15,             // 15 cm above the ground
    "CrateOffset": [0.0, 0.0, 0.0],   // [X, Y, Z] nudge from the zone center
    "Loot": {                         // zone type  ->  preset name (must exist in LootPresets.json)
        "MILITARY": "Loot_Military_Default",
        "MEDICAL":  "Loot_Medical_Default",
        "AMMO":     "Loot_Ammo_Default",
        "VEHICLE":  "Loot_Vehicle_Default",
        "UTILITY":  "Loot_Utility_Default"
    }
}
```

---

## File 2: `LootPresets.json`

Holds the actual item lists. Each **preset** is a named bundle of items; each item has a class name, a count, and a spawn chance. Presets are referenced by name from `Crates.json` — and **only** from there. They are *not* used by the boss reward system: boss crates are filled from `Boss/LootRewards.json`, a different file with a different schema (see [[Config Boss]]).

### File structure

The file has one top-level key, `Presets`. Under it, **each key is a preset name** and its value is an object containing an `Items` list:

```
Presets
 └─ "Loot_Military_Default"        ← preset name (this is what Crates.json points at)
      └─ Items                     ← the list of things that can spawn
           ├─ { ClassName, Count, Chance }
           ├─ { ClassName, Count, Chance }
           └─ ...
```

### Item field-by-field

Every entry in an `Items` list has exactly these three fields:

| Field | What it does (plain language) | Type | Default | Range / valid values | Example |
|-------|-------------------------------|------|---------|----------------------|---------|
| `ClassName` | The item that can spawn inside the crate. Must be a valid class from vanilla DayZ or a loaded mod. An invalid name spawns nothing and logs a warning. | string | `""` | any valid item class | `"M4A1"` |
| `Count` | How many copies to place **if the chance succeeds**. Each copy is a separate item (e.g. `3` = three magazines, not one magazine of 3). | int | `1` | `1` or higher | `3` |
| `Chance` | The probability the item spawns at all. `1.0` = always, `0.5` = about half the time, `0.0` = effectively never. | float | `1.0` | `0.0` to `1.0` | `0.4` |

### How `Chance` and `Count` actually work

This trips up newcomers, so read carefully:

- **`Chance` is rolled once per item, not per copy.** The mod picks a random number between 0 and 1. If it is greater than `Chance`, the item is skipped entirely.
- **If the roll succeeds, all `Count` copies are placed together.** So `Count: 3, Chance: 0.8` means "80% of the time, place 3 of them; otherwise place none." You never get a partial amount.
- Chances are **independent per item** — a preset with 10 items rolls each one separately, so the total loot varies each spawn.
- **Crate space is limited.** If a crate fills up, remaining copies silently fail to place (a warning is logged). Do not stuff a preset with more than a `WoodenCrate` can physically hold.

### Common changes ("if you want X → do Y")

| If you want... | Change |
|----------------|--------|
| A brand-new loot table | Add a new key under `Presets` with its own `Items` list, then reference that name from `Crates.json` |
| To add or swap an item | Add / edit an entry's `ClassName` |
| More of an item per drop | Raise that item's `Count` |
| An item to be rarer | Lower its `Chance` (e.g. `0.1`) |
| An item to always appear | Set its `Chance` to `1.0` |
| An item to never appear (but keep it in the file) | Set its `Chance` to `0.0` |
| A whole zone type to drop little/nothing | Point that type (in `Crates.json`) at a preset with an empty `Items` list or very low chances |

### Complete commented example — `LootPresets.json`

> ⚠️ Same warning: **remove the `//` comments before saving.** They are only here to explain the fields.

```jsonc
{
    "Presets": {                                  // container for ALL presets

        "Loot_Military_Default": {                // <-- this name is used in Crates.json "Loot"
            "Items": [
                {"ClassName": "M4A1",             "Count": 1, "Chance": 0.40},  // 40% chance for 1 rifle
                {"ClassName": "AK74",             "Count": 1, "Chance": 0.40},
                {"ClassName": "Mag_STANAG_30Rnd", "Count": 3, "Chance": 0.80},  // 80% chance for 3 mags
                {"ClassName": "Mag_AK74_30Rnd",   "Count": 3, "Chance": 0.80},
                {"ClassName": "BallisticHelmet_Black", "Count": 1, "Chance": 0.50},
                {"ClassName": "PlateCarrierVest", "Count": 1, "Chance": 0.40},
                {"ClassName": "Ammo_556x45",      "Count": 2, "Chance": 0.90},
                {"ClassName": "Ammo_545x39",      "Count": 2, "Chance": 0.90},
                {"ClassName": "CombatKnife",      "Count": 1, "Chance": 0.60},
                {"ClassName": "NVGHeadstrap",     "Count": 1, "Chance": 0.20}   // rare 20% item
            ]
        },

        "Loot_Medical_Default": {
            "Items": [
                {"ClassName": "SalineBagIV",     "Count": 3, "Chance": 0.70},
                {"ClassName": "BloodBagFull",    "Count": 2, "Chance": 0.60},
                {"ClassName": "Morphine",        "Count": 3, "Chance": 0.70},
                {"ClassName": "Epinephrine",     "Count": 2, "Chance": 0.60},
                {"ClassName": "BandageDressing", "Count": 5, "Chance": 0.90},
                {"ClassName": "Defibrillator",   "Count": 1, "Chance": 0.30},
                {"ClassName": "Tetracycline",    "Count": 2, "Chance": 0.70}
            ]
        },

        "Loot_Ammo_Default": {
            "Items": [
                {"ClassName": "AmmoBox_556x45_20Rnd", "Count": 4, "Chance": 0.80},
                {"ClassName": "AmmoBox_545x39_20Rnd", "Count": 4, "Chance": 0.80},
                {"ClassName": "Mag_STANAG_30Rnd",     "Count": 3, "Chance": 0.70},
                {"ClassName": "Mag_AK74_30Rnd",       "Count": 3, "Chance": 0.70},
                {"ClassName": "Ammo_762x54",          "Count": 2, "Chance": 0.60},
                {"ClassName": "Ammo_9x39",            "Count": 2, "Chance": 0.50}
            ]
        },

        "Loot_Vehicle_Default": {
            "Items": [
                {"ClassName": "CarBattery",       "Count": 1, "Chance": 0.60},
                {"ClassName": "SparkPlug",        "Count": 2, "Chance": 0.70},
                {"ClassName": "CarRadiator",      "Count": 1, "Chance": 0.50},
                {"ClassName": "HeadlightH7",      "Count": 2, "Chance": 0.60},
                {"ClassName": "CanisterGasoline", "Count": 1, "Chance": 0.40},
                {"ClassName": "TireRepairKit",    "Count": 1, "Chance": 0.50}
            ]
        },

        "Loot_Utility_Default": {
            "Items": [
                {"ClassName": "DuctTape",          "Count": 3, "Chance": 0.80},
                {"ClassName": "Whetstone",         "Count": 2, "Chance": 0.60},
                {"ClassName": "WeaponCleaningKit", "Count": 1, "Chance": 0.50},
                {"ClassName": "Lockpick",          "Count": 2, "Chance": 0.60},
                {"ClassName": "Shovel",            "Count": 1, "Chance": 0.40},
                {"ClassName": "CableReel",         "Count": 1, "Chance": 0.50},
                {"ClassName": "Hacksaw",           "Count": 1, "Chance": 0.50}
            ]
        }
    }
}
```

---

## Editing safely

1. **Stop** (or plan to restart) the server — changes are read at startup.
2. **Back up** both files before you touch them.
3. Edit with a JSON-aware editor. Remove any `//` comments and check for a missing/extra comma.
4. Keep the two files in sync: every preset name in `Crates.json` must exist in `LootPresets.json`.
5. **Restart** and watch the server log — it reports the crate config and how many presets loaded, and warns if a preset name is missing.

Full workflow, validation tips, and how to recover from a broken file: [[Editing Configs]].

---

**Related:** [[Editing Configs]], [[Config Reference]], [[Config Boss]]
