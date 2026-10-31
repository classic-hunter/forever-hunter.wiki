# 🐾 Pet Stat Mechanics

Hunter pets inherit several stats from the Hunter in WoW Forever.

These inherited values are not simple copies of the Hunter's character sheet. Each stat uses its own conversion rule, and some pet stats still come from the pet's own base attributes.

This page documents the **stat relationships themselves**.

For damage calculations, see [[Pet Attack Formulas]].  
For pet systems such as Focus, Loyalty, Training Points, and Happiness, see [[Pet Fundamentals]].

---

## Summary

| Hunter Stat | Pet Benefit |
|---|---|
| Highest of RAP or MAP | `10%` inherited as Pet AP |
| Hunter Crit | `100%` inherited from the higher of ranged or melee Crit |
| Hunter Stamina | `2 Pet Health` per point |
| Hunter Armor | `30%` inherited |
| Hit | Pets can inherit Hunter Hit |
| Expertise | Pets can benefit from applicable Expertise effects |

Additional pet stat rules:

- `1 Strength = 2 Pet AP`
- Pet Agility does **not** provide Attack Power
- Pet Agility contributes Crit
- Pets retain their own base Strength, Agility, Stamina, Armor, and Attack Power
- Family modifiers are applied separately
- Normal player stat buffs no longer directly buff the pet
- Pet inheritance is based on the Hunter's current stats

---

# ⚔️ Attack Power

Pets gain Attack Power from both:

- their own base stats
- inherited Hunter Attack Power

Forever uses the **higher** of the Hunter's ranged or melee Attack Power.

> Inherited Pet AP = MAX(Hunter RAP, Hunter MAP) × 0.10

### Example

If the Hunter has:

> 1,400 RAP

and:

> 900 MAP

the inherited amount is:

> 1,400 × 0.10 = 140 Pet AP

The lower MAP value is ignored.

---

# 💪 Strength

Pet Strength directly provides Attack Power.

> 1 Strength = 2 Pet AP

This is part of the pet's own stat system and is separate from Hunter AP inheritance.

For example:

> +20 Pet Strength = +40 Pet AP

Pet base Strength therefore contributes directly to melee damage.

---

# 🦅 Agility

Pet Agility does **not** provide Attack Power.

Its main offensive contribution is Crit.

At level 60, the approximate relationship is:

> 20 Pet Agility ≈ 1% Crit

This means pet Agility should not be treated like Hunter Agility.

For pets:

> Agility → Crit

not:

> Agility → Attack Power

This distinction matters when reconstructing pet damage from raw stats.

---

# 🎯 Crit Inheritance

Pets inherit the Hunter's Crit chance.

Forever uses the **higher** of the Hunter's ranged Crit or melee Crit.

> Inherited Pet Crit = MAX(Hunter Ranged Crit, Hunter Melee Crit)

The pet receives:

> 100% of that Crit chance

### Example

If the Hunter has:

> 25% Ranged Crit

and:

> 18% Melee Crit

the inherited value is:

> 25% Pet Crit

---

## Pet Base Crit

The inherited Hunter Crit is not necessarily the pet's entire Crit value.

Pets can also have their own baseline Crit contribution from:

- base Agility
- other pet-specific talents

Conceptually:

> Pet Crit = Pet Base Crit + Inherited Hunter Crit + Applicable Bonuses

The exact final value should be verified through combat testing when precision is required.

---

# ❤️ Stamina and Health

Hunter Stamina contributes directly to pet Health.

> 1 Hunter Stamina = 2 Pet Health

Therefore:

> Inherited Pet Health = Hunter Stamina × 2

### Example

If the Hunter has:

> 100 Stamina

the pet gains:

> 100 × 2 = 200 Health

This is **Health inheritance**, not literal Stamina inheritance.

---

## Pet Base Health

The pet still has its own base Health from:

- level
- family modifier
- pet Stamina
- trained Stamina effects

Hunter Stamina inheritance is added on top of that underlying pet value.

> Final Pet Health = Base Pet Health + Pet Stat Contributions + Inherited Hunter Health

See [[Pet Families and Abilities]] for family Health modifiers.

---

# 🛡️ Armor

Pets inherit a portion of the Hunter's Armor.

> Inherited Pet Armor = Hunter Armor × 0.30

### Example

If the Hunter has:

> 2,000 Armor

the pet gains:

> 2,000 × 0.30 = 600 Armor

This is added to the pet's own Armor.

---

## Final Pet Armor

Conceptually:

> Final Pet Armor = Base Pet Armor + Trained Armor + Inherited Hunter Armor

Family Armor modifiers are then relevant to the pet's final defensive profile.

See [[Pet Families and Abilities]] for family modifiers.

---

# 🎯 Hit

Pets can benefit from the Hunter's Hit.

