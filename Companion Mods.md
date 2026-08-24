# Companion Mods

This page documents the **three smaller companion mods** that run alongside DME-WAR on the server. Their configs live in the server profile folder but were previously undocumented anywhere in this wiki:

| Mod | Purpose | Config file(s) |
|-----|---------|----------------|
| DME-VoteSystemV2 | Top-Games.net vote rewards | `$profile:PsysVoteSystem/Config.json` |
| PsyernsRadioShowV2 | Synchronized ingame radio stations | `$profile:DeadmansEcho/PsyernsRadioShow/psyernsradioshow.json` + `radio-child.json` |
| Psyerns_Framework | Server web framework (REST, alerts, whitelist, AuctionHouse) | `$profile:DeadmansEcho/PsyernsFramework/PsyernsFrameworkConfig.json` + `PsyernsAuctionHouseConfig.json` |

All files are **created automatically with defaults** on first server start — start the server once, then edit the file that appears. As always: stop the server, back up, edit, restart. See [[Editing Configs]].

---

## 1. DME-VoteSystemV2 — Vote Rewards

**Purpose:** rewards players for voting on **Top-Games.net**. The server polls the Top-Games API for new votes, credits a reward item (default: `Psyern_Object_DogeCoin`) as *pending* balance, and pays it out ingame. Weekly and monthly **top-voter rankings** get extra place rewards and can be announced via **Discord webhooks**. Admins manage the system through `#vote` chat commands (or a COT admin form when Community Online Tools is loaded).

