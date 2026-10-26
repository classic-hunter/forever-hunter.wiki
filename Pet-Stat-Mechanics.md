# 📊 Pet Stat Mechanics

Current Hunter pet stat scaling mechanics in WoW Forever.

This page focuses on **how pet stats currently work**, including Hunter-to-pet scaling and mechanics that are not obvious from tooltips.

---

## Summary

| Hunter Stat | Pet Benefit |
|---|---:|
| Stamina | **2 Pet Health per 1 Stamina** |
| Armor | **30% of Hunter Armor** |
| Highest Attack Power | **10% Pet Attack Power** |
| Highest Crit Chance | **100% inherited Crit chance** |

Pets also benefit from **Expertise** and applicable racial Crit bonuses.

---

## Attack Power

Pets inherit **10% of the Hunter's highest Attack Power value**.

The game uses whichever is higher:

- Ranged Attack Power
- Melee Attack Power

Formula:

`Inherited Pet AP = max(RAP, MAP) × 0.10`

This inherited Attack Power is added to the pet's own Attack Power.

Pet Strength still follows the normal pet conversion:

`1 Strength = 2 Pet Attack Power`

Pet Agility does **not** grant Attack Power.

See [[Pet Attack Formulas]] for damage calculations.

---

## Critical Strike

Pets inherit **100% of the Hunter's higher Crit chance**.

The game uses whichever is higher:

- Ranged Crit
- Melee Crit

Applicable racial Crit bonuses can also affect the pet.

At level 60, pet Agility also contributes to the pet's own Crit chance.

`20 Agility ≈ 1% Crit`

---

## Stamina and Health

Hunter Stamina contributes directly to pet Health.

`1 Hunter Stamina = 2 Pet Health`

This is direct Health scaling rather than granting the pet additional Stamina.

Pet Stamina still contributes to Health through the pet's normal stat conversion.

---

## Armor

Pets inherit **30% of the Hunter's Armor**.

`Inherited Pet Armor = Hunter Armor × 0.30`

This is added to the pet's own Armor.

Pet family Armor modifiers are applied separately.

See [[Pet Families and Abilities]] for family modifiers.

---

## Expertise

Pets benefit from **Expertise**.

Expertise reduces the chance for pet melee attacks to be dodged or parried.

---

## External Buffs

Pets no longer gain stats from normal external player buffs.

Pet scaling instead comes from:

- The pet's own base stats
- Pet training
- Hunter stat inheritance
- Talents or effects specifically designed to affect the pet

---

## Family Modifiers

Pet families have separate Health, Armor, and Damage modifiers.

These are independent of Hunter stat inheritance.

For example, a family with an Armor modifier above `1.00` will still receive its normal family Armor adjustment in addition to inherited Hunter Armor.

See [[Pet Families and Abilities]] for the full modifier table.

---

## Related Mechanics

- [[Pet Fundamentals]]
- [[Pet Attack Formulas]]
- [[Pet Families and Abilities]]

---

## Testing Notes

The values above are based on current WoW Forever behavior and in-game testing.

*Sixx's Notes: Pet stat inheritance should be tested independently from direct pet stat bonuses whenever possible, since family modifiers and trained pet stats can otherwise obscure the inherited amount.*