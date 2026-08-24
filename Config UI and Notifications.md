# Config: UI and Notifications

This page documents the four config files that control **name-tag display** and **server notifications** in DME-WAR. It is written for absolute beginners: every field is explained in plain words, with its type, default, allowed values, an example, and a "if you want X, do Y" recipe. Each file section ends with a complete, copy-ready example.

**Before you edit anything, read [[Editing Configs]] first.** It explains what JSON is, the golden rules (commas, quotes, brackets), **where the profile folder is on your server**, how to make a backup, and when changes take effect. This page assumes you know that. In short, every time: **stop the server (or plan a restart) → make a backup copy → edit only the value → save → restart.**

All four files live under `$profile:DeadmansEcho/War/` and **auto-create with the defaults shown here the first time the server (or, for `UI.json`, the client) starts.** So start once, stop, then edit.

> **A note on the arrows in the examples:** the `←` comments in the example blocks are teaching notes. Real JSON does **not** allow comments — delete every `←` note before saving.

| File | Purpose | Side |
|------|---------|------|
| `UI.json` | Show/hide rank text and name tags in your own client | Client (each player) |
| `DME_Tags.json` | Nametag config: admin IDs, custom tags, icons, stars, render distance | Server |
| `war_webhook.json` | Discord webhook: announce zone captures and boss kills in a channel | Server |
| `teleport_config.json` | Fast-travel points (interact with an object to teleport) | Server |

---

## 1. `UI.json`

- **Location:** `$profile:DeadmansEcho/War/UI.json`
- **Class:** `DMEW_UISettings` (`DME_War/scripts/5_Mission/DMEW_UIConfig.c`)
- **Purpose:** Three on/off switches that control what **your own game client** draws for name tags.

**Important — this is a client file, not a server file.** It lives in the **player's** profile, and each player toggles these in-game via the Faction Book (the game writes the file for them). The **dedicated server never creates or reads it** — it will not appear in the server's `War` folder. As a server owner you usually leave this alone; it is documented here so players and testers understand it. Changes apply the next time that client loads.

All three values are **numbers**: `1` means on, `0` means off.

| Field | What it does | Type | Default | Values | Example |
|-------|--------------|------|---------|--------|---------|
| `ShowRankInNameTag` | Shows the faction **rank** text (e.g. "General") inside a player's name tag. | int (on/off) | `1` | `1` = show, `0` = hide | `"ShowRankInNameTag": 1` |
| `ShowOwnNameTag` | Shows **your own** name tag (only visible in 3rd person anyway). | int (on/off) | `1` | `1` = show, `0` = hide | `"ShowOwnNameTag": 0` |
| `ShowOtherNameTags` | Shows the name tags of **other** players. | int (on/off) | `1` | `1` = show, `0` = hide | `"ShowOtherNameTags": 1` |

**If you want to…**

| Goal | Do this |
|------|---------|
| Hide the rank text but keep names | Set `ShowRankInNameTag` to `0` |
| Stop seeing your own tag in 3rd person | Set `ShowOwnNameTag` to `0` |
| Play with no other-player tags at all | Set `ShowOtherNameTags` to `0` |
| Reset everything to normal | Set all three to `1` |

**Complete example (`UI.json`):**

```json
{
    "ShowRankInNameTag": 1,   ← 1 = show rank text in tags, 0 = hide it
    "ShowOwnNameTag": 1,      ← 1 = show your own tag (3rd person), 0 = hide
    "ShowOtherNameTags": 1    ← 1 = show other players' tags, 0 = hide  (no comma after last line)
}
```

---

## 2. `DME_Tags.json`

- **Location:** `$profile:DeadmansEcho/War/DME_Tags.json`
- **Class:** `DME_NameTagsConfig` (`DME_War/scripts/3_Game/DMENameTags/DME_NameTagsConfig.c`)
- **Purpose:** The **server-side** name-tag configuration: who is an admin, who is hidden, custom text tags (like `[OWNER]`), custom icons, star ratings, and how far away tags are drawn.
- **Hot-reload:** Yes — this file supports server-side hot-reload via the admin reload tool; otherwise a restart applies changes (see [[Server Setup]]). Behaviour that name tags produce on screen is described in [[Nametags and HUD]].