**Config location:** `$profile:PsysVoteSystem/Config.json` (the "modern" path — this is what the live server uses)
**Legacy location:** `$profile:DeadmansEcho/voteconfig.json` — only read if the modern file does **not** exist. If neither exists, the modern file is created with defaults.
**Loaded:** server start (`Load()`, called from the mod's `MissionServer.OnInit()`), dedicated server only.
**Class in code:** `obfc_DMEVoteConfig` (`DME-VoteSystemV2/Scripts/3_Game/config/DMEVoteConfig.c`)

> The mod's source classes carry the `obfc_` / `obfm_` / `obfv_` obfuscation prefixes (class / method / variable). Only the JSON field names below matter for editing the config — they are **not** prefixed.

> **Which folder is which?** The mod uses **two** profile folders: `$profile:PsysVoteSystem/` holds only the config, while `$profile:DeadmansEcho/Votes/` holds all runtime state (`database.json` + one JSON per player). The config field `ProfileFolderName` (default `"DeadmansEcho"`) is declared but currently **unused** — all state paths are hardcoded to `DeadmansEcho`. Changing it has no effect.

### Fields

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `ApiBaseUrl` | string | `"https://api.top-games.net"` | Top-Games API host. Scheme + host only — a trailing slash or an accidental `/v1/...` path is stripped automatically at load (with a log warning). |
| `ApiKey` | string | `""` | Top-Games **server token** — the authoritative key. Also used to derive the ranking endpoint if `PlayersRankingEndpoint` is empty (`/v1/servers/<ApiKey>/players-ranking`). |
| `ServerToken` | string | `""` | **Legacy alias** for `ApiKey`. If non-empty it overwrites `ApiKey` at load. |
| `PlayersRankingEndpoint` | string | `""` | API path (relative to `ApiBaseUrl`) for the players-ranking poll. Leave empty to auto-derive from `ApiKey`. |
| `PlayerRankingUrl` | string | `""` | **Legacy alias** — old full-URL form. If non-empty, the `ApiBaseUrl` prefix is stripped and the remainder overwrites `PlayersRankingEndpoint`. |
| `DiscordWebhookBase` | string | `"https://discord.com/api/webhooks/"` | Base URL prepended to the webhook paths below. |
| `DiscordWebhookPath` | string | `""` | **Legacy** single webhook path. Used as fallback for weekly **and** monthly if the specific paths are empty. |
| `DiscordWebhookPathWeekly` | string | `""` | Webhook path (`<id>/<token>`) for the weekly top-voter announcement. |
| `DiscordWebhookPathMonthly` | string | `""` | Webhook path for the monthly top-voter announcement. |
| `WebhookContextUrl` | string | `""` | **Legacy alias** for `DiscordWebhookBase` — overwrites it if non-empty. |
| `WebhookWeeklyAddress` | string | `""` | **Legacy alias** for `DiscordWebhookPathWeekly` — migrated if the new field is empty. |
| `WebhookMonthlyAddress` | string | `""` | **Legacy alias** for `DiscordWebhookPathMonthly` — migrated if the new field is empty. |
| `RewardItemClassName` | string | `"Psyern_Object_DogeCoin"` | Item class given as the vote reward. |
| `RewardItem` | string | `""` | **Legacy alias** for `RewardItemClassName` — overwrites it if non-empty. |
| `VoteRewardAmount` | int | `2` | Reward items credited per vote. |
| `RewardAmount` | int | `0` | **Legacy alias** for `VoteRewardAmount` — overwrites it if `> 0`. |
| `VoteCooldownHours` | int | `2` | Hours between reward-eligible votes per player. |
| `VoteReminderMinutes` | int | `0` | **Legacy alias** — if `> 0`, converted to hours (`ceil(min/60)`) and overwrites `VoteCooldownHours`. |
| `ProfileFolderName` | string | `"DeadmansEcho"` | Declared but **not used** by the current code (state paths are hardcoded). Reserved. |
| `MaxPendingReward` | int | `1000` | Cap on the pending reward balance any single player may accumulate. |
| `WeeklyFirstPlaceReward` | int | `15` | Extra reward for the weekly #1 top voter. |
| `WeeklySecondPlaceReward` | int | `10` | Extra reward for weekly #2. |
| `WeeklyThirdPlaceReward` | int | `5` | Extra reward for weekly #3. |
| `MonthlyFirstPlaceReward` | int | `25` | Extra reward for the monthly #1 top voter. |
| `MonthlySecondPlaceReward` | int | `20` | Extra reward for monthly #2. |
| `MonthlyThirdPlaceReward` | int | `15` | Extra reward for monthly #3. |
| `MessageColorSuccess` | int (ARGB) | `-256` | Chat color for success messages. `-256` = `ARGB(255,255,255,0)` (yellow). |
| `MessageColorInfo` | int (ARGB) | `-256` | Chat color for info messages (yellow). |
| `MessageColorWarning` | int (ARGB) | `-23296` | Chat color for warnings. `-23296` = `ARGB(255,255,165,0)` (orange). |
| `AdminSteam64Ids` | string[] | `[]` | Steam64 IDs allowed to use admin `#vote` commands (in addition to COT `DMEVote.Admin` permission holders). |
| `VoteLogLevel` | int | `0` | Log verbosity: `0` = errors only, `1` = info, `2` = debug. Applied at load. (Named `VoteLogLevel`, not `LogLevel`, because `LogLevel` collides with a type from another server mod.) |

### Legacy alias handling — `ApplyCompatibilityOverrides()`

Runs on **every load and save**. In order:

1. Re-initializes `AdminSteam64Ids` if the JSON left it null; sanitizes `ApiBaseUrl` (trailing slash / path fragments removed).
2. Every **non-empty legacy field wins** over its modern counterpart: `ServerToken` → `ApiKey`, `PlayerRankingUrl` → `PlayersRankingEndpoint` (base URL stripped), `RewardItem` → `RewardItemClassName`, `RewardAmount` → `VoteRewardAmount`, `VoteReminderMinutes` → `VoteCooldownHours`, `WebhookContextUrl` → `DiscordWebhookBase`, `WebhookWeeklyAddress`/`WebhookMonthlyAddress` → the weekly/monthly paths (only if those are still empty), then `DiscordWebhookPath` as last fallback for both.
3. **Psyerns_Framework sync:** the config registers/updates a `TopGames` endpoint in `PF_WebConfig` (see section 3). If the framework endpoint already has a `BaseUrl`/`ApiKey`, the **framework values win** and are written back into `ApiBaseUrl`/`ApiKey`/`ServerToken`. So once the framework is installed, maintain the Top-Games token in `PsyernsFrameworkConfig.json`.
4. If `PlayersRankingEndpoint` is still empty and `ApiKey` is set, it is derived as `/v1/servers/<ApiKey>/players-ranking`.

> **Practical rule:** set only the modern fields (`ApiKey`, `DiscordWebhookPathWeekly/Monthly`, `RewardItemClassName`, `VoteRewardAmount`, `VoteCooldownHours`) and leave every legacy field empty / `0`. A non-empty legacy field silently overrides your modern value on every restart.

### State files (do not edit while the server runs)

**`$profile:DeadmansEcho/Votes/database.json`** — global state, class `obfc_DMEVoteDatabase`:

| Field | Type | Meaning |
|-------|------|---------|
| `LastWeeklyResetTimestamp` | int | Timestamp (mod-internal UTC epoch) of the last weekly ranking reset. |
| `LastMonthlyResetTimestamp` | int | Timestamp of the last monthly reset. |
| `LastWeeklyResetWeek` | int | Week counter of the last weekly reset (guards against double resets). |
| `LastMonthlyResetMonth` | int | Month counter of the last monthly reset. |
| `AllPlayerSteamIDs` | string[] | All known player Steam64 IDs (Steam64 only — Bohemia IDs are cleaned out on load). |
| `SteamToBohemiaMap` / `BohemiaToSteamMap` | map | Steam64 ↔ Bohemia ID mappings (needed because the API keys by Steam64, the game by Bohemia ID). |
| `SteamToVoteNameMap` / `VoteNameToSteamMap` | map | Steam64 ↔ vote-site username mappings (created via `#vote linkme` / `#vote link`). |
| `LastSeenTimestampMap` | map | Steam64 → last successful connect/claim (Unix seconds). |
| `VoteNotFoundCountMap` | map | Steam64 → number of consecutive "vote not found" API answers. |
| `OfflineClaimCursor` | int | Round-robin position of the offline-claim poll, persisted so a restart cannot starve the cursor. |

**`$profile:DeadmansEcho/Votes/<Steam64>.json`** — one file per player, class `obfc_DMEPlayerVoteData`: `SteamID`, `BohemiaID`, `PlayerName`, `TotalVotes`, `LastKnownAPIVotes` (API counter watermark; a lower API value is treated as a monthly counter reset and re-synced without paying out), `WeeklyVotes`, `MonthlyVotes`, `PendingBitcoins` (unclaimed reward balance), `TotalBitcoinsReceived`, `LastVoteTimestamp`, `LastRewardTimestamp`, plus the deferred top-voter announcement fields `PendingWeeklyWinPlace` / `PendingWeeklyWinAmount` and `PendingMonthlyWinPlace` / `PendingMonthlyWinAmount` (place `0` = nothing pending, `1`–`3` = the place won; set at reset time and delivered on the winner's next login, because resets run at server start when winners are practically always offline).

### Chat commands (`#vote ...`)

The `#` prefix passes through Expansion chat to the vanilla handler. Public commands: `#vote linkme <votename>` (link your own vote-site name), `#vote status`, `#vote help`. Admin-only (COT permission `DMEVote.Admin` or `AdminSteam64Ids`): `#vote fake [n]`, `#vote reset weekly|monthly`, `#vote give <player> <n>`, `#vote poll` (force an API poll), `#vote link <player> <votename>`.

---

## 2. PsyernsRadioShowV2 — Radio Stations

**Purpose:** a multiplayer-synchronized radio system. Vehicles (any `CarScript`, radio menu via hotkey) and portable `TransmitterBase` radios (PersonalRadio, BaseRadio) play one of **7 preset stations** — West, East, DME, Enklave, LostSignal, FreeSpirit, Bandits. The server syncs only state (on/off, track ID, seek position, volume) via RPC; the audio itself ships as `.ogg` tracks inside the PBOs, so all players hear the same track at the same position, including late joiners. Powered radios attract zombies, and radio sound bypasses earplugs — both configurable.

**Main config:** `$profile:DeadmansEcho/PsyernsRadioShow/psyernsradioshow.json`
**Legacy location:** `$profile:DeadmansEcho/psyernsradioshow.json` — migrated to the new path automatically.
**Loaded:** on first `RadioConfig.GetInstance()` call; versioned (`ConfigVersion`, current `3`) with automatic migration of older files.
**Class in code:** `RadioConfigData` (`PsyernsRadioShowV2/Scripts/3_Game/RadioConfig.c`)

> The fields are booleans in code; `JsonFileLoader` writes them as `0` / `1` in the generated file. Both forms are accepted.

### Fields — `psyernsradioshow.json`

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `ConfigVersion` | int | `3` | Config schema version. Managed by the mod — do not change. Older files are migrated up automatically. |
| `GlobalVolume` | float | `0.8` | Master volume multiplier for all radio playback (0.0–1.0). |
| `DebugMode` | bool | `false` | Verbose `[PsyernsRadioShow]` logging. |
| `EarplugBypass` | bool | `true` | Radio sound ignores equipped earplugs (keeps full volume). |
| `RadioWestActive` | bool | `true` | Station 1 (West Radio) selectable in the radio menu. |
| `RadioEastActive` | bool | `true` | Station 2 (East Radio). |
| `RadioDMEActive` | bool | `true` | Station 3 (DME Radio). |
| `RadioEnklaveActive` | bool | `true` | Station 4 (Enklave Radio). |
| `RadioLostSignalActive` | bool | `true` | Station 5 (Lost Signal Radio). |
| `RadioFreeSpiritActive` | bool | `true` | Station 6 (Free Spirit Radio). |
| `RadioBanditsActive` | bool | `true` | Station 7 (Bandits Radio). |
| `ZombieAttractorEnabled` | bool | `true` | Server-side noise that draws infected to a playing radio. `false` = powered radios no longer attract zombies. Added in `ConfigVersion` 3 (performance fix); v2 files get these four fields on the next start. |
| `ZombieAttractorInterval` | float (seconds) | `4.0` | How often the noise is emitted. The interval doubles as the noise lifetime, so two noises never overlap. Higher = less server work. |
| `ZombieAttractorBaseMultiplier` | float | `0.5` | Strength multiplier of the emitted noise. |
| `ZombieAttractorPlayerRange` | float (meters) | `150.0` | Only emit when a player is within this range. `<= 0` disables the proximity check (noise is always emitted). |
| `DisableSeekForDebug` | bool | `false` | Debug only: disables the server-side seek-position sync (tracks start from 0 instead of the synced position). Leave off in production. |

### Child PBO — station/track overrides (`radio-child.json`)

The sibling mod **`PsyernsRadioShowV2Child`** replaces individual station tracks with custom `.ogg` files **without touching the main mod**. It must be loaded **after** `@PsyernsRadioShowV2`. Track overrides are baked into the child PBO (sound shaders in `config.cpp` + registration script), and a runtime profile config mirrors them:

**Runtime config:** `$profile:DeadmansEcho/PsyernsRadioShow/radio-child.json` (legacy: `$profile:DeadmansEcho/radio-child.json`, migrated). On load it is normalized against the PBO's baked-in track list and rewritten.
**Class in code:** `PRSChildProfileConfigData` (`PsyernsRadioShowV2Child/Scripts/3_Game/PsyernsRadioShowV2ChildProfileConfig.c`)

`tracks[]` entries (JSON keys are lowercase — they match the class members exactly):

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `trackKey` | string | — | Which station to override: `West`, `East`, `DME`, `Enklave`, `LostSignal`, `FreeSpirit`, `Bandits`. |
| `enabled` | bool (0/1) | `0` | `1` = the override for this station is active. |
| `displayName` | string | station name | Name shown in the radio menu. |
| `filename` | string | — | `.ogg` filename (without extension) inside the child PBO's `sound/` folder. |
| `duration` | float | `0.0` | Track length in **seconds** — must match the actual `.ogg` length, it drives the synced seek position. |
| `volume` | float | `0.5` | Per-track volume. |
| `range` | int | `120` | Audible range in meters. |

**Workflow (`GenerateConfig.ps1`):** edit `radio-child.json` in the child mod source folder (copy from `radio-child.json.example`), drop the `.ogg` files into `sound/`, run `.\GenerateConfig.ps1` — it regenerates `config.cpp` (sound shaders/sets) and `Scripts/3_Game/PsyernsRadioShowV2Child.c` (track registration) — then pack the PBO, deploy, restart. Full guide: `PsyernsRadioShowV2Child/GENERATOR_USAGE.md` and the `MANUAL_SETUP_*.md` files in the same folder. Note the **track content lives in the PBO**, so changing `filename`/`duration` in the live profile JSON alone is not enough — re-run the generator and repack.

---

## 3. Psyerns_Framework — Server Web Framework

**Purpose:** shared server-side framework used by the other companion mods (and the DME web integrations): REST/WebClient with named endpoints, Discord notifications, kill feed, alert system, whitelist, player lookup, leaderboard export and the AuctionHouse WordPress bridge. Since 2026-07 it also carries the `DME_Api` integration — that file (`DME_Api.json`) is documented in [[MapLink Setup]]. The framework ships its own full documentation (repo `Psyerns_Framework/README.md` and `data/PsyernsFrameworkConfig.example.md`), so this section stays short.

**Main config:** `$profile:DeadmansEcho/PsyernsFramework/PsyernsFrameworkConfig.json`
**Class in code:** `PF_WebConfig` (`Psyerns_Framework_V2/scripts/3_Game/Psyerns_Framework/Web/Config/PF_WebConfig.c` — the PBO folder is `Psyerns_Framework_V2`), versioned with auto-upgrade (`CURRENT_VERSION = 4`).
**Reference:** `PsyernsFrameworkConfig.example.json` in the repo root (commented).

Structure (booleans serialize as `0`/`1`):

- **Core:** `ConfigVersion`, `EnableDebugLogging`, `DefaultRetryCount` (3), `QueueMaxSize` (100), `EnableServerStartNotification`, `ServerStartDelaySeconds` (30), `ServerName`, `DiscordAvatarUrl`.
- **`Endpoints[]`** — named HTTP targets, each `{ Name, BaseUrl, ApiKey, Enabled, RateLimitMs }`. All four defaults — `WordPress`, `Discord`, `Leaderboard` and `TopGames` — are re-created by the framework itself on every load if missing; DME-VoteSystemV2 additionally fills and syncs the `TopGames` entry (see section 1). `WordPress` and `Leaderboard` deliberately share one auto-generated API key, because the WordPress plugin validates both against the same `pf_api_key`.
- **Feature toggles:** `EnableWhitelist`, `EnablePlayerLookup`, `EnableServerStatus` (+ `ServerStatusIntervalSeconds`), `EnableKillFeed` (+ `WebhookUrls[]`), `EnableDiscordEvents` (+ `DiscordWebhookId`/`DiscordWebhookToken`), `EnableAlertSystem`, `EnableServerStopNotification`, `EnableHeartbeat` (+ `HeartbeatIntervalSeconds`), `EnableModUpdateNotification`, `EnableQuestNotifications`.
- **`AlertRules[]`** — each `{ TriggerType, Radius, PosX, PosY, PosZ, WebhookUrl, MessageTemplate }` (e.g. `zone_enter` with `{playerName}`/`{posX}`/`{posZ}` placeholders).
- **`AdminIDs[]`** — Steam64 IDs for framework admin actions (e.g. ingame config reload).
- **Leaderboard export:** `EnableLeaderboardExport`, `LeaderboardExportIntervalSeconds` (600), `NinjinPlayersPath`, `LeaderboardMaxPlayers` (100); config v4 adds `EnablePlayerDetailsExport` plus Terje skill export (`EnableTerjeSkillsExport`, `TerjeSkillsPath`) — a live v3 file gains these fields automatically on the next start.

**AuctionHouse config:** `$profile:DeadmansEcho/PsyernsFramework/PsyernsAuctionHouseConfig.json` — deliberately a **separate sibling file** (class `PF_AH_Config`):

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `Enabled` | bool (0/1) | `0` | Turns the AuctionHouse ↔ WordPress sync on. |
| `WpUrl` | string | `"https://your-site.com"` | WordPress site URL (the Psyerns AuctionHouse plugin must be installed there). |
| `ApiKey` | string | `""` | API key matching the WordPress plugin settings. |
| `PushIntervalSeconds` | int | `30` | Upload interval to WordPress. Clamped to 10–3600. |
| `PollIntervalSeconds` | int | `10` | Download/poll interval. Clamped to 3–300. |
| `CurrencyMode` | string | `"Expansion"` | Which currency system the auction house uses. Empty resets to `"Expansion"`. |

---

**Related:** [[Home]] · [[Config Reference]] · [[Editing Configs]]
