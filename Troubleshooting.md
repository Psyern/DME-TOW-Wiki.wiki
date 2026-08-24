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
- **Fix:** The menu is bound to `UADMEBossTreeToggle` — verify the keybind (Options → Controls) and confirm it does not collide with another mod. The menu id is `11200` (`DMEW_BOSS_TREE_MENU`); check the client RPT for `[DMEW_BossTree] Menu: CreateWidgets failed for DME_War/GUI/layouts/BossTree/BossTreeMenu.layout`, which indicates a missing/renamed layout. See [[Boss System]].

### Boss Call always says "Kein Boss gefunden!"

- **Symptom:** The "Boss rufen" (Call) button always returns *"Kein Boss gefunden!"*.
- **Cause:** The player is outside every waypoint's `CallRadius` (or the boss is not unlocked).
- **Fix:** Check the boss entry's `BossWaypointsPoints` and `CallRadius` in `Boss/boss_config.json`, and confirm the boss is unlocked (Row N-1 complete). The player must stand within `CallRadius` of at least one waypoint. See [[Boss Call and Spawn]].

### Boss reward previews are empty in the menu

- **Symptom:** The 6-tile loot preview on a boss detail page is blank.
- **Cause:** `Boss/LootRewards.json` has no `Rewards[]` entry for that boss, or the entry's `GuaranteedItems` / `Items` lists are empty.
- **Fix:** Fill in the boss's items in `Boss/LootRewards.json`. Preview **and** actual crate loot now come from that one file — the old `Boss/DMEBossRewards.json` is only read once as a migration source and is then moved aside as `DMEBossRewards.json.migrated`. The menu renders at most 6 preview tiles; anything beyond that is summarised as "+N weitere". Class names that exist in neither `CfgVehicles`, `CfgMagazines` nor `CfgWeapons` are logged (`[DMEW_BossTree] Rewards: unbekannte Klasse '…'`) but kept in the config; a tile whose object cannot be created logs `[DMEW_BossTree] Menu: reward preview class unknown:` and stays blank.

## Server Crashes

> These two crash signatures were identified across six analyzed sessions in the crash report. They are distinct bugs, not one.

### Crash at "Loading core data" on startup (CE/Hive init)

- **Symptom:** `ACCESS_VIOLATION` exactly at `[CE][Hive] :: Loading core data ...`, roughly 44 seconds after script start; the next expected line (`TERJE_STORAGE_VERSION`) is never reached. No `SCRIPT (E)` errors appear, and all DME modules initialize identically in crashing and stable sessions. Non-deterministic — the same config can boot fine on the next restart.
- **Cause:** An engine-level race condition in CE `LoadCoreData()`. The contributing factor identified at the time was `DMEW_ObjectiveManager` calling `g_Game.GetObjectsAtPosition()` synchronously during `OnInit()` — before the world is fully loaded. Prior crashes can also leave `modstorageplayers.bin` in a dirty state.
- **Fix:** The init-time `GetObjectsAtPosition` call has since been removed from `DMEW_ObjectiveManager` (it now works from stored entity references, same pattern as the `SpawnControlCenter` fix), so make sure your PBO is current. If it still happens: delete/regenerate the CE storage (`storage_1/data/types.bin`) and check/delete a dirty `modstorageplayers.bin`. Validate by running 5 consecutive restarts — no crash at "Loading core data" confirms the cause. (One `GetObjectsAtPosition` call site remains, in `DMEW_AltarSpawner.c` — event-triggered with a hard-capped radius, not an init-time call.)

### Crash ~5s after an early player disconnect (use-after-free)

- **Symptom:** `ACCESS_VIOLATION` in "Unknown module" (no `crash_*.log` generated) about 5 seconds after a player disconnects **before** the 25s logout timer expires; preceded by three `NetServer::SendMsg` failures and the player-destroy sequence.
- **Cause:** Use-after-free — a DME system that still holds a reference to the disconnecting player (e.g. ElectroBall, HeliEvent, an active Boss, ZedWave sync) accesses the already-destroyed player/network object.
- **Fix:** DME systems that cache player references must react to the disconnect event and null their references. To reproduce: log in, activate COT, and disconnect before the logout timer completes.

---

## Storage & Locks

### Code locks vanish or end up on the ground

- **Symptom:** Locked containers lose their lock. The lock is either gone or lying next to the container — and, because the locked state *is* the attachment, the container is now **open to everyone**.
- **Cause:** The lock is an attachment. If it gets virtualized along with the contents, it is deleted, and a failed re-attach on restore drops it on the ground. Affects the A6 openable storages, which accept code locks and are whitelisted.
- **Fix:** Update `DME_Virtual_Storage` — lock slots (`Att_CombinationLock`, `CodeLock`) are now hard-coded as never-virtualized, independent of `Settings.json`. Contents are still virtualized; only the lock stays attached. See [[Virtual Storage]].
- **Note:** Locks on **fences and tents** are never affected — `TentBase` extends `ItemBase`, not `Container_Base`, so virtualization cannot reach them. If those disappear too, the cause is elsewhere.

### Every player gets a new secure container on each login ("box in box")

- **Symptom:** Players receive an additional secure container on every connect, often nested inside the previous one. The `SecureContainer` slot itself stays empty.
- **Cause:** Two independent faults that reinforce each other — the storage directory was never created (`MakeDirectory` only creates one level), so no `.dat` exists and every connect looks like a fresh player; and the starter container was created with `CreateInInventory`, which resolves `CARGO|ATTACHMENT` and puts it in cargo rather than the slot.
- **Check:** RPT for `InitStorage: cannot write probe at: …`, and whether `$profile:DME_Secure_Container/dmee_storage/profiles/` exists at all.
- **Fix:** Update `DME_Secure_Container`. Existing broken characters are repaired automatically — a stray container is moved into the slot instead of a new one being handed out. See [[Secure Container]].

### Two secure container slots, one permanently empty

- **Symptom:** The player has two `SecureContainer` slots; only one can be filled.
- **Cause:** The original `A6_SecureContainers` mod is loaded alongside the DME asset PBO. Both add the slot to `SurvivorBase`, and config merging does not deduplicate.
- **Fix:** Remove the original mod from `-mod`. This cannot be fixed from script; the startup check reports it as `SLOT CONFLICT: 'SecureContainer' is declared 2x on SurvivorBase.`

### Server hangs for several seconds at a time

- **Check first:** `grep "SLOW SCOPE" ` in the RPT. Any scope blocking longer than 1 s reports itself with its name and duration, without a special build. See [[Performance and Scaling]].

---

**Related:** [[Getting Started]], [[Boss System]], [[Boss Call and Spawn]], [[Zone Capture]], [[Config Reference]], [[Performance and Scaling]], [[Virtual Storage]], [[Secure Container]], [[Server Setup]]
