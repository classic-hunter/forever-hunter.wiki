# 🎯 Ranged Attack Table

Reference information for Hunter ranged attack mechanics in WoW Forever.

Hunter ranged attacks use a fundamentally different attack table from melee attacks. Most importantly, ranged attacks cannot be **Dodged, Parried, or Glancing Blows**, which makes Hunters unusually effective against higher-level targets.

This applies to both white ranged attacks such as Auto Shot and yellow ranged attacks such as Hunter shots.

---

## Summary

- Base ranged Miss chance against an equal-level target is **5%**
- Base Miss chance against a +3-level target is **8%**
- At a 15-point Defense / Weapon Skill gap, the first **1% Hit** from gear or talents is suppressed
- This makes the effective Hit cap against a +3-level target **9% at 300 Weapon Skill**
- At **305 Weapon Skill**, the +3-level Miss chance falls to **6%** and Hit suppression disappears
- Crit chance is reduced by **1% per level** the target is above the Hunter
- Against +3-level targets, Crit gained directly from talents, gear, buffs, and similar effects receives approximately **1.8% additional suppression**
- Ranged attacks cannot be Dodged, Parried, or Glance
- Ranged attacks can be Blocked when attacking from the front
- Ranged attacks use a **two-roll system**

---

# ❌ Miss Chance

Ranged Miss chance is determined by the difference between:

- the target's Defense Skill
- the Hunter's ranged Weapon Skill

For a normal creature:

> Defense Skill = Target Level × 5

---

## PvE

When:

> Target Defense - Attacker Weapon Skill ≤ 10

Miss chance is:

> Miss Chance = 5% + (Target Defense - Weapon Skill) × 0.1%

When:

> Target Defense - Attacker Weapon Skill ≥ 11

Miss chance is:

> Miss Chance = 5% + (Target Defense - Weapon Skill) × 0.2%

### Example: Equal-Level Target

A level 60 Hunter with 300 Weapon Skill attacking a level 60 target:

> Target Defense = 60 × 5 = 300

> Defense - Skill = 300 - 300 = 0

Therefore:

> Miss Chance = 5%

---

### Example: +3-Level Target

A level 60 Hunter with 300 Weapon Skill attacking a level 63 target:

> Target Defense = 63 × 5 = 315

> Defense - Skill = 315 - 300 = 15

Therefore:

> Miss Chance = 5% + (15 × 0.2)%

> Miss Chance = 8%

---

## Targets Below Level 10

Against creatures below level 10:

> Miss Chance = Normal Miss Chance × (Target Level / 10)

---

## PvP

Against another player:

> Miss Chance = 5% + (Player Defense - Attacker Skill) × 0.04%

The larger PvE penalty for large Defense / Skill differences does not use the same formula against players.

---

# 🏹 Weapon Skill

Weapon Skill has an unusually large effect against higher-level PvE targets because it influences both:

- base Miss chance
- Hit suppression

This becomes especially important against raid-level enemies.

---

## Hit Suppression

When the target has more than 10 Defense Skill above the Hunter's Weapon Skill, part of the Hunter's Hit from gear or talents is suppressed.

The suppression follows:

> Hit Suppression = (Target Defense - Weapon Skill - 10) × 0.2%

At a 15-point skill difference:

> (15 - 10) × 0.2% = 1%

This is the source of the familiar rule that the **first 1% Hit is ignored** against a +3-level target at normal Weapon Skill.

The suppression decreases as Weapon Skill approaches the target's Defense.

---

## +3-Level Target

Against a level 63 target with 315 Defense:

| Weapon Skill | Skill Difference | Base Miss | Hit Suppression | Effective Hit Cap |
|---:|---:|---:|---:|---:|
| 300 | 15 | 8.0% | 1.0% | **9.0%** |
| 301 | 14 | 7.8% | 0.8% | **8.6%** |
| 302 | 13 | 7.6% | 0.6% | **8.2%** |
| 303 | 12 | 7.4% | 0.4% | **7.8%** |
| 304 | 11 | 7.2% | 0.2% | **7.4%** |
| 305 | 10 | 6.0% | 0% | **6.0%** |

The large jump between 304 and 305 occurs because the Defense / Skill difference reaches 10 and switches to the lower Miss formula.

---

## 300 vs 305 Weapon Skill

At 300 Weapon Skill:

> Base Miss = 8%

> Hit Suppression = 1%

> Effective Hit Cap = 9%

At 305 Weapon Skill:

> Base Miss = 6%

> Hit Suppression = 0%

> Effective Hit Cap = 6%

This means +5 Weapon Skill is effectively worth approximately **3% Hit** against a +3-level target.

This is why relatively small amounts of Weapon Skill can have disproportionately large value against raid-level enemies.

---

# 💥 Critical Strike

Target level also reduces the Hunter's effective ranged Crit chance.

Crit is reduced by approximately:

> 1% per target level above the Hunter

Against a +3-level target:

> -3% Crit

