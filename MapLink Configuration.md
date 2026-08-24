# MapLink Configuration

Field-by-field reference for the MapLink config (stored as DME_Api global `"MapLink"`, schema: `Schema/MapLink.json`). Edit it directly in your API storage — see [[MapLink Setup]].

Top level:

| Field | Type | Meaning |
|-------|------|---------|
| `ConfigVersion` | string | Managed by the mod (config migration marker) — leave it alone. |
| `Servers` | array | All hive servers (below). |
| `ArrivalPoints` | array | Named destinations with per-server spawn points (below). |
| `DepaturePoints` | array | Terminals players can travel **from** (below). |
| `Currencies` | array | Payment definitions (below). |
| `LogLevel_File` | int −1…3 | File log level (−1 off, 0 errors only, 1 verbose, 2 info, 3 debug). |
| `LogLevel_API` | int −1…3 | API log level, same scale. |
| `m_DataReceived` | int | Internal flag, always 0 — ignore. |

---

## Servers[]

One entry per hive server.

| Field | Type | Notes |
|-------|------|-------|
| `Name` | string | **Must equal the server's `ServerID` in DME_Api.json.** Referenced by every other section. |
| `Map` | string | World name, shown to players. Normalized display names exist for `enoch`(+gloom), `chernarusplus`(+gloom), `deerisle`, `chiemsee`, `rostow`, `namalsk`, `esseker`, `sakhal`; anything else is shown capitalized. |
| `IP` | string | Public IP the **clients** reconnect to. |
| `Port` | int | Game port (default 2302). |
| `QueryPort` | int | Steam query port (default 27016). Used by the transfer/respawn menus to show Online/Offline, player count and queue. `0` disables the status check (entry is treated as online). |
| `Password` | string | Server password, sent to the client for the reconnect. Empty if none. |
| `RespawnServer` | string | Respawn policy of **this** server: empty = players may respawn here; a server `Name` = dead players are force-redirected there; `"ANYBLANK"` = players must pick any server whose own `RespawnServer` is blank. See [[Map-Link]] → Respawn-Server Selection. |
| `ItemBlacklist` | string array | Patterns of items that may **not** be carried onto this server. Matching is case-insensitive substring **or** class inheritance (`IsKindOf`). See [[MapLink Protection and Blacklist]]. |

---

## ArrivalPoints[]

A named destination. The same arrival point can have spawn points on several servers.

| Field | Type | Notes |
|-------|------|-------|
| `Name` | string | Referenced by `DepaturePoints[].ArrivalPoints[].ArrivalPointName`. |
| `SpawnPoints[]` | array | Per-server spawn definitions: |
| — `ServerName` | string | Which server this spawn belongs to (= `Servers[].Name`). |
| — `DisplayName` | string | Shown on the destination button in the transfer menu. |
| — `ProtectionTime` | int (s) | Spawn protection on arrival (god mode + weapon/melee lock + HUD countdown). `0`/negative = none. |
| — `Positions[]` | array | One or more weighted spawn positions: |
| —— `X`,`Y`,`Z` | number | World position. `Y` = `0` (or below) snaps to ground level. |
| —— `D` | number | Facing direction in degrees (yaw). |
| —— `Radius` | number | `< 2` = exact point. Otherwise a random point in the ring (15–100 % of radius) around X/Z, retried up to 25× to avoid sea/pond, then snapped to ground. |
| —— `Chance` | number | Weight for random selection among multiple positions (`<= 0` counts as 0.01). |

---

## DepaturePoints[]

Where players can start a transfer.

| Field | Type | Notes |
|-------|------|-------|
| `DisplayName` | string | Heading of the transfer menu. |
| `ServerName` | string | Documentation field: the server this terminal physically exists on. **Not evaluated by the code** — departure points are resolved by position (and, for non-`Hive_Terminal` types, by `TerminalType`) only. |
| `TerminalType` | string | Class name of the world object that carries the travel action (e.g. `Hive_Terminal` or any other object class). Only checked for the generic action; the `Hive_Terminal` action matches on distance alone. |
| `Position` | [x,y,z] | Must be within **20 m** of a `Hive_Terminal`, or within **0.7 m** of the exact object for any other `TerminalType`. If several points are in range of a `Hive_Terminal`, the closest one wins. |
| `SafeZoneRadius` / `SafeZoneCoolDown` | number | **Not implemented** — reserved fields, currently do nothing. |
| `ArrivalPoints[]` | array | Destinations reachable from this terminal: |
| — `ArrivalPointName` | string | = `ArrivalPoints[].Name`. Destinations on the **current** server are hidden from the menu automatically. |
| — `Icon` | string | Icon on the destination button: an imageset name (`plane`, `boat`, `car`, `bus`, `train`, `portal` from `maplink_icons`) or a full `set:` / `.paa` / `.edds` path. |
| — `TransitionWaitTime` | int (s) | Countdown after clicking Travel before the transfer fires (cancelable). |
| — `Cost` | int | Price. `0` = free. |
| — `AcceptedCurrencyId` | int | = `Currencies[].ID` to pay with. |