Players are identified by their **SteamID64** — the 17-digit number that starts with `7656119…`. Every "who gets this" list below is a list of those IDs.

### Top-level settings

| Field | What it does | Type | Default | Values | Example |
|-------|--------------|------|---------|--------|---------|
| `ConfigVersion` | Internal schema version. **Do not change by hand** — the mod uses it to auto-upgrade old files. | int | `6` | managed by mod | `"ConfigVersion": 6` |
| `MaxDistance` | How far away (in metres) another player's name tag is still drawn. | float | `50.0` | any positive number (metres) | `"MaxDistance": 75.0` |
| `ShowSelf` | Whether your own tag is allowed to render (works together with `UI.json` `ShowOwnNameTag`). | bool | `true` | `true` = yes, `false` = no | `"ShowSelf": true` |
| `DebugLevel` | Extra debug logging for troubleshooting tags. Leave at `0` for normal play. | int | `0` | `0` = off, higher = more logs | `"DebugLevel": 0` |

### Who-gets-what lists (arrays of SteamID64)

| Field | What it does | Type | Default | Example entry |
|-------|--------------|------|---------|---------------|
| `AdminSteamIDs` | SteamIDs treated as **admins** by the tag system. | array of text | `[]` (empty) | `"76561198000000001"` |
| `NoTagsSteamIDs` | SteamIDs whose tags are **hidden** (they show no name tag to others). | array of text | `[]` (empty) | `"76561198000000002"` |
| `Icon_Eye` | SteamIDs that get the **eye** icon on their tag. | array of text | `[]` | `"76561198000000003"` |
| `Icon_Bulb` | SteamIDs that get the **light-bulb** icon. | array of text | `[]` | `"76561198000000003"` |
| `Icon_Game` | SteamIDs that get the **controller/game** icon. | array of text | `[]` | `"76561198000000003"` |
| `Icon_Hand` | SteamIDs that get the **hand** icon. | array of text | `[]` | `"76561198000000003"` |
| `Icon_Tweet` | SteamIDs that get the **bird/tweet** icon. | array of text | `[]` | `"76561198000000003"` |
| `Stars_1` … `Stars_5` | SteamIDs that get **1 to 5 stars** shown on their tag (put an ID in the list for the number of stars you want them to have). | array of text (×5 lists) | `[]` | `"Stars_3": ["76561198000000004"]` |

### `CustomTags` — coloured text labels

An array of tag definitions. Each entry gives a **label** and a **colour**, plus the list of SteamIDs that wear it. Four defaults ship out of the box: `[OWNER]` (blue), `[ADMIN]` (red), `[MOD]` (green), `[VIP]` (yellow) — all with empty ID lists, so nobody wears them until you add SteamIDs.

| Sub-field | What it does | Type | Example |
|-----------|--------------|------|---------|
| `TagName` | The text shown in front of the name, e.g. `[OWNER]`. | text | `"[OWNER]"` |
| `TagColor` | The colour of the label, as a **signed ARGB integer** (see colour table below). | int | `-16776961` (blue) |
| `SteamIDs` | Who wears this tag. | array of text | `["76561198000000001"]` |

**Colour numbers (`TagColor`).** DayZ stores colours as one big signed number in `AARRGGBB` form (A = opacity). You do not have to calculate them — just copy a value from this table:

| Colour | `TagColor` value |
|--------|------------------|
| Blue | `-16776961` |
| Red | `-65536` |
| Green | `-16711936` |
| Yellow | `-256` |
| Cyan | `-16711681` |
| Orange | `-23296` |
| White | `-1` |
| Black | `-16777216` |

> Want a colour that isn't listed? Take your hex colour as `FFRRGGBB` (leading `FF` = fully opaque) and convert that 8-digit hex to a **signed 32-bit integer** with any online "hex to signed int32" converter. Paste the resulting negative number as `TagColor`.

