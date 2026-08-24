# Boss Figures (DME_Collection)

Collectible figures, one per boss. Each figure is a placeable item; a separate altar object
displays one of them in a socket.

> **Status 2026-08-24:** 13 of 16 figures exist. The mapping figure → boss is **not** doc-only:
> every figure's in-game description names its boss (`stringtable.csv`), and DME_War's altar
> config binds a figure class to each of the eleven altar bosses. See
> [the sources section](#where-the-mapping-comes-from) below.

## What exists

| Item | Count | Notes |
|------|------:|-------|
| Figures | 13 | `DME_Collection_Figur_01` … `_13` |
| Altar | 1 | `DME_Collection_Altar`, exactly one figure slot, no cargo |
| Textures | 14 | `figur_01.paa` … `figur_13.paa`, `figur_altar.paa` |
| Models | 14 | one `.p3d` per texture |

## Figure to boss

| # | Boss | Tree row |
|--:|------|----------|
| 01 | Grimlock | 2 |
| 02 | Deadeye | 3 |
| 03 | Scarecrow | 2 |
| 04 | Executioner | 3 |
| 05 | Havoc | 2 |
| 06 | Glukhar | 1 |
| 07 | Birdeye | 1 |
| 08 | Knight | 1 |
| 09 | Shturman | 1 |
| 10 | Tagilla | 1 |
| 11 | Warhound | 3 |
| 12 | Reaper | 2 |
| 13 | Viper | 3 |

Three bosses have **no figure yet**: **Overseer**, **Phantom** and **The King**. Figures are
intended for them, the files simply did not exist on 2026-08-24. The naming scheme is already
fixed by the existing pattern — `figur_14` … `figur_16` with classes
`DME_Collection_Figur_14` … `_16`.

Which number goes to which boss is no longer open: the altar config assigns
**14 → Overseer**, **15 → Phantom** and **16 → The King**. The King does get an ordinary
figure class, not a special object — `DME_Collection_Figur_16` is *produced* at the King
altar by combining the five end-of-chain figures (`_11`, `_13`, `_15`, `_04`, `_02`). Until
the three assets ship, the altars for SpawnID 3, 8 and 11 are rejected by the config
validation and stay unusable; SpawnID 11 additionally cannot work because Phantom's figure
is one of its ingredients.

## Where the mapping comes from

There are three sources, and they all agree with the table above.

**1. The in-game descriptions — complete, all 13.** `DME_Collection/stringtable.csv` gives every
figure its own `descriptionShort`, and each one opens with the boss's name: `FIGUR01_DESC`
starts "Grimlock — …", `FIGUR06_DESC` "Glukhar — …", `FIGUR13_DESC` "Viper — …". The
descriptions are translated into all 14 stringtable languages. This is the only source that
covers the five Row-1 figures (06–10).

**2. DME_War's altar config — the 11 altar bosses.** The altar system binds one
`RequiredFigure.ClassName` per boss, in code (`DMEBossSpawnLocationService.BuildDefaultConfig`,
SpawnID 1–11) and in the shipped template `DME_War/ExampleConfigs/BossSpawnLocation.json`.
That covers rows 2 and 3 plus The King, and it is where the reserved numbers 14/15/16 come from.

**3. The documentation.** `DME_Collection_Docs/BOSS_FIGUREN_ZUORDNUNG.md` carries the full table
with evidence: SHA-256 hashes of the renamed texture copies the server operator produced on
2026-08-24 (all 14 byte-identical to the shipped ones, copies deleted afterwards), and the
texture-to-model binding read out of the `.p3d` binaries rather than assumed from matching names.

What DME_Collection does **not** encode is the mapping in a *machine-readable* form: the file
names stay neutral (`figur_01`, `figur_02`, …), the class names carry no boss name, and nothing
in that mod's script or config links a figure to a boss other than the description text.

> Keep `BOSS_FIGUREN_ZUORDNUNG.md`: it is the only place that carries the *evidence* rather than
> just the result, and it is what makes the other two sources checkable against each other.

## The link to the boss system

Since 2026-08-24 there **is** a link, but only in one direction: the altar system in DME_War
reads figure class names as plain strings out of `BossSpawnLocation.json`. DME_War does not
know those classes at compile time and DME_Collection knows nothing about DME_War. A figure
is the key to its altar — it must sit in the altar's slot, and a successful summon costs
`HealthCostPerUse` durability.

What is still missing is the **other half**: nothing hands a figure out. Searching the mission
folder and the server profile for `DME_Collection` finds only the mod load list — no reward
entry, no loot table, no central-economy entry, and no boss drops one. The chains are
described in `DME_War_Docs/BOSS_ALTAR_SCHEMA.md` but are not implemented, so the altar system
cannot currently be entered at all. See [[Config Boss]].

## Altar

`DME_Collection_Altar` is a `Container_Base` with `scope = 1` — it is not spawnable through
the normal item lists and has to be placed deliberately. It has exactly **one** attachment
slot (`DME_Slot_Altar_Figur`) and **no cargo**, so it cannot hold several figures at once.

The boss altar of the new summon system is a different object, `DMEW_BossAltar` (and
`DMEW_BossAltar_King`), defined in DME_War — see [[Config Boss]]. It reuses the same slot name
`DME_Slot_Altar_Figur` so the existing figures fit without changes, and it reuses this mod's
model: `model = "dme_collection\models\altar.p3d"`. That model is the only one carrying the
figure proxy, so **DME_Collection has to load before DME_War** — without it the boss altar
stays model-less. `requiredAddons` was deliberately *not* extended, so DME_War still loads on
servers that do not run DME_Collection.

## Known quirks

- `DME_Collection_Figur_11` … `_13` have no script class of their own and fall back to the
  base class.
- All 13 figures share the same `displayName` (`"Collectible figure"`), so the item name gives
  no hint which one you are holding. The **description** does: it names the boss.
- Each figure has its own `descriptionShort`, and those texts are finished and fully translated
  — not placeholders.
- Figures have 150 hit points and are destructible. The altar system does **not** work in raw
  hitpoints: it reads durability as a percentage of max health, so `HealthCostPerUse: 20` gives
  five uses whether the class carries 150 or 100 hitpoints.

## Documentation

| Document | Content |
|----------|---------|
| `DME_Collection_Docs/BOSS_FIGUREN_ZUORDNUNG.md` | the authoritative mapping table with evidence |
| `DME_Collection_Docs/TECHNIK.md` | class hierarchy, scripts, persistence |
| `DME_Collection_Docs/SPIELERSICHT.md` | the same without class names |
| `DME_War_Docs/BOSS_FIGUREN_MECHANIK.md` | durability scale, cost per summon, destruction |


---

**Related:** [[Boss System]] · [[Boss Call and Spawn]] · [[Config Boss]] · [[Config Reference]] · [[Home]]
