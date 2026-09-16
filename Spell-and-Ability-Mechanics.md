# ✨ Spell & Ability Mechanics

Reference information for **Hunter spells and abilities in WoW Classic**.

---

## 🎯 Aimed Shot

Aimed Shot is a physical ranged attack with a base cast time of:

`3.0 seconds`

Ranged haste reduces its cast time.

Aimed Shot:

- Uses ranged weapon damage
- Scales with Ranged Attack Power
- Shares a cooldown with Arcane Shot
- Can delay Auto Shot if poorly timed

For cast timing and ranged haste, see [[Shot Mechanics]].

---

## 💥 Multi-Shot

Multi-Shot is a physical ranged attack that can hit up to 3 targets.

It has an unhasted cast time of:

`0.5 seconds`

Ranged haste reduces this cast time.

Multi-Shot uses ranged weapon damage and scales with Ranged Attack Power.

For damage calculations, see [[Attack Formulas]].

---

## ✨ Arcane Shot

Arcane Shot deals **Arcane spell damage**.

Unlike Aimed Shot and Multi-Shot:

- It does **not** scale with Attack Power or Ranged Attack Power
- It can scale with Spell Power
- It uses spell-damage mechanics
- It shares a cooldown with Aimed Shot

---

## 🐍 Serpent Sting

Serpent Sting deals periodic **Nature spell damage**.

It:

- Does not scale with Ranged Attack Power
- Can scale with Spell Power
- Deals its damage over multiple ticks

For the damage formula, see [[Attack Formulas]].

---

# 🪤 Traps

Hunter traps are placed at the Hunter's location in baseline Classic and normally require the Hunter to be **out of combat**.

Feign Death can therefore be used to leave combat and immediately place a trap.

Traps have a short arming period after being placed and remain active until triggered or expired.

---

## 🔥 Fire Traps

Fire traps include:

- **Immolation Trap**
- **Explosive Trap**

Immolation Trap deals single-target Fire damage over time.

Explosive Trap deals AoE Fire damage when triggered.

---

## ❄️ Frost Traps

Frost traps include:

- **Freezing Trap**
- **Frost Trap**

Freezing Trap incapacitates the first enemy that triggers it.

Frost Trap creates an area that slows enemies moving through it.

---

## 🔁 Trap Cooldowns

With **Trap Launcher**, Fire and Frost traps use separate shared cooldown categories.

Using a Fire trap places the other Fire trap on cooldown, but does not place the Frost trap category on cooldown.

Likewise, using a Frost trap does not place the Fire trap category on cooldown.

> Without Trap Launcher, baseline Classic trap restrictions still apply.

---

# 💀 Feign Death

Feign Death attempts to drop the Hunter from combat and causes enemies to ignore the Hunter if successful.

This allows several important interactions, including:

- Escaping combat
- Dropping threat
- Feign Death → Trap
- Interrupting enemy targeting or casts

Feign Death can be **resisted** by nearby enemies.

---

## 🎲 Feign Death Resist

Historical PvE resist rates are:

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

## 📏 Feign Death Distance

Feign Death resist checks apply to relevant enemies within approximately:

`40 yards`

Enemies farther away generally do not receive the resist check.

If multiple nearby enemies are involved, any one of them resisting can prevent a clean combat drop.

---

## 🪤 Feign Death → Trap

Traps normally require you to be out of combat.

Feign Death can be used to briefly drop combat, allowing a trap to be placed immediately afterward.

Basic interaction:

`Feign Death → Combat Drops → Place Trap`

If Feign Death is resisted, the Hunter remains in combat and the trap cannot be placed.

---

# 🦅 Aspects

Hunter Aspects are instant abilities.

Only one Aspect can be active at a time.

Changing Aspects triggers the normal **Global Cooldown**.

This means switching Aspects can temporarily prevent another GCD-based ability from being used immediately.

Example:

`Aspect Change → GCD → Ability`

---

## 📋 Quick Reference

| Ability | Important Mechanic |
|---|---|
| **Aimed Shot** | Physical ranged attack; 3.0 sec unhasted cast |
| **Multi-Shot** | Physical ranged attack; 0.5 sec unhasted cast |
| **Arcane Shot** | Arcane spell damage; does not scale with RAP |
| **Serpent Sting** | Nature spell damage; does not scale with RAP |
| **Fire Traps** | Immolation / Explosive |
| **Frost Traps** | Freezing / Frost |
| **Trap Launcher** | Separates Fire and Frost trap cooldown categories |
| **Feign Death** | Can be resisted by nearby enemies |
| **FD Resist Range** | Approximately 40 yd |
| **FD vs +3 Mob** | 17% resist chance |
| **Feign Death → Trap** | Drops combat so a trap can be placed |
| **Aspects** | Instant and trigger the normal GCD |