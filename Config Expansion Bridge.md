# Config: Expansion Bridge

The **Expansion Bridge** ("ExpBridge") connects DME-WAR's faction and rank system to **DayZ Expansion**. It does two things:

1. **Gated trading** — it can lock Expansion **Market** categories, individual items, and traders behind a **faction** (EAST/WEST) and/or a **minimum rank**. A player who is the wrong faction or too low rank is refused at the trader with a yellow on-screen message.
2. **Quest rewards** — when a player completes a specific Expansion **Quest**, it can award **faction points** (which is how players rank up). This needs Expansion Quests to be installed.

This page documents all five ExpBridge config files for absolute beginners: every field with its plain-language effect, type, default, allowed values, an example, and a "if you want X, do Y" recipe. Each file section ends with a complete, copy-ready example.

**Before you edit anything, read [[Editing Configs]] first** — it covers JSON syntax, where the profile folder is, making backups, and when changes apply. Every time: **stop the server (or plan a restart) → back up the file → change only the value → save → restart.**

All five files live under `$profile:DeadmansEcho/War/ExpBridge/` and **auto-create with defaults on first server start.** So start once, stop, then edit.

> The `←` notes in the examples are teaching aids. **Real JSON has no comments** — delete every `←` note before saving.

| File | Purpose |
|------|---------|
| `ExpBridgeSettings.json` | One global switch for the whole bridge (selling behaviour) |
| `categorykey.json` | Lock whole market **categories** to a faction/rank |
| `ItemKey.json` | Lock individual **items** to a faction/rank |
| `traderkey.json` | Lock whole **traders** to a faction/rank |
| `questhook.json` | Award faction points when a quest is completed |

---

## The two building blocks: Faction and Rank

Almost every rule below uses the same two ideas, so learn them once.

**Faction** is one of:

| Value | Meaning |
|-------|---------|
| `"EAST"` | Player must belong to the EAST faction |
| `"WEST"` | Player must belong to the WEST faction |
| `""` (empty text) | Any faction is accepted (no faction requirement) |

> A **NEUTRAL** player (someone who has not joined a faction yet) is **always refused** by any market gate that has a rule for that category/item/trader — even if the rule's faction is empty and `MinRank` is `0`. Gating is for faction members. See [[Faction System]].

**Rank** is a number from `0` to `6`. Players earn faction points and climb these ranks (see [[Faction System]]):

| `MinRank` | Rank name | Faction points needed |
|-----------|-----------|-----------------------|
| `0` | Neutral | 0 (no rank requirement) |
| `1` | Neuling | over 750 |
| `2` | Rekrut | 2000 |
| `3` | Gefreiter | 4000 |
| `4` | Veteran | 6000 |
| `5` | Offizier | 8000 |
| `6` | General | 10000 |

`MinRank` means "**this rank or higher**". `MinRank: 0` adds no rank requirement (but the NEUTRAL rule above still applies — the player must have picked a faction).

**How a market gate decides (same logic for category, item, and trader):**

1. If the file's `Enabled` is `0`, or there is **no rule** for this category/item/trader → **allowed**.
2. If the player is **NEUTRAL** → **denied**.
3. If the rule's `RequiredFaction` is set and the player's faction does not match → **denied**.
4. If the player's rank is **below** `MinRank` → **denied**.
5. Otherwise → **allowed**.

Anything you do **not** write a rule for is **not** restricted. You only list what you want to lock.

---

## 1. `ExpBridgeSettings.json`

- **Location:** `$profile:DeadmansEcho/War/ExpBridge/ExpBridgeSettings.json`
- **Class:** `DMEW_ExpBridgeSettingsData` (`DME_War/scripts/4_World/ExpBridge/DMEW_ExpBridgeSettings.c`)
- **Purpose:** One global option for the bridge.
- **Hot-reload:** Yes — supports server-side reload; otherwise restart (see [[Server Setup]]).

| Field | What it does | Type | Default | Values | Example |
|-------|--------------|------|---------|--------|---------|
| `AllowSellWithoutRank` | Whether players may **sell** items to traders even when their rank is too low for the gate. `0` = selling is also blocked by the rank rules; `1` = selling is always allowed (rank rules only restrict **buying**). | int (on/off) | `0` | `0` = block low-rank selling, `1` = always allow selling | `"AllowSellWithoutRank": 1` |

