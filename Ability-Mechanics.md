# ✨ Ability Mechanics

Non-obvious Hunter spell and ability interactions in WoW Forever.

This page intentionally avoids repeating normal tooltip information or straightforward spell changes. It focuses on mechanics and interactions that are not obvious from the spellbook.

---

## Periodic Damage

### DoTs Can Crit

Hunter periodic damage can critically strike.

DoT ticks use the Hunter's **ranged Crit chance**, not spell Crit.

This includes effects such as Serpent Sting.

---

### Dynamic Scaling

Hunter periodic effects dynamically update from the Hunter's current offensive stats rather than fully snapshotting those stats when the effect is applied.

For example:

`Apply Serpent Sting → Gain RAP → Later ticks increase`

The effect does not need to be reapplied for the new RAP value to affect subsequent ticks.

See [[Attack Formulas]] for known scaling coefficients.

---

## Ranged Attacks Against Higher-Level Targets

Hunter ranged attacks use the ranged attack table, which avoids several of the major penalties applied to melee attacks against higher-level targets.

Ranged attacks cannot:

- Dodge
- Parry
- Glance

This applies to both:

- white ranged attacks such as Auto Shot
- yellow ranged attacks such as Hunter shots

The Hunter still suffers increased Miss chance against higher-level enemies, but does not suffer the severe Dodge, Parry, and Glancing Blow penalties applied to melee attacks.

### Practical Result

Hunters are exceptionally effective at damaging targets above their own level compared with physical melee classes.

This becomes increasingly important as the level difference grows because melee attacks lose a much larger portion of their effective damage to the attack table.

See [[Ranged Attack Table]] for the full ranged attack table.

---

## Melee On-Hit Effects

Hunter melee attacks can trigger normal melee **on-hit effects**.

This applies broadly to successful melee attacks, including both normal melee swings and melee abilities.

Examples include:

- Windfury
- Fiery Weapon
- Dragonbreath Chili
- other applicable melee on-hit effects

Hunter melee abilities capable of triggering these effects include:

- Raptor Strike
- Mongoose Bite
- Strider Kick
- Wing Clip

This means the value of a melee ability is not limited to its displayed damage. Each successful melee attack can also provide another opportunity to trigger applicable on-hit effects.

See [[Melee Weaving]] for how these effects contribute to a melee window.

---

## Auto Shot During Casts

Auto Shot can continue firing while the Hunter is casting compatible ranged abilities.

Examples include:

- Aimed Shot
- Multi-Shot
- Sniper Shot

The Auto Shot cycle therefore continues during these casts instead of being paused by them.

See [[Shot Mechanics]] for Auto Shot timing and retry behavior.

---

## Feign Death

Feign Death has several interactions that are not apparent from the tooltip.

### Swing Timer Reset

Feign Death resets both:

- the ranged swing timer
- the melee swing timer

Any progress toward the next Auto Shot or melee swing is lost when Feign Death is used.

This matters when Feign Death is used during normal damage rotations or while melee weaving.

A poorly timed Feign Death can therefore delay the Hunter's next weapon attack even when Feign Death itself succeeds.

---

### Resist Chance

Feign Death is not a guaranteed combat drop.

Nearby enemies can resist the effect.

Historical Classic PvE resist rates are:

| Enemy Level | Resist Chance |
|---|---:|
| Same Level | 4% |
| +1 | 5% |
| +2 | 6% |
| +3 | 17% |
| +4 | 28% |
| +5 | 39% |
| +6 | 50% |

Each additional level beyond this adds approximately:

`+11% resist chance`

---

### Resist Distance

Enemies within approximately:

`40 yd`

can receive a Feign Death resist check.

Enemies outside that range generally do not.

With multiple nearby enemies, each relevant enemy can independently resist Feign Death.

This means Feign Death becomes less reliable as the number of nearby enemies increases.

---

## Trap Mechanics

### Trap Trigger Checks Are Batched

Trap activation is not checked continuously.

Trap triggering is evaluated on approximately an:

`800 ms`

check interval.

A player can therefore cross the trap's trigger area between checks without activating it.

This can occur when moving quickly through a trap, including:

- riding over it while mounted
- charging through it
- using other sufficiently fast movement

The player can enter and leave the trigger area before the next trap check occurs.

---

### Trap Trigger Range

Hunter traps have approximately a:

`4 yd`

trigger radius.

Normal melee range is effectively approximately:

`0–4 yd`

This creates an important defensive interaction.

If the Hunter is standing directly on the trap:

`Trap Trigger Range = Melee Range`

A melee attacker normally must enter the trap's trigger area before getting close enough to hit the Hunter.

The approximately `800 ms` trigger check still means sufficiently fast movement can sometimes cross the trap before it activates.

---

## Debuff Interactions

### Scorpid Sting and Insect Swarm

Scorpid Sting's hit reduction does not stack with **Insect Swarm**.

This is a cross-class debuff interaction that is not apparent from the Hunter's tooltip alone.

---

## Related Pages

- [[Ranged Attack Table]]
- [[Shot Mechanics]]
- [[Attack Formulas]]
- [[Melee Weaving]]
- [[WoW Forever Hunter Changes]]