# Boss Figures (DME_Collection)

Collectible figures, one per boss. Each figure is a placeable item; a separate altar object
displays one of them in a socket.

> **Status 2026-08-24:** 13 of 16 figures exist. The mapping figure → boss lives **only** in
> the documentation — see the warning at the bottom of this page.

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
`DME_Collection_Figur_14` … `_16`. Which number goes to which boss is still open, as is
whether The King gets an ordinary figure or something of its own.

## Where the mapping comes from — read this before deleting anything

The mapping above is **not** stored in any config, script or file name. The mod ships the
figures under neutral names (`figur_01`, `figur_02`, …) and nothing in the code links a figure
to a boss.

The server operator made the mapping visible on 2026-08-24 by placing renamed copies of the
textures in a temporary folder. Those copies were deleted afterwards. Their byte-identity with
the shipped textures was verified by SHA-256 before deletion, and the texture-to-model binding
was read out of the `.p3d` binaries rather than assumed from matching names.

> **`DME_Collection_Docs/BOSS_FIGUREN_ZUORDNUNG.md` is therefore the only remaining source of
> this information.** Losing that file loses the mapping. It is not redundant with this page —
> it carries the hashes, the class names and the evidence.

## Not connected to the boss system

There is currently **no technical link** between DME_Collection and DME_War. Searching the
mission folder and the server profile for `DME_Collection` finds only the mod load list — no
reward entry, no loot table, no central-economy entry. How a player is supposed to obtain a
figure is not defined anywhere in the code.

This matters for the altar system described in [[Config Boss]]: that system needs figures as
its currency, and the way they are handed out still has to be decided.

## Altar

`DME_Collection_Altar` is a `Container_Base` with `scope = 1` — it is not spawnable through
the normal item lists and has to be placed deliberately. It has exactly **one** attachment
slot (`DME_Slot_Altar_Figur`) and **no cargo**, so it cannot hold several figures at once.

The boss altar of the new summon system is a different object — see [[Config Boss]].

## Known quirks

- `DME_Collection_Figur_11` … `_13` have no script class of their own and fall back to the
  base class.
- All 13 figures share the same `displayName`; a player sees no number in-game, only the model.
- The string-table descriptions are placeholders.
- Figures have 150 hit points and are destructible.

## Documentation

| Document | Content |
|----------|---------|
| `DME_Collection_Docs/BOSS_FIGUREN_ZUORDNUNG.md` | the authoritative mapping table with evidence |
| `DME_Collection_Docs/TECHNIK.md` | class hierarchy, scripts, persistence |
| `DME_Collection_Docs/SPIELERSICHT.md` | the same without class names |
