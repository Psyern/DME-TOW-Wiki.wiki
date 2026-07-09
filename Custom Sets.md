# Custom Sets

`DME_Custom_Sets` (internal prefix **DMECS**) is a server-authoritative, JSON-driven equipment-set system. Wearing matching pieces of a themed gear set grants stat bonuses; wearing the corrupted variant adds penalties. Those bonuses and penalties are drawn from the project's **"Boon & Bane"** modifier catalogue — the full list of player values the mod family can raise (a *boon*) or lower (a *bane*) through gear, sets, trinkets, faction bonuses or status effects, applied through a Terje adapter. Set pieces are not world loot: they drop exclusively from [[Boss System]] reward crates.

> **Reality check:** only **6 of the catalogued modifiers are wired to a live in-game effect** today. The remaining resistance-style modifiers and all corrupted penalties are recorded in the ledger but currently no-op, because Terje's public API exposes no resistance lane. See [Modifier reference](#modifier-reference) below.

---

## Set anatomy

DMECS ships **five sets**, each with **six clothing slots** in **four quality tiers**:

- **Sets:** Tank, Assault, Recon, Medic (Medic-Survival), Hazmat (Hazmat-Bio)
- **Slots:** Helmet, Vest, Jacket, Pants, Gloves, Boots
- **Qualities:** Poor, Normal, Epic, Corrupted

| Set | Theme | Full-Set ability (6/6) | Design intent |
|-----|-------|------------------------|---------------|
| **Tank** | Damage-soak | `Juggernaut` | First heavy hit deals strongly reduced shock damage |
| **Assault** | Aggressive push | `AdrenalineRush` | Auto-triggered adrenaline at low HP |
| **Recon** | Stealth / scout | `GhostProtocol` | Cold-Blooded (thermal signature) permanently on |
| **Medic** | Support / heal | `FieldSurgeon` | Bandage effect doubled for self + allies |
| **Hazmat** | Anti-hazard | `ContainmentProtocol` | Radiation / biohazard block (short duration) |

> Full-Set abilities currently have **cooldown bookkeeping only** — no keypress, RPC, damage-hook or aggro trigger is wired yet. `MarkAbilityUsed` / `CanUseAbility` exist as the future hook-up contract.

---

## How a set is defined

The runtime config is auto-created on first boot and thereafter never rewritten while it parses cleanly:

- **Path:** `$profile:DeadmansEcho/CustomSets/dme_custom_sets.json`
- **Schema:** `Version = 1`

Each set entry carries three bonus mechanisms plus its slot item lists:

| Element | Purpose |
|---------|---------|
| `Slots[]` | Per slot: `ItemClasses` (one class-name list per quality), a `SlotBonus` (one modifier + per-quality `Values`) and a `CorruptedPenalty` |
| `SetBonuses[]` | Piece-count thresholds — e.g. 2 pieces → `+5% Pain Resistance` — each with a `Modifier`, `Value` and display `Label` |
| `FullSetAbility` | The 6/6 payoff: `AbilityId`, `DisplayName`, `CooldownSeconds`, `Description` |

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
    "FullSetAbility": { "AbilityId": "Juggernaut", "DisplayName": "Juggernaut", "CooldownSeconds": 90,
                        "Description": "First heavy hit deals strongly reduced shock damage." }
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

Bonuses and penalties are dispatched through the singleton `DMECS_TerjeAdapter`, which keeps a `uid → modifier → sourceId → value` ledger (SUM or MAX stacking) so an unequip cleanly removes only that piece's contribution. Of the ~18 spec modifiers, these are the wired ones:

### Live (WORKS)

| Modifier | Terje setter used |
|----------|-------------------|
| `Adrenalin` | `SetAdrenalinValue(v)` |
| `BloodRegen` | `SetBloodRegen(v, v)` |
| `HealthGain` | `SetHealthExtraRegenTimer(v)` |
| `Hemostatic` | `SetHemostatic(min(v,1.0), v)` |
| `Immunity` | `SetImmunityGainValue(v, v)` |
| `Disinfected` | `SetDisinfectedHands(v)` |

### Recorded but inert (STUBBED)

Terje exposes only *inflict* and *cure* setters — no resistance lane — so these dispatch to a warn-log + no-op, but the source-id ledger is still populated so a future deeper integration is a one-file fix:

| Group | Modifiers |
|-------|-----------|
| Resistance-style | `Pain`, `Contusion`, `Hematomas`, `Wounds`, `Sepsis`, `Biohazard`, `Poison`, `Influenza`, `ZVirus`, `Rabies`, `Mind`, `PsionicScriptableAreas` |
| Corrupted penalties (via `ApplyPenalty`) | `StaminaRecovery`, `MaxStamina`, `Hunger`, `Thirst`, `MovementSpeed`, `WeaponSway`, `MindInstability`, `BleedChance`, `OverdoseRisk`, `ColdExposure`, `CarryWeight`, `InfectionRiskOutsideBio` |
| Unknown name | warn + no-op (default dispatch branch) |

**Count: 6 WORKS, 12 spec modifiers + all penalties STUBBED.** Realising the rest requires either overriding Terje modifier tick-handlers to scale incoming deltas, or re-mapping the spec onto Terje's cure setters as resistance proxies — decision pending.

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

With either kill-switch at `0`, injection returns early and no `[DMECS]` log lines fire. See [[Config Reference]] for the full field list.

---

**Related:** [[Boss System]] · [[Faction System]] · [[Config Reference]] · [[Server Setup]]
