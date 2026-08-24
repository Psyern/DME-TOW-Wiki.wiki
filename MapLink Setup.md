# MapLink Setup

How to get MapLink running on a hive of DayZ servers. MapLink is **not standalone** — it is a Psyerns Framework module and every participating server needs the same stack.

---

## Requirements

| Component | Why |
|-----------|-----|
| **Psyerns_Framework** (mod) | `requiredAddons[] = {"Psyerns_Framework"}` — provides the REST API client (`DME_Api`), player database and currency system (`DME_Api_Currency`). Must load **before** MapLink. |
| **DME_Api backend** | The external "DME_Api WebService" all servers talk to over REST (`ServerURL` in `DME_Api.json`). Player data and the shared MapLink config live there — without a reachable API, transfers silently degrade to fresh spawns. |
| **MapLink** (this mod) | Server **and** client side (`-mod`), on **every** server of the hive. |

Load order in the `-mod` parameter: `...;@Psyerns_Framework;@MapLink;...`

---

## Server Identity — the one thing that must match

Every server in the hive has a `ServerID` in its framework config at `$profile:DeadmansEcho\PsyernsFramework\DME_Api.json` (a legacy `$profile:UApi\UniversalApi.json` is migrated automatically on first start). MapLink references that ID in **two** places that are actually evaluated, and both must match exactly (case-sensitive):

1. `Servers[].Name` in the MapLink config
2. `ArrivalPoints[].SpawnPoints[].ServerName`

`DepaturePoints[].ServerName` exists too and should be filled in for readability, but no code path reads it — departure points are matched by position (and `TerminalType`), not by server.

A mismatch is the most common reason for "player was redirected to the wrong server", "no spawn point found" (`GetSpawnPointPos - Failed`) or an arrival point silently not listing.

---

## First Start

1. Start one server with Psyerns_Framework + MapLink loaded.
2. On first load MapLink calls `DME_Api().Rest().GlobalsLoad("MapLink", ...)`. If the API has no config yet, the built-in defaults (one empty server entry, demo departure/arrival point `Demo000`, Rubles + Tickets currencies) are written back to the API.
3. Edit the `MapLink` globals document in your API storage. The JSON schema ships in the repo at `Schema/MapLink.json`. (There is currently **no settings panel** — the framework has no settings registry, so the shipped template `MapLink/data/mod-settings.html` is unused.)
4. The server re-pulls the config on mission start and roughly every 90 seconds on player connects (`MAPLINK_CONFIG_REFRESH_TIME`), so most config changes do **not** need a restart.

See [[MapLink Configuration]] for every field.

---

## Placing a Terminal

Two ways to give players a departure point:

**A. Hive Terminal (dedicated object)**
- Spawn/place the `Hive_Terminal` object (e.g. via your object spawner). It is `scope = 1`, so it can be placed by an object spawner but does not show up in inventory/item pickers. It carries the scroll action *"Open Departure Terminal"* (`ActionMapLinkOpenOnTerminal`).
- Add a `DepaturePoints` entry whose `Position` is within **20 m** (`MAX_DEPATUREPOINT_DISTANCE`) of the terminal.

**B. Any world object as terminal**
- Add a `DepaturePoints` entry with `TerminalType` = the **class name** of any world object and `Position` within **0.7 m** (`MAX_DEPATUREPOINTANY_DISTANCE`) of that exact object.
- The generic action (`ActionMapLinkOpenOnAny`) then appears on that object. `Hive_Terminal` objects are deliberately excluded from the generic action — they use their own.

Static dressing props (no logic, just scenery for your transfer site) ship in the `Hive_Statics` addon: `GN_Hive_Boat`, `Hive_Small/Medium/Long_Boarding_Plank`, `HiveStaticHeli`.

---

## Logging

- `LogLevel_File` (−1…3) writes `MapLink_<date>_<time>.log` into the server **profile** folder (dedicated server only).
- `LogLevel_API` (−1…3) additionally ships log lines to the DME_Api backend.
- Level 2 (info) also mirrors into the DayZ **admin log**.
- 3 = debug (verbose, for setup/testing), 2 = info (recommended live), −1 = off.

---

**Next:** [[MapLink Configuration]] · [[MapLink Transfer and Data]] · [[MapLink Troubleshooting]] · Overview: [[Map-Link]]
