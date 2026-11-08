# 🐺 Pet Attack Formulas

This page documents Hunter pet damage formulas and attack behavior in WoW Forever.

Pet damage generally follows:

> Base Damage → Pet Damage Modifiers → Crit → Target Mitigation

Not every ability uses the same structure.

Physical attacks, magical attacks, periodic effects, and utility abilities should be treated separately.

For base stats and inheritance, see [[Pet Stat Mechanics]].  
For family abilities and eligibility, see [[Pet Families and Abilities]].  
For Focus, Happiness, and autocast behavior, see [[Pet Fundamentals]].

---

## Summary

| Attack | Formula / Structure | Notes |
|---|---|---|
| Auto Attack | `(Base DPS + Pet AP / 14) × Swing Speed × Mods` | Physical white attack |
| Bite | `Rank Damage × Mods` | Physical yellow attack |
| Claw | `Rank Damage × Mods` | Physical yellow attack |
| Lightning Breath | `Rank Damage × Mods` | Nature damage |
| Scorpid Poison | `Tick Damage × Stacks × Mods` | Periodic Nature damage |
| Sonic Blast | Direct damage | Casting slow |
| Swipe | Direct damage | Up to 3 targets |
| Mine! | Direct damage | Disarm |
| Charge | Next-attack modifier | Gap closer + immobilize |
| Demoralizing Screech | AoE damage | Melee AP reduction |
| Prowl | Opening-attack modifier | Stealth |
| Pinch | Direct damage | Movement slow |
| Dismember | Direct damage | Healing reduction |
| Trickster's Dance | Attack-speed modifier | Dodge bonus |
| Thunderstomp | AoE damage | Physical |
| Tendon Rip | Direct damage + bleed | Movement slow |
| Savage Rend | Bleed | Periodic physical damage |
| Web | Periodic damage | Root |
| Dust Cloud | Armor reduction | No direct damage |
| Shell Shield | Defensive modifier | No direct damage |
| Furious Howl | Melee AP buff | No direct damage |

> Family abilities should be tested independently for Crit behavior, modifier interactions, and exact scaling where those details matter.

---

# 📐 Core Variables

| Variable | Meaning |
|---|---|
| `BaseDPS` | Level-based pet Auto Attack DPS |
| `PetAP` | Pet Attack Power |
| `SwingSpeed` | Pet melee attack speed |
| `RankDamage` | Base damage from the ability rank |
| `HappinessMod` | Happiness damage multiplier |
| `FamilyMod` | Family damage multiplier |
| `OtherMods` | Applicable talents, racials, and temporary effects |

Pet Attack Power is calculated before the attack formula.

See [[Pet Stat Mechanics]].

---

# 😊 Happiness

Pet Happiness modifies damage.

| Happiness | Modifier |
|---|---:|
| Unhappy | `0.75` |
| Content | `1.00` |
| Happy | `1.25` |

For a Happy pet:

> Damage × 1.25

---

# 🐾 Auto Attack

Pet Auto Attack uses the pet's level-based base DPS plus Attack Power.

Attack Power contributes:

> Pet AP DPS = Pet AP / 14

Total raw DPS:

> Raw Pet DPS = Base Pet DPS + Pet AP / 14

Damage per swing:

> Raw Swing Damage = Raw Pet DPS × Swing Speed

Full structure:

> Auto Attack = (Base Pet DPS + Pet AP / 14) × Swing Speed × Applicable Damage Modifiers

---

## Example

At level 60:

> Base Pet DPS ≈ 60.45

With:

> 350 Pet AP

and:

> 2.0 sec Swing Speed

Pet AP contributes:

> 350 / 14 = 25 DPS

Total raw DPS:

> 60.45 + 25 = 85.45 DPS

Raw damage per swing:

> 85.45 × 2.0 = 170.9 Damage

This is before:

- Happiness
- family damage modifier
- talents
- racials
- Crit
- target Armor

The `60.45` level-60 value is **base DPS**, not damage per hit.

