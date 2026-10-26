# ⚔️ Melee Weaving

Hunter melee weaving mechanics in WoW Forever.

Melee weaving uses the downtime between ranged attacks to add high-value melee attacks while minimizing the ranged damage lost to movement and timing.

---

## Summary

- Melee weaving converts part of the ranged attack cycle into additional **weapon-damage attacks**
- Slow melee weapons carry substantially more damage per hit than ranged weapons, and several Hunter melee abilities reuse that larger damage packet
- Raptor Strike, Mongoose Bite, Strider Kick, and Wing Clip can all trigger **Windfury**
- A full base-speed weave requires about **1.90 sec of movement alone**
- Even excellent execution generally adds another **~0.6–0.7 sec** of combined reaction time
- **~2.6 sec** is an exceptionally fast base-speed weave, while **~2.8–3.0 sec** is a more realistic clean weave
- Movement speed helps until **reaction time, GCD availability, or melee swing timing** becomes the limiting factor
- BM has substantial rotational room for weaving, while MM and especially Survival have increasingly competitive GCD usage
- **Current Forever bug:** a melee swing resets the ranged swing timer

---

## Why Weaving Is Valuable

The value of melee weaving comes from more than simply adding another auto attack.

Hunter melee weapons can carry considerably more **damage per hit** than ranged weapons, and several melee abilities reuse that weapon damage.

For any weapon:

`Average Weapon Damage ≈ Weapon DPS × Weapon Speed`

This means both weapon DPS and weapon speed affect the amount of damage packed into each individual attack.

### Rhok'delar Example

Using Rhok'delar as a familiar ranged example:

**Rhok'delar**
- `89–166` weapon damage
- `2.90` speed
- `43.97 DPS`

With WoW Forever's `22 DPS` epic ammunition:

`43.97 + 22 = 65.97 effective ranged DPS`

Average weapon damage:

`(89 + 166) / 2 = 127.5`

Ammo contribution per shot:

`22 × 2.90 = 63.8`

Total before Ranged Attack Power:

`127.5 + 63.8 = 191.3 average ranged damage`

For comparison, a `3.80` speed melee weapon with approximately `77.4 DPS` deals:

`77.4 × 3.80 = ~294 average weapon damage`

That gives:

`294 / 191.3 = ~1.54`

or approximately **54% more raw damage per melee weapon event**.

This is before considering Attack Power, ability bonuses, Crit, or Windfury.

---

### Why Weapon Speed Matters

Even if a ranged and melee weapon had the **same DPS**, the slower weapon would still carry more damage in each individual weapon hit.

At equal DPS:

`3.8 / 3.2 = 1.1875`

A `3.8` speed weapon therefore has approximately:

**18.75% more weapon damage per hit**

than a `3.2` speed weapon of identical DPS.

Compared with Rhok'delar's `2.90` speed:

`3.8 / 2.9 = ~1.31`

At identical DPS, the `3.8` speed weapon would still carry about:

**31% more weapon damage per hit**.

This matters because weapon-based melee abilities can repeatedly leverage that larger damage packet.

---

## Melee Damage Payload

A melee window can contain more than one weapon-damage event.

Potential sources include:

- Raptor Strike
- Mongoose Bite
- Strider Kick
- White melee attacks
- Windfury

A simplified representation is:

`Weave Damage = Raptor + Mongoose + Strider + White Swing + Expected Windfury`

Only abilities actually available during that particular weave are included.

The important comparison is not simply:

`Melee Hit vs. Auto Shot`

but:

`Melee Damage Added - Ranged Damage Lost`

A clean weave can add several melee damage events while causing relatively little ranged delay.

A poor weave can land all of its melee attacks and still lose damage overall if the next ranged attack is delayed too heavily.

---

## Windfury

Several Hunter melee abilities can trigger Windfury:

- Raptor Strike
- Mongoose Bite
- Strider Kick
- Wing Clip

When Windfury triggers, the extra attack occurs immediately rather than waiting for the next normal melee swing.

Expected Windfury value can be represented as:

`Expected Windfury Damage = Proc Chance × Windfury Attack Damage`

Across repeated melee windows, Windfury becomes part of the expected value of weaving rather than something that can simply be ignored as occasional bonus damage.

---

## Weave Timing

After Auto Shot fires, the ranged weapon enters its cooldown.

That cooldown provides the initial opportunity to weave.

A complete weave involves:

1. Reacting to the Auto Shot
2. Moving through the dead zone
3. Reacting to entering melee range
4. Performing the melee action or actions
5. Reacting and turning back toward ranged distance
6. Moving back through the dead zone
7. Reactivating Auto Shot once ranged distance is reached

