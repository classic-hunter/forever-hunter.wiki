# 🎯 Shot Mechanics

Reference information for **Hunter ranged weapon mechanics in WoW Classic**.

---

## 🏹 Auto Shot

Auto Shot is the Hunter's basic ranged attack.

Its firing rate is based on:

- Ranged weapon speed
- Quiver / Ammo Pouch haste
- Rapid Fire
- Improved Aspect of the Hawk
- Berserking
- Other ranged attack speed effects

Auto Shot has an unhasted cast / firing time of:

`0.5 seconds`

This cast time is affected by ranged haste.

Auto Shot does not require you to remain stationary for the entire weapon-speed interval.

You only need to stop long enough for the firing period when the shot is ready.

Between Auto Shots, you can:

- Move
- Reposition
- Use instant abilities
- Melee weave

A basic movement pattern looks like:

`Auto Shot → Move → Stop → Auto Shot`

---

## ✂️ Auto Shot Clipping

**Clipping** occurs when Auto Shot is ready to fire but another action prevents it from firing.

Common causes include:

- Moving while Auto Shot is trying to fire
- Being inside minimum ranged distance
- Performing another action during the firing window

Clipping delays the Auto Shot and reduces overall damage.

A ranged swing timer is very useful for tracking this.

---

## 🚶 Movement

Hunters cannot fire Auto Shot while moving.

However, movement during the downtime between Auto Shots does not prevent the next shot as long as you stop before the firing window.

Example:

`Auto Shot → Move → Stop → Auto Shot`

This is the basis of Hunter movement, kiting, and ranged positioning.

---

## 📏 Range & Dead Zone

Hunter melee and ranged attacks use different distance calculations.

### Melee Range

Melee range is measured approximately:

`Hitbox Edge → Hitbox Edge`

Normal melee range is roughly:

`5 yards`

### Ranged Minimum Range

Ranged attacks are measured approximately:

`Player Hitbox Edge → Target Center`

The nominal minimum ranged distance is:

`8 yards`

Because the target's hitbox radius is included when measuring to its center, the practical ranged minimum is farther away than 8 yards.

Against a typical player-sized target with roughly a 2.8-yard hitbox radius:

`8 + 2.8 ≈ 10.8 yards`

This creates a practical dead zone of approximately:

`5–11 yards`

The exact dead zone changes based on target hitbox size.

Larger targets can therefore have a larger practical dead zone.

---

## ⚡ Ranged Attack Speed / Haste

Ranged attack speed effects stack **multiplicatively**.

Haste affects Auto Shot's:

- Time between shots
- 0.5-second firing time

Sources include:

- Quivers / Ammo Pouches
- Rapid Fire
- Improved Aspect of the Hawk
- Troll Berserking
- Other ranged attack speed effects

A simplified haste formula is:

`Attack Time = Base Attack Time / Haste Modifier 1 / Haste Modifier 2 / ...`

Example:

If two separate effects provide:

`15% Haste`

and:

`40% Haste`

They are applied multiplicatively:

`Base Attack Time / 1.15 / 1.40`

rather than simply adding them together as 55%.

More haste results in:

- Faster Auto Shots
- Shorter firing windows
- Smaller gaps between Auto Shots
- Less room for movement
- Less room for melee weaving
- Greater clipping risk

---

## 🚀 Rapid Fire

Rapid Fire significantly increases ranged attack speed.

This reduces both:

- Time between Auto Shots
- Auto Shot firing time

During Rapid Fire, Auto Shots occur much more frequently, leaving less room for movement and melee weaving.

---

## 🦅 Improved Aspect of the Hawk

Improved Aspect of the Hawk can proc from **Auto Shot only**.

The proc chance depends on the number of talent points invested.

When active, it increases ranged attack speed.

The haste stacks multiplicatively with other ranged attack speed effects such as:

- Quiver / Ammo Pouch haste
- Rapid Fire
- Berserking
- Other haste effects

> **TODO:** Add exact proc chance by talent rank, haste amount, and duration.

---

## 🕒 Weapon Speed

Weapon speed affects both damage and Auto Shot timing.

Slower ranged weapons provide larger gaps between Auto Shots.

This gives more room for:

- Movement
- Repositioning
- Melee weaving

Faster weapons provide more frequent Auto Shots but leave smaller windows between them.

Weapon speed therefore affects:

- Auto Shot timing
- Clipping
- Movement windows
- Melee weaving
- Damage calculations

See [[Attack Formulas]] for ranged damage formulas.

---

## 📋 Quick Reference

| Mechanic | Behavior |
|---|---|
| **Auto Shot** | 0.5 sec unhasted firing time |
| **Movement** | Prevents Auto Shot from firing while moving |
| **Clipping** | Delaying an Auto Shot with another action |
| **Minimum Ranged Range** | 8 yd measured toward target center |
| **Practical Dead Zone** | Approximately 5–11 yd vs normal-sized targets |
| **Haste** | Stacks multiplicatively |
| **Rapid Fire** | Speeds Auto Shot timing and firing time |
| **Improved Aspect of the Hawk** | Procs from Auto Shot only and stacks with other haste |
| **Weapon Speed** | Determines Auto Shot spacing and available movement windows |

---

## 🔍 To Verify / Expand

- Exact Auto Shot firing-window behavior
- Additional hitbox behavior for very large targets