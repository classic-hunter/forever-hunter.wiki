# 🐺 Pet Fundamentals

Reference information for **Hunter pet behavior, progression, and combat mechanics in WoW Classic**.

---

## 😊 Happiness

Pet happiness affects pet damage.

| Happiness | Damage Modifier |
|---|---:|
| **Unhappy** | 75% |
| **Content** | 100% |
| **Happy** | 125% |

Each happiness level is approximately:

`350 Happiness`

At Loyalty Rank 6, happiness decays at approximately:

`0.7 Happiness every ~6 seconds`

This works out to roughly:

`~40 minutes per happiness level`

---

## 🍖 Feeding & Happiness

Feeding your pet increases happiness.

Appropriately leveled food gives the full happiness value.

Lower-level food gives approximately:

`50% Happiness`

---

## ❤️ Loyalty

Hunter pets have **6 loyalty ranks**.

| Rank | Loyalty | XP Required | Minimum Time |
|---|---|---:|---:|
| 1 | Rebellious | — | — |
| 2 | Unruly | 5% of Hunter XP required for current level | 0 min |
| 3 | Submissive | 5% | 30 min |
| 4 | Dependable | 5% | 45 min |
| 5 | Faithful | 5% | 60 min |
| 6 | Best Friend | 5% | 90 min |

Both the XP requirement and minimum time requirement must be met before gaining the next loyalty rank.

---

## 🎓 Training Points

Training Points are used to teach pet abilities and passive upgrades.

Formula:

`Pet Level × (Loyalty Level - 1)`

At level 60 and Loyalty 6:

`60 × 5 = 300 Training Points`

---

## ⚡ Focus

Pets use **Focus** for active abilities.

Observed focus regeneration:

`~25.5 Focus every 5.2 seconds`

Average:

`~4.9 Focus per second`

Observed tick range:

`~4.8–5.6 seconds`

Focus regenerates in periodic ticks rather than continuously.

---

## 🔁 Ability Autocast Priority

When multiple pet abilities are enabled for autocast, the pet prioritizes abilities from **left to right on the pet action bar**.

The left-most ability that:

- Is ready
- Has enough Focus
- Can currently be used

is attempted first.

This means action-bar placement can affect how your pet spends Focus.

---

## ⚔️ Pet Attack Types

Pet attacks behave similarly to player melee attacks.

### White Attacks

Normal pet auto attacks are **white attacks**.

### Yellow Attacks

Pet damaging abilities such as Bite and Claw behave as **yellow attacks**.

---

## 🛡️ Pet Class Behavior

Pets are treated as the **Warrior class** for applicable buff interactions.

---

## 🐾 Pet Attack Speed

Pet attack speed determines how frequently normal white attacks occur.

Different pets can have different base attack speeds.

Attack speed affects:

- Auto attack frequency
- Frenzy uptime
- Spell pushback
- On-hit effects

It does not change the Focus cost or cooldown of pet abilities.

---

# 🧮 Pet Attack Formulas

## 🐾 Pet Auto Attack

Pet auto attack damage is based on:

- Pet base DPS
- Pet Attack Power
- Pet swing speed
- Happiness
- Pet family modifier
- Talents
- Racial bonuses
- Gear bonuses

Formula:

`(PetBaseDPS + AP / 14) × HappinessMod × FamilyMod × UnleashedFury × BestialWrath × OrcCommandMod × BeastMasterMod × AQGearMod × PetSwingSpeed`

---

## 🦷 Pet Abilities

Pet damaging abilities use:

`RankDmg × HappinessMod × FamilyMod × UnleashedFury × BestialWrath × OrcCommandMod × BeastMasterMod × AQGearMod`

Unlike pet auto attacks, pet abilities do not use:

`PetSwingSpeed`

---

## 📊 Pet Damage Modifiers

| Modifier | Effect |
|---|---|
| `HappinessMod` | 75%, 100%, or 125% based on happiness |
| `FamilyMod` | Damage modifier based on pet family |
| `UnleashedFury` | Increased pet damage from talent |
| `BestialWrath` | Increased pet damage while active |
| `OrcCommandMod` | Orc Command racial pet damage bonus |
| `BeastMasterMod` | Beastmaster set pet damage bonus |
| `AQGearMod` | AQ set pet damage bonus |

---

## 👁️ Pet Range

Pets despawn when they move outside of the Hunter's **view range**.

---

## 📋 Quick Reference

| Mechanic | Behavior |
|---|---|
| **Happy** | 125% damage |
| **Content** | 100% damage |
| **Unhappy** | 75% damage |
| **Happiness Level Size** | ~350 Happiness |
| **Loyalty 6 Happiness Decay** | ~0.7 every ~6 sec |
| **Time per Happiness Level** | ~40 min |
| **Lower-Level Food** | ~50% Happiness value |
| **Loyalty Ranks** | 6 total |
| **Training Points** | Pet Level × (Loyalty - 1) |
| **Level 60 / Loyalty 6** | 300 Training Points |
| **Focus Regen** | ~25.5 Focus every ~5.2 sec |
| **Average Focus Regen** | ~4.9 Focus/sec |
| **Autocast Priority** | Left-most ready ability has priority |
| **Pet Auto Attacks** | White attacks |
| **Pet Abilities** | Yellow attacks |
| **Pet Class** | Warrior for applicable buff interactions |
| **Pet Despawn** | Outside Hunter view range |