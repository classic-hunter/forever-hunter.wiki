# 📏 Anatomy of Range Checks

Hunter range is not measured only from the distance shown on an ability tooltip.

Actual attack boundaries can also depend on **combat reach**, the type of range check being performed, and in some cases movement.

For Hunters, this creates the familiar **dead zone** between maximum melee reach and minimum ranged distance.

> **Scope:** This page documents Classic reference behavior and historical testing. Forever-specific behavior should be tested separately where necessary.

---

## Summary

For two ordinary stationary players:

| Range | Approximate Center-to-Center Distance |
|---|---:|
| Melee | `0–5 yd` |
| Dead zone | `5–11 yd` |
| Ranged | `11–38 yd` |

The important boundaries are:

> Melee Range ≈ 5 yd

> Minimum Shooting Distance ≈ 11 yd

> Dead-Zone Width ≈ 6 yd

These distances are measured **center to center**, not from the visible edges of the character models.

Race, form, movement, and the type of ability being checked can change these boundaries.

---

# 🎯 Combat Reach

A character's visible model is not a reliable representation of attack range.

Three different concepts are relevant:

- **Hitbox** — collision or targeting geometry
- **Combat reach** — a value used in attack-range calculations
- **Center-to-center distance** — physical distance between the positions of two units

In a July 29, 2014 theorycrafting discussion, Blizzard developer **Celestalon** explained:

> What actually matters is combat reach. That's always 1.5yd for players, and larger for larger creatures.

