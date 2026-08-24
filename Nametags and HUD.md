# Nametags and HUD

DME-WAR renders faction-aware overhead name tags for players and (currently) boss AI, a PvP/PvE zone indicator, map zone overlays and boss HP bars — all client-side. The name-tag renderers are built on the **SimpleNameTags** architecture (widget pool + per-frame screen projection) but feed it faction and rank data instead of raw reputation.

Source: `DME_War/scripts/5_Mission/DMEW_DMENameTags.c` (players), `DMEW_DMEAINameTags.c` (AI), `DMEW_PvPIconHud.c`, all driven from `MissionGameplay.OnUpdate`. Layouts live under `DME_War/GUI/layouts/DMENameTags/`. Reference analysis: `DME_War_Docs/createnametags.md`, `nametaghook.md`.

## SimpleNameTags architecture
Both renderers reuse the proven SimpleNameTags pattern:
- A fullscreen `Root.layout` frame is created once in `Init()`; individual `NameTag.layout` widgets are pooled (`m_NameTagPool`) and reused — no per-frame widget allocation.
- On each update all pool widgets are hidden, then one is claimed per visible target via `GetNameTagFromPool(index)`.
- **Position:** head bone world position + a small vertical offset → `g_Game.GetScreenPos()` → pixel offsets (`BASE_X_SHIFT` 150). Only drawn when `screenPos[2] > 0` (target in front of the camera).
- **Visibility:** `DayZPhysics.RayCastBullet` line-of-sight from camera to head; a hit on the target or its hierarchy root counts as visible.

## Player name tags
`DMEW_DMENameTags.UpdateNameTags`:
- Candidate players come from `ClientData.m_PlayerBaseList`, pre-filtered to `MaxDistance` (default **50 m**, from `DME_NameTagsConfig` / `m_DME_LocalConfig`); self is appended explicitly.
- **Party members** (Expansion Groups, `Expansion_GetPartyID`) bypass the distance and LOS checks entirely — visible at unlimited range with no raycast.
- **Name colour by DMEW faction:** EAST red `(255,120,120)`, WEST blue `(100,180,255)`, BANDIT grey `(100,100,100)`, neutral light grey.
- **Voice indicator:** green mic icon while the player is talking (flag synced from the server).
- **Vitals icons:** critical health / blood / food / water flags (synced booleans).
- **Custom tags / icons / stars** by SteamID from `DME_Tags.json`; the per-player hide toggle and COT invisibility are honoured.
- The self tag only shows in third person and when enabled (`ShowSelf` + `DMEW_UIConfig.ShowOwnNameTag()`).

## Reputation hook → rank
The original SimpleNameTags shows an Expansion Hardline reputation number: `PlayerBase.GetSNTReputation()` returns the NetSync int `m_SNT_CachedReputation`, which the server refreshes every ~5 s in `OnScheduledTick` by calling `Expansion_GetReputation` (only when `DayZExpansion_Hardline_Scripts` exists), then `SetSynchDirty()` replicates it to clients (`nametaghook.md`).

DME-WAR **reuses that "Rep" text slot for the rank** instead: the `RepText` widget is filled from `otherPlayer.DMEW_FormatRankLine()`, the rank name is parsed out and coloured via `DMEW_RankColors.GetRankColorARGBByName()`. Display is gated by `DMEW_UIConfig.ShowRankInNameTag()` (from `UI.json`). This keeps the replicated-int + getter + UI-slot pipeline of SimpleNameTags intact while swapping the data source from reputation to faction rank.

## AI name tags
`DMEW_DMEAINameTags` (`#ifdef EXPANSIONMODAI`), sharing the same pool and layout. It iterates `eAIBase.eAI_GetAll()`.

