# Config: Sub-Mods

This page documents the **editable settings files** of the three DME-WAR side-mods that keep their own config (separate from the main War configs in [[Config Reference]]):

| Sub-mod | File | Wiki page |
|---------|------|-----------|
| Secure Container | `$profile:DME_Secure_Container/Settings.json` | [[Secure Container]] |
| Startscreen | `$profile:DeadmansEcho/StartScreen/config.json` | [[Startscreen]] |
| Virtual Storage | `$profile:DME_Virtual_Storage/Settings.json` | [[Virtual Storage]] |

**How to read this page** — for every field you get: what it does (plain text), the type, the default, the allowed values, an example, and a "if you want X → do Y" recipe.

### Before you touch anything

- `$profile:` is your **server profile folder** — the folder you pass to the server with the `-profiles=` launch parameter. See [[Server Setup]].
- All three files are **created automatically** with the defaults below the first time the server starts. You do not have to create them by hand — start the server once, then edit the file that appears.
- **Always stop the server, back up the file, edit, then restart.** Full steps: [[Editing Configs]].
- These files are **server-only**. Do not put them in the client mod folder.
- **JSON has no comments.** The `//` notes in the example blocks on this page are for *you*, not for the game. DayZ's config reader will refuse a file that contains `//`. Copy the values, never the comment lines.

---

## 1. Secure Container — `Settings.json`

**Purpose:** controls the personal secure container each player gets (which case they start with, how long it lives, and what items are allowed inside it). Full feature overview: [[Secure Container]].

**Location:** `$profile:DME_Secure_Container/Settings.json`
**Loaded:** server start (dedicated server only). If the file is missing, the defaults are written out for you.
**Class in code:** `DME_SecureSettings` (`DME_Secure_Container/Scripts/3_Game/DME_SecureSettings.c`)

### Fields

| Field | Type | Default | Values / range | Example | What it does |
|-------|------|---------|----------------|---------|--------------|
| `FileUpdateEnable` | int (0/1) | `1` | `0` or `1` | `1` | Carried over from the original A6 base (same meaning as there). It does **not** control the player `.dat` persistence — that always runs. Today its only effect is to allow the one-time `ItemListMode` self-correction described below: at `1` the mod may fix the inverted mode, at `0` it never rewrites `Settings.json`. Leave it at `1` unless you want the file left strictly untouched. |
| `StarterContainerType` | string | `"DME_SecureContainer_Alpha"` | any DME secure-container class name, or `""` | `"DME_SecureContainer_Gamma"` | The container a brand-new player is given. Must be one of the mod's case classes (see values table below). Empty string `""` = players get no starter container. |
| `Lifetime` | int (seconds) | `604800` | `0`+ (seconds) | `1209600` | How long the container's despawn timer is refreshed to. `604800` = 7 days. Higher = the container survives longer if it ever ends up on the ground. |
| `ItemListMode` | int | `1` | `1` = blacklist, `2` = whitelist, anything else (incl. `0` or a missing key) = **no filter** | `1` | Decides how `ItemList` is read. `1` (blacklist, the A6 default) = the listed types are the only ones **blocked**. `2` (whitelist) = **only** the listed types may go in. Any other value lets everything in, so a typo can never make the container unusable. |
| `ItemList` | list of strings | `["Clothing", "Weapon_Base"]` | any item class or base class names | `["Clothing", "Weapon_Base", "Ammunition_Base"]` | The item types the blacklist/whitelist applies to. Base classes (like `Weapon_Base`) match every item that inherits from them. With the default `ItemListMode` `1`, this list means "clothes and guns are the only things you may **not** store". |

> **One-time self-correction.** An early DME build shipped `ItemListMode` `2` (whitelist) together with A6's *blacklist* entries `["Clothing", "Weapon_Base"]`, which inverted the meaning — nothing but clothes and guns fit in the 2×2 starter case. On load the mod detects exactly that fingerprint (mode `2` + exactly those two entries + `FileUpdateEnable` `1`), resets the mode to `1` and re-saves, with a warning in the log. A deliberately configured whitelist with any other content is left alone.

**Values for `StarterContainerType`** (from [[Secure Container]]): `DME_SecureContainer_Alpha` (2×2), `DME_SecureContainer_Beta` (3×2), `DME_SecureContainer_Epsilon` (4×2), `DME_SecureContainer_Gamma` (4×3), `DME_SecureContainer_Kappa` (4×4). The `Military` / `Special` variants only exist when the TerjeRadiation mod is installed.

### If you want… → do this