A useful approximation is:

`Weave Time = Travel Time + Reaction Time + Ability / Swing Delays`

---

![Anatomy of a Melee Weave](https://raw.githubusercontent.com/classic-hunter/forever-hunter/master/anatomy%20of%20weave.png)

> Anatomy of a Melee Weave — top-down range diagram showing melee range, dead zone, ranged boundary, movement distance, reaction points, and example weave timing.

---

### Travel Time

The practical ranged boundary is approximately:

`10.67 yd`

Effective melee range is approximately:

`4.0 yd`

The Hunter therefore travels approximately:

`10.67 - 4.0 = 6.67 yd`

through the dead zone in each direction.

Base player run speed is approximately:

`7 yd/sec`

#### Base Movement Speed

One-way travel:

`6.67 / 7 = ~0.95 sec`

Full in-and-out travel:

`~1.90 sec`

#### 130% Movement Speed

Movement speed:

`7 × 1.30 = 9.1 yd/sec`

One-way travel:

`6.67 / 9.1 = ~0.73 sec`

Full in-and-out travel:

`~1.47 sec`

#### General Formula

`One-Way Travel = 6.67 / (7 × MovementSpeedMod)`

`Total Travel = 13.34 / (7 × MovementSpeedMod)`

---

### Reaction Time

There are roughly four major reaction points during a weave:

1. **Auto Shot fires → begin moving in**
2. **Enter melee range → activate the melee attack**
3. **Melee attack occurs → turn and move out**
4. **Enter ranged distance → reactivate Auto Shot**

Even very strong weaves generally accumulate approximately:

`0.6–0.7 sec`

of combined reaction delay across these four transitions.

At base movement speed:

`~1.90 sec travel + ~0.6–0.7 sec reaction`

produces a practical lower range of approximately:

`~2.5–2.6 sec`

A **~2.6 sec weave at base movement speed is very fast**.

For an average player, a clean weave around:

`~2.8–3.0 sec`

is a more realistic expectation.

#### Practical Timing

- **~2.6 sec:** exceptionally fast base-speed weave
- **~2.8–3.0 sec:** realistic clean weave for an average player
- **Above ~3.0 sec:** increasingly likely to cause meaningful ranged delay depending on weapon speed and haste

---

### Movement Speed and Diminishing Value

Movement speed directly reduces the travel portion of the weave.

At base speed:

`~1.90 sec travel`

At `130%` movement speed:

`~1.47 sec travel`

Difference:

`~0.43 sec`

Movement speed does not remove:

- reaction time
- Global Cooldown restrictions
- melee swing timing
- ability availability

As movement becomes faster, these other delays become a larger portion of the total weave.

This means movement speed eventually provides diminishing returns for reducing the total time of the melee sequence.

---

### Global Cooldown Limitation

Most instant Hunter abilities use the **1.5 sec Global Cooldown**.

Consider:

`Ranged Instant → Move In → Melee Instant`

If the ranged ability starts a GCD immediately before the Hunter moves into melee, reaching melee range before that GCD expires does not allow the melee ability to be used sooner.

For example:

`1.0 sec movement + 0.5 sec waiting for GCD`

provides little rotational advantage over taking approximately:

`1.5 sec`

to reach melee range.

This is particularly relevant when weaving:

- Mongoose Bite
- Strider Kick
- Wing Clip

Movement speed still improves positioning and the return trip, but the GCD can become the actual limiting factor.

---

## Rotational Space

Different Hunter builds have very different amounts of rotational time available for melee abilities.

The examples below use a **15-second reference window**. They are not intended to define a mandatory rotation; they simply show the relative GCD and cast-time pressure created by different ability packages.

Assumptions:

- `1.5 sec` Global Cooldown
- approximately `15%` ranged haste
- Aimed Shot treated as approximately `1.5 sec`
- Sniper Shot treated as approximately `3.5 sec`
- Serpent Sting once every `15 sec`
- Arcane Shot / Summon Hawk every `6 sec`
- Multi-Shot / Aimed Shot every `6 sec`
- Sniper Shot every `15 sec`
- Mongoose Bite every `5 sec`
- Strider Kick every `8 sec`

| Rotation Example | Occupied Time | Utilization | Rotational Space |
|---|---:|---:|---:|
| BM ranged baseline | `~9.0 sec` | `60%` | **~6.0 sec free** |
| MM + Sniper Shot | `~12.5 sec` | `83%` | **~2.5 sec free** |
| MM / SV + Sniper + Strider Kick | `~15.3 sec` | `102%` | **~0.3 sec over** |
| SV + Mongoose Bite + Strider Kick | `~16.3 sec` | `109%` | **~1.3 sec over** |

The important takeaway is not that every ability must be used exactly on cooldown.

Instead, this shows the relative rotational pressure:

- **BM** has substantial unused GCD space, so weaving can often fill otherwise empty rotational time.
- **MM** is tighter because Sniper Shot occupies a significant amount of cast time.
- **MM / SV** approaches full rotational occupancy once Strider Kick is added.
- **SV** can easily demand more GCD time than exists when Mongoose Bite and Strider Kick are both prioritized.

Abilities will naturally drift, be delayed, or be skipped depending on priority, encounter length, target count, and whether effects such as Serpent Sting are maintained.

---

## Melee Window

### Raptor Strike

Raptor Strike is the primary weave attack.

It modifies the next eligible Main Hand swing rather than immediately performing an attack.

The resulting attack:

- uses the special melee attack table
- cannot glance
- can critically strike
- adds Raptor Strike bonus damage
- can trigger Windfury

Raptor Strike should generally be activated **after entering melee range**.

Pre-queueing from range can delay the attack once melee range is reached.

*Sixx's Notes: Queue Raptor Strike after entering melee range rather than during the approach.*

See [[Attack Formulas]] for the damage formula.

---

### Mongoose Bite

Through **Expose Prey**, attacks against a target affected by Hunter's Mark can activate Mongoose Bite offensively.

Mongoose Bite deals **melee weapon damage plus bonus damage** and can trigger **Windfury**.

An available Mongoose Bite substantially increases the damage potential of the next melee window.

---

### Strider Kick

Strider Kick deals **100% melee weapon damage** and can trigger **Windfury**.

Its movement-speed effect can also shorten the return trip to ranged distance.

This gives Strider Kick value both as:

- additional weapon-based melee damage
- movement assistance during the weave

---

### Wing Clip

Wing Clip can also trigger **Windfury**.

Its direct damage is not the main reason to use it offensively, but it provides another possible Windfury trigger during a melee window.

---

### White Weaving

Raptor Strike does not need to be available for a melee window to have value.

A ready normal melee swing can also be woven:

`Auto Shot → Move In → White Swing → Move Out → Auto Shot`

White melee attacks can:

- hit
- crit
- miss
- glance

Their value depends heavily on whether they can be added without causing additional ranged delay.

---

## Weapon Speed and Haste

Both ranged and melee weapon speed affect weaving.

A slower ranged weapon provides a larger time window between Auto Shots.

A slower melee weapon generally delivers more weapon damage per successful melee attack.

Ranged haste reduces:

- Auto Shot cast time
- Auto Shot cooldown
- ranged ability cast times

This reduces the amount of real time available to complete a weave.

Melee haste separately changes when the next melee swing becomes available.

A weave that fits cleanly at one haste value may not fit at another.

---

## Current Forever Swing Reset Bug

In Classic, melee and ranged swing timers normally operate independently.

**Current Forever behavior:** a melee swing resets the ranged swing timer.

A ranged attack does **not** similarly reset the melee swing timer.

This means the melee attack itself currently starts a new ranged swing cycle.

The bug materially changes the normal cost of weaving and prevents Classic optimization from being applied directly to Forever.

See [[WoW Forever Hunter Changes#-known-forever-bugs|Known Forever Bugs]].

---

## Automatic Auto Attack / Auto Shot Switching

WoW Forever can automatically switch between Auto Attack and Auto Shot based on range.

For melee weaving, this should generally be **disabled**.

Automatic switching can introduce delays when:

- entering melee range
- returning to ranged range

Manual control produces more predictable timing.

---

## Evaluating a Weave

The correct way to evaluate a weave is to consider the entire ranged-to-melee-to-ranged sequence rather than simply checking whether the melee attacks landed.

Important timing points include:

- previous Auto Shot
- movement start
- entry into melee range
- GCD state
- melee swing state
- Raptor Strike
- Expose Prey / Mongoose Bite availability
- Strider Kick
- Windfury
- movement back toward ranged distance
- return to ranged distance
- Auto Shot reactivation
- Auto Shot retry behavior
- next Auto Shot

The final comparison is:

`Melee Damage Added vs. Ranged Damage Lost`

A successful weave maximizes the first while minimizing the second.

---

## Related Pages

- [[Shot Mechanics]]
- [[Attack Formulas]]
- [[Ranged Attack Table]]
- [[Spell and Ability Mechanics]]