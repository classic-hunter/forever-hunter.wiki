# 🧮 Attack Formulas

Known Hunter attack formulas for **WoW Classic**.

---

## 🎯 Ranged Attacks

### Variables

| Variable | Description |
|---|---|
| `WeaponSpeed` | Base speed of the ranged weapon |
| `AmmoDPS` | DPS added by ammunition |
| `RAP` | Ranged Attack Power |
| `AverageWeaponDamage` | Average weapon damage |
| `Scope` | Bonus damage from a scope |
| `SlayingMod` | Damage bonus from Slaying talents |
| `RWSMod` | Ranged Weapon Specialization modifier |
| `SaygeDamageMod` | Darkmoon Faire Sayge damage buff |
| `SilithystBuff` | Traces of Silithyst damage modifier |
| `AimedShotBonus` | Bonus damage from Aimed Shot |
| `MultiShotBonus` | Bonus damage from Multi-Shot |
| `RankDmg` | Base damage listed for the ability rank |
| `SpellPower` | Spell damage contribution |
| `GSMod` | Multi-Shot talent modifier |
| `BarrageMod` | Barrage talent modifier |

Unless otherwise stated, ranged attacks are multiplied by:

`SlayingMod × RWSMod × SaygeDamageMod × SilithystBuff`

---

## 🏹 Auto Shot

`AmmoDPS × WeaponSpeed + (RAP / 14 × WeaponSpeed + Scope + AverageWeaponDamage)`

---

## 🎯 Aimed Shot

At max rank:

`AimedShotBonus = 600`

Formula:

`AmmoDPS × WeaponSpeed + (RAP / 14 × 2.8 + Scope + AverageWeaponDamage + AimedShotBonus)`

---

## 💥 Multi-Shot

At max rank:

`MultiShotBonus = 150`

Formula:

`GSMod × BarrageMod × (AmmoDPS × WeaponSpeed + (RAP / 14 × 2.8 + Scope + AverageWeaponDamage + MultiShotBonus))`

---

## 🌀 Scatter Shot

`(AmmoDPS × WeaponSpeed + (RAP / 14 × WeaponSpeed + Scope + AverageWeaponDamage)) × 0.5`

---

## ✨ Arcane Shot

`RankDmg + SpellPower × (1.5 / 3.5)`

At max rank:

`RankDmg = 183`

---

## 🐍 Serpent Sting

`RankDmg + SpellPower × (15 / 15)`

To calculate damage per tick:

`Total Damage / 5`

---

## 🌧️ Volley

`RankDmg + SpellPower × (1 / 3)`

---

# ⚔️ Melee Attacks

### Variables

| Variable | Description |
|---|---|
| `MHSwingSpeed` | Main-hand weapon speed |
| `OHSwingSpeed` | Off-hand weapon speed |
| `MHAverageDamage` | Average main-hand weapon damage |
| `OHAverageDamage` | Average off-hand weapon damage |
| `mAP` | Melee Attack Power |
| `RaptorBonus` | Bonus damage from Raptor Strike |
| `WindfuryAP` | Bonus Attack Power added to a Windfury attack |

Unless otherwise stated, melee attacks are multiplied by:

`SlayingMod × SaygeDamageMod × SilithystBuff`

---

## 🗡️ Main-Hand Swing

`mAP / 14 × MHSwingSpeed + MHAverageDamage`

---

## 🗡️ Off-Hand Swing

`(mAP / 14 × OHSwingSpeed + OHAverageDamage) × 0.5`

---

## 🌪️ Windfury Proc

`(mAP + WindfuryAP) / 14 × MHSwingSpeed + MHAverageDamage`

---

## 🦖 Raptor Strike

At max rank:

`RaptorBonus = 140`

Formula:

`mAP / 14 × MHSwingSpeed + MHAverageDamage + RaptorBonus`

---

# 🐺 Pet Attacks

### Variables

| Variable | Description |
|---|---|
| `PetBaseDPS` | Pet base DPS before Attack Power |
| `AP` | Pet Attack Power |
| `HappinessMod` | Pet happiness modifier |
| `FamilyMod` | Pet family damage modifier |
| `UnleashedFury` | Unleashed Fury talent modifier |
| `BestialWrath` | Bestial Wrath damage modifier |
| `OrcCommandMod` | Orc Command pet damage modifier |
| `BeastMasterMod` | Beastmaster set damage modifier |
| `AQGearMod` | AQ set pet damage modifier |
| `PetSwingSpeed` | Pet attack speed |
| `RankDmg` | Base damage of the pet ability |

---

## 😊 Pet Happiness

| Happiness | Modifier |
|---|---:|
| Unhappy | 75% |
| Content | 100% |
| Happy | 125% |

---

## 🐾 Pet Auto Attack

`(PetBaseDPS + AP / 14) × HappinessMod × FamilyMod × UnleashedFury × BestialWrath × OrcCommandMod × BeastMasterMod × AQGearMod × PetSwingSpeed`

---

## 🦷 Pet Damaging Abilities

`RankDmg × HappinessMod × FamilyMod × UnleashedFury × BestialWrath × OrcCommandMod × BeastMasterMod × AQGearMod`