| Goal | Change |
|------|--------|
| New players start with a bigger case | Set `StarterContainerType` to a larger class, e.g. `"DME_SecureContainer_Kappa"` |
| New players get **no** free container | Set `StarterContainerType` to `""` |
| Allow *everything except* a few types (the default) | Keep `ItemListMode` at `1` and list the types to block in `ItemList` |
| Also block ammo | Keep `ItemListMode` at `1`, add the ammo base to `ItemList`: `["Clothing", "Weapon_Base", "Ammunition_Base"]` |
| Allow **only** clothes, guns and ammo | Set `ItemListMode` to `2` and put exactly those types in `ItemList` |
| Allow anything at all | Set `ItemListMode` to `0` |
| Make the container last 14 days | Set `Lifetime` to `1209600` (14 × 86400) |

### Complete example (`Settings.json`)

```jsonc
{
    "FileUpdateEnable": 1,                        // A6 flag; 0 = never rewrite this file
    "StarterContainerType": "DME_SecureContainer_Alpha",  // starter case for new players ("" = none)
    "Lifetime": 604800,                          // container lifetime refresh in seconds (7 days)
    "ItemListMode": 1,                           // 1 = blacklist, 2 = whitelist, else = no filter
    "ItemList": [                                // types the mode above applies to
        "Clothing",
        "Weapon_Base"
    ]
}
```

---

## 2. Startscreen — `config.json`

**Purpose:** turns the login/respawn pages on or off (rules, name, face, faction, loadout, map, overview) and controls how the player is protected while the start screen is open. Full flow overview: [[Startscreen]].

**Location:** `$profile:DeadmansEcho/StartScreen/config.json`
**Legacy location:** `$profile:DME_Startscreen/config.json` — if only this old file exists it is read once and **migrated** to the new path automatically. Edit the new path from then on.
**Loaded:** server start. If missing, defaults are written out for you.
**Class in code:** `PsyernsStartScreenConfig` (`DME_Startscreen/Scripts/4_World/PsyernsStartScreenConfig.c`)

> In this file the on/off fields are real JSON booleans — they appear as `true` / `false` in the generated file (the reader also accepts `1` / `0`).

### 2a. "While the screen is open" protection (`OnActive…`)

These protect the player from dying or being griefed during character selection. All are `bool`.

| Field | Type | Default | Values | Example | What it does |
|-------|------|---------|--------|---------|--------------|
| `OnActiveGodMode` | bool | `false` | `true`/`false` | `true` | Full god mode while the screen is open. Broadest protection; usually the other flags below are enough. |
| `OnActiveIndestructible` | bool | `true` | `true`/`false` | `true` | Player entity cannot be destroyed. |
| `OnActiveIgnoreDamage` | bool | `true` | `true`/`false` | `true` | Incoming damage is ignored. |
| `OnActiveInvisible` | bool | `true` | `true`/`false` | `true` | Player is invisible to others while selecting. |
| `OnActiveNoClip` | bool | `true` | `true`/`false` | `true` | Player has no physical collision. |
| `OnActiveNoTargeting` | bool | `true` | `true`/`false` | `true` | AI will not target the player. |
| `OnActiveFreeze` | bool | `true` | `true`/`false` | `true` | Player is frozen in place. |
| `OnActiveNoSim` | bool | `true` | `true`/`false` | `true` | Player simulation is disabled (no physics stepping). |
| `OnActiveNoHeatComf` | bool | `true` | `true`/`false` | `true` | Heat-comfort (temperature) drain is paused. |
| `OnActiveSafePos` | bool | `true` | `true`/`false` | `true` | Teleports the player to `TeleportSafePos` while the screen is open. |
| `TeleportSafePos` | string | `"7500 500 7500"` | `"x y z"` coords | `"7500 500 7500"` | The safe spot used when `OnActiveSafePos` is on. High Y (500) keeps the player above the map. |

### 2b. Page toggles & options