### `CustomIcons` — custom icon images

An array of icon definitions. One default ships: a refresh icon (`set:dayz_gui image:icon_refresh`) with an empty ID list.

| Sub-field | What it does | Type | Example |
|-----------|--------------|------|---------|
| `IconPath` | The image reference, in DayZ `set:… image:…` imageset format. | text | `"set:dayz_gui image:icon_refresh"` |
| `SteamIDs` | Who shows this icon. | array of text | `["76561198000000001"]` |

**If you want to…**

| Goal | Do this |
|------|---------|
| Give yourself the `[OWNER]` tag | Find the `[OWNER]` block in `CustomTags`, put your SteamID64 into its `SteamIDs` list |
| Make a new custom tag colour | Add a new object to `CustomTags` with `TagName`, a `TagColor` from the table, and `SteamIDs` |
| Hide a player's tag completely | Add their SteamID64 to `NoTagsSteamIDs` |
| See tags from further away | Raise `MaxDistance` (e.g. `75.0` or `100.0`) |
| See tags only up close | Lower `MaxDistance` (e.g. `25.0`) |
| Give a player 3 stars | Add their SteamID64 to the `Stars_3` list |
| Give a player an eye icon | Add their SteamID64 to the `Icon_Eye` list |

**Complete example (`DME_Tags.json`):**

```json
{
    "ConfigVersion": 6,              ← do NOT change this by hand
    "MaxDistance": 50.0,             ← tags for other players draw within 50 m
    "ShowSelf": true,                ← true = your own tag may render, false = never
    "DebugLevel": 0,                 ← 0 = normal, higher = debug logging
    "AdminSteamIDs": [
        "76561198000000001"          ← this player is treated as admin
    ],
    "NoTagsSteamIDs": [],            ← players here show no tag at all
    "CustomTags": [
        {
            "TagName": "[OWNER]",    ← label text
            "TagColor": -16776961,   ← blue (see colour table)
            "SteamIDs": [ "76561198000000001" ]   ← who wears [OWNER]
        },
        {
            "TagName": "[ADMIN]",
            "TagColor": -65536,      ← red
            "SteamIDs": []
        },
        {
            "TagName": "[MOD]",
            "TagColor": -16711936,   ← green
            "SteamIDs": []
        },
        {
            "TagName": "[VIP]",
            "TagColor": -256,        ← yellow
            "SteamIDs": []
        }
    ],
    "CustomIcons": [
        {
            "IconPath": "set:dayz_gui image:icon_refresh",
            "SteamIDs": []
        }
    ],
    "Icon_Eye": [],
    "Icon_Bulb": [],
    "Icon_Game": [],
    "Icon_Hand": [],
    "Icon_Tweet": [],
    "Stars_1": [],
    "Stars_2": [],
    "Stars_3": [ "76561198000000004" ],   ← this player shows 3 stars
    "Stars_4": [],
    "Stars_5": []
}
```

---

## 3. `war_webhook.json`

- **Location:** `$profile:DeadmansEcho/War/war_webhook.json`
- **Class:** `WarWebhookConfig` (`DME_War/scripts/3_Game/WarWebhookConfig.c`; sender: `DME_War/scripts/4_World/WarWebhookService.c`)
- **Purpose:** Posts a message to a **Discord channel** on three events: a zone is **captured**, a zone is **sabotaged** by a bandit, and a **player is killed by a boss**. Turn it on, paste a webhook URL, and pick your text and colours.
- **Note on the "boss kill" message:** despite the field names, it fires when a **boss squad kills a player**, not when players kill a boss. The default text (`{PLAYER} was killed by '{BOSS}'!`) matches that behaviour.
- A zone that is **auto-neutralised** after 7200s without an ownership change also posts a *capture* message, with the player name `Banditen` and faction `Neutral`.
- **Hot-reload:** Yes — URL, templates, and colours are picked up on the next send after a server-side reload; otherwise restart (see [[Server Setup]]).

