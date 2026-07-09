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

\* Triangulation and main-objective durations are configurable per zone in `POIs.json` (defaults 15s / 25s) and are scaled by zones owned — see below.

**Sequence rules:**
- Power must be on before any triangulation is offered.
- Triangulations must be done **in order** (1 → 2 → 3).
- All three must be completed by **one** faction. If a different faction activates a triangulation, progress **resets** and that faction takes over.
- The main objective is only offered to the faction that finished the triangulations, and never to the faction that already owns the zone.

On a successful main-objective capture the zone flips ownership and triggers announcements, sounds, AI reinforcements ([[HeliBackup]]), and a Discord webhook. NEUTRAL players cannot interact with any node. A **BANDIT** capture is a sabotage — the zone resets to NEUTRAL instead (see [[Faction System]]).

## CAS-Style Validation

Because several players can work a site at once, every step re-checks its preconditions at the moment it *finishes*, not just when it starts (compare-and-swap style):

- Each triangulation re-confirms it is still the next required step for the acting faction; a duplicate or out-of-order finish is rejected (*"This station was already activated"*).
- An in-progress lock (`InProgressStep`) with a safety timeout guards a step while it is being activated.
- The main objective re-validates power, triangulation completeness, faction match, ownership, and cooldowns before flipping ownership.

This prevents race conditions from double-activation or two factions finishing simultaneously.

## Duration Scaling

Activation times grow with the number of zones the capturing faction already owns, to slow down a dominant faction:

- Factor: `pow(1.35, zonesOwned - 1)`.
- `zonesOwned` counts the faction's zones in `POIState.json` (Zone1–Zone5), clamped to a minimum of 1.
- Applied to **both** triangulation and main-objective durations (each clamped to a safe maximum).

## NetSync Duration Sync

Action durations are authored server-side and pushed to clients via `RegisterNetSyncVariableFloat` on each objective entity:

- The `DMEW_ObjectiveManager` sets each node's duration (`DMEW_SetActionDuration`) at spawn time.
- Client and server therefore always run the **identical** hold time — this fixes the older freeze-after-progress-bar bug caused by a client/server duration mismatch.

## Same-Faction Cooldown

After a capture, the **owning** faction cannot immediately re-capture the same zone:

- The cooldown is keyed to the objective's `Cooldown` value (from `POIs.json`) and only blocks the faction that currently owns the zone; the opposing faction may attack at any time.
- A separate global post-capture cooldown also applies to the zone before any faction can start again.
- Ownership timestamps (`LastCapturedAt`, `LastChangeAt`) backing these checks are stored per zone.

## Persistence

| File | Purpose |
|------|---------|
| `POIs.json` | Objective positions, per-node object types, and configurable durations / cooldown per zone. |
| `POIState.json` | Zone ownership (`EAST` / `WEST` / `NEUTRAL`) with `LastCapturedAt` and `LastChangeAt` timestamps. |

`LastChangeAt` also drives the auto-neutral revert (a zone untouched for 7200s returns to NEUTRAL) documented in [[Faction System]].

**Related:** [[Faction System]], [[HeliBackup]], [[Config Reference]]