| Field | Type | Default | Values / range | Example | What it does |
|-------|------|---------|----------------|---------|--------------|
| `RulesPageEnabled` | bool | `true` | `true`/`false` | `true` | Show the server-rules page. |
| `RulesShowAlways` | bool | `false` | `true`/`false` | `false` | `true` = show rules on every respawn; `false` = only the first time. |
| `RulesScroll` | bool | `true` | `true`/`false` | `true` | Require the player to scroll through the rules text. |
| `RulesTimeout` | float (seconds) | `5` | `0`+ | `10` | Rules-page timeout/countdown in seconds. |
| `NamePageEnabled` | bool | `true` | `true`/`false` | `true` | Show the name-entry page. |
| `DisplayPlayerNamesMode` | int | `0` | `-1`,`0`,`1`,`2`,`3` | `0` | When a player's character name shows on look: `0` = always, `1` = only when the target is dead/unconscious, `2` = only when the target's face is visible (no mask), `3` = only when dead **and** face visible. Any value below `0` (e.g. `-1`) = never show. |
| `NameLengthMin` | int | `3` | `1`+ | `3` | Minimum characters for a character name. |
| `NameLengthMax` | int | `16` | ≥ min | `16` | Maximum characters for a character name. |
| `LastNameEnabled` | bool | `false` | `true`/`false` | `false` | Second (last) name field. **Force-disabled:** the mod resets this to `false` on every load for single-name characters, so setting `true` has no lasting effect. |
| `UniqNameChecks` | bool | `true` | `true`/`false` | `true` | `true` = forbid duplicate character names across players. |
| `FacePageEnabled` | bool | `true` | `true`/`false` | `true` | Show the character/face selection page. |
| `FactionPageEnabled` | bool | `true` | `true`/`false` | `true` | Show the EAST / WEST / NEUTRAL faction page (the DME addition — see [[Faction System]]). |
| `FactionShowOnRespawn` | bool | `true` | `true`/`false` | `true` | `true` = re-show the faction page on every respawn, not just the first spawn. |
| `LoadoutPageEnabled` | bool | `true` | `true`/`false` | `true` | Show the loadout-selection page. |
| `MapPageEnabled` | bool | `true` | `true`/`false` | `true` | Show the map spawn-point page. |
| `MapPageAttempts` | int | `8` | `1`+ | `8` | How many times the server tries to find a valid spawn placement on the map page. |
| `OverviewPageEnabled` | bool | `true` | `true`/`false` | `true` | Show the final overview/summary page. |
| `OverviewPageDel` | bool | `true` | `true`/`false` | `true` | Offer the "delete character" option on the overview page. |

### If you want… → do this

| Goal | Change |
|------|--------|
| Skip the rules page entirely | `"RulesPageEnabled": false` |
| Show rules after every death, not just once | `"RulesShowAlways": true` |
| Let players pick their faction only once (first spawn) | `"FactionShowOnRespawn": false` |
| Allow longer names (up to 24) | `"NameLengthMax": 24` |
| Only reveal a player's name when they are dead | `"DisplayPlayerNamesMode": 1` |
| Never show character names on look | `"DisplayPlayerNamesMode": -1` |
| Stop players deleting their character from the overview | `"OverviewPageDel": false` |
| Remove player protection while selecting (not recommended) | Set the relevant `OnActive…` flags to `false` |

### Complete example (`config.json`)

```jsonc
{
    // --- protection while the start screen is open ---
    "OnActiveGodMode": false,           // full god mode (off by default)
    "OnActiveIndestructible": true,     // cannot be destroyed
    "OnActiveIgnoreDamage": true,       // ignore incoming damage
    "OnActiveInvisible": true,          // invisible to others
    "OnActiveNoClip": true,             // no collision
    "OnActiveNoTargeting": true,        // AI ignores the player
    "OnActiveFreeze": true,             // frozen in place
    "OnActiveNoSim": true,              // simulation paused
    "OnActiveNoHeatComf": true,         // no temperature drain
    "OnActiveSafePos": true,            // teleport to safe spot below
    "TeleportSafePos": "7500 500 7500", // "x y z" safe position

    // --- pages ---
    "RulesPageEnabled": true,           // rules page on
    "RulesShowAlways": false,           // false = first spawn only
    "RulesScroll": true,                // must scroll the rules
    "RulesTimeout": 5,                  // rules timeout in seconds
    "NamePageEnabled": true,            // name entry on
    "DisplayPlayerNamesMode": 0,        // 0=always 1=dead 2=face 3=dead+face  (-1=never)
    "NameLengthMin": 3,                 // min name length
    "NameLengthMax": 16,                // max name length
    "LastNameEnabled": false,           // force-disabled by the mod
    "UniqNameChecks": true,             // forbid duplicate names
    "FacePageEnabled": true,            // face selection on
    "FactionPageEnabled": true,         // EAST/WEST/NEUTRAL page on
    "FactionShowOnRespawn": true,       // ask faction on every respawn
    "LoadoutPageEnabled": true,         // loadout page on
    "MapPageEnabled": true,             // map spawn page on
    "MapPageAttempts": 8,               // spawn placement tries
    "OverviewPageEnabled": true,        // summary page on
    "OverviewPageDel": true             // allow character delete
}
```