---

# ⚡ Attack Speed Normalization

Different pet attack speeds use the same underlying DPS basis.

Conceptually:

> Faster Pet → More Swings, Lower Damage per Swing

> Slower Pet → Fewer Swings, Higher Damage per Swing

For pets with the same DPS:

> Damage per Swing ∝ Swing Speed

Attack speed can still affect:

- Frenzy uptime
- spell pushback
- on-hit frequency
- PvP pressure

---

# 🦷 Bite

Bite is a physical yellow attack.

Working structure:

> Bite = Rank Damage × Applicable Damage Modifiers

Bite can:

- Hit
- Crit
- Miss
- Dodge
- Parry

It does not Glance.

---

# 🐾 Claw

Claw is a physical yellow attack with no normal cooldown.

Working structure:

> Claw = Rank Damage × Applicable Damage Modifiers

Claw can:

- Hit
- Crit
- Miss
- Dodge
- Parry

It does not Glance.

Because it has no cooldown, Claw functions as a frequent Focus dump.

---

# ⚡ Lightning Breath

Lightning Breath is a ranged Nature-damage attack.

Working structure:

> Lightning Breath = Rank Damage × Applicable Damage Modifiers

Because it deals Nature damage:

> Lightning Breath is not reduced by Armor

Its final damage instead depends on magical mitigation.

---

# 🦂 Scorpid Poison

Scorpid Poison applies a stacking Nature DoT.

The basic structure is:

> Tick Damage = Rank Tick Damage × Stack Count × Applicable Damage Modifiers

At 5 stacks:

> 5-Stack Tick = Rank Tick Damage × 5

Total damage:

> Total Damage = Tick Damage × Number of Ticks

The effect can stack up to:

> 5 Stacks

Because it deals Nature damage:

> Scorpid Poison is not reduced by Armor

Periodic Crit behavior should be treated separately from direct pet attacks.

---

# 🦇 Sonic Blast

Sonic Blast is the Bat family ability.

It:

- deals direct damage
- slows spellcasting

Working structure:

> Sonic Blast = Base Damage × Applicable Damage Modifiers

The casting slow is separate from the damage.

---

# 🐻 Swipe

Swipe is the Bear family ability.

It deals physical damage to up to:

> 3 Targets

Per-target structure:

> Swipe = Base Damage × Applicable Damage Modifiers

Each target should be evaluated separately for mitigation and Crit behavior.

---

# 🦅 Mine!

Mine! is the Bird of Prey family ability.

It:

- deals direct damage
- disarms the target

Working structure:

> Mine! = Base Damage × Applicable Damage Modifiers

The disarm is separate from the damage calculation.

---

# 🐗 Charge

Charge is primarily a movement and control ability.

It:

- rapidly moves the pet to the target
- immobilizes the target
- modifies the following attack

Conceptually:

> Charge → Apply Next-Attack Bonus

Then:

> Next Attack = Normal Attack Formula + Charge Bonus

The exact bonus should be tested separately.

---

# 📣 Demoralizing Screech

Demoralizing Screech is the Carrion Bird family ability.

It:

- deals AoE damage
- reduces nearby enemies' melee Attack Power

Damage:

> Screech Damage = Base Damage × Applicable Damage Modifiers

The Attack Power reduction is a separate debuff.

---

# 🐈 Prowl

Prowl deals no direct damage.

Instead, it modifies the pet's first attack from stealth.

Conceptually:

> Prowled Opening Attack = Normal Attack Damage × Prowl Modifier

Prowl should therefore be modeled as an attack modifier rather than its own damage source.

---

# 🦀 Pinch

Pinch is the Crab family ability.

Observed testing showed approximately:

> 19–21 Damage

and:

> 50% Movement Slow for ~9 sec

Working structure:

> Pinch = Base Damage × Applicable Damage Modifiers

The slow is separate from the damage.

---

# 🐊 Dismember

Dismember is the Crocolisk family ability.

It:

