# MapLink Transfer and Data

What actually happens during a transfer, and exactly which character data survives the jump.

---

## Transfer sequence

```
Terminal action (client)
  -> transfer menu opens (destinations, price, live server status via Steam query)
  -> player clicks destination -> TransitionWaitTime countdown (cancelable)
  -> MAPLINK_REQUESTTRAVEL RPC to the server
Server validation
  -> departure point within range? destination + price valid?
  -> item blacklist of the TARGET server (deny + notification if hit)
  -> balance >= Cost? -> currency items removed
  -> transfer point stamped on the character (IsBeingTransferred = true)
  -> full character snapshot (PlayerDataStore) -> DME_Api player DB
  -> public record "<ServerID>~<ArrivalPoint>" -> DME_Api public DB
  -> MAPLINK_REDIRECTKICKED RPC (Name/IP/Port/Password of the target)
  -> 350 ms later: character killed + body flagged for deletion
Client
  -> disconnects, main menu skips the intro cutscene, auto-reconnects to the target
Target server (on join)
  -> loads the snapshot from the player DB (queued at OnClientPrepareEvent)
  -> creates the character at the arrival spawn point, restores all data
  -> arrival protection starts, snapshot re-saved, queue entry cleared
```

The respawn-server flow ([[Map-Link]] → Respawn-Server Selection) uses the same redirect RPC, just triggered from the death screen instead of a terminal.

---

## What is migrated (PlayerDataStore)

| Category | Details |
|----------|---------|
| Vitals | global Health, Blood, Shock + **per damage zone** Health/Blood/Shock |
| Position | position + orientation (used when arriving without a transfer point, e.g. same-server rejoin) |
| Stats | playtime, players killed, infected killed, distance, longest survivor hit |
| Lifespan | beard state, last-shaved time, blood type (+ visibility), bloody hands |
| Flags | persistent flags (e.g. area exposure), broken-leg state, 3rd-person preference |
| Sickness | active persistent modifiers (with attached time), agent pool (viruses), stomach contents (amount, food stage, agents, temperature), persistent symptoms |
| Bleeding | bleeding-source bits **including remaining active time** per source |
| Arrows | stuck arrows (type, position, angle, pivot) are re-attached on arrival |
| Inventory | full inventory tree incl. item in hands (serialized via `DME_Api_EntityStore`) |

Not migrated: anything a server-local mod stores outside the vanilla player. A mod can opt in by hooking `PlayerBase.OnUFSave`/`OnUFLoad` or by extending `PlayerDataStore.SavePlayer`/`SetupPlayer` — the shipped Terje and DayZ-Dog compatibility PBOs use the latter.

---

## Body & duplicate prevention

The old body must not stay lootable on the source server, and a half-transferred or junk character must not overwrite the API snapshot:

- **Transferring players** are killed ~350 ms after the redirect; `HandleBody` deletes the corpse.
- **Fresh spawns** (60 s playtime or less, `MAPLINK_BODYCLEANUPTIME`) are killed on disconnect and their bodies deleted — prevents junk characters from ever hitting the local DB.
- `OnStoreSave` still runs the vanilla local save, but the **API snapshot push** is skipped for characters that are dead, under `MAPLINK_BODYCLEANUPTIME` playtime, mid-transfer or already flagged for deletion — so a half-transferred character never overwrites the good snapshot. The snapshot is additionally refreshed on unconsciousness start/stop and (for real deaths) in `EEKilled`.
- On the target server, a character that is **dead or unconscious in the snapshot** is not restored: the player spawns fresh (and is bounced to the configured `RespawnServer` first, if the current server has one).
- If a player connects to server B while their snapshot says "server A, no transfer pending", they are automatically redirected back to A ("Redirecting to the correct server").

---

## The reconnect (client side)

The redirect data (`Name/IP/Port/Password`) is held in the modded `DayZGame`. After the forced disconnect the main menu runs `HiveDoReconnect`: intro cutscene is skipped (`MAPLINK_DISABLECUTSCENE_ONTRANSFER`) and `Connect()` is called with the stored target. If the target rejects (full, wrong password), the player simply lands in the main menu — the snapshot stays valid on the API, so joining the target manually still restores the character.

---

**Next:** [[MapLink Protection and Blacklist]] · [[MapLink Troubleshooting]] · Config: [[MapLink Configuration]]