---

## 3. Virtual Storage — `Settings.json`

**Purpose:** tunes the server-side container virtualization (which world containers get emptied to disk while closed, how fast they restore, and the safety limits). Full overview: [[Virtual Storage]].

**Location:** `$profile:DME_Virtual_Storage/Settings.json`
**Loaded:** server start (dedicated server only). If missing, defaults are written out for you. Every value is **validated and clamped** on load, so a typo can only make a value safe, never break the server.
**Class in code:** `DMEVS_Settings` (`DME_Virtual_Storage/Scripts/3_Game/DMEVS_Settings.c`)

> The on/off fields here are **integers** (`0` / `1`), not `true`/`false`. Anything that is not exactly `1` counts as "off" for the toggles.

### Fields

| Field | Type | Default | Values / range (after clamp) | Example | What it does |
|-------|------|---------|------------------------------|---------|--------------|
| `Version` | int | `1` | `1`+ | `1` | Config format version. Do not lower it. Leave at `1`. |
| `Enabled` | int (0/1) | `1` | `0` or `1` | `1` | Master switch. `1` = virtualization on, `0` = off (containers stay fully physical). |
| `AutoCloseMinutes` | int (minutes) | `10` | `0`+ | `10` | Minutes an *openable* container may sit open before it auto-closes (and then can virtualize). `0` = never auto-close. |
| `IdleVirtualizeMinutes` | int (minutes) | `15` | `0`+ | `15` | Minutes a closed container waits, untouched, before it is written to disk. `0` = **off** — the idle sweep is skipped entirely and containers are never idle-virtualized. |
| `ColdVirtualizeEnabled` | int (0/1) | `0` | `0` or `1` | `0` | Opt-in extra pass that virtualizes containers that were never touched this session. `0` keeps existing servers unchanged. |
| `ColdVirtualizeMinutes` | int (minutes) | `30` | `0`+ | `30` | Idle grace time for the cold pass above. Only used when `ColdVirtualizeEnabled` is `1`. |
| `RestoreRootNodesPerTick` | int | `10` | `0`+ | `10` | How many top-level item subtrees are spawned back per restore step. Higher = faster open but a bigger hitch. `0` = restore everything at once (synchronous). |
| `RestorePumpIntervalMs` | int (ms) | `250` | `50`+ (min 50) | `250` | Milliseconds between restore steps. Lower = faster restore, more load. |
| `VirtualizePerTick` | int | `2` | `0`+ | `2` | How many containers may be virtualized per scheduler tick. |
| `SchedulerTickSeconds` | int (seconds) | `10` | `1`+ (min 1) | `10` | How often the background scheduler runs. |
| `ResyncDebounceSeconds` | int (seconds) | `5` | `0`+ | `5` | Wait time to batch rapid open/close before re-saving. |
| `MaxItemsPerContainer` | int | `512` | `1`–`512` (hard cap 512) | `512` | Safety cap on items captured per container. You may lower it; it can never go above 512. |
| `MaxRecursionDepth` | int | `8` | `1`–`8` (hard cap 8) | `8` | Safety cap on nested-container depth. You may lower it; it can never go above 8. |
| `UseNativeStoreStream` | int (0/1) | `1` | `0` or `1` | `1` | `1` = also preserve each item's native mod data (Terje/Expansion/CF) through the round-trip. Leave at `1` unless told otherwise. |
| `OnContainerDestroyed` | string | `"drop"` | `"drop"` or `"delete"` | `"drop"` | What happens to stored items if the container entity is destroyed: `"drop"` = spill them into the world, `"delete"` = discard them. Any other text is forced to `"drop"`. |
| `VirtualizedLifetimeSeconds` | int (seconds) | `3888000` | `0`+ | `3888000` | Lifetime a `.dat`-stored container is treated as having. `3888000` = 45 days. `0` = no lifetime tracking. |
| `DebugLog` | int (0/1) | `0` | `0` or `1` | `0` | `1` = verbose logging to the server `.RPT`. Turn on only while diagnosing. |
| `RunSelfTestOnStart` | int (0/1) | `0` | `0` or `1` | `0` | `1` = run the built-in self-test once at boot (for testing installs). |
| `RunMaterializeAllOnStart` | int (0/1) | `0` | `0` or `1` | `0` | One-shot uninstall helper: set to `1` and reboot to force every stored container back into the world. It auto-resets to `0` afterwards. |
| `ContainerWhitelist` | list of strings | see below | container base-class names | `["Barrel_ColorBase", "SeaChest"]` | Which world containers are eligible (matched by class inheritance). An entry whose class does not exist on the server is simply ignored. |
| `ItemBlacklist` | list of strings | `["Container_Base", "ExpansionEntityStoragePlaceholder"]` | item base-class names | see below | Item subtrees that must **stay physical** (never virtualized), e.g. nested containers. |
| `SlotBlacklist` | list of strings | `[]` | attachment slot names | `["Att_Flashlight"]` | **Extra** attachment slots to keep physical. The lock slots (`Att_CombinationLock`, `CodeLock`) are hard-coded as never-virtualized and do **not** need an entry here — see [[Troubleshooting]]. |

