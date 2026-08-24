# Faction System

DME-WAR splits players into two warring factions — **EAST** and **WEST** — plus **BANDIT** outlaws and a protected **NEUTRAL** state. Faction identity is server-authoritative, persisted per player, and drives PvP rules, ranks, zone capture, HUD colour, and AI relationships.

## Factions

| Faction | Sync ID | Alignment axis | Rank progression | Role |
|---------|:------:|----------------|------------------|------|
| NEUTRAL | 0 | `0` | none | Unassigned / protected. Never deals or takes PvP damage in any zone. |
| EAST | 1 | positive | yes | Warzone faction. |
| WEST | 2 | negative | yes | Warzone faction. |
| BANDIT | 3 | `0` (none) | none — static `BANDIT • Outlaw` | Outlaw: highest risk, no team support, no zone ownership. |

Faction id, alignment, and points are synced to clients via `RegisterNetSyncVariableInt` on `PlayerBase`. Per-player state persists to `Players/<steam64>.json`; the shared EAST/WEST point pool lives in `faction_points.json`.

## Alignment (Mirrored)

EAST and WEST share a single signed axis instead of two separate counters:

- **Positive = EAST**, **negative = WEST**, **0 = NEUTRAL/BANDIT**.
- Range: `[-10000, +10000]`.
- EAST gains push the value positive; WEST gains push it negative.
- The **absolute value** is the player's faction points, which determine rank.
- BANDIT has no alignment progression (`Alignment = 0`, no rank-up).

## Rank System

Rank is derived from faction points (absolute alignment). See `DMEW_Ranks.c`.

| Rank | Index | Min Points |
|------|------:|-----------:|
| Neutral | 0 | 0 |
| Neuling | 1 | 751 |
| Rekrut | 2 | 2000 |
| Gefreiter | 3 | 4000 |
| Veteran | 4 | 6000 |
| Offizier | 5 | 8000 |
| General | 6 | 10000 |

The rank labels ship in **German** — those are the exact strings the game renders in name tags, HUD and Faction Book (`DMEW_Ranks.GetRankName`, `DMEW_RankColors.GetRankNameByPoints`). There is no English translation layer.

Players with ≤ 750 points remain **Neutral**. Faction career begins at 751. A player whose faction is NEUTRAL always shows the hard-coded rank line `NEUTRAL • Neuling`, regardless of points.

## Faction Points & Zone Tick

Shared faction points accumulate in `faction_points.json` (clamped to 250000). A server-side tick runs every **360 seconds**:

- **+5 points** per held zone for the owning faction.
- **Dominance penalty:** if one faction holds **every** configured zone, the opposing faction loses **20 points**. (The check counts all objectives in `POIs.json`, not a fixed number of five.)
- **Auto-neutral:** a zone with no ownership change for **7200s** reverts to NEUTRAL.

> Two managers start on that same 360 s cadence, not one: `DMEW_ZoneTickManager` awards the
> points above, and `DMEW_ZoneProgressionManager` runs alongside it (`MissionServer.c:85-86`).
> Both are server-only and both are started once at mission init.

## BANDIT Faction (Outlaw)

Bandits operate outside the EAST/WEST conflict — highest risk, no team support, no zone ownership.

### PvP Matrix (warzone, `DMEW_WZ_ZoneType.WAR`)

| Attacker → Victim | NEUTRAL | EAST | WEST | BANDIT |
|-------------------|---------|------|------|--------|
| NEUTRAL | BLOCK | BLOCK | BLOCK | BLOCK |
| EAST | BLOCK | BLOCK | ALLOW | ALLOW |
| WEST | BLOCK | ALLOW | BLOCK | ALLOW |
| BANDIT | BLOCK | ALLOW | ALLOW | ALLOW |

- **Outside the warzone:** all PvP is blocked, including BANDIT vs BANDIT. Bandits are protected outside the warzone exactly like EAST/WEST.
- **NEUTRAL** is always protected — never deals or takes PvP damage in any zone.
- BANDIT vs BANDIT is the **only** same-faction PvP allowed, and only inside the warzone. All other same-faction PvP stays blocked (friendly-fire protection).