— [Celestalon, Warlords of Draenor Theorycraft Discussion, post #503](https://www.bluetracker.gg/wow/topic/us-en/13087818929-warlords-of-draenor-theorycraft-discussion/)

For two ordinary players:

> Attacker Reach + Target Reach = 1.5 + 1.5 = 3 yd

This does **not** mean every player literally has a 3-yard physical hitbox.

It represents the combined combat reach used by the range calculation.

---

# ⚔️ Melee Range

Celestalon described melee range with:

> Stationary Melee Range = MAX(5, Attacker Reach + Target Reach + 4/3)

For two ordinary players:

> MAX(5, 1.5 + 1.5 + 1.333) = 5 yd

The important part is the **5-yard minimum**.

Simply adding the combat reach of both players does not determine melee range by itself.

Larger combat reach can push the final range beyond this minimum.

---

# 🏹 Ranged Distance

Classic testing shows that the Hunter's ranged tooltip does not represent center-to-center distance directly.

Auto Shot may display an `8 yd` minimum, but testing between ordinary players places the actual center-to-center boundary at approximately:

> 8 + 1.5 + 1.5 = 11 yd

Likewise, a `35 yd` maximum range becomes approximately:

> 35 + 1.5 + 1.5 = 38 yd

This gives ordinary players an approximate ranged window of:

> 11–38 yd

The `11 yd` minimum comes from Classic testing rather than an explicit Blizzard-published minimum-range formula.

---

## Why 8 Yards Becomes ~11

The important distinction is **where the measurement begins and ends**.

The tooltip describes the spell's nominal range.

The tested center-to-center distance also includes the combat reach of both units.

Conceptually:

> Center-to-Center Range ≈ Tooltip Range + Attacker Reach + Target Reach

For ordinary players:

> 8 + 1.5 + 1.5 = 11 yd

---

# 🚫 The Hunter Dead Zone

The dead zone is the distance where the target is:

- too far away for melee
- too close for ranged attacks

Its width can be approximated as:

> Dead-Zone Width = Minimum Shooting Distance - Maximum Melee Reach

For two ordinary stationary players:

> 11 - 5 = 6 yd

Therefore:

| Position | Approximate Distance |
|---|---:|
| Melee | Up to `5 yd` |
| Dead zone | Approximately `5–11 yd` |
| Ranged | Approximately `11–38 yd` |

This is why the Hunter has to travel roughly:

> 11 - 5 = 6 yd

from the ranged boundary to enter melee range under the ordinary Classic model.

Different race and form combinations can change the exact distance.

---

## Blizzard Confirmation

During the 2019 Classic beta, Blizzard specifically addressed Hunter dead-zone behavior.

In the **Hunter Beta Issues Update**, Blizzard listed the following as **Not a Bug**:

> Hunter “dead zone” is working as expected and is consistent with the Reference Client

— [Aggrend, Hunter Beta Issues Update](https://us.forums.blizzard.com/en/wow/t/hunter-beta-issues-update/223166)

This confirms the Classic behavior itself.

It does not publish the complete internal range formula, so community testing is still needed to explain the exact boundaries.

---

# 🐂 Tauren and Shapeshift Forms

Combat reach is not identical for every race or form.

Classic testing shows that changing the race or form of **either participant** can move both the melee and ranged boundaries.

| Stationary Matchup | Maximum Melee | Minimum Ranged | Dead Zone |
|---|---:|---:|---:|
| Non-Tauren vs. Non-Tauren | ~5 yd | ~11 yd | ~6 yd |
| Male Tauren vs. Non-Tauren | ~6.95 yd | ~13.55 yd | ~6.6 yd |
| Female Tauren vs. Non-Tauren | ~6.6 yd | ~13.2 yd | ~6.6 yd |
| Male Tauren vs. Male Tauren | ~9.5 yd | ~16.1 yd | ~6.6 yd |

The important result is that increased reach moves **both boundaries**.

A Tauren may be able to shoot from farther away center-to-center, but melee range also extends farther.

The dead zone therefore does not increase by the same amount as the ranged boundary.

---

## Empirical Reach Adjustments

The Classic range-testing video modeled the observed results with the following adjustments:

| Race or Form | Empirical Adjustment |
|---|---:|
| Non-Tauren | `0 yd` |
| Male Tauren | `+2.55 yd` |
| Female Tauren | `+2.2 yd` |
| Cat Form | `-0.1 yd` |
| Bear, Travel, or Wolf Form | `-0.45 yd` |

These values are **empirical model adjustments** derived from testing.

They are not Blizzard-published combat reach values.

---

## Magey's Research

[Magey's Tauren hitbox, reach, and deadzone research thread](https://github.com/magey/classic-warrior/issues/21) documents the measured boundaries and competing explanations for the behavior.

The discussion is useful because it separates two things that should not be treated as identical:

- **observed attack boundaries**
- the **model used to explain those boundaries**

The measurements can be correct even when the terminology used to explain them changes.

---

# 🏃 Movement and Leeway

Stationary measurements do not describe every combat situation.

Celestalon's 2014 range formulas included additional allowances while units were moving.

| Check | Movement Allowance |
|---|---:|
| Melee | `+8/3 yd` when both units are running |
| Ranged | `+2 yd` when both units are running |
| Area Effect | `+2 yd` when the source is running |

For ordinary players, the historical melee allowance gives approximately:

> 5 + 2.667 = 7.67 yd

This behavior is commonly referred to as **melee leeway**.

Movement can therefore allow an attack to connect from farther away than the stationary range suggests.

---

## Minimum Ranged Distance While Moving

The 2014 formula provides useful context for moving ranged checks, but it does not by itself establish exactly how Classic's Hunter **minimum ranged boundary** behaves in every moving situation.

The stationary dead-zone measurements should therefore not simply have movement allowances added to them without testing.

---

# 🔀 Different Abilities, Different Checks

Not every ability uses the same type of range calculation.

A similar tooltip range does not guarantee identical behavior.

Classic testing shows, for example, that **Arcane Explosion** does not receive the same Tauren-related range extension observed with targeted attacks.

This means:

- melee reach does not define every AoE radius
- larger combat reach does not automatically enlarge every spell interaction
- targeted attacks and area effects should be tested independently
- traps should not automatically be assumed to use targeted-spell range behavior

The type of ability matters as much as the displayed range.

---

# 🔬 Testing Range

Classic range testing has used both positional measurements and direct ability-range checks.

The measurement addon demonstrated in [Classic WoW Hitbox and Deadzone Mechanics](https://www.youtube.com/watch?v=By8Ny6BJwKY) uses:

- `UnitPosition`
- three-dimensional distance
- `IsSpellInRange`
- Wing Clip for melee range
- Auto Shot for ranged distance

Distance is calculated with:

> Distance = √((x₁ - x₂)² + (y₁ - y₂)² + (z₁ - z₂)²)

The player then moves across the attack boundary while the addon records the distance where each ability becomes available or unavailable.

---

## Practical Range Testing

For Hunter testing, the most useful questions are usually:

1. At what distance does the melee ability become usable?
2. At what distance does Auto Shot become usable?
3. Does the boundary change with race or form?
4. Does movement change the result?
5. Does another ability use the same range check?

Ability-range checks provide direct evidence of whether an attack is currently legal.

Exact numerical distance additionally requires valid positional data.

---

## Measurement Precision

Displayed decimal precision does not necessarily equal measurement accuracy.

For example, a distance displayed as:

> 10.673 yd

should not automatically be interpreted as accurate to the nearest `0.001 yd`.

Possible sources of variation include:

- movement between samples
- update frequency
- terrain height
- latency
- the exact moment the boundary changes
- coordinate availability

Repeated boundary crossings provide stronger evidence than a single measurement.

---

# 📐 Practical Hunter Model

For an ordinary stationary player-versus-player matchup, a useful working model is:

> Melee: 0–5 yd

> Dead Zone: ~5–11 yd

> Ranged: ~11–38 yd

For positioning and melee weaving, the important travel distance is therefore approximately:

> Minimum Ranged Boundary - Maximum Melee Boundary

> 11 - 5 = ~6 yd

Race, form, movement, and the target's combat reach can shift these values.

See [[Melee Weaving]] for how this distance affects weave timing.

---

## Sources

- [Classic WoW Hitbox and Deadzone Mechanics — video demonstration and measurement code](https://www.youtube.com/watch?v=By8Ny6BJwKY)
- [Magey's Classic research — Tauren hitbox, reach and deadzone test #21](https://github.com/magey/classic-warrior/issues/21)
- [Celestalon — Warlords of Draenor Theorycraft Discussion, July 29, 2014, post #503](https://www.bluetracker.gg/wow/topic/us-en/13087818929-warlords-of-draenor-theorycraft-discussion/)
- [Aggrend — Hunter Beta Issues Update, July 2019](https://us.forums.blizzard.com/en/wow/t/hunter-beta-issues-update/223166)

---

## Related Pages

- [[Shot Mechanics]]
- [[Melee Weaving]]
- [[Ranged Attack Table]]
- [[Hunter Testing Methodology]]