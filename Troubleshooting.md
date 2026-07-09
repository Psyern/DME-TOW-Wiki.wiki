# Troubleshooting

Common DME-WAR issues and their fixes, organized **Symptom → Cause → Fix**. Most action and boss problems are diagnosable from the server or client RPT log. For where every config lives, see [[Config Reference]]; for scaling/FPS problems, see [[Performance and Scaling]].

## Actions

### Action does not appear

- **Symptom:** A DME-WAR scroll action (capture, triangulation, power, backup) never shows up.
- **Cause:** The script patch is not loading, or another mod is overriding it.
- **Fix:** Check the server RPT for `[DMEW] ActionConstructor: Registered DME-WAR actions`. For the PersonalRadio backup action, also check for `[DMEW] PersonalRadio.SetActions(): adding backup actions`. If either line is missing, the patch is not loading or is overridden — verify mod load order and that the PBO is current.

### Player freezes after the action progress bar

- **Symptom:** The player locks up after an action's progress bar completes.
- **Cause:** Client/server action-duration mismatch.
- **Fix:** Fixed in 0.8.x by syncing durations via `RegisterNetSyncVariableFloat` on each objective entity, so client and server always use identical hold times. Ensure your PBO is up to date. (Details in [[Zone Capture]].)

### Action visible but cannot start

- **Symptom:** The action shows in the scroll menu but won't begin.
- **Cause:** Older versions used `CCTCursor`, which failed on models with broken fire geometry.
- **Fix:** Fixed in 0.8.x by switching to `CCTNone` — all target validation is now handled by `ActionCondition()`. Update the PBO.

## Boss Menu, Call & Rewards

### Boss Tree menu does not open

- **Symptom:** Pressing the Boss Tree keybind does nothing.
- **Cause:** The keybind is unset/colliding, or the menu layout is missing/renamed in the PBO.
- **Fix:** The menu is bound to `UADMEBossTreeToggle` — verify the keybind (Options → Controls) and confirm it does not collide with another mod. The menu id is `11200` (`DMEW_BOSS_TREE_MENU`); check the client RPT for `CreateWidgets failed for DME_War/GUI/layouts/DMEBossTreeMenu.layout`, which indicates a missing/renamed layout. See [[Boss System]].

### Boss Call always says "Kein Boss gefunden!"

- **Symptom:** The "Boss rufen" (Call) button always returns *"Kein Boss gefunden!"*.
- **Cause:** The player is outside every waypoint's `CallRadius` (or the boss is not unlocked).
- **Fix:** Check the boss entry's `BossWaypointsPoints` and `CallRadius` in `Boss/boss_config.json`, and confirm the boss is unlocked (Row N-1 complete). The player must stand within `CallRadius` of at least one waypoint. See [[Boss Call and Spawn]].

### Boss reward previews are empty in the menu

- **Symptom:** The 6-tile loot preview on a boss detail page is blank.
- **Cause:** `Boss/DMEBossRewards.json` ships with empty item lists.
- **Fix:** Fill in up to 6 class names per boss to populate the 3D previews. Unknown class names are logged and skipped. This file is separate from the actual crate loot in `Boss/LootRewards.json`.

## Server Crashes

> These two crash signatures were identified across six analyzed sessions in the crash report. They are distinct bugs, not one.

### Crash at "Loading core data" on startup (CE/Hive init)

- **Symptom:** `ACCESS_VIOLATION` exactly at `[CE][Hive] :: Loading core data ...`, roughly 44 seconds after script start; the next expected line (`TERJE_STORAGE_VERSION`) is never reached. No `SCRIPT (E)` errors appear, and all DME modules initialize identically in crashing and stable sessions. Non-deterministic — the same config can boot fine on the next restart.
- **Cause:** An engine-level race condition in CE `LoadCoreData()`. Contributing factor: `DMEW_ObjectiveManager.c:230` calls `g_Game.GetObjectsAtPosition()` synchronously during `OnInit()` — before the world is fully loaded — which may corrupt engine state. Prior crashes can also leave `modstorageplayers.bin` in a dirty state.
- **Fix:** Delete/regenerate the CE storage (`storage_1/data/types.bin`) and check/delete a dirty `modstorageplayers.bin`. Replace the init-time `GetObjectsAtPosition` call with stored entity references (same pattern as the `SpawnControlCenter` fix). Validate by running 5 consecutive restarts — no crash at "Loading core data" confirms the cause. (Ten further `GetObjectsAtPosition`/`GetObjectsAtPosition3D` call sites across 8 files are lower-priority follow-ups.)

### Crash ~5s after an early player disconnect (use-after-free)

- **Symptom:** `ACCESS_VIOLATION` in "Unknown module" (no `crash_*.log` generated) about 5 seconds after a player disconnects **before** the 25s logout timer expires; preceded by three `NetServer::SendMsg` failures and the player-destroy sequence.
- **Cause:** Use-after-free — a DME system that still holds a reference to the disconnecting player (e.g. ElectroBall, HeliEvent, an active Boss, ZedWave sync) accesses the already-destroyed player/network object.
- **Fix:** DME systems that cache player references must react to the disconnect event and null their references. To reproduce: log in, activate COT, and disconnect before the logout timer completes.

**Related:** [[Getting Started]], [[Boss System]], [[Boss Call and Spawn]], [[Zone Capture]], [[Config Reference]], [[Performance and Scaling]]