### How to get a Discord webhook URL (step by step)

A "webhook URL" is a private link that lets the server post messages into one Discord channel. To create one you need **Manage Webhooks** permission on the Discord server:

1. In Discord, go to **Server Settings** (click the server name → *Server Settings*).
2. Open **Integrations**.
3. Click **Webhooks** → **New Webhook**.
4. Give it a name and choose the **channel** the messages should appear in.
5. Click **Copy Webhook URL**. It looks like `https://discord.com/api/webhooks/1234567890/abcdEFgh...`.
6. Paste that link as the value of `WebhookURL` in this file (keep the double quotes).
7. Set `Enabled` to `true` and restart. Optionally set `SendTestOnServerStart` to `true` once to confirm a test message appears.

> Treat the webhook URL like a password. Anyone who has it can post to that channel. Do not share your config file publicly with the URL in it.

### Fields

| Field | What it does | Type | Default | Values | Example |
|-------|--------------|------|---------|--------|---------|
| `Enabled` | Master switch. If off, **nothing** is sent no matter what else is set. | bool | `false` (off) | `true` = on, `false` = off | `"Enabled": true` |
| `WebhookURL` | The Discord webhook link (see steps above). Empty = nothing is sent. | text | `""` | a full Discord webhook URL | `"https://discord.com/api/webhooks/123/abc"` |
| `Username` | The name the message is posted under in Discord. | text | `"DeadmansEcho War"` | any text | `"War Report"` |
| `AvatarURL` | Optional image URL used as the poster's avatar. Leave empty for the webhook default. | text | `""` | an image URL, or empty | `"https://i.imgur.com/xxxx.png"` |
| `EmbedTitle` | Title line of the **zone-capture** message — and of the sabotage and startup-test messages, which reuse the same embed builder. | text | `"Zone eingenommen!"` | any text | `"Zone captured!"` |
| `ColorsHex` | Left border colour of the capture embed, chosen by faction. A small group of `"Faction": "#RRGGBB"` pairs. **Effectively not editable — see the known issue below.** | object (text→text) | `East #e6000f`, `West #0058e6`, `Neutral #ffeb0a` | hex colours `#RRGGBB` | see example |
| `MessageTemplate` | Body text of the zone-capture message. Supports placeholders. | text | `"Zone {ZONE} wurde eingenommen von Spieler {PLAYER} fuer Fraktion {FACTION}!"` | any text + placeholders | `"{ZONE} taken by {PLAYER} ({FACTION})"` |
| `SendTestOnServerStart` | Sends one test message each time the server boots (handy for checking the URL). | bool | `false` (off) | `true` = on, `false` = off | `"SendTestOnServerStart": true` |
| `TestMessageTemplate` | The text of that startup test message. | text | `"[TEST] Serverstart: Webhook OK ({TIME})"` | any text + `{TIME}` | `"[TEST] up at {TIME}"` |
| `BossKillEmbedTitle` | Title line of the **boss-kill** message (sent when a boss kills a player). | text | `"Boss Kill!"` | any text | `"A survivor has fallen!"` |
| `BossKillMessageTemplate` | Body text of the boss-kill message. Supports placeholders — `{PLAYER}` is the player who **died**, `{BOSS}` the boss that killed them. | text | `"{PLAYER} was killed by '{BOSS}'!"` | any text + placeholders | `"{BOSS} killed {PLAYER}"` |
| `BossKillColorHex` | Left border colour of the boss-kill embed. | text (hex) | `"#8B0000"` (dark red) | `#RRGGBB` | `"#FF0000"` |

**Placeholders** (the mod replaces these automatically):

| Placeholder | Replaced with | Used in |
|-------------|---------------|---------|
| `{ZONE}` | the zone name | `MessageTemplate` |
| `{PLAYER}` | the capturing player in `MessageTemplate`; the **killed** player in `BossKillMessageTemplate` | `MessageTemplate`, `BossKillMessageTemplate` |
| `{FACTION}` | the capturing faction | `MessageTemplate` |
| `{BOSS}` | the boss name | `BossKillMessageTemplate` |
| `{TIME}` | server timestamp | `TestMessageTemplate` |

