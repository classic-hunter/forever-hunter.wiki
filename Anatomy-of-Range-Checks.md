# 📏 Anatomy of Ranged Checks

Hunter range is not measured only from the distance shown on an ability tooltip.

Actual attack boundaries also depend on **combat reach**, the type of range check being performed, and in some circumstances movement.

For Hunters, this creates the familiar **dead zone** between maximum melee reach and minimum ranged distance.

> **Scope:** This page documents Classic reference behavior and historical testing. Forever-specific behavior should be tested separately where necessary.

---

## Summary

The Hunter dead zone is not one universal center-to-center distance.

Its boundaries depend on the combat reach of both the Hunter and the target.

Two useful practical cases are:

| Situation | Approximate Dead-Zone Width |
|---|---:|
| Ordinary non-Tauren player vs. player / very small target | `~6 yd` |
| Most NPCs and bosses | `~6.67 yd` |

For PvE positioning and melee weaving, the practical value is generally:

> Dead-Zone Travel ≈ 6.67 yd each direction

The exact melee and ranged boundaries can move outward or inward depending on the target's combat reach.

The important value for weaving is therefore the **distance between those two boundaries**, not either boundary by itself.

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

Larger combat reach can push the final melee boundary farther outward.

This is especially relevant against NPCs and bosses, which may have larger combat reach than an ordinary player.

---

# 🏹 Ranged Distance

Classic testing shows that the Hunter's ranged tooltip does not represent center-to-center distance directly.

Against two ordinary players, Auto Shot's `8 yd` minimum becomes approximately:

> 8 + 1.5 + 1.5 = 11 yd

Likewise, a `35 yd` maximum range becomes approximately:

> 35 + 1.5 + 1.5 = 38 yd

This gives the ordinary player-vs-player model an approximate ranged window of:

> 11–38 yd

The `11 yd` minimum comes from Classic testing rather than an explicit Blizzard-published minimum-range formula.

Against targets with different combat reach, these center-to-center boundaries also change.

---

# 🚫 The Hunter Dead Zone

The dead zone is the distance where the target is:

- too far away for melee
- too close for ranged attacks

Its width is:

> Dead-Zone Width = Minimum Shooting Distance - Maximum Melee Reach

The key point is that **both boundaries can move with combat reach**.

The dead-zone width should therefore not be inferred from one fixed melee distance and one fixed ranged distance for every target.

---

## Player-Sized Targets

Against two ordinary non-Tauren players, Classic testing gives approximately:

> Maximum Melee Reach ≈ 5 yd

> Minimum Shooting Distance ≈ 11 yd

Therefore:

> 11 - 5 = ~6 yd

This is the source of the commonly quoted **6-yard Hunter dead zone**.

It is most representative of ordinary player-to-player interactions and similarly small targets.

---

## Most NPCs and Bosses

Most PvE targets do not reproduce the exact ordinary-player geometry.

Their combat reach changes both the melee and ranged boundaries.

In practical PvE testing, the distance the Hunter must cross between the ranged boundary and melee range is commonly closer to:

> ~6.67 yd

This is the value most relevant to **PvE melee weaving**.

Importantly, this does **not** mean that melee range is always one specific distance or that minimum ranged distance is always one specific distance.

Instead:

> PvE Dead-Zone Travel ≈ 6.67 yd

while the absolute center-to-center positions of the melee and ranged boundaries depend on the target.

---

## Practical Dead-Zone Model

For most Hunter applications:

| Target Type | Practical Dead-Zone Width |
|---|---:|
| Ordinary player / small-reach target | `~6 yd` |
| Most NPCs and bosses | `~6.67 yd` |
| Large or unusual reach targets | Target-dependent |

For melee weaving, use:

> Travel Distance ≈ 6.67 yd each direction

unless testing shows that the specific target has unusual combat reach.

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

The dead zone therefore changes much less than either absolute boundary.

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

The discussion is useful because it separates:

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

Stationary dead-zone measurements should therefore not simply have movement allowances added to them without testing.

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
3. What is the distance **between those two boundaries**?
4. Does the boundary change with target combat reach?
5. Does movement change the result?
6. Does another ability use the same range check?

For melee weaving, question 3 is generally the most important.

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

For ordinary player-sized targets:

> Dead-Zone Width ≈ 6 yd

For most NPCs and bosses:

> Dead-Zone Width ≈ 6.67 yd

For PvE melee-weaving calculations:

> One-Way Dead-Zone Travel ≈ 6.67 yd

> Round-Trip Dead-Zone Travel ≈ 13.34 yd

The absolute melee and ranged boundaries remain target-dependent.

See [[Melee Weaving]] for how this travel distance affects weave timing.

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