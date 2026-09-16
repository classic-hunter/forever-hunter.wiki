# 🎯 Shot Mechanics

Reference information for **Hunter ranged weapon mechanics in WoW Classic**.

---

## 🏹 Auto Shot

Auto Shot is the Hunter's basic ranged attack.

Its timing has two distinct parts:

- **Cast Time** — the brief period where you must be stationary for the shot to fire
- **Cooldown** — the time between Auto Shots, during which you are free to move

### Cast Time

Auto Shot has an unhasted cast time of:

`0.5 seconds`

You must be stationary during this cast for the shot to fire.

Ranged haste reduces this cast time.

### Cooldown

After Auto Shot fires, it enters a cooldown based on your ranged weapon speed and haste.

During the cooldown you can:

- Move
- Reposition
- Use instant abilities
- Melee weave

You only need to stop again when the cooldown ends and the next Auto Shot begins casting.

Basic Auto Shot cycle:

`Cast → Auto Shot fires → Cooldown → Cast → Auto Shot fires`

Movement example:

`Stop & Cast → Auto Shot → Move during Cooldown → Stop & Cast → Auto Shot`

This separation between **cast time** and **cooldown** is the basis of Hunter movement and shot timing.

---

## ✂️ Auto Shot Clipping

**Clipping** occurs when Auto Shot is ready to cast but another action prevents or delays it.

Common causes include:

- Moving while Auto Shot is ready
- Performing another action during the Auto Shot cast window
- Being inside minimum ranged distance
- Triggering the Auto Shot retry timer at a bad time

Clipping delays the next Auto Shot and reduces overall damage.

A ranged swing timer is very useful for tracking this.

---

## 🔁 Auto Shot Retry Time

Auto Shot has a hidden **0.5-second retry timer**.

The retry timer occurs whenever the game attempts to cast Auto Shot but the cast cannot begin.

Common examples include:

- Moving while Auto Shot is ready to cast
- Recasting Auto Shot while another spell is being cast
- Casting another ability immediately before Auto Shot attempts to cast
- Recasting Auto Shot at any point during its cooldown

When this happens, Auto Shot does not continuously check every frame for the next opportunity to cast.

Instead, it waits:

`0.5 seconds`

and then tries again.

If the next attempt also fails, another 0.5-second retry begins.

### Example

`Auto Shot attempts to cast → Cannot cast → 0.5 sec retry → Attempts again`

This continues until Auto Shot is able to cast successfully.

### Resetting the Retry Timer

The retry timer can be reset by manually recasting Auto Shot when you are actually able to cast it.

If Auto Shot is ready and you manually recast it while:

- Stationary
- Not casting another spell
- In valid ranged distance
- Otherwise able to fire

the Auto Shot cast can begin immediately instead of waiting for the next retry attempt.

### Practical Effect

A failed Auto Shot attempt can delay the next cast by up to roughly:

`0.5 seconds`

The retry mechanic is especially important when:

- Moving
- Stutter stepping
- Melee weaving
- Recasting Auto Shot manually
- Casting abilities close to the Auto Shot cast window

The ideal pattern is to make sure Auto Shot is able to begin casting when its cooldown finishes.

If it misses that opportunity, you can either:

- Wait for the next 0.5-second retry
- Manually recast Auto Shot once you are able to cast it

---

## 🚶 Movement

Hunters must be stationary during Auto Shot's **cast time**, but are free to move during its **cooldown**.

Auto Shot has a base unhasted cast time of:

`0.5 seconds`

Once the shot fires, you can move freely during the cooldown.

If Auto Shot attempts to cast while you are moving, the cast fails and the **0.5-second retry timer** begins.

Example:

`Stop → Cast → Auto Shot → Move during Cooldown → Stop before next Cast → Auto Shot`

Moving during the cast prevents the shot from firing.

Moving during the cooldown is safe as long as Auto Shot is able to begin casting when the cooldown finishes.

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

- Cast time
- Cooldown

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

- Faster Auto Shot casts
- Shorter Auto Shot cooldowns
- Smaller movement windows
- Less room for melee weaving
- Greater clipping risk

---

## 🚀 Rapid Fire

Rapid Fire significantly increases ranged attack speed.

This reduces both:

- Auto Shot cast time
- Auto Shot cooldown

During Rapid Fire, Auto Shots occur much more frequently, leaving less room for:

- Movement
- Repositioning
- Melee weaving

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

Weapon speed affects both Auto Shot damage and timing.

Slower ranged weapons provide longer Auto Shot cooldowns.

This gives more room for:

- Movement
- Repositioning
- Melee weaving

Faster weapons provide more frequent Auto Shots but leave smaller windows between casts.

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
| **Auto Shot Cast Time** | 0.5 sec unhasted; you must be stationary |
| **Auto Shot Cooldown** | Based on weapon speed and haste; you can move freely |
| **Movement** | Allowed during cooldown, not during cast |
| **Clipping** | Delaying the next Auto Shot cast/fire |
| **Retry Time** | Failed Auto Shot casts retry every 0.5 sec |
| **Manual Recast** | Recasting Auto Shot while able to cast can reset the retry timer |
| **Minimum Ranged Range** | 8 yd measured toward target center |
| **Practical Dead Zone** | Approximately 5–11 yd vs normal-sized targets |
| **Haste** | Stacks multiplicatively |
| **Rapid Fire** | Speeds both Auto Shot cast time and cooldown |
| **Improved Aspect of the Hawk** | Procs from Auto Shot only and stacks with other haste |
| **Weapon Speed** | Determines Auto Shot spacing and available movement windows |

---

## 🔍 To Verify / Expand

- Improved Aspect of the Hawk proc chance by rank
- Improved Aspect of the Hawk haste amount and duration
- Additional hitbox behavior for very large targets