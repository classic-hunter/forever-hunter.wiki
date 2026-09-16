# ⚔️ Melee Weaving

Reference information for **Hunter melee weaving in WoW Classic**.

---

## 🦖 What is Melee Weaving?

Melee weaving is adding melee attacks into your ranged rotation without significantly delaying ranged attacks.

Ranged and melee attacks operate independently, allowing you to use the downtime between Auto Shots to move in, attack, and move back out.

Basic weave:

`Auto Shot → Move In → Raptor Strike → Move Out → Auto Shot`

For Auto Shot timing, movement, retry time, and range behavior, see [[Shot Mechanics]].

---

## ⏱️ Ranged and Melee Attacks

Ranged and melee attacks operate independently.

If a melee attack is ready but the target is out of range, the attack waits until the game is able to attempt it again.

There appears to be a hidden retry behavior when a melee attack cannot occur. This is why pre-queuing Raptor Strike can sometimes delay the attack after entering melee range.

---

## 🦖 Raptor Strike

Raptor Strike is an **on-next-swing** ability that converts your next melee attack into a **yellow attack**.

Compared to a normal white swing, Raptor Strike:

- Cannot glance
- Uses the special attack table
- Adds bonus damage
- Can proc Windfury

### Do Not Pre-Queue Raptor Strike

Activate Raptor Strike **after entering melee range**.

Pre-queuing it while out of range can cause a delay before the attack occurs.

Use:

`Enter Melee → Activate Raptor Strike → Attack → Leave`

Avoid:

`Queue Raptor Strike at Range → Move In → Delayed Attack`

---

## ⚪ White Attacks

Normal melee swings are **white attacks** and can:

- Hit
- Crit
- Miss
- Glance

Raptor Strike is a yellow attack and therefore cannot be a glancing blow.

---

## 🧠 Advanced Weaving

If Raptor Strike is still on cooldown but you have an open ranged window, you can use it for a normal melee swing.

Example:

`Auto Shot → Move In → White Swing → Move Out → Auto Shot`

This lets you add extra melee damage between Raptor Strike weaves without waiting for Raptor Strike to come back up.

---

## 🌪️ Windfury & Wing Clip

Both **Raptor Strike** and **Wing Clip** can proc Windfury.

When Windfury procs, the extra attack occurs **immediately on the same server tick**.

Wing Clip can be used during the weave for an additional Windfury proc opportunity.

### Raptor Strike Macro

```lua
#showtooltip
/stopcasting
/cast Raptor Strike
/startattack
```

Use this macro **after entering melee range**.

It:

- Stops your current cast
- Activates Raptor Strike
- Starts your melee attack

---

## 💪 Melee-Specific Buffs

Melee weaving allows Hunters to benefit from melee-only effects such as:

- Juju Might
- Juju Power
- Strength food
- Melee Attack Power
- Melee Crit
- Elemental Sharpening Stone
- Windfury

See [[Consumables]] for more information.

---

## 🏃 Movement Speed

Movement speed makes weaving easier by reducing the time required to:

- Enter melee range
- Return to ranged position

This reduces the amount of ranged uptime lost during a weave.

---

## ✂️ Avoiding Ranged Delay

The goal is to gain melee damage without unnecessarily delaying your ranged attacks.

Poor timing can cause:

- Auto Shot clipping
- Auto Shot retry time
- Lost ranged uptime

See [[Shot Mechanics]] for Auto Shot timing and retry behavior.

---

## 📋 Quick Reference

| Mechanic | Behavior |
|---|---|
| **Ranged / Melee Attacks** | Operate independently |
| **Raptor Strike** | On-next-swing yellow melee attack |
| **Raptor Strike Timing** | Activate after entering melee range |
| **Yellow Attacks** | Cannot glance |
| **White Attacks** | Can glance |
| **Advanced Weaving** | Use open ranged windows for extra white swings |
| **Raptor Strike** | Can proc Windfury |
| **Wing Clip** | Can proc Windfury |
| **Windfury** | Extra attack occurs immediately on the same server tick |
| **Movement Speed** | Reduces time spent completing the weave |