**If you want to…**

| Goal | Do this |
|------|---------|
| Let anyone sell but still gate buying by rank | Set `AllowSellWithoutRank` to `1` |
| Apply rank rules to selling too | Set `AllowSellWithoutRank` to `0` |

**Complete example (`ExpBridgeSettings.json`):**

```json
{
    "AllowSellWithoutRank": 0    ← 0 = rank rules also block selling, 1 = selling always allowed
}
```

---

## 2. `categorykey.json`

- **Location:** `$profile:DeadmansEcho/War/ExpBridge/categorykey.json`
- **Class:** `DMEW_CategoryKeyConfigData` (`DME_War/scripts/4_World/ExpBridge/DMEW_CategoryKeyConfig.c`)
- **Purpose:** Locks whole **Expansion Market categories** behind a faction/rank. A category is a market file such as `Ammo.json`, `Weapons.json`, etc.
- **Hot-reload:** Yes — supports server-side reload; otherwise restart (see [[Server Setup]]).

**The `CategoryKey` is the market category's file name, lowercased, without `.json`.** So the market file `Ammo.json` becomes the key `"ammo"`; `Weapons.json` becomes `"weapons"`. Matching is case-insensitive.

### Top level

| Field | What it does | Type | Default | Values | Example |
|-------|--------------|------|---------|--------|---------|
| `Enabled` | Master switch for **all** category rules in this file. | int (on/off) | `1` | `1` = rules active, `0` = ignore this file | `"Enabled": 1` |
| `Rules` | The list of category rules (see below). | array of objects | one example rule (`ammo`) | any number of rules | see example |

### Each rule in `Rules`

| Sub-field | What it does | Type | Default | Values | Example |
|-----------|--------------|------|---------|--------|---------|
| `CategoryKey` | Which market category this rule locks (lowercased file name). | text | `""` | e.g. `"ammo"`, `"weapons"` | `"ammo"` |
| `RequiredFaction` | Faction the player must be. Empty = any faction. | text | `""` | `"EAST"`, `"WEST"`, `""` | `"WEST"` |
| `MinRank` | Minimum rank (0–6) needed. | int | `0` | `0`–`6` (see rank table) | `1` |

**If you want to…**

| Goal | Do this |
|------|---------|
| Lock the ammo category to WEST, rank 1+ | Add a rule: `CategoryKey` `"ammo"`, `RequiredFaction` `"WEST"`, `MinRank` `1` |
| Lock a category to a rank but any faction | Set `RequiredFaction` to `""` and `MinRank` to the rank |
| Temporarily disable all category locks | Set `Enabled` to `0` |
| Stop locking one category | Delete that rule's `{ … }` block from `Rules` |

**Complete example (`categorykey.json`):**

```json
{
    "Enabled": 1,                    ← 1 = category rules active, 0 = off
    "Rules": [
        {
            "CategoryKey": "ammo",   ← the market file Ammo.json, lowercased
            "RequiredFaction": "WEST",  ← only WEST players
            "MinRank": 1             ← rank 1 (Neuling) or higher   (no comma after last field)
        }
    ]
}
```

---

## 3. `ItemKey.json`

- **Location:** `$profile:DeadmansEcho/War/ExpBridge/ItemKey.json` (note the capital **I** in the file name)
- **Class:** `DMEW_ItemKeyConfigData` (`DME_War/scripts/4_World/ExpBridge/DMEW_ItemKeyConfig.c`)
- **Purpose:** Locks **individual items** behind a faction/rank, no matter which category they sit in.
- **Hot-reload:** Yes — supports server-side reload; otherwise restart (see [[Server Setup]]).

**`ItemClassName` is the DayZ class name of the item** (the same name used in types.xml / market, e.g. `AK74`, `M4A1`). Matching is case-insensitive. Two example rules ship by default (AK74→EAST, M4A1→WEST).

### Top level

| Field | What it does | Type | Default | Values | Example |
|-------|--------------|------|---------|--------|---------|
| `Enabled` | Master switch for all item rules. | int (on/off) | `1` | `1` = active, `0` = off | `"Enabled": 1` |
| `Rules` | The list of item rules. | array of objects | two example rules | any number | see example |

