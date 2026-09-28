# 🎯 Ranged Attack Table

Reference information for **Hunter ranged attack mechanics in WoW Classic**.

---

## 📌 Core Mechanics

- Base miss chance against an equal-level target is **5%**.
- Against a target **3 levels higher**, base miss chance is **8%**.
- Critical Strike chance is reduced by **1% per level** the target is above you.
- Ranged attacks use a **two-roll system**.
- Ranged attacks can be **blocked**.
- If the target has more than **10 Defense Skill** above your Weapon Skill, the first **1% Hit** from gear or talents is ignored.

---

## ❌ Miss Chance

### PvE

If:

`Target Defense - Attacker Skill >= 11`

Use:

`Miss Chance = 5% + (Target Level × 5 - Attacker Skill) × 0.4%`

If:

`Target Defense - Attacker Skill <= 10`

Use:

`Miss Chance = 5% + (Target Level × 5 - Attacker Skill) × 0.1%`

### Targets Below Level 10

`Miss Chance = Normal Miss Chance × (Target Level / 10)`

### PvP

`Miss Chance = 5% + (Player Defense - Attacker Skill) × 0.04%`

---

## 🏹 Weapon Skill

Against a level 63 target:

### 300 Weapon Skill

| Stat | Value |
|---|---:|
| Target Defense | 315 |
| Weapon Skill | 300 |
| Difference | 15 |
| Base Miss Chance | 8% |
| Effective Hit Cap | 9% |

Because the skill difference is greater than 10, the first **1% Hit** from gear or talents is ignored.

### 305 Weapon Skill

| Stat | Value |
|---|---:|
| Target Defense | 315 |
| Weapon Skill | 305 |
| Difference | 10 |
| Miss Chance | 6% |

The additional 1% Hit penalty no longer applies.

Because of this, **+5 Weapon Skill is roughly equivalent to 3% Hit** against a +3-level target.

---

## 💥 Critical Strike

Crit chance is reduced by:

**1% per target level above the player**

Against a +3-level target:

**-3% Crit**

There is also approximately **-1.8% Crit Suppression** on Crit gained from:

- Gear
- Talents
- Buffs

This does not include Crit gained from Agility.

Examples:

- **2% Bonus Crit → ~0.2% observed increase**
- **10% Bonus Crit → ~8.2% observed increase**

---

## 🛡️ Block

Ranged attacks can be blocked.

A block reduces damage by a flat amount based on the target.

Observed ranged Block chance:

**~4%**

---

## 🎲 Attack Results

A ranged attack can result in:

- Miss
- Hit
- Block (facing the front)
- Critical Strike

Ranged attacks use a **two-roll system**.

Observed Crit rate is approximately:

`Crit Chance × (1 - Miss Chance - Block)`

---

## 🧪 Test Results

### +3-Level Target — +5 Weapon Skill

| Stat | Value |
|---|---:|
| Hunter Level | 15 |
| Weapon Skill | 80 / 80 |
| Crit | 4.00% |
| Target Level | 20 |
| Attacks | 582 |

| Result | Percentage | Count |
|---|---:|---:|
| Hit | 93.13% | 542 |
| Crit | 0.86% | 5 |
| Miss | 6.01% | 35 |
| Block | 0.00% | 0 |

### +3-Level Target — Normal Weapon Skill

| Stat | Value |
|---|---:|
| Hunter Level | 10 |
| Weapon Skill | 50 / 50 |
| Crit | 4.66% |
| Target Level | 30 |
| Attacks | 566 |

| Result | Percentage | Count |
|---|---:|---:|
| Hit | 87.59% | 487 |
| Crit | 1.98% | 11 |
| Miss | 10.43% | 58 |
| Block | 0.00% | 0 |

---

## 📊 Quick Reference

| Scenario | Value |
|---|---:|
| Equal-level miss chance | 5% |
| +3-level miss chance | 8% |
| +3-level Hit cap at 300 Skill | 9% |
| +3-level miss chance at 305 Skill | 6% |
| Crit loss per target level | 1% |
| Crit suppression vs +3 target | 3% |
| Additional Crit suppression | Up to 1.8% |
| Approx. ranged Block chance | 4% |