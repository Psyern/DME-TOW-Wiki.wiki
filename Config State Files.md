# Config: State Files

Some JSON files under `$profile:DeadmansEcho/War/` are **not settings** — they are the server's live **memory**: who owns which zone, how many faction points each side has, boss cooldowns, per-player data, and so on. DME-WAR writes them for you automatically. They are listed here so you know what each one holds and what happens if you remove one — **not** so you can edit them by hand.

> ### ⚠️ Do not hand-edit state files
> - **Never open or edit these while the server is running.** The server holds the data in memory and rewrites the file on the next change, so your edit is either overwritten or the two copies disagree and data is corrupted.
> - Editing them "just needs one number changed" is exactly how faction points, zone ownership, or a player's whole profile get wiped.
> - The **only** safe manual action is to **stop the server and delete** a file (or its whole folder) to force a **reset** — the file is recreated clean on the next start. Effects of each reset are listed below.
> - Always back up first. Stop → back up → delete → restart: see [[Editing Configs]].

For the **editable** settings files, see [[Config Reference]] (main War configs) and [[Config Sub-Mods]] (side-mods).

---

## Quick overview

| File | Tracks | Delete = reset to |
|------|--------|-------------------|
| `POIState.json` | Which faction owns each zone | All zones NEUTRAL |
| `faction_points.json` | EAST/WEST war score | 0 / 0 (then rebuilt from player files) |
| `ai_backup_state.json` | AI-backup cooldowns & locks | No cooldowns / locks |
| `Boss/boss_cooldown.json` | Per-boss respawn cooldowns | All bosses ready immediately |
| `Boss/boss_live.json` | Live boss status (read-only sidecar) | Regenerated on next boss event |
| `roadblock_state.json` | Currently placed roadblocks | No roadblocks (re-picked from zone leader) |
| `CrateState.json` | Per-zone loot-crate timers + active crates | Crate timers restart; orphaned crate objects stay in world |
| `Boss/TreeProgress/<steam64>.json` | One player's boss-tree kill progress | That player's tree back to row 1 |
| `Boss/PlayerCallCooldowns/<steam64>.json` | That player's boss-call cooldowns | Cooldowns cleared — see [[Boss Call and Spawn]] |
| `Players/<steam64>.json` | One player's faction, alignment, kills | That player back to NEUTRAL defaults |
| `../Nuke/nuke_state.json` | Active nuke fallout zones + remaining junk | All fallout zones gone on next start |
| Startscreen state (3 locations) | Player profiles, respawn-object owners, taken names | See [Startscreen state files](#startscreen-state-files) |

Unless a different path is shown, all files are under `$profile:DeadmansEcho/War/` — the `$profile:` folder is your server profile (`-profiles=` launch parameter, see [[Server Setup]]).

---

## `POIState.json`

**Holds:** the current owner of every capture zone. See [[Zone Capture]].
**Class in code:** `DMEW_POIStateData` (`DME_War/scripts/4_World/DMEW_POIState.c`)
**Written:** whenever a zone's owner changes (a capture), and once when a newly-configured zone is first added (seeded as `NEUTRAL`).
**Delete (reset):** on the next start every zone is recreated as `NEUTRAL`. Zone *definitions* live in `POIs.json` (a config, not this file), so only ownership is lost.

**Schema**

| Field | Type | Meaning |
|-------|------|---------|
| `Owners` | map: zone name → faction | One entry per zone. Value is `"NEUTRAL"`, `"EAST"`, or `"WEST"`. |
| `LastCapturedAt` | map: zone name → int | Server time of the zone's last capture (written by the objectives system, `DMEW_ObjectiveState`). |
| `LastChangeAt` | map: zone name → int | Server time of the zone's last ownership change. |

Example shape:

```json
{
    "Owners": {
        "Zone1": "EAST",
        "Zone2": "NEUTRAL",
        "Zone3": "WEST"
    },
    "LastCapturedAt": { "Zone1": 5400 },
    "LastChangeAt": { "Zone1": 5400 }
}
```

> ⚠ Two classes write this file: `DMEW_POIState` (legacy, `Owners` only) and `DMEW_ObjectiveState` (`Owners` + the timestamp maps). A save from the legacy class drops the timestamp maps — harmless for ownership, but don't rely on the timestamps surviving every write.

---

## `faction_points.json`

**Holds:** the shared EAST/WEST war score. See [[Faction System]].
**Class in code:** `DMEW_FactionPointsData` (`DME_War/scripts/4_World/DMEW_FactionPoints.c`)
**Written:** every time points are added or removed for a faction, and whenever the totals are rebuilt from the per-player files (a rebuild is queued after each points change and debounced to at most one run per 30 s).
**Delete (reset):** points reset to `0 / 0` on next start. Because the server periodically **rebuilds these totals from `Players/*.json`** (summing each player's `Alignment`), the score will climb back toward its real value as players connect — it is a cache, not the source of truth. To truly zero the war you must also reset the player files.

**Schema**

| Field | Type | Meaning |
|-------|------|---------|
| `WestPoints` | int | WEST faction points. Runtime adds are clamped to `0 … 250000`; the periodic **rebuild from `Players/*.json`** clamps to `2 500 000` — after a rebuild the total can exceed the runtime cap. |
| `EastPoints` | int | EAST faction points. Same clamping as `WestPoints`. |
| `WarPoints` | int | Derived automatically: `EastPoints − WestPoints`. Positive = EAST leads, negative = WEST leads. Do not set by hand — it is recalculated on load. |

Example shape:

```json
{
    "WestPoints": 1200,
    "EastPoints": 1850,
    "WarPoints": 650
}
```

---

## `ai_backup_state.json`

**Holds:** the runtime cooldowns and short "busy" locks for the AI-backup request system. See [[AI Backup]].
**Class in code:** `DMEW_AiBackupState` (`DME_War/scripts/3_Game/DMEW_AiBackupState.c`)
**Written:** when a player makes an AI-backup request (records the request time and a short active lock), and once on first creation.
**Delete (reset):** all cooldowns and locks are cleared. The file is recreated on next start with everything at `0`, so the next backup request is immediately allowed. (The *config* for costs/limits is `ai_backup.json`, a separate editable file.)

**Schema**

| Field | Type | Meaning |
|-------|------|---------|
| `LastCall` | int (seconds) | Server-uptime time of the last global request; used with the global cooldown. |
| `ActiveZone` | string | Zone currently being processed. |
| `ActiveUntil` | int (seconds) | Server-uptime time the short global lock expires. |
| `ZoneActive` | map: zone → seconds | Per-zone lock: value is the time that zone's lock expires. Default keys `Zone1`…`Zone5`. |

Example shape:

```json
{
    "LastCall": 3540,
    "ActiveZone": "Zone2",
    "ActiveUntil": 3550,
    "ZoneActive": { "Zone1": 0, "Zone2": 3600, "Zone3": 0, "Zone4": 0, "Zone5": 0 }
}
```

---

## `Boss/boss_cooldown.json`

**Holds:** when each boss is allowed to spawn again. See [[Boss System]] and [[Boss Call and Spawn]].
**Class in code:** `DMEBossCooldownData` (`DME_War/scripts/4_World/DMEW_Boss/DMEBossCooldown.c`)
**Written:** whenever a boss cooldown is set (after a boss spawns or is defeated), and once on first creation.
**Delete (reset):** all cooldowns are cleared. On next start every boss is off cooldown and may spawn/be summoned right away.

**Schema**

| Field | Type | Meaning |
|-------|------|---------|
| `Version` | int | Data version (currently `1`). |
| `CooldownUntil` | map: key → unix time | One entry per boss/cooldown key. Value is the Unix timestamp until which that boss stays on cooldown. |

Example shape:

```json
{
    "Version": 1,
    "CooldownUntil": {
        "Knight": 1780332700,
        "Tagilla": 0
    }
}
```

---

## `Boss/boss_live.json`

**Holds:** a live status snapshot of every boss, written for **external tools** (dashboards, map integrations) to read. It is a **read-only sidecar** — the gameplay does not depend on it. See [[Boss System]].
**Class in code:** written manually by `DMEBossLiveStatus` (`DME_War/scripts/4_World/DMEW_Boss/DMEBossLiveStatus.c`); each entry is a `DMEBossLiveEntry`.
**Written:** when a boss spawns, when a boss despawns/dies, and once at boot when the full boss roster is seeded from the config.
**Delete (reset):** harmless — it is regenerated on the next boss event or the next server boot. Deleting it loses no gameplay state (cooldowns live in `boss_cooldown.json`).

**Schema** — a map keyed by boss name; each value is an object:

| Field | Type | Meaning |
|-------|------|---------|
| `Alive` | int (0/1) | `1` if the boss is currently spawned. |
| `DespawnAt` | int (unix time) | When an alive boss is scheduled to despawn (`0` = no schedule). |
| `NextSpawnAt` | int (unix time) | When a non-alive boss may next appear (`0` = unknown/ready). A value in the past means "ready now". |

Example shape:

```json
{
    "Knight":   { "Alive": 1, "DespawnAt": 1780332700, "NextSpawnAt": 0 },
    "Tagilla":  { "Alive": 0, "DespawnAt": 0,          "NextSpawnAt": 1780331800 }
}
```

---

## `roadblock_state.json`

**Holds:** which roadblock object sets are currently placed, based on which faction leads the zone war.
**Class in code:** `DMEW_RB_State` (`DME_War/scripts/4_World/DMEW_RB_Manager.c`)
**Written:** when the roadblock selection changes — i.e. when the leading faction / captured-zone count changes and roadblocks are (re)spawned or cleared.
**Delete (reset):** the current roadblock placement is forgotten. On the next evaluation the manager re-derives roadblocks from the current zone ownership, so they simply get re-picked. (The roadblock `.map` object files themselves live under `War/RoadBlock/` and are inputs, not state.)

**Schema**

| Field | Type | Meaning |
|-------|------|---------|
| `LeaderFaction` | string | Faction currently leading (`"NONE"`, `"EAST"`, `"WEST"`). |
| `LeaderZones` | int | How many zones the leader holds. |
| `RoadblocksTarget` | int | How many roadblock sets should be placed. Derived from `LeaderZones`: ≤1 → 0, 2 → 5, 3 → 7, 4 → 10, 5 → 12, 6+ → 15. |
| `SelectedMapFiles` | list of strings | The `.map` object files chosen for the current placement. |
| `SpawnedAt` | int | Server time the current set was spawned. |
| `SpawnedObjects` | list of objects | Each placed object: `Type` (class name), `Pos` (x,y,z), `Ori` (yaw,pitch,roll). |

Example shape:

```json
{
    "LeaderFaction": "EAST",
    "LeaderZones": 4,
    "RoadblocksTarget": 10,
    "SelectedMapFiles": ["roadblock_a.map", "roadblock_b.map"],
    "SpawnedAt": 5400,
    "SpawnedObjects": [
        { "Type": "Land_Wreck_Ural", "Pos": [7500.0, 320.0, 8100.0], "Ori": [90.0, 0.0, 0.0] }
    ]
}
```

---

## `CrateState.json`

**Holds:** the loot-crate scheduler state per zone — when each zone's next crate is due and which crates are currently active. See [[Config Loot and Crates]].
**Class in code:** `DMEW_CrateStateData` (`DME_War/scripts/4_World/DMEW_CrateState.c`)
**Written:** when a crate is spawned or cleaned up and when a zone's next-crate timer is (re)scheduled.
**Delete (reset):** all crate timers restart from scratch on next boot. Already-placed crate **objects are not tracked anymore** and are neither cleaned up nor counted against `MaxActive` — remove leftovers manually or let their CE lifetime expire.

**Schema**

| Field | Type | Meaning |
|-------|------|---------|
| `POIs` | map: zone name → entry | One entry per crate-enabled zone. |
| `POIs.<zone>.NextCrateAt` | int | Server time the zone's next crate becomes due. |
| `POIs.<zone>.ActiveCrates` | list | Currently active crates: each `{ CreatedAt (int), Pos [x,y,z] }`. |

---

## `Boss/TreeProgress/<steam64>.json`

**Holds:** one file per player — their progress through the boss tree (which bosses killed, which rows unlocked). See [[Boss System]].
**Class in code:** `DMEBossTree_PlayerProgress` (`DME_War/scripts/4_World/DMEW_Boss/DMEBossTree_PlayerProgress.c`)
**Written:** on every credited boss kill and on row/final-boss unlocks.
**Delete (reset):** that player's tree restarts at row 1; their call cooldowns (separate file, below) are unaffected.

**Schema**

| Field | Type | Meaning |
|-------|------|---------|
| `Version` | int | Schema version. |
| `KillBossClasses` | list of strings | NPC class names of bosses this player has killed (source of truth). |
| `KillBossNames` | list of strings | Display names — deprecated, kept for old files. |
| `KillCounts` | map: class → int | Kill count per boss class. |
| `UnlockedRows` | list of ints | Boss-tree rows unlocked for this player. |
| `FinalBossUnlocked` | int (0/1) | `1` = the final boss is callable. |

---

## `Boss/PlayerCallCooldowns/<steam64>.json`

Per-player boss-**call** cooldowns (`{ PlayerSteam64, Cooldowns { bossNPCClass → unix expiry } }`). Expired entries are pruned automatically on load; deleting the file resets that player's call cooldowns. Details in [[Boss Call and Spawn]].

---

## `Players/<steam64>.json`

**Holds:** one file per player (filename = the player's Steam64 ID), storing their faction standing and kill counters. This is the **source of truth** for a player's faction state. See [[Faction System]].
**Class in code:** `DMEW_PlayerState` (`DME_War/scripts/4_World/DMEW_PlayerState.c`), managed by `DMEW_Storage`.
**Written:** whenever the player's data changes — faction change, alignment shift, boss/team/player kill counters — and on save.
**Delete (reset):**
- Delete **one** file → that player is recreated with defaults (NEUTRAL, alignment `0`, all counters `0`) the next time they connect.
- Delete the **whole `Players/` folder** → a full faction wipe. `faction_points.json` then rebuilds toward `0` because there are no player alignments left to sum.

**Schema**

| Field | Type | Meaning |
|-------|------|---------|
| `PlayerName` | string | Last known player name. |
| `Faction` | string | `"NEUTRAL"`, `"EAST"`, `"WEST"`, or `"BANDIT"`. |
| `Rep` | int | Reputation (legacy field, kept for compatibility). |
| `Level` | int | Level (legacy field, kept for compatibility). |
| `LastFactionChange` | string | Timestamp text of the last faction change (legacy field). |
| `Alignment` | int | The real faction value, signed `−10000 … +10000`. Positive = EAST, negative = WEST, `0` = NEUTRAL. EAST points = the positive part, WEST points = the absolute of the negative part. This is what the war score aggregates. |
| `FactionChangeCooldownUntil` | int (unix time) | The player may not change faction again until this timestamp. |
| `BossKills` | int | Number of boss AI this player has killed. |
| `TeamKills` | int | Same-faction kills. At `10` the player is auto-demoted to BANDIT. Reset to `0` on an EAST/WEST switch. |
| `PlayerKills` | int | All PvP kills. Gates the voluntary BANDIT choice (needs `10`). Reset to `0` on an EAST/WEST switch. |

Example shape:

```json
{
    "PlayerName": "SurvivorJoe",
    "Faction": "EAST",
    "Rep": 0,
    "Level": 0,
    "LastFactionChange": "",
    "Alignment": 1850,
    "FactionChangeCooldownUntil": 1780900000,
    "BossKills": 3,
    "TeamKills": 0,
    "PlayerKills": 7
}
```

---

## `$profile:DeadmansEcho/Nuke/nuke_state.json`

**Holds:** every active nuke fallout zone and the junk piles still left to clean up. See [[Nuke System]].
**Class in code:** `DMENukeState` (`DME_Nuke/scripts/5_Mission/Persistence/DMENukeState.c`)
**Written:** when a detonation spawns its junk (new zone entry), and every time a junk pile is shoveled away (position removed; an emptied zone is deleted from the file).
**Delete (reset):** all fallout is forgotten — on next start no radiation areas and no junk piles are respawned. The editable target/junk *config* is `nuke_config.json` in the same folder (see [[Nuke System]]), not this file.

**Schema**

| Field | Type | Meaning |
|-------|------|---------|
| `Zones` | list of objects | One entry per active fallout zone. |
| `Zones[].Center` | vector | Impact point — the persistence spawner rebuilds the controller entity and the Terje radiation area here. |
| `Zones[].JunkPositions` | list of vectors | Remaining `psyerns_waste_pile` positions; respawned on boot, removed as players shovel them. |

Example shape:

```json
{
    "Zones": [
        { "Center": [4500.0, 0.0, 10200.0], "JunkPositions": [ [4507.2, 0.0, 10195.1], [4493.8, 0.0, 10210.4] ] }
    ]
}
```

---

## Startscreen state files

The [[Startscreen]] keeps its own state outside `DeadmansEcho/War/` — short entries here, full field tables on the [[Startscreen]] page:

| File | Holds | Delete (reset) |
|------|-------|----------------|
| `$profile:DME_Startscreen/Players/<steam64>.json` | One player's startscreen profile (`PsyernsPlayerProfile`): name, face, last loadout/respawn, rules-accepted flag, timeout timestamps, condition variables, respawn-object data | That player re-runs the full first-join flow (name, rules, faction page) on next connect |
| `$mission:psyerns_storage/respawn_object_owners.json` | Which Steam64 owns each spawned respawn object | Ownership links lost; objects are no longer matched to their players |
| `$mission:psyerns_storage/names_index/` | One hex-encoded file per taken character name (duplicate-name check) | All names become available again — existing characters keep theirs, but new players may take them |

Note the `$mission:` files live in the **mission folder** (`psyerns_storage/`), not the profile folder.

---

**Related:** [[Editing Configs]], [[Config Reference]], [[Faction System]], [[Zone Capture]], [[Boss System]], [[Nuke System]], [[Startscreen]], [[Server Setup]]
