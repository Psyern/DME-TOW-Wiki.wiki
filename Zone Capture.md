# Zone Capture

Zones are captured through a multi-step, server-authoritative objective chain: power the site, triangulate three antennas in order, then activate the main radio station. Every step is validated CAS-style to survive concurrent players, and all action durations are synced to clients so there is no progress-bar desync.

## Capture Flow

Each zone (objective) exposes five interaction nodes. They must be completed in order by a single faction:

| Step | Node (entity) | Default duration | Notes |
|-----:|---------------|-----------------:|-------|
| 1 | **Power Switch** (control panel) | 5s | Must be activated first. Broadcasts an early warning to the defending (owner) faction. |
| 2 | **Triangulation 1** (antenna) | 15s* | Requires power on. |
| 3 | **Triangulation 2** (antenna) | 15s* | Requires Triangulation 1. |
| 4 | **Triangulation 3** (antenna) | 15s* | Requires Triangulation 2. |
| 5 | **Main Objective** (radio station) | 25s* | Available only after all 3 triangulations by the **same** faction. Captures the zone. |

\* Triangulation and main-objective durations are configurable per zone in `POIs.json` (defaults 15s / 25s). The power-switch hold is **not** configurable — it is hard-coded to 5s. See [[Config Zones and Objectives]].

**Sequence rules:**
- Power must be on before any triangulation is offered.
- Triangulations must be done **in order** (1 → 2 → 3).
- All three must be completed by **one** faction. If a different faction activates a triangulation, progress **resets** and that faction takes over.
- The main objective is only offered to the faction that finished the triangulations, and never to the faction that already owns the zone.

On a successful main-objective capture the zone flips ownership and triggers announcements, sounds, AI reinforcements ([[HeliBackup]]), and a Discord webhook. NEUTRAL players cannot interact with any node. A **BANDIT** capture is a sabotage — the zone resets to NEUTRAL instead (see [[Faction System]]).

**Rewards:** each completed triangulation step gives the acting player **±10** personal alignment; the final capture gives **+20** shared faction points to the capturing faction and **±20** personal alignment to the capturing player (EAST positive, WEST negative). A BANDIT sabotage awards nothing.

## CAS-Style Validation

Because several players can work a site at once, every step re-checks its preconditions at the moment it *finishes*, not just when it starts (compare-and-swap style):

- Each triangulation re-confirms it is still the next required step for the acting faction; a duplicate or out-of-order finish is rejected (*"This station was already activated"*).
- The main objective re-validates power, triangulation completeness, faction match, ownership, and cooldowns before flipping ownership.

This prevents race conditions from double-activation or two factions finishing simultaneously.

The progress object also carries an in-progress lock (`InProgressStep` / `InProgressUntil`, 30s safety timeout), but it is only ever **released** (`UnlockStep`) — `LockStep()` / `IsStepLocked()` have no callers, so a step is never actually locked while it is being held. Concurrency therefore rests entirely on the finish-time re-validation above.

## Duration Scaling (present in code, currently inactive)

`DMEW_ObjectiveManager` contains a scaling API that would grow activation times with the number of zones the capturing faction already owns (`pow(1.35, zonesOwned - 1)`, clamped to a minimum of 1 zone and to safe maxima of 600s / 1800s).

**It is not wired up.** `GetTriangulationDurationScaled()`, `GetMainObjectiveDurationScaled()` and `ScaleDurationSeconds()` have no callers anywhere in the mod — the hold time a player actually gets is the plain per-zone value from `POIs.json`, identical for every faction no matter how many zones it holds.

## NetSync Duration Sync

Action durations are authored server-side and pushed to clients via `RegisterNetSyncVariableFloat` on each objective entity:

- The `DMEW_ObjectiveManager` sets each node's duration (`DMEW_SetActionDuration`) at spawn time — 5s for the power switch, `TriangulationDurationSeconds` for the three antennas, `MainActivationDurationSeconds` for the main objective.
- The action reads that synced value when it builds its progress component (`CAContinuousTime`), so client and server always run the **identical** hold time — this fixes the older freeze-after-progress-bar bug caused by a client/server duration mismatch.
- Because the value is written once at spawn, editing the durations in `POIs.json` needs a **server restart** to take effect.

## Capture Cooldowns

Two independent cooldowns guard a zone after a capture:

- **Global zone cooldown — 1200s (20 min), hard-coded.** After any successful capture, *no* faction may start again on that zone: the power switch is hidden (with a throttled "Zonen cooldown aktiv" chat notice) and the main objective is rejected until the 20 minutes are up.
- **Per-objective `Cooldown` (from `POIs.json`, default 900s).** This check only ever applies to the faction that **currently owns** the zone. That faction is already blocked from re-capturing its own zone outright ("Gebiet ist bereits von deiner Fraktion gehalten"), so in practice the `Cooldown` value has no observable effect on top of the global cooldown.
- Ownership timestamps (`LastCapturedAt`, `LastChangeAt`) backing these checks are stored per zone in `POIState.json`. `GetZoneCaptureCooldownRemaining` also repairs millisecond or future timestamps found in hand-edited state files.

## Persistence

| File | Purpose |
|------|---------|
| `POIs.json` | Objective positions, per-node object types, and configurable durations / cooldown per zone. |
| `POIState.json` | Zone ownership (`EAST` / `WEST` / `NEUTRAL`) with `LastCapturedAt` and `LastChangeAt` timestamps. |

`LastChangeAt` also drives the auto-neutral revert (a zone untouched for 7200s returns to NEUTRAL) documented in [[Faction System]].

**Related:** [[Faction System]], [[HeliBackup]], [[Config Zones and Objectives]], [[Config Reference]]
