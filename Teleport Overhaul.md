# Teleport Overhaul

**DME_Teleport_Overhaul** is a standalone teleport mod (separate PBO, not part of DME_War) with two independent teleport systems plus supporting configs:

1. **F2 teleport menu** — a GUI opened with the **F2** key, showing destination cards with pictures, costs, and per-player cooldowns. Server-authoritative over CF RPC, with optional economy (Hardline reputation or item currency), optional Expansion-Quest gating, prohibited-zone checks, portal particles/sounds, a full-screen loading screen and an optional temporary player-name marker at the departure position.
2. **World teleports** — physical interaction points: the server spawns a configured object in the world, the player holds the interact key (~3 s) on it and is teleported, optionally consuming/damaging a required item in hands.

Both systems share the loading screen, the surface-safety logic and the preload config. **Prohibited zones apply to the F2 menu teleports only**, not to world teleports.

> ⚠️ **Same filename, different mod!** There are **two** `teleport_config.json` files on a DME server:
>
> | Path | Mod | Schema |
> |------|-----|--------|
> | `$profile:DeadmansEcho/War/teleport_config.json` | **DME_War** fast-travel feature | Top-level list `Teleports`, coordinates as **text** (`"x, y, z"`) — documented in [[Config UI and Notifications]] |
> | `$profile:DeadmansEcho/TeleportOverhaul/teleport_config.json` | **DME_Teleport_Overhaul** (this page) | Top-level list `TeleportEntries`, coordinates as **arrays** (`[x, y, z]`) |
>
> They are unrelated — same name, different folder, different mod, different fields. Editing the wrong one does nothing (or breaks the other mod's teleports). Always check the **folder** before editing.

---

## Files at a glance

All files live in `$profile:DeadmansEcho/TeleportOverhaul/` and are **auto-created with example data on first server start**. Existing files are version-checked and migrated (missing fields backfilled, file re-saved) on every start.

| File | System | Loader (source) |
|------|--------|-----------------|
| `teleport_menu_config.json` | F2 menu destinations + economy | `DME_TeleportConfigLoader` (`scripts/3_game/dme_teleport_config.c`) |
| `teleport_config.json` | World teleport points | `DME_OverhaulJsonConfigManager` (`scripts/4_world/jsonconfigmanager.c`) |
| `teleport_preload_config.json` | Client object preloading before teleport | `DME_OverhaulJsonConfigManager` |
| `ProhibitedZones.json` | No-teleport zones (F2 menu only) | `DME_ProhibitedZonesConfigLoader` (`scripts/3_game/dme_teleport_prohibited_zones.c`) |
| `Logs/teleport.log` | World-teleport usage log (who, from, to) | written by the interact action |

**Reload behavior:** all configs are read **once during server start** (`MissionServer` constructor / `OnInit`). There is no hot-reload — restart the server after editing. Config migrations write the file back automatically, so a freshly started server always leaves a complete, current-version file behind.

---

## 1. `teleport_menu_config.json` — F2 menu

Class: `DME_TeleportConfig`. Current `Version`: **5**.

| Field | Type | Meaning |
|-------|------|---------|
| `Version` | int | Migration marker, managed by the mod — leave it alone. |
| `RepMode` | int | **Legacy** field from pre-v4 configs. Only used once during migration (`0` → `EconomyMode 1`, `1` → `EconomyMode 2`). Ignored afterwards. |
| `EconomyMode` | int 0–3 | How `Cost` is interpreted (table below). |
| `CurrencyClassName` | string | Item classname used as currency when `EconomyMode = 3` (e.g. `ExpansionBanknoteHryvnia`). Empty otherwise. |
| `CurrencyDisplayName` | string | GUI label for the player balance. Plain text or a `#STR_...` stringtable key (default `#STR_DME_TELEPORT_BALANCE`). |
| `Destinations` | array | Destination cards shown in the menu (below). |

### EconomyMode

| Value | Mode | Behavior |
|-------|------|----------|
| `0` | Free | `Cost` is ignored for the payment check. |
| `1` | Hardline minimum reputation | Player needs `Cost` reputation, **nothing is deducted**. Requires Expansion Hardline. |
| `2` | Hardline reputation cost | `Cost` reputation is **deducted** on successful teleport. Requires Expansion Hardline. |
| `3` | Item currency | Player inventory is searched **recursively** for `CurrencyClassName` (`IsKindOf` match); quantity-bearing items count their quantity, others count as 1. The amount is deducted (items deleted / quantity reduced). |

If the server starts **without** Hardline and finds `EconomyMode` 1 or 2, the loader resets it to `0` and logs a hint — the mod never hard-depends on Hardline.

### Destinations[]

| Field | Type | Meaning |
|-------|------|---------|
| `TeleportName` | string | Unique name, shown on the card and used as cooldown key. |
| `TeleportPos` | [x, y, z] | Target position. `y = 0` snaps to surface height; the final position also gets surface-safety correction (lifted to ground + 0.35 m if below). |
| `Cost` | int | Price in the active economy (see `EconomyMode`). |
| `CooldownSec` | int | Per-player, per-destination cooldown in seconds. Held **in memory** (keyed by Steam UID) — resets on server restart. |
| `Picture` | int 0–12 | Card thumbnail index (table below). |
| `Marker` | 0/1 | `1` = after the teleport, a temporary marker with the player's name appears at the **departure** position — lifetime 5 minutes, only rendered for players within 10 m. `0` = off. |
| `Expansion_Quest_Enable` | 0/1 | `1` = destination requires a completed Expansion quest. Only active when Expansion Quests is loaded (`#ifdef EXPANSIONMODQUESTS`); otherwise silently passes. |
| `Expansion_Quest_ID` | int | Quest ID the player must have completed. `-1` = disabled. |

**Picture IDs:** `0` none · `1` airport · `2` airport2 · `3` baloon · `4` city · `5` fishing · `6` forest · `7` forest2 · `8` galaxy · `9` landhouse · `10` landside · `11` mountains · `12` tisy (textures in `DME_Teleport_Overhaul/gui/assets/`).

### Server-side checks (in order)

Every travel click is validated on the server (`DME_TeleportManager.RPC_TravelRequest`): request throttle (500 ms per player) → alive / not unconscious / not restrained / not in a vehicle → destination exists → **prohibited zone** check on the player's position *and* the destination → quest requirement → cooldown → affordability → payment. Only then the teleport is scheduled: source portal particle + sound immediately, teleport + 12 s loading screen after 7 s, arrival portal effect 2 s before the loading screen ends.

---

## 2. `teleport_config.json` — world teleports

Class: `DME_OverhaulTeleportConfig`, list `TeleportEntries`. On server start, each entry with `EnableTeleport: 1` spawns its `ObjectType` at `ObjectCoordinates` **plus** an invisible interaction object (`DME_Teleport_OverhaulPoint`) at the same spot. Players hold the continuous interact action (~3 s) on it to teleport.

| Field | Type | Meaning |
|-------|------|---------|
| `EnableTeleport` | 0/1 | `0` = entry is skipped, nothing spawns. |
| `TeleportName` | string | Unique name — cooldown/active-time key and the link key into `teleport_preload_config.json`. |
| `ObjectType` | string | Class of the **visible** object to spawn (e.g. `Land_Door_germa_1`). |
| `ObjectCoordinates` | [x, y, z] | World position of the object. The action matches a used object to its entry by distance (< 3 m), so keep entries at least a few meters apart. |
| `ObjectOrientation` | [yaw, pitch, roll] | Rotation of the visible object. |
| `TeleportPosition` | [x, y, z] | Destination. A random ±1 m X/Z offset is added per use. |
| `CheckRadius` | float | Max distance between player and object for the teleport to fire. |
| `RequiredItem` | string | Exact item classname that must be **in the player's hands** (`GetType()` match, no inheritance). Empty = no item needed. |
| `RequiredItemDamagePercent` | float | Damage applied to the held item per use, as % of max health (`100` = one use destroys it, `25` = ~4 uses, `0` = no damage). Already-ruined items are not damaged further. |
| `TeleportActiveTimeSeconds` | int | After a successful item-paid activation the teleport stays "open" for this many seconds — during the window **anyone** can use it without the item. `0` = item required every use. |
| `TeleportCooldownSeconds` | int | Cooldown in seconds — **global per teleport, not per player** (in-memory, resets on restart). `0` = none. |
| `MissingItemMessage` | string | Status message shown when the required item is missing. |
| `UseSurfaceSafety` | 0/1 | `1` = destination is lifted to ground + 0.35 m if below the surface, plus a position recheck 1.2 s after arrival. |
| `PreloadObjectTypes` | string array | Filled **at runtime** from `teleport_preload_config.json` (global + per-name merge) — values written here in the file are overwritten on load, so maintain preloads in the preload config instead. |

Every use is logged to `Logs/teleport.log` (player name, Steam ID, source object, destination).

---

## 3. `teleport_preload_config.json` — client preloading

Class: `DME_OverhaulTeleportPreloadConfig`. Before the teleport fires, the client receives this object-type list and calls `PreloadObject` on it, so heavy structures (e.g. underground bunkers) are streamed in before the player arrives — this is the main defense against falling through unloaded geometry.

| Field | Type | Meaning |
|-------|------|---------|
| `VersionID` | int | Migration marker (currently `1`). |
| `GlobalPreloadObjectTypes` | string array | Preloaded for **every** teleport — world teleports *and* F2 menu teleports. If the list is empty on load, the shipped underground-bunker defaults are re-inserted. |
| `TeleportPreloads` | array | Per-teleport additions: |
| — `TeleportName` | string | Must match a `TeleportName` in `teleport_config.json` (**world teleports only** — F2 menu teleports use just the global list). |
| — `PreloadObjectTypes` | string array | Extra types merged (duplicates removed) with the global list for that teleport. |

---

## 4. `ProhibitedZones.json` — no-teleport zones

Class: `DME_ProhibitedZonesConfig`. Checked server-side for **F2 menu teleports only**, against both the player's current position and the destination. World teleports ignore these zones. Height is ignored — all checks are 2D (X/Z).

| Field | Type | Meaning |
|-------|------|---------|
| `VersionID` | int | Migration marker (currently `1`). |
| `ProhibitedTeleportZones` | array | Zone list: |
| — `POI` | [x, y, z] | Center of a **radius zone**. |
| — `Radius` | float | Radius in meters around `POI`. `0` (with polygon disabled) = zone inactive. Negative values are reset to 0 on load. |
| — `WarningMessage` | string | Message shown to the player. Plain text or `#STR_...` key (defaults: `#STR_DME_TELEPORT_WARNING_ZONE` / `..._DESTINATION`). |
| — `PolygonZoneEnable` | 0/1 | `1` = use `PolygonVectors` instead of `POI`+`Radius`. Auto-disabled on load if fewer than 3 points are defined. |
| — `PolygonVectors` | array of [x, y, z] | Polygon corner points (≥ 3, order matters — point-in-polygon test). |

> **Gotcha:** if the zone list is **empty**, the loader re-inserts the two shipped example zones on every start (`EnsureExampleZones`). You cannot run with zero zones — if you want no restrictions in practice, keep one dummy zone with `Radius: 0` and `PolygonZoneEnable: 0` far off-map instead of emptying the list.

---

## Admin notes

- **No permission gating.** The F2 menu is available to **every alive player** — the key is hardcoded (`KC_F2` in `scripts/5_mission/missiongameplay.c`) and only suppressed while another menu is open. Access control is purely economic (`Cost`, `EconomyMode`) and/or quest-based (`Expansion_Quest_*`). If you need the menu admin-only or on another key, that requires a code change, not a config change.
- **Cooldowns are volatile.** Both cooldown systems (menu: per player+destination; world: global per teleport) live in memory only — every restart clears them.
- **Dependencies:** CF (`JM_CF_Scripts`) is required (RPC transport). Expansion Hardline is optional (EconomyMode 1/2), Expansion Quests is optional (quest gating). Without them the respective features are compiled out via `#ifdef`.
- **Loading screen images** (`data/dme1.edds`–`dme3.edds`, random pick per teleport) are baked into the PBO — replacing them means repacking the mod. See `LOADING_SCREEN_CUSTOMIZATION_EN.md` in the mod repository (also available in DE/FR/ES/RU/PL/CZ/PT/JA/ZH).
- **Logs:** world-teleport usage in `$profile:DeadmansEcho/TeleportOverhaul/Logs/teleport.log`; config load/migration messages in the server script log (prefixes `[DME_Teleport_Menu]` and `[DME_Teleport_Overhaul]`).

---

**Related:** [[Home]] · [[Config Reference]] · [[Config UI and Notifications]] · [[Editing Configs]]