**`ColorsHex` keys.** `East`, `West`, and `Neutral` (Neutral is also used for Bandits and for the startup test message). A **sabotage** message (BANDIT resets a zone to neutral) always uses a fixed dark colour (`#1A1A1A`) and ignores these; its body text is hard-coded too (`"Sabotage: <zone> wurde von <player> (BANDIT) auf NEUTRAL zurueckgesetzt."`) — only `EmbedTitle` still applies to it.

> **KNOWN ISSUE — custom `ColorsHex` values are reset on load.** The loader's migration step (`WarWebhookService.MigrateCfg`) not only fills in *missing* `East`/`West`/`Neutral` entries, it also **overwrites any entry whose value differs from the built-in default** and saves the file back. In practice this means editing `ColorsHex` does not work: your custom colour is replaced with the default (`East #e6000f`, `West #0058e6`, `Neutral #ffeb0a`) the next time the config is loaded. Until this is changed in code, faction embed colours are effectively fixed.

> **Note:** `EmbedTitle` and `MessageTemplate` are now **kept as you set them** — the loader only fills them in with defaults if you leave them empty. (In older builds these two were force-reset to defaults on every load; that was fixed. If either is blank, the built-in default is written back.)

**If you want to…**

| Goal | Do this |
|------|---------|
| Turn Discord reports on | Set `Enabled` to `true` **and** paste a real `WebhookURL` |
| Test that it works right now | Set `SendTestOnServerStart` to `true`, restart, check the channel, then set it back to `false` |
| Rename the bot | Change `Username` |
| Change the boss-kill wording | Edit `BossKillMessageTemplate` (use `{PLAYER}` and `{BOSS}`) |
| Change a faction's capture colour | **Currently not possible** — the loader resets edited `ColorsHex` values to the defaults (see the known issue above) |
| Turn everything off | Set `Enabled` to `false` (or clear `WebhookURL`) |

**Complete example (`war_webhook.json`):**

```json
{
    "Enabled": true,                               ← true = send, false = off
    "WebhookURL": "https://discord.com/api/webhooks/123456/abcdEFgh",  ← your Discord link
    "Username": "DeadmansEcho War",                ← poster name in Discord
    "AvatarURL": "",                               ← optional avatar image URL
    "EmbedTitle": "Zone eingenommen!",             ← your capture title (kept as set)
    "ColorsHex": {
        "Neutral": "#ffeb0a",                      ← yellow (also Bandits) — edits are reset, see known issue
        "West": "#0058e6",                         ← blue
        "East": "#e6000f"                          ← red
    },
    "MessageTemplate": "Zone {ZONE} wurde eingenommen von Spieler {PLAYER} fuer Fraktion {FACTION}!",  ← your capture body (kept as set)
    "SendTestOnServerStart": false,                ← true = send a test at boot
    "TestMessageTemplate": "[TEST] Serverstart: Webhook OK ({TIME})",
    "BossKillEmbedTitle": "Boss Kill!",
    "BossKillMessageTemplate": "{PLAYER} was killed by '{BOSS}'!",
    "BossKillColorHex": "#8B0000"                  ← dark red  (no comma after last line)
}
```

---

## 4. `teleport_config.json`