- deals direct damage
- reduces healing received

Working structure:

> Dismember = Base Damage × Applicable Damage Modifiers

The healing reduction is a separate debuff.

---

# 🦊 Trickster's Dance

Trickster's Dance deals no direct damage.

Its offensive value comes from increasing attack frequency.

Conceptually:

> New Swing Time = Base Swing Time / Attack Speed Multiplier

Its Dodge increase affects survivability rather than damage.

---

# 🦍 Thunderstomp

Thunderstomp is the Gorilla family ability.

It deals physical AoE damage.

Per-target structure:

> Thunderstomp = Base Damage × Applicable Damage Modifiers

Because it is physical:

> Thunderstomp is reduced by Armor

---

# 🐕 Tendon Rip

Tendon Rip is the Hyena family ability.

It combines:

- direct damage
- bleed damage
- movement slow

Conceptually:

> Total Tendon Rip Damage = Direct Damage + Periodic Bleed Damage

The movement slow is separate from the damage.

---

# 🦖 Savage Rend

Savage Rend is the Raptor family ability.

It applies a bleed.

Working structure:

> Total Savage Rend Damage = Tick Damage × Number of Ticks

If an initial hit is present:

> Total Damage = Initial Hit + Periodic Damage

Bleed behavior should be tested independently for Crit and modifier interactions.

---

# 🕷️ Web

Web is the Spider family ability.

It:

- immobilizes the target
- deals periodic damage

Working structure:

> Total Web Damage = Tick Damage × Number of Ticks

The root is separate from the damage.

---

# 🌫️ Dust Cloud

Dust Cloud is the Tallstrider family ability.

It does not deal direct damage.

Observed testing showed approximately:

> Armor Reduction = 175

Conceptually:

> Target Armor after Dust Cloud = Target Armor - 175

Its value comes from increasing later physical damage.

---

# 🐢 Shell Shield

Shell Shield deals no direct damage.

It modifies the pet's defensive state and attack speed.

Conceptually:

> Modified Swing Time = Base Swing Time × Shell Shield Attack-Time Modifier

Its value should be modeled through:

- reduced incoming damage
- changed attack frequency

rather than as direct damage.

---

# 🐺 Furious Howl

Furious Howl deals no direct damage.

Forever changes it into a melee Attack Power buff.

For an affected melee attacker:

> Extra Melee DPS = Bonus MAP / 14

Extra damage per swing:

> Extra Damage per Swing = Bonus MAP / 14 × Weapon Speed

It should not be modeled as the Classic next-attack damage bonus.

---

# 🧮 Pet Damage Modifiers

Pet damage can be affected by several multiplicative modifiers.

A useful general model is:

> Final Raw Damage = Base Formula × Applicable Damage Modifiers

Common examples include:

| Modifier | Effect |
|---|---:|
| Happy | ×1.25 |
| Content | ×1.00 |
| Unhappy | ×0.75 |
| Focused Fire | ×1.02 |
| Orc Command | ×1.05 |
| Family Damage Modifier | Family-specific |
| Bestial Wrath | Applies during effect |
| Unleashed Fury | Applies where talented |

When multiple direct damage modifiers apply, the current working assumption is:

> Damage Modifiers Multiply

Example:

> Damage × Happiness × Family Mod × Focused Fire × Orc Command

This should still be verified where a family ability behaves differently from normal pet attacks.

---

# 💥 Crit Damage

Normal pet physical Crits use approximately:

> Base Crit Damage = 2.00×

Pet Crit chance includes inherited Hunter Crit plus pet-specific sources.

See [[Pet Stat Mechanics]].

Periodic effects should be tested separately rather than assumed to use identical Crit rules.

---

# 🛡️ Physical Mitigation

Physical pet attacks are reduced by target Armor.

Examples include:

- Auto Attack
- Bite
- Claw
- Swipe
- Thunderstomp
- physical family abilities

Conceptually:

> Final Physical Damage = Raw Physical Damage × (1 - Armor Reduction)

