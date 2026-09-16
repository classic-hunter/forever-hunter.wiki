# 🐺 Pets

Reference information for **Hunter pets in WoW Classic**.

---

## ❤️ Pet Loyalty

Hunter pets have **6 loyalty ranks**.

| Rank | Loyalty | XP Required | Time Required |
|---|---|---:|---:|
| 1 | Rebellious | — | — |
| 2 | Unruly | 5% of Hunter XP required for current level | 0 minutes |
| 3 | Submissive | 5% of Hunter XP required for current level | 30 minutes |
| 4 | Dependable | 5% of Hunter XP required for current level | 45 minutes |
| 5 | Faithful | 5% of Hunter XP required for current level | 60 minutes |
| 6 | Best Friend | 5% of Hunter XP required for current level | 90 minutes |

Both the **XP requirement** and **minimum time requirement** must be met before the pet can gain the next loyalty rank.

---

## 😊 Pet Happiness

Pet happiness affects pet damage.

| Happiness | Damage Modifier |
|---|---:|
| Unhappy | 75% |
| Content | 100% |
| Happy | 125% |

A **Happy** pet deals the most damage.

---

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

Unlike pet auto attacks, these abilities do not use `PetSwingSpeed`.

---

## 📊 Pet Damage Modifiers

| Modifier | Effect |
|---|---|
| `HappinessMod` | 75%, 100%, or 125% based on happiness |
| `FamilyMod` | Damage modifier based on pet family |
| `UnleashedFury` | Increased pet damage from talent |
| `BestialWrath` | Increased pet damage while active |
| `OrcCommandMod` | 5% increased pet damage |
| `BeastMasterMod` | 3% increased pet damage from Beastmaster set bonus |
| `AQGearMod` | 3% increased pet damage from AQ set bonus |