- **Location:** `$profile:DeadmansEcho/War/teleport_config.json`
- **Class:** `DMEW_TeleportConfig` (`DME_War/scripts/4_World/DMEW_TeleportConfig.c`)
- **Purpose:** Defines fast-travel points. A player walks up to the **tool object**, holds the interact action for **4 seconds** (fixed, not configurable), and is teleported to a **destination**. The default file ships with 4 points that form 2 round-trips.
- **The mod spawns the tool objects itself.** `DMEW_TeleportSpawner` creates one object per entry a few seconds after server start, at `ToolPos` with `ToolRotation`, and makes it non-takeable and immune to damage. You do **not** place them via an object spawner — just enter the coordinates here.
- **Who may use it:** teleporting is server-gated. The player must be **EAST or WEST** (NEUTRAL/BANDIT are refused) **and** their faction must currently own **at least 3 zones** ("Teleport locked. Your faction needs 3 zones."). A per-teleporter, per-player cooldown then applies, shortened by the number of zones the faction holds: 3 zones → 900s, 4 → 500s, 5 → 150s, 6 or more → 90s.
- **Hot-reload:** Yes — supports server-side reload; otherwise restart (see [[Server Setup]]).

The file has a single list called `Teleports`. Each entry is one teleport point.

### Coordinates

Positions are written as **text** in `"x, y, z"` form (comma **and** space between numbers). In DayZ, `x` and `z` are the map position and **`y` is the height**. The easiest way to get correct numbers is to stand where you want the object / destination and read your position from an admin tool or the debug menu.

| Field | What it does | Type | Default | Values | Example |
|-------|--------------|------|---------|--------|---------|
| `ToolObject` | The class name of the object that is spawned and interacted with. Only **`psyerns_handlock`** actually works — the teleport index and the hold action live on that class; any other class spawns but cannot be used. | text | `"psyerns_handlock"` | `"psyerns_handlock"` | `"psyerns_handlock"` |
| `ToolPos` | Where the tool object is spawned. | text `"x, y, z"` | `"0, 0, 0"` | any world coordinate | `"3704.38, 403.6, 6010.27"` |
| `ToolRotation` | The orientation of the tool object (`yaw, pitch, roll`). Only matters for lining the object up visually. | text `"x, y, z"` | `"0, 0, 0"` | degrees | `"137, 0, 0"` |
| `Destination` | Where the player is teleported **to**. | text `"x, y, z"` | `"0, 0, 0"` | any world coordinate | `"11829.9, 140.557, 12472.7"` |

**If you want to…**

| Goal | Do this |
|------|---------|
| Add a new teleport point | Add a new `{ … }` object to the `Teleports` list with all four fields, then restart (or hot-reload and restart to respawn the objects) |
| Make a two-way route | Add two entries: A→B and B→A (swap `ToolPos`/`Destination`) — each entry spawns its own tool object |
| Move an existing teleport's exit | Change that entry's `Destination` |
| Remove a teleport | Delete its `{ … }` block from the list (mind the commas) |

> The tool objects are spawned from this file at server start, so `ToolPos` **is** the object's position — there is nothing to place by hand. Note that a hot-reload only refreshes the data; already-spawned objects are not moved or removed, so position changes want a restart.

**Complete example (`teleport_config.json`):**

```json
{
    "Teleports": [
        {
            "ToolObject": "psyerns_handlock",        ← object you interact with
            "ToolPos": "3704.38, 403.6, 6010.27",    ← where that object stands (x, y=height, z)
            "ToolRotation": "137, 0, 0",             ← its orientation (yaw, pitch, roll)
            "Destination": "11829.9, 140.557, 12472.7"  ← where you arrive
        },
        {
            "ToolObject": "psyerns_handlock",        ← the return object at the other end
            "ToolPos": "11828, 141.7, 12473.5",
            "ToolRotation": "205, 0, 0",
            "Destination": "3705.79, 402.345, 6011.27"  ← sends you back  (no comma after last entry)
        }
    ]
}
```

---

## Where the files live, backups, and applying changes

Every file on this page sits under your server's profile folder at `$profile:DeadmansEcho/War/` (except `UI.json`, which is per-client). For the full explanation of where that folder actually is on disk, how to back a file up before editing, JSON syntax rules, and exactly when a change takes effect (restart vs. hot-reload), see **[[Editing Configs]]**. For the list of every DME-WAR config and load order, see [[Config Reference]] and [[Server Setup]].

**Related:** [[Editing Configs]], [[Config Reference]], [[Nametags and HUD]], [[Server Setup]]
