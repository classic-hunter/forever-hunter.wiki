# ⚔️ Melee Weaving

Reference information for **Hunter melee weaving in WoW Classic**.

---

## 🦖 What is Melee Weaving?

Melee weaving is the practice of adding melee attacks into your ranged rotation without significantly delaying your ranged attacks.

Hunters can do this because ranged and melee attacks operate independently.

The basic idea is:

`Auto Shot → Move In → Melee Attack → Move Out → Auto Shot`

The goal is to use the downtime between ranged attacks to add extra melee damage.

For Auto Shot timing, movement, retry time, and range behavior, see [[Shot Mechanics]].

---

## ⏱️ Ranged and Melee Attacks

Ranged and melee attacks operate independently.

A melee attack that is ready but cannot attack because the target is out of range simply waits until the game is able to perform the attack again.

Once the Hunter is back in melee range, the attack can occur.

There appears to be a hidden retry behavior involved when an attack cannot be performed, similar in concept to Auto Shot retry time, but the exact event is hidden.

This is also why pre-queuing Raptor Strike can sometimes cause a noticeable delay.

---

## 🦖 Raptor Strike & Yellow Attacks

Raptor Strike is an **on-next-swing** melee ability that converts your next main-hand melee attack into a **yellow attack**.

This gives it several advantages over a normal white swing:

- Cannot be a glancing blow
- Uses the special attack table
- Adds Raptor Strike's bonus damage
- Can trigger melee effects such as Windfury

### Important: Do Not Pre-Queue Raptor Strike

Raptor Strike should **not** be queued before entering melee range.

If it is activated while you are still out of melee range, the failed attack attempt can cause a delay before the game attempts the attack again.

For the cleanest weave:

1. Move into melee range
2. Activate Raptor Strike
3. Allow the attack to occur
4. Move back out

Ideal:

`Enter Melee → Activate Raptor Strike → Attack → Leave`

Avoid:

`Queue Raptor Strike at Range → Move In → Delayed Attack`

Because Raptor Strike replaces the next main-hand white swing, you do not receive both a normal main-hand white hit and Raptor Strike from the same swing.

---

## ⚪ White Attacks

Normal melee swings are **white attacks**.

White melee attacks can:

- Hit
- Crit
- Miss
- Glance

Against higher-level targets, glancing blows reduce the damage of normal melee swings.

Raptor Strike avoids the glancing blow penalty because it converts the attack into a yellow attack.

---

## 🔄 Basic Weave

A basic melee weave looks like:

`Auto Shot → Move In → Raptor Strike → Move Out → Auto Shot`

A typical sequence is:

1. Fire Auto Shot
2. Move toward the target during the ranged cooldown
3. Enter melee range
4. Activate Raptor Strike
5. Allow the melee attack to occur
6. Move back to ranged position
7. Resume ranged attacks

The goal is simply to add the melee attack without unnecessarily delaying your ranged attacks.

---

## 🌪️ Windfury & Wing Clip

Both **Raptor Strike** and **Wing Clip** can proc Windfury.

When Windfury procs, its extra attack occurs **immediately on the same server tick**.

Wing Clip is useful during a melee weave because it provides another opportunity to trigger Windfury while already in melee range.

A useful Raptor Strike macro is:

```lua
#showtooltip
/stopcasting
/cast Raptor Strike
/startattack
```

This macro:

- Stops any current cast
- Activates Raptor Strike
- Starts your melee attack

Use it **after entering melee range** to avoid pre-queuing Raptor Strike.

Wing Clip can then be used during the same melee visit for an additional Windfury proc opportunity.

---

## 💪 Melee-Specific Buffs

Melee weaving allows Hunters to benefit from effects that do not increase ranged damage.

Examples include:

- Juju Might
- Juju Power
- Strength food
- Melee Attack Power buffs
- Melee Crit buffs
- Elemental Sharpening Stone
- Windfury

See [[Consumables]] for Hunter consumables.

---

## 🏃 Movement Speed

Movement speed directly affects the amount of time required to complete a melee weave.

Faster movement means:

- Faster entry into melee range
- Faster return to ranged position
- Less time spent away from ranged attacks

Movement speed can therefore indirectly increase the value of melee weaving.

---

## ✂️ Avoiding Ranged Delay

The goal of melee weaving is to gain melee damage without unnecessarily sacrificing ranged damage.

Poor execution can cause:

- Auto Shot clipping
- Auto Shot retry time
- Lost ranged uptime

See [[Shot Mechanics]] for Auto Shot cast time, cooldown, and retry behavior.

---

## 🧠 When to Weave

Melee weaving is useful when:

- Raptor Strike is available
- The target can safely be approached
- Encounter mechanics allow the movement
- You can return to ranged position without excessive delay

Skipping a weave is better than forcing one that causes a large ranged delay or puts you in a bad position.

---

## 📋 Quick Reference

| Mechanic | Behavior |
|---|---|
| **Ranged / Melee Attacks** | Operate independently |
| **Melee Attack Out of Range** | Waits until another attack attempt can occur |
| **Raptor Strike** | On-next-swing yellow melee attack |
| **Raptor Strike Timing** | Activate only after entering melee range |
| **Yellow Attacks** | Cannot glance |
| **White Attacks** | Can glance |
| **Windfury** | Extra attack occurs immediately on the same server tick |
| **Raptor Strike** | Can proc Windfury |
| **Wing Clip** | Can proc Windfury |
| **Movement Speed** | Reduces the time required to complete a weave |