# Vehicle Hijack Gate

The Vehicle Hijack Gate restricts Expansion's vehicle lockpick action (`ExpansionActionPickVehicleLock`) to genuine faction-vs-faction gameplay. It layers four DME-WAR conditions on top of the vanilla Expansion checks and enforces them twice — once as a light `ActionCondition` and again server-side when the action completes. Implementation: `DME_War/scripts/4_World/DMEW_VehicleHijackGate.c` (compiled only under `EXPANSIONMODVEHICLES`).

## Conditions

The action first requires all vanilla Expansion conditions (lockpick tool present, vehicle locked, **not** in a safe zone). On top of those, the gate adds:

| # | Requirement | Notes |
|--:|-------------|-------|
| 1 | Hijacker inside a DME-WAR PvP zone | `player.DMEW_IsInPvPZone()`. Lockpicking stays disabled outside warzones even where Expansion would normally allow it. |
| 2 | Hijacker faction is **WEST** or **EAST** | NEUTRAL and BANDIT hijackers are blocked. Read from the NetSync'd `DMEW_GetFaction()`, reliable on client and server. |
| 3 | Vehicle owner is a registered **WEST** or **EAST** member | Server-only lookup. Unowned or NEUTRAL-owned vehicles are rejected. |
| 4 | Owner faction **differs** from hijacker faction | Classic PvP — no same-faction hijacks. |

## Two-Stage Enforcement

Owner lookup relies on `DMEW_Storage`, which only exists server-side, so the checks run at two points:

**`ActionCondition` (light, client + server):**
- Runs conditions 1 and 2 on both sides.
- The owner lookup (conditions 3 & 4) is gated behind `g_Game.IsDedicatedServer()`. The client-side condition stays permissive so it does not falsely hide the action; the server performs the authoritative owner check.

**`OnFinishProgressServer` (authoritative re-validation):**
- On completion the server re-checks all three facets — `hijackerOk` (WEST/EAST), `inPvP`, and `ownerOk` — before calling `super.OnFinishProgressServer`.
- If any fails, the finish is denied and logged, so a stale client-side prediction cannot bypass the gate.

## Owner Eligibility

The server-side helper `DMEW_HijackVehicleOwnerEligible` resolves the target to an `ExpansionVehicle`, reads its owner UID (`GetOwnerUID`), and loads the owner's `DMEW_PlayerState` via `DMEW_Storage.LoadOrCreate`. It returns **false** for:

- vehicles with no owner UID,
- owners whose faction is not WEST or EAST (e.g. NEUTRAL), and
- owners of the **same** faction as the hijacker.

Only a locked, non-safe-zone vehicle owned by the opposing WEST/EAST faction, targeted by a WEST/EAST hijacker standing in a PvP zone, can be lockpicked.

**Related:** [[Faction System]], [[Zone Capture]]