### Becoming a Bandit

- **Voluntary:** join via the Faction Book (`DMEW_BookMenuTabFaction`) or the Startscreen faction page. The standard `FactionChangeCooldownUntil` applies (**7 days**, `DMEW_FactionModule.COOLDOWN_SECONDS`).
  - **Kill gate:** a player who is currently **EAST or WEST** needs **10 player-kills** (`DMEW_PlayerState.PlayerKills`, any PvP kill — victim faction does not matter) before BANDIT can be chosen. NEUTRAL players are exempt and may switch to BANDIT freely.
  - Via the **Faction Book** an EAST/WEST member must additionally **leave** their faction first — the join handler rejects a direct faction-to-faction switch ("Du musst zuerst deine aktuelle Fraktion verlassen!"). The **Startscreen** page applies the change directly once the kill gate and cooldown allow it.
- **Auto-demotion:** after **10 team-kills** (killing players of your own EAST/WEST faction) the player is automatically converted to BANDIT. The counter persists in `DMEW_PlayerState.TeamKills`. Auto-demotion still arms the change cooldown, so the player cannot instantly switch back.

**Counter reset:**
- Switching to **EAST** or **WEST** resets both `TeamKills` and `PlayerKills` to 0.
- Switching to **BANDIT** (manual) does **not** reset the counters.

### AI Behaviour

- EAST-AI and WEST-AI treat BANDIT players as hostile.
- BANDIT players cannot request AI Backup — the PersonalRadio gate rejects them (see [[AI Backup]]).
- Internally, BANDIT players map to Expansion's `eAIFactionRaiders` for AI relationship checks.

### Capture = Sabotage

- Bandits **may** start and complete every capture action (Power Switch, Triangulation, Main Objective).
- Sabotage requires a **live EAST/WEST owner**: a zone that is already NEUTRAL cannot be sabotaged ("Diese Zone ist bereits NEUTRAL - keine Sabotage moeglich.").
- A successful bandit capture **resets the zone to NEUTRAL** (sabotage) — there is no BANDIT zone ownership, no faction-point reward, no personal alignment reward (not even for the triangulation steps), and no HeliBackup trigger.
- The Discord webhook reports a **sabotage** event instead of a capture. See [[Zone Capture]].

### UI

- Faction colour: black / dark anthracite (`0xFF1A1A1A`).
- Rank line is static: `BANDIT • Outlaw` (no rank progression, no points bar).
- HUD, nametags, and KillFeed render BANDIT in the bandit colour.

## Player State Schema (`Players/<steam64>.json`)

| Field | Type | Description |
|-------|------|-------------|
| `PlayerName` | string | Last known player name. |
| `Faction` | string | `EAST`, `WEST`, `BANDIT`, or `NEUTRAL`. |
| `Alignment` | int | Mirrored points: positive = EAST, negative = WEST, 0 = NEUTRAL/BANDIT. Range `[-10000, +10000]`. |
| `FactionChangeCooldownUntil` | int | Unix timestamp until the next faction change is allowed (armed with **7 days** on every change). |
| `TeamKills` | int | Same-faction kill counter. Auto-demotes to BANDIT at 10. Reset to 0 when switching to EAST/WEST; preserved when switching to BANDIT. |
| `PlayerKills` | int | All-PvP kill counter, incremented while the killer is EAST or WEST. Gate for the voluntary BANDIT switch (needs 10). Reset to 0 when switching to EAST/WEST. |
| `BossKills` | int | Incremented when this player is **killed by** a boss squad (same event that fires the boss-kill Discord message). |
| `Rep`, `Level`, `LastFactionChange` | int / int / string | Legacy fields kept for backwards compatibility; `LastFactionChange` holds the date-time string of the last faction change. |

**Related:** [[Zone Capture]], [[Vehicle Hijack Gate]], [[AI Backup]], [[Nametags and HUD]]