---

## Currencies[]

| Field | Type | Notes |
|-------|------|-------|
| `ID` | int | Referenced by `AcceptedCurrencyId`. |
| `Name` | string | Registered with the framework's `DME_Api_Currency` under this name. |
| `Icon` | string | `planeticket`, `coins`, `coins2`, `pound`, `starticket`, `rubble`, `yen`, `dollar`, `ticket`, `euro` (image names in the `maplink_money` imageset — note the ruble icon really is spelled `rubble`) or a full `set:`/`.paa`/`.edds` path. |
| `CanUseRuinedBills` | 0/1 | **Currently has no effect.** The value is parsed, but `MapLinkConfig` registers the currency with name + item values only and never calls `SetCanUseRuined()`, so the framework default applies and ruined items always count. |
| `MoneyValues[]` | array | `Item` (class name) → `Value` (int). Player balance = sum over inventory. |

Defaults shipped on first start: **Rubles** (ID 0, `MoneyRuble100/50/25/10/5/1`) and **Tickets** (ID 1, the per-map `*_Ticket` paper items worth 1 each — Chernarus, Livonia, Namalsk, Chiemsee, DeerIsle, Essker, Utes).

---

## Minimal two-server example

```json
{
  "Servers": [
    { "Name": "DE-Chernarus", "Map": "chernarusplus", "IP": "1.2.3.4", "Port": 2302, "QueryPort": 27016, "Password": "", "RespawnServer": "", "ItemBlacklist": [] },
    { "Name": "DE-Namalsk",   "Map": "namalsk",       "IP": "1.2.3.4", "Port": 2402, "QueryPort": 27017, "Password": "", "RespawnServer": "DE-Chernarus", "ItemBlacklist": ["NVGoggles"] }
  ],
  "ArrivalPoints": [
    { "Name": "Cherno-Harbor", "SpawnPoints": [ { "ServerName": "DE-Chernarus", "DisplayName": "Chernogorsk Harbor", "ProtectionTime": 30,
        "Positions": [ { "X": 6567, "Y": 0, "Z": 2408, "D": 180, "Radius": 5, "Chance": 1 } ] } ] },
    { "Name": "Namalsk-Port",  "SpawnPoints": [ { "ServerName": "DE-Namalsk", "DisplayName": "Lubjansk Port", "ProtectionTime": 30,
        "Positions": [ { "X": 4650, "Y": 0, "Z": 8570, "D": 90, "Radius": 0, "Chance": 1 } ] } ] }
  ],
  "DepaturePoints": [
    { "DisplayName": "Cherno Ferry Terminal", "ServerName": "DE-Chernarus", "TerminalType": "Hive_Terminal",
      "Position": [ 6572, 6, 2415 ], "SafeZoneRadius": -1, "SafeZoneCoolDown": -1,
      "ArrivalPoints": [ { "ArrivalPointName": "Namalsk-Port", "Icon": "boat", "TransitionWaitTime": 10, "Cost": 1, "AcceptedCurrencyId": 1 } ] },
    { "DisplayName": "Namalsk Ferry Terminal", "ServerName": "DE-Namalsk", "TerminalType": "Hive_Terminal",
      "Position": [ 4655, 3, 8560 ], "SafeZoneRadius": -1, "SafeZoneCoolDown": -1,
      "ArrivalPoints": [ { "ArrivalPointName": "Cherno-Harbor", "Icon": "boat", "TransitionWaitTime": 10, "Cost": 1, "AcceptedCurrencyId": 1 } ] }
  ],
  "Currencies": [
    { "ID": 1, "Name": "Tickets", "Icon": "ticket", "CanUseRuinedBills": 0,
      "MoneyValues": [ { "Item": "Chernarus_Ticket", "Value": 1 }, { "Item": "Namalsk_Ticket", "Value": 1 } ] }
  ],
  "LogLevel_File": 2,
  "LogLevel_API": 2
}
```

---

**Next:** [[MapLink Transfer and Data]] · [[MapLink Protection and Blacklist]] · [[MapLink Troubleshooting]] · Overview: [[Map-Link]]
