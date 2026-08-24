# MapLink Troubleshooting

Symptoms → causes, roughly in the order they occur in practice. Logs first: set `LogLevel_File` to `3` (debug) while diagnosing — the file lands in the server **profile** folder as `MapLink_<date>_<time>.log`; level‑2 lines also mirror into the DayZ admin log. See [[MapLink Setup]].

---

## Mod doesn't load / server won't start

- **Psyerns_Framework missing or loaded after MapLink** — `requiredAddons` warning in the RPT, or script compile errors around `DME_Api()` / `DME_Api_ConfigBase`. Fix the `-mod` order: Psyerns_Framework before MapLink.
- **Old/unpatched build** — the pre-2026-07-09 sources do not compile against current DayZ (missing semicolons, comma declarations, deprecated `GetGame()`/`IsClient()` patterns). Use the maintained DeadmansEcho build.

## Terminal shows no action

- Player is not within range: **20 m** of the `DepaturePoints.Position` for `Hive_Terminal`, **0.7 m** of the exact object for any other `TerminalType`.
- For a non-`Hive_Terminal` point: `TerminalType` doesn't match the object's class name exactly. (`DepaturePoints[].ServerName` is *not* checked by any code path — a wrong value there is not the cause.)
- Config never arrived from the API (see next point) — with no departure points, the action condition never passes.

## Players spawn fresh instead of transferring

Check the log around the join — the answer is almost always one of:

- `API CALL FAILED - CHECK OVER YOUR CONFIGS…` — the DME_Api backend is down/unreachable from the server. Fix connectivity first; **nothing** works without it.
- `Empty Response` (DME_API_EMPTY) — no snapshot exists for that player yet (first join of the hive). Normal.
- **ServerID mismatch** — snapshot says server `X`, but this server's ID differs from every config entry. Verify the three-way match described in [[MapLink Setup]].
- Snapshot is **dead or unconscious** — by design those spawn fresh (and are bounced to the `RespawnServer` if configured).
- Player had **60 s playtime or less** on the source server (fresh-spawn cleanup, `MAPLINK_BODYCLEANUPTIME`) — by design.
- `Server isn't set up to receive this arrival point(...)` — the destination server has no `SpawnPoints` entry (with its own `ServerName`) under that arrival point; player is bounced back to the source server.

## Destination shows "Offline" although the server runs

- `QueryPort` wrong (it's the **Steam query** port, not the game port), or the machine blocks UDP query traffic between servers/clients.
- The status check runs from the **client**: the player's machine must be able to reach the query port too.
- `Error Returning Status:` in the log = the query callback failed; the button then stays enabled as a fail-open.

## Travel denied

- Red **BLOCKED** button / "not allowed on that server" — a carried item matches the destination's `ItemBlacklist` ([[MapLink Protection and Blacklist]]). The message names the item.
- Silent fail with `…validation failed` in the log — price/currency mismatch (`AcceptedCurrencyId` has no matching `Currencies[].ID`), missing balance, or the departure point no longer resolves (moved terminal?).

## Stuck in protection / no weapon raise

- Arrival protection is still running — the countdown overlay shows the remaining time; it clears itself (`ProtectionTime` per spawn point).
- If the overlay is gone and weapons work again but the player still cannot be hurt, an admin/safezone tool holds god mode: `RemoveProtectionSafe()` deliberately skips `SetAllowDamage(true)` while VPP/ZomBerry godmode or a Trader/TraderPlus safezone is active.

## Redirect lands on the wrong server / bounce loop

- Two servers redirect at each other via `RespawnServer` — a target whose own `RespawnServer` points elsewhere is skipped by the respawn menu, but a config where *every* server forces elsewhere leaves dead players with no valid destination. Keep at least one server with a blank `RespawnServer`.
- `Redirecting to the correct server` on join is **intended**: the player's live character belongs to another hive server, MapLink sends them home.

## Log spam

- The old build logged `COULD NOT FIND A MAP LINK DEPATURE POINT` every frame while a player looked at a terminal outside any configured point (plus an API log call per line). Fixed in the maintained build — the per-frame check is silent; if you still see it in bursts, a *real* lookup failed (menu open at an unconfigured position).

---

**Related:** [[MapLink Setup]] · [[MapLink Configuration]] · [[MapLink Transfer and Data]] · Overview: [[Map-Link]]