Current Forever testing indicates pet Hit can inherit from the Hunter rather than relying only on the pet's baseline attack table.

This is particularly important against higher-level enemies, where pet Miss chance would otherwise become a significant DPS loss.

The exact inheritance behavior should be evaluated separately from Crit and Attack Power rather than assuming all stats use the same conversion rule.

---

# 🗡️ Expertise

Pets can benefit from applicable Expertise effects.

Expertise reduces:

- Dodge
- Parry

against pet melee attacks.

This is especially important because pet attacks use melee-style attack tables and can be avoided in ways Hunter ranged attacks cannot.

Expertise therefore has direct value for pet DPS against targets capable of Dodging or Parrying.

---

## Positioning Still Matters

Expertise does not eliminate the value of attacking from behind.

When the pet attacks from behind:

- Parry is removed from the attack table
- Dodge can still occur

This means proper pet positioning remains important even when Expertise is available. 

---

# ✨ External Buffs

Pets no longer receive normal player stat buffs directly in Forever.

This means effects that increase the Hunter's:

- Strength
- Agility
- Stamina
- Attack Power
- Armor

do not necessarily appear on the pet as the same direct buff.

Instead, the pet benefits through whatever stats are inherited from the Hunter.

---

## Why This Matters

A buff can still increase pet power indirectly.

For example, if a buff increases the Hunter's RAP:

> Higher Hunter RAP → Higher Inherited Pet AP

Likewise:

> Higher Hunter Stamina → More Pet Health

and:

> Higher Hunter Armor → More Pet Armor

So the distinction is:

> Pets do not receive the player buff directly

but:

> Pets can still benefit when that buff changes an inherited Hunter stat

---

# 🐺 Family Modifiers

Pet families can modify:

- Health
- Armor
- Damage

These modifiers are separate from Hunter stat inheritance.

For example, two pets with identical inherited Hunter stats can still end up with different final Health, Armor, or damage because their family modifiers differ.

Conceptually:

> Base Pet Stats → Hunter Inheritance → Family Modifiers → Final Pet Stats

The exact modifier values are listed in [[Pet Families and Abilities]].

---

# 🔄 Dynamic Stat Inheritance

Pet inheritance should be treated as based on the Hunter's **current stats**.

When the Hunter's inherited stat changes, the corresponding pet stat can change as well.

Examples include:

- gaining Attack Power
- losing Attack Power
- gaining Crit
- gaining Armor
- changing Stamina

This makes temporary Hunter stat effects relevant to pet performance even when the pet itself does not receive the buff icon.

---

## Practical Consequence

A Hunter buff that increases RAP can improve pet damage without ever appearing directly on the pet.

Likewise, losing that buff can immediately reduce inherited pet Attack Power.

This is important when comparing pet performance across:

- world buffs
- temporary procs
- gear swaps
- consumables
- different Hunter builds

---

# 🔬 Testing Pet Stat Inheritance

Pet stat testing should change **one Hunter stat at a time**.

A clean test sequence is:

1. Record the Hunter's current stat
2. Record the pet's corresponding stat or damage
3. Change only one Hunter stat
4. Recheck the pet
5. Compare the observed difference with the expected formula

### Example: Attack Power

If the Hunter gains:

> +100 RAP

the expected pet AP increase is:

> 100 × 0.10 = +10 Pet AP

If the pet instead gains a different amount, either:

- another stat changed
- MAP became the higher source
- an additional modifier is involved
- the inheritance formula is different

---

## Testing Crit

Crit requires larger sample sizes than deterministic stat values.

A better test uses:

- many attacks
- a large Crit difference
- identical target conditions
- no changes to pet level or family

A small sample can easily produce misleading results.

---

## Testing Armor and Health

Armor and Health are easier to test because they are deterministic.

For Armor:

> Expected Change = Hunter Armor Change × 0.30

For Health:

> Expected Change = Hunter Stamina Change × 2

These are ideal mechanics to verify directly from the pet character sheet when available.

See [[Hunter Testing Methodology]] for the general testing framework.

---

# 📐 Practical Pet Stat Model

A useful simplified model is:

> Pet AP = Pet Base AP + Strength AP + 10% of Higher Hunter AP

> Pet Crit = Pet Base Crit + 100% of Higher Hunter Crit + Applicable Bonuses

> Pet Health = Pet Base Health + Pet Stat Health + (Hunter Stamina × 2)

> Pet Armor = Pet Base Armor + Trained Armor + (Hunter Armor × 0.30)

These formulas describe the major Forever inheritance relationships.

Family modifiers and ability-specific damage calculations are applied separately.

---

## Related Pages

- [[Pet Fundamentals]]
- [[Pet Attack Formulas]]
- [[Pet Families and Abilities]]
- [[Attack Formulas]]
- [[Hunter Testing Methodology]]