**`ContainerWhitelist` default:** `Barrel_ColorBase`, `SeaChest`, `WoodenCrate`, `A6_Openable_Base`, `A6_Openable_Placeable_Base`, `Psyern_Object_metal_shelf_1`, `Psyern_Object_metal_shelf_2`, `Psyern_Object_metal_shelf_3`. See the whitelist table in [[Virtual Storage]] for what each covers.

### If you want… → do this

| Goal | Change |
|------|--------|
| Turn the whole system off | `"Enabled": 0` |
| Virtualize closed containers sooner | Lower `IdleVirtualizeMinutes`, e.g. `5` |
| Make opening a full container smoother (less hitch) | Lower `RestoreRootNodesPerTick` (e.g. `5`) and/or raise `RestorePumpIntervalMs` |
| Open containers faster (accept a bigger hitch) | Raise `RestoreRootNodesPerTick` or lower `RestorePumpIntervalMs` |
| Support a new furniture mod's storage | Add its container base class to `ContainerWhitelist` |
| Discard items when a stored container is destroyed | `"OnContainerDestroyed": "delete"` |
| Diagnose a problem | `"DebugLog": 1`, restart, read the `.RPT` |
| Cleanly uninstall (get all items back into the world) | `"RunMaterializeAllOnStart": 1`, reboot once (it self-resets) |

### Complete example (`Settings.json`)

```jsonc
{
    "Version": 1,                        // config version, leave at 1
    "Enabled": 1,                        // 1 = on, 0 = off
    "AutoCloseMinutes": 10,              // auto-close an open container after N min (0 = never)
    "IdleVirtualizeMinutes": 15,         // closed + idle this long -> write to disk (0 = off)
    "ColdVirtualizeEnabled": 0,          // opt-in cold pass (0 = off)
    "ColdVirtualizeMinutes": 30,         // idle grace for the cold pass
    "RestoreRootNodesPerTick": 10,       // subtrees spawned per restore step (0 = all at once)
    "RestorePumpIntervalMs": 250,        // ms between restore steps (min 50)
    "VirtualizePerTick": 2,              // containers virtualized per tick
    "SchedulerTickSeconds": 10,          // scheduler interval in seconds (min 1)
    "ResyncDebounceSeconds": 5,          // batch rapid open/close before saving
    "MaxItemsPerContainer": 512,         // safety cap, max 512
    "MaxRecursionDepth": 8,              // nested-container depth cap, max 8
    "UseNativeStoreStream": 1,           // 1 = keep foreign-mod item data
    "OnContainerDestroyed": "drop",      // "drop" or "delete"
    "VirtualizedLifetimeSeconds": 3888000, // stored lifetime in seconds (45 days)
    "DebugLog": 0,                       // 1 = verbose .RPT logging
    "RunSelfTestOnStart": 0,             // 1 = run self-test at boot
    "RunMaterializeAllOnStart": 0,       // 1 = restore-all-and-reset (uninstall helper)
    "ContainerWhitelist": [              // eligible container base classes
        "Barrel_ColorBase",
        "SeaChest",
        "WoodenCrate",
        "A6_Openable_Base",
        "A6_Openable_Placeable_Base",
        "Psyern_Object_metal_shelf_1",
        "Psyern_Object_metal_shelf_2",
        "Psyern_Object_metal_shelf_3"
    ],
    "ItemBlacklist": [                   // subtrees that must stay physical
        "Container_Base",
        "ExpansionEntityStoragePlaceholder"
    ],
    "SlotBlacklist": []                  // extra slots to keep physical (lock slots are hard-coded)
}
```

---

**Related:** [[Editing Configs]], [[Config Reference]], [[Secure Container]], [[Virtual Storage]], [[Startscreen]], [[Server Setup]]
