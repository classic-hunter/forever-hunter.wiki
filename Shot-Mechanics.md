# 🏹 Shot Mechanics

Current Hunter ranged attack timing and Auto Shot mechanics in WoW Forever.

This page covers the mechanics behind **Auto Shot timing, movement, haste, retry behavior, range, and interaction with cast-time shots**.

---

## Summary

- Auto Shot has a **0.5 sec base cast time**
- The Hunter must be stationary during the cast but can move during the weapon cooldown
- Haste affects **Auto Shot timing and ranged cast-time abilities**
- Failed Auto Shot attempts use an approximately **0.5 sec retry timer**
- `UNIT_SPELLCAST_FAILED_QUIET` can be used to detect Auto Shot retry activity
- Auto Shot can fire while casting other ranged abilities
- Aimed Shot and Multi-Shot share a **6 sec cooldown**
- Ranged minimum distance is measured differently from melee range
- Automatic Auto Attack / Auto Shot switching can interfere with melee weaving

---

## Auto Shot Cycle

Auto Shot follows a repeating cycle:

> Cast → Fire → Weapon Cooldown → Cast

The base cast time is:

> 0.5 sec

The Hunter must remain stationary during the cast. Once the shot fires, the Hunter can move freely until the next cast begins.

This means the ranged weapon speed determines both how frequently the Hunter attacks and how much time is available for movement between shots.

A slower ranged weapon generally provides a larger movement window.

---

## Haste

Ranged haste affects more than just Auto Shot.

It reduces:

- Auto Shot cast time
- Auto Shot weapon cooldown
- Ranged ability cast times

Examples of ranged abilities affected by haste include:

- Aimed Shot
- Multi-Shot
- Sniper Shot

The general relationship is:

> Attack or Cast Time = Base Time / Haste

Multiple haste effects stack multiplicatively.

Common Hunter haste sources include:

- Quiver or Ammo Pouch haste
- Rapid Fire
- Deadly Aspects
- Berserking

Because both portions of the Auto Shot cycle are hasted, ranged haste reduces the complete firing cycle rather than only the visible cast.

Rapid Fire also increases **melee attack speed** in Forever.

---

## Auto Shot Interactions

Auto Shot has several behaviors that are important when evaluating shot timing.

### Retry Timer

Auto Shot uses a hidden retry timer when an attempt to begin the next cast fails. The retry interval is approximately 0.5 sec.

The client exposes this behavior through:

`UNIT_SPELLCAST_FAILED_QUIET`

This event can fire when Auto Shot attempts to begin but is unable to do so, and can therefore be used by addons to identify retry activity.

A retry can be triggered **before the ranged weapon cooldown has finished**. This means the retry timer and weapon cooldown can overlap.

Conceptually, the cycle can look like:

> Weapon Cooldown → Retry → Auto Shot Cast

but the retry does not always add additional time.

If the retry finishes **before** the weapon cooldown ends, the weapon cooldown remains the limiting factor and the shot is not delayed.

If the retry extends **past** the end of the weapon cooldown, the Hunter must wait for the retry before the `0.5 sec` Auto Shot cast can begin.

For example, with a `2.9 sec` weapon:

- Auto Shot cast: `0.5 sec`
- Weapon cooldown: `2.4 sec`
- A retry triggered with `0.5 sec` remaining on the cooldown can overlap that remaining cooldown
- Only the portion of the retry extending beyond the cooldown produces an actual delay

Once the Auto Shot cast successfully begins, the retry state is cleared.

Retry events appear to occur frequently from normal ability usage and do not always result in a visible delay.

*Sixx's Notes: `UNIT_SPELLCAST_FAILED_QUIET` firing does not by itself mean the next Auto Shot was delayed. The retry has to extend beyond the remaining weapon cooldown before it affects the shot.*

*Sixx's Notes: Manually activating Auto Shot again while the Hunter is able to fire can sometimes avoid waiting for the next retry.*

*Sixx's Notes: With automatic Auto Attack / Auto Shot switching disabled, using abilities during the Auto Shot cooldown appears to generate retry events more frequently. This may be a bug.*

### Casting Other Abilities

Auto Shot can continue firing while casting **Aimed Shot, Multi-Shot, Sniper Shot, and other compatible cast-time ranged abilities**.

### Automatic Auto Attack / Auto Shot Switching

WoW Forever includes a Combat setting that automatically switches between **Auto Attack** and **Auto Shot** when moving between melee and ranged distance.

*Sixx's Notes: For melee weaving, this setting should generally be disabled. When enabled, entering melee range can delay the next melee swing, while returning to ranged distance can delay the next Auto Shot.*

---

## Aimed Shot and Multi-Shot

Aimed Shot and Multi-Shot share the same **6 sec cooldown**.

Their casts are affected by ranged haste:

> Aimed Shot Cast = 2.0 / Haste

> Multi-Shot Cast = 0.5 / Haste

Because Auto Shot continues during these casts, they operate within the existing ranged swing cycle rather than pausing it.

See [[Attack Formulas]] for their damage calculations.

---

## Movement

The Hunter only needs to remain stationary during the Auto Shot cast.

Movement is allowed throughout the weapon cooldown.

This allows Hunters to:

- reposition between shots
- kite while maintaining ranged attacks
- move into melee range during the cooldown
- return to ranged distance before the next Auto Shot

This movement window is the basis of [[Melee Weaving]].

---

## Ranged Minimum Distance

Ranged and melee distance are measured differently.

Melee range is approximately measured:

> Hunter hitbox edge → Target hitbox edge

Ranged minimum distance is approximately measured:

> Hunter hitbox edge → Target center

The nominal ranged minimum is approximately:

> 8 yd

Against a normal player-sized target, this produces a practical ranged minimum of roughly:

> 10.8 yd

Combined with normal melee range, this creates the traditional Hunter dead zone of approximately:

> 5–11 yd

Target hitbox size affects the practical range boundary.

---

## Known Issues

Several current Forever bugs can affect observed shot timing:

- Melee swings can reset the ranged swing timer
- Automatic Auto Attack / Auto Shot switching can introduce delays when changing ranges
- Ability use appears capable of producing additional Auto Shot retry behavior

See [WoW Forever Hunter Changes#Known Forever Bugs](https://github.com/classic-hunter/forever-hunter/wiki/Forever-Hunter-Patch-Notes#-known-forever-bugs).

---

## Related Pages

- [[Ranged Attack Table]]
- [[Attack Formulas]]
- [[Melee Weaving]]
- [[Ability Mechanics]]