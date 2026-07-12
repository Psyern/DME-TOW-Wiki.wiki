# Custom Sets

`DME_Custom_Sets` (internal prefix **DMECS**) is a server-authoritative, JSON-driven equipment-set system. Wearing matching pieces of a themed gear set grants stat bonuses; wearing the corrupted variant adds penalties. Those bonuses and penalties are drawn from the project's **"Boon & Bane"** modifier catalogue — the full list of player values the mod family can raise (a *boon*) or lower (a *bane*) through gear, sets, trinkets, faction bonuses or status effects, applied through a Terje adapter. Set pieces are not world loot: they drop exclusively from [[Boss System]] reward crates.

> **Reality check:** the catalogue is now substantially wired. **6 buff-lane modifiers** dispatch through Terje setters, **11 resistance axes** are mitigated live by the Wave-6 polling-delta service (`DMECS_TerjeResistanceService`), and the corrupted penalties are implemented across Waves 9a–9e (resistance inversion, drain amplification, sway, stamina hooks). See [Modifier reference](#modifier-reference) below for the exact routing.

---

## Set anatomy

DMECS ships **five sets**, each with **six clothing slots** in **four quality tiers**:

- **Sets:** Tank, Assault, Recon, Medic (Medic-Survival), Hazmat (Hazmat-Bio)
- **Slots:** Helmet, Vest, Jacket, Pants, Gloves, Boots
- **Qualities:** Poor, Normal, Epic, Corrupted

| Set | Theme | Full-Set ability (6/6) | Trigger (auto) | Effect |
|-----|-------|------------------------|----------------|--------|
| **Tank** | Damage-soak | `Juggernaut` | Incoming hit deals **>= 5 shock damage** (`EEHitBy`) | Restores **80 %** of that shock damage instantly; 90 s cooldown, 4 s active window |
| **Assault** | Aggressive push | `AdrenalineRush` | HP after a hit drops **below 60 %** of max | Full Terje adrenalin buff + pain wipe; 60 s cooldown, 10 s window |
| **Recon** | Stealth / scout | `GhostProtocol` | **Passive** — flag set/cleared whenever the full Recon set is worn | eAI loses aggro faster (flag on `PlayerBase`, read by the eAI target-information consumer) |
| **Medic** | Support / heal | `FieldSurgeon` | HP after a hit drops **below 40 %** of max | Recovery burst: +25 HP, +800 blood, 12 s hemostatic (no bleed), pain wipe — **also applied to every same-faction ally within 10 m** (NEUTRAL has no allies); 120 s cooldown |
| **Hazmat** | Anti-hazard | `ContainmentProtocol` | Terje **biohazard value >= 30** (server poll tick) | Radiation / Poison / Biohazard / Influenza resistance lifted to the 0.95 near-immunity cap for 30 s; 120 s cooldown |

> Trigger wiring is Wave 7 (`DMECS_AbilityTriggers`): the four auto-fire abilities are evaluated server-side (Tank/Assault/Medic in `EEHitBy`, Hazmat in the poll tick), gated by an explicit all-6-pieces check and then by the `DMECS_FullSetAbilityService.TryTrigger()` cooldown. Ghost Protocol is passive — no trigger event, no cooldown. Each fire sends a toast notification to the player.

---

## How a set is defined

The runtime config is auto-created on first boot and thereafter never rewritten while it parses cleanly:

- **Path:** `$profile:DeadmansEcho/CustomSets/dme_custom_sets.json`
- **Schema:** `Version = 1`

Each set entry carries four bonus mechanisms plus its slot item lists:

| Element | Purpose |
|---------|---------|
| `Slots[]` | Per slot: `ItemClasses` (one class-name list per quality), a `SlotBonus` (one modifier + per-quality `Values`) and a `CorruptedPenalty` (`PenaltyType`, `Value` — applied only when the worn piece is Corrupted quality) |
| `SetBonuses[]` | Piece-count thresholds — e.g. 2 pieces → `+5% Pain Resistance` — each with a `Modifier`, `Value` and display `Label` |
| `CombatBonuses[]` | Class-based combat buffs, each `{ PiecesRequired, BonusType, Category, Value, Label }`. Consumed by the damage resolver / handling hooks, **not** by the Terje adapter. `Value` is a signed fraction (`0.25` = +25 %). Empty for legacy configs (backward-compatible). |
| `FullSetAbility` | The 6/6 payoff: `AbilityId`, `DisplayName`, `CooldownSeconds`, `DurationSeconds`, `Description`. `DurationSeconds` (Wave 7) is the active-effect window after the trigger fires (`0` = instant/passive); the cooldown counts from the trigger moment. |

**`CombatBonuses[].BonusType` taxonomy** (case-sensitive, from `DMECS_CombatDefinition.c`): `WeaponDamage` (outgoing damage, optional `Category`), `HeadshotDamage` (only when the damage zone is Head), `WeaponHandling` (client sway/recoil scalar), `EffectiveHealthBonus` (incoming reduction via `1/(1+v)`), `IncomingDamageReduction` (flat incoming multiplier), `HazardProtection` (fans out into all four environmental resistance axes: Radiation + Poison + Biohazard + Influenza), `StatusEffectPower`, `SkillHaste`. Unknown types are skipped.

**`Category`** (only meaningful for `WeaponDamage`): `""` = global, `Rifle`, `Marksman`, `Shotgun`, `SMG`, `LMG`, `Signature`, plus reserved `Handgun` and `Melee`. Matching bonuses stack additively (`final multi = 1 + Σ values`).

```json
{
    "SetId": "Tank",
    "DisplayName": "Tank Set",
    "Slots": [
        {
            "SlotName": "Helmet",
            "ItemClasses": {
                "Poor":      [ "DMECS_Tank_Helmet_Poor" ],
                "Normal":    [ "DMECS_Tank_Helmet_Normal" ],
                "Epic":      [ "DMECS_Tank_Helmet_Epic" ],
                "Corrupted": [ "DMECS_Tank_Helmet_Corrupted" ]
            },
            "SlotBonus":       { "BonusType": "ShockContusionResistance", "Modifier": "Contusion",
                                 "Values": { "Poor": 5.0, "Normal": 8.0, "Epic": 12.0, "Corrupted": 15.0 } },
            "CorruptedPenalty": { "PenaltyType": "StaminaRecovery", "Value": -5.0 }
        }
    ],
    "SetBonuses":  [ { "PiecesRequired": 2, "Modifier": "Pain", "Value": 5.0, "Label": "+5% Pain Resistance" } ],
    "CombatBonuses": [
        { "PiecesRequired": 6, "BonusType": "EffectiveHealthBonus", "Category": "", "Value": 0.70, "Label": "+70% Health (effective)" },
        { "PiecesRequired": 6, "BonusType": "WeaponDamage", "Category": "LMG", "Value": 0.30, "Label": "+30% LMG Damage" }
    ],
    "FullSetAbility": { "AbilityId": "Juggernaut", "DisplayName": "Juggernaut", "CooldownSeconds": 90,
                        "DurationSeconds": 4,
                        "Description": "First heavy hit deals strongly reduced shock damage (4 s window)." }
}
```

**Detection** is server-side and event-driven: attach/detach inventory events flip a dirty flag, and a poll (`RefreshIntervalSeconds`, default 3 s) recalculates the active set, piece count and qualities per player, then re-applies bonuses through the adapter.

---

## Boon & Bane — the modifier catalogue

"Boon & Bane" is the design catalogue of every value the mod family can influence. A **modifier** is one named lever (e.g. `Pain`, `BloodRegen`, `MovementSpeed`); a slot bonus, set bonus or corrupted penalty each name one modifier and a numeric value. The catalogue spans these categories:

| Category | Example levers | Primary source |
|----------|----------------|----------------|
| Stamina | max stamina, sprint drain, regen, hold-breath, swim | Terje Athletic |
| Strength / carry | carry weight, encumbrance penalty, melee force | Terje Strength |
| Metabolism | calorie/hydration intake, hunger & thirst rate | Terje Metabolism |
| Health & healing | blood regen, wound healing, shock recovery, adrenaline | Terje Immunity + adapter |
| Damage & defence | impact/fall resistance, bone-break, attack speed/force | Terje + vanilla DamageZones |
| Diseases & resistances | poison, biohazard, intoxication, Z-virus, sepsis, rabies | Terje Immunity (resistance perks) |
| Mind (mental) | mind value, iron-mind, psionic-area damage | TerjeMedicine |
| Sleep | sleep value, fast-sleep | TerjeMedicine |
| Radiation | accumulated dose, sickness level, antirad, per-slot protection | TerjeRadiation |
| Stealth | quiet-step, cold-blooded, quiet-shooter, AI aggro | Terje Stealth |
| Combat | reload/sway, recoil, headshot multiplier, focus | Custom hooks + config |
| Survival / hunting / fishing | meat yield, skinning speed, fire, durability | Terje Survival/Hunting/Fishing |
| Medical | surgery, dressing speed, pharmacology, sterility | Terje Medicine |
| Environment / temperature | heat comfort, cold resistance, feet-warm, isolation | Vanilla + Terje |
| Sight / senses | cat-vision, shadow-tracker, tunnel-vision | Terje Stealth + vanilla PPE |
| Movement | movement speed, jump/swim/climb stamina | Terje + DMECS (stubbed) |
| Item & equipment | lifetime, wear rate, container capacity, battery drain | Vanilla + Terje |
| Faction / score | faction points, rank, boss-tree progress, reputation | DME_War + Expansion Hardline |

> Notation in the source doc: 🟢 boon (good for the player), 🔴 bane (bad — e.g. corrupted-item penalties), ⚪ neutral / context-dependent.

---

## Modifier reference

Buff-style bonuses are dispatched through the singleton `DMECS_TerjeAdapter`, which keeps a `uid → modifier → sourceId → value` ledger (SUM or MAX stacking) so an unequip cleanly removes only that piece's contribution. Resistance-style modifiers take a different route: they are accumulated into a per-player combat-state cache and consumed by the Wave-6 polling-delta service.

### Live — buff lane (Terje setters)

| Modifier | Terje setter used |
|----------|-------------------|
| `Adrenalin` | `SetAdrenalinValue(v)` |
| `BloodRegen` | `SetBloodRegen(v, v)` |
| `HealthGain` | `SetHealthExtraRegenTimer(v)` |
| `Hemostatic` | `SetHemostatic(min(v,1.0), v)` |
| `Immunity` | `SetImmunityGainValue(v, v)` |
| `Disinfected` | `SetDisinfectedHands(v)` |

### Live — resistance lane (Wave 6, `DMECS_TerjeResistanceService`)

Terje exposes no public resistance API, so DMECS mitigates **stat drift** instead: per poll tick and per axis, the service snapshots the last-seen Terje value and shaves back any "got worse" delta by the resistance fraction (`mitigatedDelta = delta × (1 − resistance)`). Eleven axes are wired:

| Axes | Direction handled |
|------|-------------------|
| `Pain`, `Contusion`, `Hematomas`, `Radiation`, `Poison`, `Biohazard`, `Influenza`, `Sepsis`, `ZVirus`, `Rabies` | Rising debuff — positive deltas are mitigated |
| `Mind` | Falling resource — negative deltas are mitigated |

Slot bonuses, set bonuses and the `HazardProtection` combat-bonus fan-out (Radiation + Poison + Biohazard + Influenza simultaneously) all feed the same lanes. Remaps: `Wounds` → Hematomas, `PsionicScriptableAreas` → Mind. Each axis is safety-capped at **±0.95** so no stack can make a wearer fully immune (and no corrupted config can amplify drift beyond ~95 %). Unknown modifier names remain a warn-log + no-op.

### Corrupted penalties (Waves 9a–9e)

A `CorruptedPenalty` fires only while the worn piece is **Corrupted** quality. Every `PenaltyType` in the shipped default config is wired, through four routes:

| Route | Wave | Penalty types | Mechanism |
|-------|------|---------------|-----------|
| Buff inversion | 9a | `HealthRegen` / `HealthRegeneration`, `Immunity`, `BloodRegen` | Negative value written into the same Terje-adapter ledger — cancels the matching slot/set buff |
| Resistance inversion | 9a / 9e | `PainResistance`, `MindStability` (signed, negative in config), `MindInstability`, `MindDebuffOccasional`, `Sepsis` (positive in config, sign-flipped) | Pushes the matching resistance axis **negative**, so the Wave-6 service *amplifies* the stat drift instead of mitigating it |
| Drain amplification | 9b | `Hunger`, `Thirst`, `HeatThirst`, `HungerThirst` (splashes into both lanes) | Extra per-tick water/energy drain injected in the server poll |
| Sway | 9c | `WeaponSway` | Subtracts from the `WeaponHandling` NetSync float (floored at 0) — cascades through sway, recoil and ADS hooks |
| Stamina hooks | 9d | `StaminaDrain`, `StaminaRecovery`, `MaxStamina` (conflated into slower recovery) | Modded `StaminaHandler.SetDepletionMultiplier` / `SetRecoveryMultiplier` multiply the DMECS factor in (recovery floored at ×0.05) |

Several originally-specced penalty types had no clean engine hook and were **substituted in Wave 9e** for equivalents in the wired pipeline: `MovementSpeed`/`CarryWeight` → `StaminaDrain`, `BleedChance` → negative `BloodRegen`, `OverdoseRisk`/`OverdoseSensitivity`/`PainSensitivity` → negative `PainResistance`, `ColdExposure` → `HungerThirst`, `InfectionRiskOutsideBioZone` → `Sepsis`, `FootInjuryRisk` → negative `StaminaRecovery`, `DirtyTreatmentSideEffect` → negative `Immunity`. Unknown penalty types are logged as deferred (no-op) with their source-id preserved.

---

## Terje-optional integration

DMECS is designed around Terje but does not hard-require the whole stack — the adapter is the single contact point, so a Terje rename hits one file. The config declares:

```cpp
requiredAddons[] = { "DZ_Data", "TerjeCore", "TerjeMedicine", "DME_War" };
```

Dependency direction is one-way: **`DME_Custom_Sets → DME_War`**. `DME_War` references no `DMECS_*` symbol and ships standalone; if DMECS is absent, boss crates simply contain their preset items with no set-drop and no error.

---

## Set items & boss drop

The 120 set items follow the pattern `DMECS_<SetId>_<Slot>_<Quality>` (5 × 6 × 4). Each inherits from a real FOG or NBC base clothing class (30 base classes total); quality is currently visible only through the `displayName` suffix. These items are **not** in `cfgeconomycore` or any `types.xml` — they spawn only via boss kill:

`DMECS_DropService.RollSetDropForBoss` → `DMECS_BossIntegration.InjectSetDrop` injects one rolled item into the [[Boss System]] reward crate (via the `GetOnRewardCrateBuiltInvoker()` ScriptInvoker) while the container still accepts inserts. Drop rules match by exact `BossClass`, then by `Row`, with per-quality chance bands (a sub-100 sum is an intentional no-drop rarity band). A VC-blocklist filters container-class items so nothing nests a virtual/secure container inside a crate.

Each `DropRules[]` entry (`DMECS_DropRuleDefinition`):

| Key | Type | Meaning |
|-----|------|---------|
| `BossClass` | string | Exact boss class override; `""` = generic row rule |
| `Row` | int | Boss-tree row this rule covers (used when `BossClass` is empty) |
| `PossibleSets` | string[] | Set IDs the roll may pick from (e.g. `"Tank"`, `"HazmatBio"`) |
| `PossibleSlots` | string[] | Slot names the roll may pick from (e.g. `"Helmet"`, `"Boots"`) |
| `QualityChances` | object | `{ "Poor": …, "Normal": …, "Epic": …, "Corrupted": … }` percentages; the shortfall to 100 is the no-drop chance |

Because the base classes are external, both base mods must load before `@DME_Custom_Sets`. Recommended `-mod=` chain:

```
... ;@DayZ-Expansion-AI;@Terje*;@CommunityFramework;@FOG;@NBC_Clothing;@DME_War;@DME_Custom_Sets
```

**`@DME_War` MUST load before `@DME_Custom_Sets`.** If a base clothing mod is missing, the affected subclasses fail to register and those rolls fall through to a warn-log (crate gets preset items only) — no crash.

---

## Config gating

Two flags in `GlobalSettings` gate the system; both must be `1` for set-drops to fire:

| Setting | Default | Purpose |
|---------|---------|---------|
| `EnableSystem` | `1` | Master kill-switch for the whole mod |
| `EnableBossDrop` | `1` | Kill-switch for boss-integration injection only |
| `DebugMode` | `1` | `[DMECS]` debug log lines (warn-level always prints) |
| `RefreshIntervalSeconds` | `3` | Inventory re-scan / bonus recalculation interval |

With either kill-switch at `0`, injection returns early and no `[DMECS]` log lines fire. For the full field list see the [set schema](#how-a-set-is-defined) and the [drop-rule schema](#set-items--boss-drop) on this page.

---

**Related:** [[Boss System]] · [[Faction System]] · [[Config Reference]] · [[Server Setup]]