This penalty applies regardless of whether the Crit originated from Agility or another source.

---

## Additional Crit Suppression

Against +3-level targets, there is an additional suppression effect on Crit gained directly from external Crit modifiers.

This includes Crit gained from effects such as:

- talents
- gear with direct Crit %
- buffs
- consumables

Testing of Classic attack tables places this additional suppression at approximately:

> 1.8%

Crit gained indirectly through **Agility** is not affected by this additional 1.8% modifier.

It is still affected by the normal level-based Crit reduction.

---

### Example

Suppose an effect adds:

> +2% Crit

Against a +3-level target, its effective contribution is approximately:

> 2% - 1.8% = 0.2%

A source providing:

> +10% Crit

would contribute approximately:

> 10% - 1.8% = 8.2%

against the same target.

This additional suppression is separate from the normal:

> -3% Crit

caused by the +3 level difference itself.

---

## Practical Crit Model

A useful conceptual model against a +3 target is:

> Effective Base / Agility Crit = Base and Agility Crit - 3%

while direct Crit bonuses behave approximately as:

> Effective Bonus Crit = Bonus Crit - 1.8%

The exact interaction of some Forever-specific racial and talent effects may still require direct testing.

---

# 🛡️ Block

Hunter ranged attacks can be Blocked when attacking a target from the front.

A Block reduces the attack's damage by the target's flat Block value.

Ranged attacks therefore avoid Dodge and Parry, but they do not completely ignore defensive facing mechanics.

Observed ranged Block chance in testing has been approximately:

> ~4–5%

The exact chance depends on the target.

Attacking from behind removes Block from the available result set.

---

# 🎲 Ranged Attack Results

A Hunter ranged weapon attack can result in:

- Miss
- Hit
- Critical Strike
- Block when attacking from the front

Ranged attacks do **not** result in:

- Dodge
- Parry
- Glancing Blow

This is one of the major differences between ranged and melee physical attacks.

---

## Two-Roll System

Hunter ranged attacks use a **two-roll system**.

Conceptually:

1. the attack must first successfully reach the target
2. Crit is then determined separately

This means displayed Crit chance is not necessarily the percentage of all fired attacks that will appear as Crits.

A simplified observed-Crit model is:

> Observed Crit ≈ Effective Crit Chance × Chance the Attack Reaches the Crit Roll

Using Miss and Block as the major competing ranged outcomes:

> Observed Crit ≈ Effective Crit × (1 - Miss - Block)

This differs from a one-roll melee attack table where outcomes directly compete for space on one combined roll.

---

# 🆚 Higher-Level Targets

The ranged attack table gives Hunters an important advantage against enemies above their own level.

Melee attacks against higher-level enemies can suffer from:

- increased Miss
- increased Dodge
- increased Parry
- increasingly frequent Glancing Blows
- increasingly severe Glancing Blow damage penalties

Hunter ranged attacks suffer increased Miss and Crit suppression, but avoid:

- Dodge
- Parry
- Glancing Blows

This applies to both **white and yellow ranged attacks**.

---

## Why This Matters

Against a +3-level enemy, a melee white attack can lose substantial effective damage before armor is even considered.

A Hunter ranged attack does not face those same penalties.

This makes Hunters exceptionally effective at damaging targets above their own level compared with physical melee attackers.

The advantage becomes more pronounced as the target's level increases because melee attack-table penalties grow considerably harsher.

---

# 📊 Common Level Differences

Assuming normal Weapon Skill for the Hunter's level:

| Target | Defense Difference | Base Miss | Level-Based Crit Reduction |
|---|---:|---:|---:|
| Equal Level | 0 | 5% | 0% |
| +1 Level | 5 | 5.5% | -1% |
| +2 Levels | 10 | 6% | -2% |
| +3 Levels | 15 | 8% | -3% |

The +3-level case is especially important because the Defense / Skill difference exceeds 10, activating the higher Miss formula and Hit suppression.

---

# 🔬 Verification and Research

The ranged attack-table mechanics on this page are based on established Classic mechanics and Hunter testing.

Magey's Classic Warrior attack-table research was particularly useful for establishing the underlying Weapon Skill, Miss, Hit suppression, and Crit suppression behavior that also governs Hunter physical attacks. [Magey's Classic Warrior Wiki — Attack Table](https://github.com/magey/classic-warrior/wiki/Attack-table)

Forever-specific mechanics should still be retested where there is reason to suspect the underlying system has changed.

Useful areas for continued Hunter testing include:

- ranged Block chance
- Crit suppression with Forever-specific racial Crit effects
- Weapon Skill effects from new or changed sources
- behavior against targets more than three levels above the Hunter

See [[Hunter Testing Methodology]] for the testing process used to verify formulas and attack-table behavior.

---

## Related Pages

- [[Attack Formulas]]
- [[Hunter Testing Methodology]]
- [[Shot Mechanics]]
- [[Melee Weaving]]
- [[Ability Mechanics]]
- [[Stat Mechanics]]