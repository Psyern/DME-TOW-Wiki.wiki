# MapLink Protection and Blacklist

Two guard systems: **arrival protection** (anti-spawnkill) and the **per-destination item blacklist** (economy separation between servers).

---

## Arrival protection

Configured per spawn point via `ProtectionTime` (seconds) — see [[MapLink Configuration]].

While active:

- **God mode** (`SetAllowDamage(false)`) on the server.
- **Weapon raise and melee are locked** (`OverrideRaise` / `OverrideMeleeEvade` plus `DayZPlayerMeleeFightLogic_LightHeavy.HandleFightLogic` returning early), and `ActionUnpin` is blocked so a protected player cannot pull a grenade pin — they can neither deal nor take damage.
- The client shows the **UnderProtectionInfo** countdown overlay (synced via `MAPLINK_UNDERPROTECTION`).
- The state is netsynced (`m_MapLink_UnderProtection`), so other mods can query `IsUnderMapLinkProtection()`.

Protection ends when the timer expires — or immediately if the player **suicides** (damage is re-enabled so the suicide works; prevents protection abuse).

**Interplay with admin tools:** when protection expires, the overlay, the netsynced flag and the weapon/melee locks always clear — but `SetAllowDamage(true)` is only issued if no other system claims god mode. Checked at runtime in `RemoveProtectionSafe()` (compile-gated per mod): VPPAdminTools godmode, ZomBerry godmode, Dr. Jones Trader safezone, TraderPlus safezone. Inside those, MapLink leaves `AllowDamage` untouched.

**Base-raid guard:** while a player is mid-transfer, the kit-disassembly actions (Shelter/Fence/Watchtower/TerritoryFlag kits) are blocked for them — no dismantling in the death-window between redirect and body cleanup.

---

## Per-destination item blacklist

Each server entry has an `ItemBlacklist` (string array). Before any transfer **to** that server the traveling player's whole inventory (including hands) is checked.

**Matching, per pattern (case-insensitive):**

1. **Substring** — pattern `nvg` blocks `NVGoggles`, `Expansion_NVG…`, etc.
2. **Inheritance** — pattern `Rifle_Base` blocks every class that `IsKindOf` it.

Empty patterns are ignored. First hit wins.

**Enforcement happens twice:**

- **Client (UX):** in the transfer menu the destination button turns red/`BLOCKED` if the player currently carries a blacklisted item; clicking explains which item blocks (display name is resolved from config).
- **Server (authority):** the travel request re-checks and denies with a notification — a modified client cannot bypass the list.

**Notes:**
- Broad substring patterns are dangerous: `mag` would also block `Magnum`. Prefer inheritance patterns (base classes) for whole categories.
- The blacklist protects the **destination**, not the source: players can bring items *back* unless the return server also lists them.
- Blacklisted items are **not deleted** — travel is simply refused until the player drops/stashes them.

---

**Next:** [[MapLink Troubleshooting]] · Flow: [[MapLink Transfer and Data]] · Overview: [[Map-Link]]