**Boss-only mode.** The renderer currently skips every non-boss AI right after the boss check (`if (!isBossTag) continue;`) — regular AI get **no** marker at all. Only bosses (`DMEW_GetIsBoss() == 1`) are drawn:
- Range is **120 m** for bosses. (A hard-coded 80 m value for regular AI exists in the code but is never applied while boss-only mode is active; it is deliberately decoupled from the player `MaxDistance` so shortening the player range would not hide AI markers.)
- **Boss tags:** show the boss name (via `DMEW_BossNameRPCClient`, falling back to the display name / class name until the RPC arrives) in dark red, with the same `RayCastBullet` line-of-sight check as the player tags.
- **Continuous size:** `160 / distance`, clamped to `[4, 22]` pt, so the tag stays proportional to the shrinking silhouette instead of hitting a fixed floor.
- Mic, custom tag, rank and rep widgets are hidden on AI tags; the skull panel is hidden for bosses because the boss name tag already marks them.

The following paths are implemented but **not reachable** while boss-only mode is on — they take effect again once the non-boss skip is removed:
- **Faction-tagged AI** (`DMEW_GetFactionSide` > 0) would show a rank label (`DMEW_AINameTagText.RankToString`, e.g. "General") in the faction colour (EAST red, WEST blue, BANDIT grey); AI without DMEW faction data would show the skull only.
- **Skull marker:** red for hostile, grey-green for friendly. Friendliness is a two-pass check (`DMEW_IsAIFriendlyToPlayer`): Expansion-native `eAIFaction.IsFriendlyEntity` first, then a DMEW faction-id match.

## PvP / PvE indicator
`DMEW_PvPIconHud` — a dedicated top-right icon (48 px, 20 px margins), one image per state (no colour swapping):
- PvP (WAR) → `pvp.edds`, shown when `player.DMEW_IsInPvPZone()`.
- PvE → `scope.edds`, shown when `player.DMEW_IsInPvEZone()`.
- The container is hidden when the player is in neither state, **and for NEUTRAL players in every state** — the icon is a combat indicator, and faction id `0` never takes part in PvP (it also stays hidden for the first moments after connect, until the faction id has synced).
- The PvP state itself is server-driven: `DMEW_WZ_ZoneManager.RuntimeTick` (every 1.5 s) writes it into NetSync, including the `PvPExitCountdown` grace period after leaving a WAR zone.

## Map zone overlays & party
- **Map zone overlays** are polygon-based, configured in `dme_warzones.json` (the warzone overlay / map polygon config). See [[Map-Link]].
- **Party markers:** party members are surfaced through the name tags at unlimited range (above); the separate overhead party-marker path is disabled in favour of that.
- **Boss HP bar** renders for bosses flagged `ShowHPBar` (see [[Boss System]]).

## Update throttling
`MissionGameplay.OnUpdate` accumulates `timeslice` and runs the name-tag + HUD managers at roughly **60 Hz** (`DMEW_TAG_UPDATE_INTERVAL_SEC = 0.0166`) rather than every frame — each `Update()` sweeps all players / AI with raycasts and widget mutations, so the cap mainly matters for clients running above 60 FPS. A distance pre-filter skips raycasts for targets that are out of range anyway: player tags at `MaxDistance` (default 50 m, party members excepted), boss tags at 120 m. See [[Performance and Scaling]].

## Debug log & legacy config migration
- **Debug log:** `DME_Logger` writes to `$profile:DMETAG/DMETAG_Debug.txt` — server-only (client writes are skipped), buffered and flushed at most every **5 s**. Debug-level entries only appear when `DebugLevel > 0` in `DME_Tags.json`.
- **Legacy migration:** on load, if `DME_Tags.json` is missing but the old `DMETAG_Config.json` exists (both under `$profile:DeadmansEcho/War/`), the legacy file is read, patched, and saved under the new name `DME_Tags.json` automatically.

**Related:** [[Faction System]] · [[Zone Capture]] · [[Map-Link]] · [[Boss System]] · [[Performance and Scaling]] · [[Config Reference]]
