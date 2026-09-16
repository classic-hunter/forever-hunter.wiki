# 📊 Stat Mechanics

Reference information for **Hunter stats in WoW Classic**.

---

## 🏃 Agility

Agility is the primary all-around Hunter stat.

For Hunters:

`1 Agility = 2 Ranged Attack Power`

`1 Agility = 1 Melee Attack Power`

Agility also increases:

- Critical Strike Chance
- Armor
- Dodge Chance

> **TODO:** Verify exact Agility required for 1% Crit at level 60.

---

## 🏹 Ranged Attack Power

Ranged Attack Power increases ranged weapon damage.

`14 Ranged Attack Power = 1 Ranged DPS`

Damage added per shot:

`RAP / 14 × Weapon Speed`

Example:

`140 RAP = 10 Ranged DPS`

With a 3.0 speed weapon:

`10 × 3.0 = 30 additional damage per shot`

---

## ⚔️ Melee Attack Power

Melee Attack Power increases melee weapon damage.

For Hunters:

`1 Agility = 1 Melee Attack Power`

`1 Strength = 1 Melee Attack Power`

`14 Melee Attack Power = 1 Melee DPS`

Melee Attack Power does **not** increase ranged weapon damage.

This is mainly relevant for:

- Melee weaving
- Raptor Strike
- Other melee attacks

---

## 🎯 Hit

Hit reduces your chance to miss.

Against a level 63 raid target with 300 Weapon Skill:

- Base Miss Chance: **8%**
- First 1% Hit from gear or talents is ignored
- Effective Hit Cap: **9%**

With 305 Weapon Skill:

- Miss Chance: **6%**
- The additional 1% Hit penalty no longer applies

See [[Ranged Attack Table]] for full details.

---

## 💥 Critical Strike

Critical Strike Chance increases the chance for attacks to critically hit.

Hunter Crit can come from:

- Agility
- Gear
- Talents
- Buffs
- Weapon Skill

Higher-level targets suppress Crit Chance.

Against a target 3 levels higher:

`Approximately -3% Crit`

Additional suppression can apply to Crit from gear, talents, and buffs.

See [[Ranged Attack Table]] for more information.

---

## 🧠 Intellect

Intellect increases maximum Mana.

`1 Intellect = 15 Mana`

Example:

`100 Intellect = 1500 Mana`

Intellect also increases Spell Critical Strike Chance.

> **TODO:** Verify exact Intellect required for 1% Spell Crit at level 60.

---

## ❤️ Stamina

Stamina increases maximum Health.

At normal high-level scaling:

`1 Stamina ≈ 10 Health`

Stamina does not directly increase damage.

---

## 👻 Spirit

Spirit increases Health and Mana regeneration.

For Hunters, its main value is regeneration rather than direct damage.

> **TODO:** Add exact Hunter Mana regeneration formula.

---

## 🗡️ Weapon Skill

At level 60, normal maximum weapon skill is:

`300`

A level 63 target has:

`315 Defense`

Weapon Skill affects Hit and Crit behavior against higher-level enemies.

### 300 Weapon Skill

`315 - 300 = 15`

- 8% base Miss Chance
- 9% effective Hit Cap

### 305 Weapon Skill

`315 - 305 = 10`

- 6% Miss Chance
- No extra 1% Hit penalty

See [[Ranged Attack Table]] for the full formulas.

---

## 📋 Quick Reference

| Stat | Effect |
|---|---|
| **1 Agility** | +2 RAP, +1 Melee AP, Crit, Armor, Dodge |
| **1 Strength** | +1 Melee AP |
| **14 RAP** | +1 Ranged DPS |
| **14 Melee AP** | +1 Melee DPS |
| **1 Intellect** | +15 Mana |
| **1 Stamina** | ~10 Health |
| **Hit** | Reduces chance to miss |
| **Crit** | Increases Critical Strike Chance |
| **Weapon Skill** | Improves Hit/Crit behavior vs higher-level targets |
| **Spirit** | Increases regeneration |

---

## 🔍 To Verify

- Agility required for 1% Crit at level 60
- Intellect required for 1% Spell Crit
- Exact Agility-to-Dodge conversion
- Exact Hunter Mana regeneration formula