### Each rule in `Rules`

| Sub-field | What it does | Type | Default | Values | Example |
|-----------|--------------|------|---------|--------|---------|
| `ItemClassName` | The item's DayZ class name. | text | `""` | any class name | `"AK74"` |
| `RequiredFaction` | Faction the player must be. Empty = any. | text | `""` | `"EAST"`, `"WEST"`, `""` | `"EAST"` |
| `MinRank` | Minimum rank (0–6). | int | `0` | `0`–`6` | `1` |

**If you want to…**

| Goal | Do this |
|------|---------|
| Restrict the AK74 to EAST, rank 1+ | Add a rule: `ItemClassName` `"AK74"`, `RequiredFaction` `"EAST"`, `MinRank` `1` |
| Make a high-tier gun General-only | Add a rule with `MinRank` `6` (faction as you like) |
| Lock an item to a rank but any faction | Set `RequiredFaction` to `""` |
| Stop restricting an item | Delete its rule from `Rules` |

**Complete example (`ItemKey.json`):**

```json
{
    "Enabled": 1,                        ← 1 = item rules active, 0 = off
    "Rules": [
        {
            "ItemClassName": "AK74",     ← DayZ class name of the item
            "RequiredFaction": "EAST",   ← only EAST players
            "MinRank": 1                 ← rank 1+ (Neuling)
        },
        {
            "ItemClassName": "M4A1",
            "RequiredFaction": "WEST",   ← only WEST players
            "MinRank": 1                 ← (no comma after last field / last entry)
        }
    ]
}
```

---

## 4. `traderkey.json`

- **Location:** `$profile:DeadmansEcho/War/ExpBridge/traderkey.json`
- **Class:** `DMEW_TraderKeyConfigData` (`DME_War/scripts/4_World/ExpBridge/DMEW_TraderKeyConfig.c`)
- **Purpose:** Locks a **whole trader** behind a faction/rank — a player who fails the check cannot use that trader at all.
- **Hot-reload:** Yes — supports server-side reload; otherwise restart (see [[Server Setup]]).

**`TraderKey` is the file name of the trader's Expansion market-trader JSON, without the `.json` extension.** Those files live in `$profile:ExpansionMod/Traders/` — so `Waffen_West.json` becomes the key `"Waffen_West"`, and the shipped example `"BitcoinTrader"` refers to `BitcoinTrader.json`. Matching is case-insensitive. To find the key you need, simply look at the file names in your `$profile:ExpansionMod/Traders/` folder.

### Top level

| Field | What it does | Type | Default | Values | Example |
|-------|--------------|------|---------|--------|---------|
| `Enabled` | Master switch for all trader rules. | int (on/off) | `1` | `1` = active, `0` = off | `"Enabled": 1` |
| `Rules` | The list of trader rules. | array of objects | one example rule (`BitcoinTrader`) | any number | see example |

### Each rule in `Rules`

| Sub-field | What it does | Type | Default | Values | Example |
|-----------|--------------|------|---------|--------|---------|
| `TraderKey` | The trader JSON's file name without `.json`. | text | `""` | any file name from `$profile:ExpansionMod/Traders/` | `"BitcoinTrader"` |
| `RequiredFaction` | Faction the player must be. Empty = any. | text | `""` | `"EAST"`, `"WEST"`, `""` | `"WEST"` |
| `MinRank` | Minimum rank (0–6). | int | `0` | `0`–`6` | `4` |

**If you want to…**

| Goal | Do this |
|------|---------|
| Lock a trader to WEST, rank 4+ (Veteran) | Add a rule: `TraderKey` your key, `RequiredFaction` `"WEST"`, `MinRank` `4` |
| Make a trader faction-only (any rank) | Set `RequiredFaction` and leave `MinRank` at `0` |
| Find the right `TraderKey` | List `$profile:ExpansionMod/Traders/` and take the file name without `.json` |
| Disable all trader locks | Set `Enabled` to `0` |

**Complete example (`traderkey.json`):**

```json
{
    "Enabled": 1,                          ← 1 = trader rules active, 0 = off
    "Rules": [
        {
            "TraderKey": "BitcoinTrader",  ← name of BitcoinTrader.json in $profile:ExpansionMod/Traders/
            "RequiredFaction": "WEST",     ← only WEST players
            "MinRank": 4                   ← rank 4+ (Veteran)   (no comma after last field)
        }
    ]
}
```

