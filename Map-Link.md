# Map-Link

`DME_Map-Link` (mod name **MapLink**) is a cross-server transfer and fast-travel mod for the **Deadmans Echo** hive, maintained by **Psyern**. Players travel between the hive's servers through in-world departure terminals; their character data is carried across via the **Psyerns Framework** API (`DME_Api`), and travel is paid for through a configurable ticket / currency economy. It is based on the GPL-licensed MapLink by DaemonForge, further developed by Deadmans Echo (respawn-server selection, per-destination item blacklist, 1.29 modernization, re-target from daemonforge's UFramework onto Psyerns_Framework).

---

## Dependency

- **Psyerns_Framework** (`requiredAddons[] = {"Psyerns_Framework"}`) — provides the REST API client (`DME_Api`), player database and currency system. It must load **before** MapLink. Configuration lives in the `MapLink` globals document of the API storage (JSON schema: `Schema/MapLink.json`); there is currently no settings panel — the shipped template `MapLink/data/mod-settings.html` is unused.

### Optional compatibility PBOs (`DME_Map-Link_com/`)

| PBO | Adds |
|-----|------|
| `MapLinkTerjeCompatibility` | carries Terje player records (medicine/skills) across transfers via the `PlayerDataStore` |
| `MapLinkDayZDogCompatibility` | DayZ-Dog `PlayerBase` hook so dog ownership survives a transfer |
| `MapLinkExpansionHeliTerminal` | makes the Expansion UH-1H usable as a flying departure terminal |

Each loads only alongside its target mod and is skipped otherwise.

---

## What It Does

Three core functions:

1. **Fast travel / transfer terminals.** Interacting with a **Hive Terminal** (or a configured departure point) opens the transfer menu, listing the destinations reachable from that terminal.
2. **Cross-server transfer with character migration.** On travel the player's data is carried to the destination server and the client is redirected to reconnect there, arriving at the destination's spawn point with spawn protection.
3. **Respawn-server selection.** On death/respawn the player can choose which hive server to respawn on (RespawnServer overrides, including an `ANYBLANK` catch-all).

Player data migrated via the `DME_Api` includes health zones, stats, modifiers, agents, stomach, bleedings, symptoms, arrows and inventory. (The serialization/transport internals are handled by the framework — see [[MapLink Transfer and Data]] for details.)

---

## Departure Terminals & Menu

The terminal is a static building entity, and travel points are defined in config:

- **`Hive_Terminal`** — `HouseNoDestruct`, model `MapLink\data\hive_terminal.p3d`. Its script class (`Hive_Terminal extends BuildingSuper`) adds the scroll action `ActionMapLinkOpenOnTerminal` to open the menu. (`Hive_Terminal` and the static boat/plank/heli props ship as a separate `Hive_Statics` / `Hive_Assest` addon requiring only `DZ_Data`.)
- **Departure points** (`MapLinkDepaturePoint`) — each has a `DisplayName`, `ServerName`, `TerminalType`, world `Position`, an optional safe-zone (`SafeZoneRadius` / `SafeZoneCoolDown`), and a list of reachable **arrival points**. A player must be within `MAX_DEPATUREPOINT_DISTANCE` (20 m) of a point to use it.
- Actions `ActionOpenMapLinkMenu` and `MapLinkOpenOnAny` also drive opening the menu; GUI layouts include `TransferMenu`, `TransferPoint`, `DeparturePointWidget` and `UnderProtectionInfo`.

---

## Ticket Economy

Each **arrival point reference** (`MapLinkArrivalPointsRef`) carries a `Cost` and an `AcceptedCurrencyId`, so every destination has its own price in a chosen currency. Currencies (`MapLinkCurrency`) are configurable; each maps a set of item class names to point values (`MapLinkMoneyValue` = `Item` -> `Value`) and is registered with the framework's `DME_Api_Currency`. Two currencies are built in by default:

| Currency | ID | Pays with |
|----------|----|-----------|
| **Rubles** | 0 | `MoneyRuble100 / 50 / 25 / 10 / 5 / 1` (ruined bills allowed) |
| **Tickets** | 1 | per-map paper ticket items, each worth 1 |

The per-map ticket items are `Paper`-derived inventory items (`Ticket_base` "Blank Ticket" + `Chernarus_Ticket`, `Livonia_Ticket`, `Namalsk_Ticket`, `Chiemsee_Ticket`, `DeerIsle_Ticket`, `Essker_Ticket`, `Utes_Ticket`, `SwansIsland_Ticket`), each with its own map texture. This lets an operator price travel either in money or in destination-specific tickets.

---

## Transfer Flow

```
Open terminal menu  ->  pick destination  ->  pay Cost in accepted currency
   ->  item-blacklist check for the target server
   ->  player data serialized + sent via DME_Api
   ->  MAPLINK_REDIRECTKICKED RPC (target Name / IP / Port / Password) to the client
   ->  client reconnects to the destination server
   ->  spawn at the arrival point + spawn protection
```

- **Arrival spawn** — each `MapLinkArrivalPoint` holds per-server spawn points with optional weighted-random positions and a `ProtectionTime`; on arrival the player is placed there and shown the `UnderProtectionInfo` overlay (`MAPLINK_UNDERPROTECTION`).
- **Redirect** — `UServerData.SendRedirectRPC` writes the target server's `Name / IP / Port / Password` and sends `MAPLINK_REDIRECTKICKED` so the client reconnects to the destination.

---

## Per-Destination Item Blacklist

Each server entry (`UServerData`) carries an `ItemBlacklist`. Before a transfer the player's inventory is enumerated (`FindFirstBlacklistedItem`) and travel is denied (`MAPLINK_BLACKLISTDENIED`) if any carried item matches. Matching is by **partial name** (`Contains`) **or class inheritance** (`IsKindOf`), so a whole class hierarchy can be blocked with one pattern.

---

## Respawn-Server Selection

On death/respawn a menu lets the player choose the hive server to respawn on:

- GUI: `RespawnMenu` / `RespawnServerEntry` layouts, driven by `RespawnServerMenu` / `RespawnServerWidget`.
- Each `UServerData` has a `RespawnServer` override; `ANYBLANK` acts as a wildcard/catch-all destination (`RespawnServerEntry`).

---

## Configuration

Config is loaded and saved through the framework (`DME_Api().Rest().GlobalsLoad/Save("MapLink", ...)`). The `MapLinkConfig` object holds four lists:

| Field | Purpose |
|-------|---------|
| `Servers` | hive server entries — `Name`, `Map`, `IP`, `Port` (2302), `QueryPort` (27016), `Password`, `RespawnServer`, `ItemBlacklist` |
| `DepaturePoints` | terminal / departure locations and their reachable arrivals |
| `ArrivalPoints` | destination spawn points (per server) + protection times |
| `Currencies` | currency definitions (money / tickets) and their item values |

World names are normalized to display names via `GetNiceMapName` (e.g. `enoch` -> Livonia, `chernarusplus` -> Chernarus, `deerisle` -> Deer Isle, `namalsk`, `esseker`, `chiemsee`, `rostow`, `sakhal`).

> Deep-dive guides: [[MapLink Setup]] (installation, ServerID matching, terminals), [[MapLink Configuration]] (field-by-field JSON reference + full example), [[MapLink Transfer and Data]] (flow + exactly what migrates), [[MapLink Protection and Blacklist]] and [[MapLink Troubleshooting]].

---

**Related:** [[MapLink Setup]] · [[MapLink Configuration]] · [[MapLink Transfer and Data]] · [[MapLink Protection and Blacklist]] · [[MapLink Troubleshooting]] · [[Home]]
