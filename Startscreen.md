# Startscreen

`DME_Startscreen` drives the complete login, respawn and character-selection flow: server rules, name entry, character face, **faction choice**, loadout selection and map respawn. It is a fork of Terje's `TerjeStartScreen` (MIT), rebuilt under the `Psyerns*` namespace, decoupled from `TerjeCore`, given its own condition system, and wired into the DME_War [[Faction System]]. State persists in a per-player JSON profile, and the flow re-runs on death/respawn as configured.

The screen is a sequence of up to **8 pages**, each individually toggleable. The distinctive DME addition is the `faction` page (where Terje has a `skills` page) — the point at which the player picks EAST / WEST / NEUTRAL and the choice is written into their DME_War state.

---

## The pages

| # | Page | Purpose |
|---|------|---------|
| 1 | **Rules** | Server rules (Markdown), acceptance required |
| 2 | **Name** | First/last name, duplicate check, 3–16 char validation |
| 3 | **Face** | Character selection (27 configurable faces), conditional visibility |
| 4 | **Faction** | EAST / WEST / NEUTRAL choice — DME_War integration |
| 5 | **Loadout** | Gear selection: single-pick or points-based |
| 6 | **Map** | Spawn-point pick on the map with markers |
| 7 | **Overview** | Summary + character-delete option |
| 8 | **Loading** | Overlay while the loadout is spawned |

Pre-configured maps for the Map page: Chernarus+, Banov, Chiemsee, Deer Isle, Enoch (Livonia), Namalsk, Pripyat, Sakhal.

---

## Configuration

- **Server config:** `$profile:DeadmansEcho/StartScreen/config.json` (built from the repo Template XMLs on first boot; the runtime file wins over the templates thereafter)
- **Player profile:** `$profile:DME_Startscreen/Players/{steam64}.json` — stores name, chosen face, last loadout, last respawn, rules-accepted flag, cooldown timestamps and condition variables

Key page toggles:

| Setting | Default | Meaning |
|---------|---------|---------|
| `RulesPageEnabled` | `1` | Show rules page |
| `NamePageEnabled` | `1` | Show name entry |
| `FacePageEnabled` | `1` | Show character selection |
| `FactionPageEnabled` | `1` | Show faction choice |
| `FactionShowOnRespawn` | `1` | Re-show faction choice on every respawn |
| `LoadoutPageEnabled` | `1` | Show loadout selection |
| `MapPageEnabled` | `1` | Show map respawn |
| `OverviewPageEnabled` | `1` | Show overview page |
| `OnActiveGodMode` | `true` | God-mode while the startscreen is open |

---

## Faction, rank & spawn integration

The startscreen is where a player commits to a faction and where that commitment gates their loadouts and spawns. It reads and writes the DME_War [[Faction System]] directly:

- **Faction page** writes EAST / WEST / NEUTRAL (with a 7-day faction-change cooldown enforced via a `Timeout` condition).
- **Loadouts and respawns are condition-gated** by faction and rank, so a spawn point or kit only appears to eligible players.
- **Alignment sync** pulls the DME_War war-state on connect / respawn and normalizes it on faction change.

Two DME-specific condition types bridge the systems:

| Condition | Example | Meaning |
|-----------|---------|---------|
| `Faction` | `<Faction value="EAST" hideOwnerWhenFalse="1" />` | Faction check; hide the loadout/respawn entirely when false |
| `MinRank` | `<MinRank value="2" />` | Minimum rank (0 = Neutral … 6 = General) |

These plug into the DME_War APIs: `DMEW_FactionModule` (cooldown/time), `DMEW_Storage` (load/save per steam64), `DMEW_Ranks` (`GetRankIndex` / `GetRankName`) and `DMEW_PlayerBase` (`DMEW_GetFaction` / `DMEW_SetFactionByName` / `DMEW_SetAlignment`).

### Condition system

The 23-type condition system (Terje-compatible plus the DME extensions above) controls visibility and availability of loadouts, respawns and face options. It covers arithmetic (`Set`, `Sum`, `Subtract`, `Multiply`, `Divide`), comparison (`Equal`, `LessThen`, `GreaterOrEqual`, …), logic (`All`, `Any`, `One`, `Fail`) and specialized checks (`Timeout`, `SpecificPlayers`, `SkillLevel`, `SkillPerk`, `CustomCondition`). Variables carry a prefix that sets their persistence: `&` profile (survives death + restart), `%` session (lost on death), `$` computed system alias.

Loadouts, respawns and faces are authored in Template XMLs (`Loadouts.xml`, `Respawns_<map>.xml`, `Faces.xml`, `General.xml`). Loadout items support attributes like `classname`, `quantity`, `health`, `position` (`@Attachment:Slot`, `@InHands`, `@Cargo`), `ammoType`/`ammoCount` and `cost`, and `Selector` blocks (`RANDOM`, `SINGLE`, `MULTIPLE`) for choice or points spending.

---

## A6 SecureContainer compatibility

Optional (`#ifdef A6_SecureContainers`): while the startscreen is open, `RetrieveSecureContainer()` is blocked and the container plus its contents are protected during the loadout clear; once the flow finishes, the container is re-attached with its items intact. This keeps a player's secure container (and everything in it) alive across the respawn.

---

## Relationship to TerjeStartScreen

`DME_Startscreen` follows the same context-based page flow as Terje — the server decides the page order and the client only renders the current context; "Next" sends the page output back and the server builds the next context — but it is a standalone fork rather than a thin extension:

| Aspect | TerjeStartScreen | DME_Startscreen |
|--------|------------------|-----------------|
| Base | `modded class` on top of `TerjeCore` | TerjeCore base mirrored locally; no `TerjeCore` dependency |
| Middle page | `skills` | `faction` |
| Name page opens when | first **and** last name empty | **first name** empty (single-name logic) |
| Background | Vanilla loading-screen fallback | Own `ResolveBackgroundImage()` with `RANDOM` over `DME_Startscreen/data/*.edds` |
| Client menu open | opens each `OnUpdate` when none open | guard flag + wait timer + 60 s timeout, plus input/cursor restore |
| Persistence | Terje profiles / stats | `PsyernsPlayerProfile`, explicit StartScreen-progress flag + save |

Practical debugging consequence: compare **flow logic** against `TerjeStartScreen` first, **widget/command behaviour** against `TerjeCore`, but check **reconnect, profiles, faction, input-freeze and backgrounds** directly in `DME_Startscreen` — those areas are now self-contained.

---

**Related:** [[Faction System]] · [[Secure Container]] · [[Config Reference]] · [[Server Setup]]