---

## 5. `questhook.json`

- **Location:** `$profile:DeadmansEcho/War/ExpBridge/questhook.json`
- **Class:** `DMEW_QuestHookConfig` (`DME_War/scripts/4_World/ExpBridge/DMEW_QuestHookConfig.c`)
- **Purpose:** When a player **completes an Expansion Quest** with a matching ID, award **faction points** — which is how players rank up (see [[Faction System]]).
- **Requires Expansion Quests.** This system is only active when the server is built with Expansion Quests present (`EXPANSIONMODQUESTS`). Without it, the file is ignored.
- **Hot-reload:** Yes — supports server-side reload; otherwise restart (see [[Server Setup]]).

The file has one list, `Entries`. Each entry links a **quest ID** to a **point reward** (and optionally a specific faction).

### Each entry in `Entries`

| Sub-field | What it does | Type | Default | Values | Example |
|-----------|--------------|------|---------|--------|---------|
| `ID` | The Expansion **quest ID** to react to (the ID from your quest definition). | int | `0` | your quest's ID (must be > 0) | `71` |
| `Faction` | Which faction the points go to. Empty means "the player's own faction". | text | `""` | `"EAST"`, `"WEST"`, `""` (use player's faction) | `""` |
| `FactionReward` | How many faction points to add on completion. | int | `0` | any positive number | `50` |

> **Recommended pattern:** create **one entry per quest ID** and set `Faction` to `""` so the reward goes to whichever faction the completing player belongs to. If two entries share the same `ID`, only the **last one loaded** is used for that ID — so avoid duplicate IDs unless you know that behaviour.

> **Note on the auto-created default file:** on first start the server writes **4 example entries** — ID `71` twice (once `WEST`, once `EAST`, 50 points each) and ID `210` twice (`WEST` + `EAST`, 150 points each). Because the quest index is keyed by `ID` with last-wins, the **`EAST` entry wins for both IDs** — the `WEST` duplicates are dead entries. These are placeholders: **replace them with your own quest IDs** (one entry per ID, `Faction` `""`) before relying on the file.

### Correct file format (important)

The loader expects an **object with an `Entries` list**, like the live/auto-generated file:

```json
{ "Entries": [ { "ID": 71, "Faction": "", "FactionReward": 50 } ] }
```

> The bundled sample `DME_War/ExampleConfigs/questhook.json` now uses this correct `{ "Entries": [ … ] }` shape (it was previously a bare array `[ { ... } ]`, which the loader does not accept). Always use the object-with-`Entries` form shown here — it matches what the server writes on first start.

**If you want to…**

| Goal | Do this |
|------|---------|
| Give 50 points for finishing quest 71, to the player's own side | Add one entry: `ID` `71`, `Faction` `""`, `FactionReward` `50` |
| Give a big reward for a hard quest | Add an entry with a higher `FactionReward` (e.g. `150`) |
| Send points to a fixed faction regardless of who finishes | Set `Faction` to `"EAST"` or `"WEST"` |
| Stop rewarding a quest | Delete its entry from `Entries` |

**Complete example (`questhook.json`):**

```json
{
    "Entries": [
        {
            "ID": 71,                ← Expansion quest ID
            "Faction": "",           ← empty = award the player's own faction
            "FactionReward": 50      ← add 50 faction points on completion
        },
        {
            "ID": 210,
            "Faction": "",
            "FactionReward": 150     ← harder quest, bigger reward  (no comma after last entry)
        }
    ]
}
```

---

## Where the files live, backups, and applying changes

All five files sit under your server's profile folder at `$profile:DeadmansEcho/War/ExpBridge/`. For where that folder is on disk, how to back up a file, the JSON syntax rules, and exactly when changes take effect (restart vs. hot-reload), see **[[Editing Configs]]**. For the full list of DME-WAR configs see [[Config Reference]]; for load order and the reload tool see [[Server Setup]]. The faction/rank system these gates depend on is explained in [[Faction System]].

**Related:** [[Editing Configs]], [[Config Reference]], [[Faction System]], [[Server Setup]]