See [[Attack Formulas]] for Armor mitigation.

---

# ✨ Magical Mitigation

Magical pet attacks do not use Armor.

Examples include:

- Lightning Breath
- Scorpid Poison

Their final damage depends on magical hit and resistance mechanics.

This can make them particularly valuable against high-Armor targets.

---

# 🎯 Pet Attack Tables

Different pet attacks use different attack tables.

## White Attacks

Pet Auto Attacks can:

- Hit
- Crit
- Miss
- Dodge
- Parry
- Glance

## Yellow Melee Attacks

Abilities such as Bite and Claw can:

- Hit
- Crit
- Miss
- Dodge
- Parry

They do **not** Glance.

## Magical Attacks

Magical family abilities should be tested using spell-style hit and resistance behavior rather than assuming the normal melee attack table.

---

# 🔬 Testing Pet Ability Damage

When testing a pet ability, record:

- pet level
- family
- ability rank
- Pet AP
- Focus cost
- cooldown
- target Armor or resistance
- damage range
- Crit behavior
- family damage modifier
- Happiness state

Change only one variable at a time.

See [[Hunter Testing Methodology]].

---

## Testing Damage Modifiers

To determine whether a modifier applies:

1. Establish a baseline damage range.
2. Add one modifier.
3. Predict the new range.
4. Compare observed results.
5. Reject the formula if clean results fall outside the prediction.

For example:

> Formula A = Base Damage

versus:

> Formula B = Base Damage × Family Mod

A result outside one predicted range can rule that model out.

---

## Testing Periodic Effects

For periodic abilities, determine:

- duration
- tick interval
- tick count
- stack behavior
- Crit behavior
- dynamic vs snapshot behavior
- applicable damage modifiers

Do not assume one pet DoT behaves like another.

---

# 📋 Formula Status

| Ability | Structure | Status |
|---|---|---|
| Auto Attack | Base DPS + Pet AP / 14 | Verified structure |
| Bite | Rank Damage | Working formula |
| Claw | Rank Damage | Working formula |
| Lightning Breath | Rank Damage | Working formula |
| Scorpid Poison | Tick × Stacks | Partially verified |
| Sonic Blast | Direct Damage | Needs testing |
| Swipe | Multi-target Damage | Needs testing |
| Mine! | Direct Damage | Needs testing |
| Charge | Next-Attack Modifier | Needs testing |
| Demoralizing Screech | AoE Damage | Needs testing |
| Prowl | Opening-Attack Modifier | Needs testing |
| Pinch | Direct Damage | Partially observed |
| Dismember | Direct Damage | Needs testing |
| Trickster's Dance | Attack-Speed Modifier | Utility |
| Thunderstomp | AoE Damage | Needs testing |
| Tendon Rip | Direct + Bleed | Needs testing |
| Savage Rend | Bleed | Needs testing |
| Web | Periodic Damage | Needs testing |
| Dust Cloud | Armor Reduction | Utility |
| Shell Shield | Defensive / Speed Modifier | Utility |
| Furious Howl | Melee AP Buff | Utility |

---

# 📐 Practical Formula Model

For pet white attacks:

> Auto = (Base DPS + Pet AP / 14) × Swing Speed × Applicable Damage Modifiers

For fixed-damage direct abilities:

> Ability = Rank Damage × Applicable Damage Modifiers

For periodic abilities:

> Total Damage = Tick Damage × Number of Ticks × Applicable Damage Modifiers

For stacked periodic abilities:

> Tick Damage = Base Tick × Stack Count × Applicable Damage Modifiers

For utility abilities:

> Model the stat or debuff change rather than inventing direct damage

This keeps pet damage modeling consistent while still allowing each family ability to be tested independently.

---

## Related Pages

- [[Pet Stat Mechanics]]
- [[Pet Fundamentals]]
- [[Pet Families and Abilities]]
- [[Attack Formulas]]
- [[Hunter Testing Methodology]]