# ♾️ WoW Forever Hunter Changes

Documented Hunter and pet changes in **WoW Forever** compared with standard WoW Classic.

This page is intended to function as an unofficial set of Hunter patch notes for WoW Forever.

## 🔎 Verification Note

A 🔵 marks information **explicitly confirmed by Blizzard** in official WoW Forever class updates, deep dives, or patch notes.

Unmarked information comes from current tooltips, client data, or in-game testing.

---

## 📑 Table of Contents

- [✨ New Hunter Abilities](#-new-hunter-abilities)
- [🏹 Hunter Ability Changes](#-hunter-ability-changes)
- [🪤 Trap Changes](#-trap-changes)
- [⚙️ Hunter Mechanics](#️-hunter-mechanics)
- [🧬 Racial Changes](#-racial-changes)
- [🐺 Pet Stat Scaling](#-pet-stat-scaling)
- [⚡ Pet Focus Regeneration](#-pet-focus-regeneration)
- [😊 Pet Happiness](#-pet-happiness)
- [💪 Pet Buffs](#-pet-buffs)
- [🐾 Pet Attack Speed and Damage](#-pet-attack-speed-and-damage)
- [🐺 Pet Family and Ability Changes](#-pet-family-and-ability-changes)
- [🌳 Talent Changes](#-talent-changes)
- [🦖 Devilsaur Tooth](#-devilsaur-tooth)
- [🛡️ Tier 1 Hunter Set Bonuses](#️-tier-1-hunter-set-bonuses)
- [🐛 Known Beta Bugs](#-known-beta-bugs)

---

## ✨ New Hunter Abilities

### Summon Hawk

- 🔵 New **16-point Beast Mastery milestone talent**
- 🔵 Deals initial damage and summons a Hawk to attack the target for **18 sec**
- 🔵 Up to **2 Hawks** can be active at once
- 🔵 Shares a cooldown with **Arcane Shot**
- Rank 1 is granted by the talent
- Later ranks are learned from the Hunter trainer

**Damage:**  
`Talent / 58 / 96 / 119`

---

### Sniper Shot

- 🔵 New **31-point Marksmanship milestone talent**
- 🔵 Requires **Trueshot Aura**
- 🔵 **4 sec cast**
- 🔵 **15 sec cooldown**
- 🔵 **45 yd base range**
- 🔵 Increases the range of the next **3 Shots by 10 yd**
- Rank 1 is granted by the talent
- Later ranks are learned from the Hunter trainer

**Bonus Damage:**  
`Talent / 225 / 295`

---

### Strider Kick

- 🔵 New **21-point Survival milestone talent**
- 🔵 Instant melee attack
- 🔵 Increases movement speed by **30% for 3 sec**
- 🔵 Can be used while **disarmed or without a Main Hand weapon equipped**
- Deals **100% melee weapon damage**
- **8 sec cooldown**

---

## 🏹 Hunter Ability Changes

### Aimed Shot

- 🔵 ~~Talent ability~~ → baseline ability learned at **level 20**
- Cast time reduced from ~~3 sec~~ to **2 sec**
- 🔵 Shares a cooldown with **Multi-Shot**

**Classic Bonus Damage:**  
`70 / 125 / 200 / 330 / 460 / 600`

**Forever Bonus Damage:**  
`20 / 34 / 55 / 89 / 125 / 166`

---

### Arcane Shot

- 🔵 No longer shares a cooldown with **Aimed Shot**
- Scales with **10% Ranged Attack Power**
- Classic Spell Power scaling removed

**Formula:**

`Base Damage + (RAP × 0.10)`

**Classic Base Damage:**  
`13 / 21 / 33 / 59 / 83 / 115 / 145 / 183`

**Forever Base Damage:**  
`20 / 26 / 39 / 65 / 94 / 134 / 170 / 217`

---

### Serpent Sting

- Scales with **15% RAP** over its full duration
- Each tick gains **3% RAP**
- Ticks can **crit**
- Uses the Hunter's **ranged Crit chance**
- Damage is dynamically recalculated and does **not snapshot Attack Power**
- RAP changes while active affect subsequent ticks
- Classic Spell Power scaling removed

**Classic Total Base Damage:**  
`20 / 40 / 80 / 140 / 210 / 290 / 385 / 490 / 555`

**Forever Total Base Damage:**  
`10 / 30 / 60 / 110 / 170 / 240 / 320 / 415 / 555`

---

### Damage over Time

- Hunter damage-over-time effects can **crit**
- Hunter DoTs use **ranged Crit**
- DoTs dynamically recalculate damage rather than snapshotting Attack Power

---

### Raptor Strike

- Bonus damage progression changed
- Rank 1 Mana cost reduced from ~~15~~ to **10 Mana**
- Uses **melee weapon damage + bonus damage**

**Classic Bonus Damage:**  
`5 / 11 / 21 / 34 / 50 / 80 / 110 / 140`

**Forever Bonus Damage:**  
`5 / 11 / 21 / 30 / 35 / 40 / 55 / 70`

---

### Mongoose Bite

Changed from flat damage to:

`Melee Weapon Damage + Bonus Damage`

**Classic Flat Damage:**  
`25 / 45 / 75 / 115`

**Forever Bonus Damage:**  
`15 / 22 / 37 / 57`

---

### Multi-Shot

- 🔵 Shares a cooldown with **Aimed Shot**
- ~~Ranks 2–5~~ removed
- Now has **one rank**
- ~~Instant~~ → **0.5 sec cast**
- Cooldown reduced from ~~10 sec~~ to **6 sec**
- Costs **13.9% base Mana**
- Cast time is affected by haste

---

### Scorpid Sting

- 🔵 ~~Reduces Strength and Agility~~ → reduces target **chance to hit by 2%**
- Does **not stack with Insect Swarm**
- ~~Ranks 2–4~~ removed
- Now has **one rank**
- Duration is **20 sec**
- Costs **9% base Mana**

---

### Volley

- ~~1 min cooldown~~ removed
- Damage increased
- Attack Power scaling still needs to be verified

**Classic Damage per Tick:**  
`50 / 65 / 80`

**Forever Damage per Tick:**  
`70 / 91 / 112`

---

### Rapid Fire

- Now increases both **ranged and melee attack speed by 40% for 15 sec**

---

### Viper Sting

- Now has a **15 sec cooldown**

---

### Aspect of the Beast

- 🔵 Now grants **melee Attack Power**
- Expanded from **1 rank to 4 ranks**
- Still makes the Hunter untrackable

**Melee Attack Power:**  
`50 / 70 / 90 / 110`

---

### Aspect of the Monkey

- Now has a **100 yd aura range**
- The Hunter's pet can benefit from the Aspect through **Improved Aspect of the Monkey**

---

### Eyes of the Beast

- 🔵 ~~Improved Eyes of the Beast~~ removed as a talent and its functionality made baseline
- Duration increased from ~~1 min~~ to **2 min**

---

### Disengage

- 🔵 Threat reduction effect has been **doubled**
- 🔵 Disables auto-attack

---

### Feign Death

- Still lasts up to **360 sec**
- If the full duration expires without being cancelled, the Hunter **dies**

---

### Trueshot Aura

- 🔵 Moved from row 7 to row 4
- 🔵 Now the **21-point Marksmanship milestone talent**
- 🔵 Lower-level ranks have been added
- 🔵 Now affects the **entire raid**
- Remains active **until cancelled**

---

## 🪤 Trap Changes

### General Trap Mechanics

- 🔵 Traps can now be placed **in combat**
- 🔵 Trap cooldowns increased from ~~15 sec~~ to **30 sec**
- 🔵 Fire and Ice traps have **separate cooldowns**
- 🔵 One **Fire Trap** and one **Ice Trap** can be active at the same time
- 🔵 Traps are still placed at the **Hunter's location**

---

### Immolation Trap

- 🔵 Fire traps now scale with **Attack Power**
- Immolation Trap gains **2% RAP per tick**
- Total RAP scaling is **10%**

**Formula:**

`Total Damage = Base Damage + (RAP × 0.10)`

`Each Tick = Base Tick Damage + (RAP × 0.02)`

---

### Explosive Trap

- 🔵 Explosive Trap now scales with **Attack Power**
- Exact scaling still needs to be verified
- Testing is still needed to determine the coefficients for:
  - Initial explosion
  - Periodic damage

---

## ⚙️ Hunter Mechanics

### Auto Shot During Casts

- 🔵 Auto Shot can fire while the Hunter is casting abilities such as **Aimed Shot** and **Sniper Shot**
- Cast-time abilities no longer necessarily block Auto Shot from firing

---

### Auto Shot Retry Timer

- The hidden **Auto Shot retry timer still exists**
- Retry behavior remains consistent with [[Shot Mechanics]]

---

### Auto Attack / Auto Shot Swap Setting

- 🔵 WoW Forever includes a Combat setting that automatically swaps between **Auto Attack** and **Auto Shot** when entering melee or ranged combat

For melee weaving, it is recommended to **disable this setting**.

When enabled:

- Entering melee range can delay the next **melee swing**
- Returning to ranged distance can delay the next **Auto Shot**
- This can interfere with consistent melee-weave timing

For consistent weaving behavior, control **Auto Attack** and **Auto Shot** manually.

---

### Melee and Ranged Swing Interaction

- Melee attacks currently **reset the ranged swing timer**
- This significantly affects melee weaving
- It is unclear whether this behavior is intended

---

## 🧬 Racial Changes

The following covers racial changes relevant to races that can play Hunter in WoW Forever.

### Human

- 🔵 **Human Hunters are now available**
- **Will to Survive** — **NEW** — removes all Stun effects
- **Perception** — increases Stealth detection for **20 sec**
- 🔵 **Ruthless** — replaces ~~Sword Specialization~~ and grants **+2% Crit**
- **The Human Spirit** — increases Spirit by **5%**
- ~~Diplomacy~~ removed
- ~~Mace Specialization~~ removed

**Hunter Notes:**
- Ruthless grants **+2% Crit to ranged, melee, and spell attacks**

---

### Dwarf

- **Stoneform** — removes and grants immunity to Bleed, Poison, and Disease effects
  - ~~+10% Armor~~ → **10% reduced Physical damage taken**
- 🔵 **Find Treasure** can remain active alongside other tracking effects and can find **additional items in most chests**
- 🔵 **Earth Fury** — **NEW** — increases **critical strike bonus damage and healing by 2%**
- **Big Game Hunter** — **NEW** — increases damage dealt to **Beasts by 5%**
- ~~Gun Specialization~~ removed
- ~~Frost Resistance~~ removed

**Hunter Notes:**
- Dwarves no longer gain Gun skill
- Earth Fury increases **critical strike damage**, not Crit chance
- Big Game Hunter grants **+5% damage against Beasts**

---

### Night Elf

- **Elune's Light** — **NEW** — increases Crit chance with **all spells and attacks by 10% for 15 sec**
- **Shadowmeld** can now be used **in combat**
  - Causes enemies to deprioritize the Hunter
  - Combat use has a **2 min cooldown**
- **Quickness** retains **+1% Dodge** and now grants **+2% movement speed**
- 🔵 Quickness movement speed stacks with other movement-speed effects
- **Wisp Spirit** movement speed increased from ~~50%~~ to **75%**
- ~~Nature Resistance~~ removed

**Hunter Notes:**
- Elune's Light grants **+10% ranged, melee, and spell Crit**
- Quickness provides permanent **+2% movement speed**

---

### Orc

- **Blood Fury** — increases **Attack Power and Spell Power by 10% for 15 sec**
  - ~~Base melee Attack Power only~~ → benefits ranged Attack Power
  - ~~Healing reduction~~ removed
  - 🔵 Cooldown is **3 min**
- 🔵 **Shatter Curse** — **NEW** — removes all **Curses and Banes** and reduces Magical damage taken by **5% for 8 sec**
- 🔵 **Savage** — replaces ~~Axe Specialization~~ and grants **+1% Crit**
- **Hardiness** — ~~25% chance to resist Stuns~~ → **20% reduced Stun duration**
- ~~Command~~ removed

**Hunter Notes:**
- Blood Fury benefits **ranged Attack Power**
- Savage grants **+1% Crit to Auto Shot and Hunter abilities**
- Orc pets no longer receive the Classic **Command** damage bonus

---

### Troll

- **Berserking** — grants **10% attack and spellcasting speed for 10 sec**
  - ~~10–30% based on current Health~~ → fixed **10%**
- **Rapid Regeneration** — **NEW** — restores **50% maximum Health over 6 sec**
  - Cancelled by movement, actions, or taking damage
- **Beast Slaying** remains **+5% damage against Beasts**
- 🔵 **Regeneration**
  - Health regeneration increased from ~~10%~~ to **20%**
  - In-combat Health regeneration increased from ~~10%~~ to **20%**
- ~~Bow Specialization~~ removed
- ~~Throwing Specialization~~ removed

**Hunter Notes:**
- Trolls no longer gain Bow skill
- Berserking is now a consistent **10% Haste cooldown**

---

### Skyborne

Skyborne are a **new race in WoW Forever** and can be Hunters on either faction.

#### Shared Racials

- **Walk on Air** — glide downward through the air for **10 sec**
  - 🔵 **90 sec cooldown**
- 🔵 **Wind Blessed** — **+3% melee, ranged, and spellcasting Haste**
- **Elemental Insight** — **+5% damage against Elementals**

#### High Order — Alliance

**Read Leyline**
- 🔵 Can be cast while moving
- Increases Health and Mana regeneration by **100%**
- 🔵 Minimum duration is **30 sec**
- Lasts **15 min** when a leyline is found

#### Windshaper — Horde

**Skysight**
- 🔵 Can be cast while moving
- Increases movement and mounted movement speed by **10%**
- Lasts **30 sec** normally
- Lasts **15 min** when an Elemental Convergence is found

**Hunter Notes:**
- Wind Blessed provides permanent **+3% ranged and melee Haste**
- Elemental Insight provides **+5% damage against Elementals**

---

## 🐺 Pet Stat Scaling

- 🔵 Pets now gain stats based on their Hunter's gear
- **Stamina:** 1 player Stamina → **2 pet Health**
- **Armor:** Pet gains **30% of player Armor**
- **Attack Power:** Pet gains **10% of the player's highest Attack Power source**
- 🔵 **Critical Strike:** Pet inherits the higher of the Hunter's **melee or ranged Crit chance**
- Pets inherit **100% of that Crit chance**
- 🔵 Pets benefit from **Expertise**
- Pets benefit from applicable **racial Crit bonuses**

---

## ⚡ Pet Focus Regeneration

- ~~Periodic regeneration of roughly 25.5 Focus every 5.2 sec~~
- Focus regeneration is now **continuous**
- Pets regenerate **100 Focus over 10 sec**
- Equivalent to **10 Focus per second**
- Roughly double the Classic Focus regeneration rate

---

## 😊 Pet Happiness

- Pet happiness decays **much more slowly**
- Exact decay rate is still being determined

### Happiness Meter

😞 `0–350` | 😐 `351–700` | 😊 `701–1050`

---

## 💪 Pet Buffs

- 🔵 Pets can no longer receive external player buffs that increase their stats

---

## 🐾 Pet Attack Speed and Damage

- Pets can have different **base attack speeds**
- Individual pets may differ even within the same family
- Pet damage is currently **not normalized by attack speed**
- It is unclear whether this is intended
- Pets despawn at approximately **100 yd** from the Hunter

---

## 🐺 Pet Family and Ability Changes

- 🔵 **Foxes** are a new pet family
- 🔵 **Owl** has been renamed **Bird of Prey**
- 🔵 Every pet family can learn either **Bite or Claw**, with some able to learn both
- 🔵 Every pet family can learn either **Dash or Dive**
- 🔵 Every pet family now has a **unique family ability**

---

### Bat — Sonic Blast

- 🔵 Deals **Nature damage**
- 🔵 Increases the target's spell cast time by **30% for 20 sec**
- **80 Focus**
- 🔵 **60 sec cooldown**

---

### Bear — Swipe

- 🔵 Damages **3 nearby enemies**
- Damage: `4 / 9 / 12 / 17 / 21`
- **20 Focus**
- **5 sec cooldown**

---

### Bird of Prey — Mine!

- 🔵 Deals damage and **disarms** the target
- Damage: `11 / 15 / 22 / 35 / 44`
- 🔵 Disarm duration: **3 sec**
- **20 Focus**
- 🔵 **90 sec cooldown**

---

### Boar — Charge

- 🔵 Charges and **immobilizes** the target
- 🔵 Grants Attack Power to the pet's next attack

---

### Carrion Bird — Demoralizing Screech

- 🔵 Deals damage to nearby enemies and reduces their **melee Attack Power**
- ~~Screech~~ renamed **Demoralizing Screech**

---

### Cat — Prowl

- 🔵 Grants Stealth
- 🔵 Increases the damage of the first attack from Stealth

---

### Crab — Pinch

- 🔵 Deals damage and slows the target
- Damage: `20 / 34 / 44 / 73 / 95`
- Reduces movement speed by **50% for 9 sec**
- **50 Focus**
- **30 sec cooldown**

---

### Crocolisk — Dismember

- 🔵 Deals damage and reduces healing received
- Damage: `12 / 19 / 28 / 42 / 54`
- 🔵 Reduces healing received by **25% for 6 sec**
- **35 Focus**
- 🔵 **15 sec cooldown**

---

### Fox — Trickster's Dance

- 🔵 Increases pet Dodge and attack speed for **12 sec**
- **+50% Dodge**
- **+30% attack speed**
- Single rank learned at **level 20**
- **10 Focus**
- **3 min cooldown**

---

### Gorilla — Thunderstomp

- 🔵 Deals damage to enemies around the pet
- New Rank 4 learned at **level 60**
- Rank 4 deals **132 Nature damage within 8 yd**
- **60 Focus**
- **60 sec cooldown**

---

### Hyena — Tendon Rip

- 🔵 Applies a Bleed and movement slow
- Damage: `12 / 21 / 27 / 45 / 60 over 9 sec`
- Reduces movement speed by **50% for 9 sec**
- **25 Focus**
- **30 sec cooldown**

---

### Raptor — Savage Rend

- 🔵 Applies a Bleed
- Damage: `30 / 54 / 72 / 120 / 156 over 18 sec`
- **50 Focus**
- **60 sec cooldown**

---

### Scorpid — Scorpid Poison

- 🔵 Stacking damage-over-time ability

---

### Spider — Web

- 🔵 Immobilizes the target and deals Nature damage over time
- Damage: `12 / 20 / 28 / 40 / 52 over 4 sec`
- **20 Focus**
- **40 sec cooldown**

---

### Tallstrider — Dust Cloud

- 🔵 Reduces the target's Armor
- Armor reduction: `65 / 175 / 285 / 395 / 505`
- Duration: **30 sec**
- Does **not stack with Faerie Fire**
- Does **not stack with Curse of Recklessness**
- **10 Focus**
- **No cooldown**

---

### Turtle — Shell Shield

- 🔵 Reduces damage taken and attack speed for **12 sec**

---

### Wind Serpent — Lightning Breath

- 🔵 **20 yd ranged** damaging attack

---

### Wolf — Furious Howl

- 🔵 Increases the **melee Attack Power** of nearby party or raid members
- Duration: **1 min**
- Does **not stack with Battle Shout**

**Classic:**  
~~Increases the damage of the next physical attack for the wolf and nearby party members.~~

---

**Core Hounds** retain **Lava Breath** from Season of Discovery.

---

## 🌳 Talent Changes

- 🔵 Forever retains the Classic-style **11, 21, and 31-point milestone talents**
- 🔵 Each talent tree gains an additional **16-point milestone talent**

---

### Beast Mastery

- 🔵 ~~Improved Aspect of the Hawk~~ replaced by **Deadly Aspects**
- 🔵 Deadly Aspects can grant ranged attack speed while **Aspect of the Hawk** is active or melee attack speed while **Aspect of the Beast** is active
- 🔵 **Endurance Training** incorporates the old ~~Thick Hide~~ effect and increases pet Health and Armor
- 🔵 **NEW — Focused Fire** — increases all damage dealt by the Hunter and pet while the pet is active
- 🔵 **Improved Aspect of the Monkey** grants increased Dodge and gives the pet **half of the Aspect's benefit**
- Improved Aspect of the Monkey reduced from **5 ranks to 3**
- 🔵 **Pathfinding** moved from row 3 to row 2
- **Bestial Swiftness** no longer specifies an outdoor restriction
- 🔵 **Unleashed Fury** also affects Hawk summons
- Rank 1: ~~4%~~ → **3%**
- 🔵 **Improved Mend Pet** also reduces Mend Pet Mana cost
- 🔵 **Ferocity** also affects Hawk summons
- Rank 1: ~~3%~~ → **2% Crit**
- **Spirit Bond** Rank 2 changes from ~~2% every 10 sec~~ to **1% every 5 sec**
- 🔵 **NEW — Summon Hawk** — **16-point milestone talent**
- 🔵 **Intimidation** now requires **Bestial Swiftness**
- 🔵 Intimidation gives the pet's next attack **+100% Crit chance**
- **Bestial Discipline** allows part of the Hunter's Mana regeneration to continue while casting
- 🔵 ~~Improved Eyes of the Beast~~ removed and its functionality made baseline
- 🔵 ~~Thick Hide~~ removed and incorporated into **Endurance Training**

---

### Marksmanship

- 🔵 **Hawk Eye** moved from row 3 to row 1
- 🔵 ~~Lethal Shots~~ replaced by **Lethal Attacks**
- 🔵 Lethal Attacks now increases Crit chance with **all attacks**
- 🔵 ~~Improved Serpent Sting~~ replaced by **Improved Stings**
- 🔵 Improved Stings increases Serpent Sting damage, reduces Viper Sting cooldown, and increases Scorpid Sting duration
- 🔵 **Efficiency** now affects Stings and melee abilities in addition to Shots
- Rank 5: ~~10%~~ → **15% Mana reduction**
- 🔵 **NEW — Careful Aim** — grants melee and ranged Attack Power equal to `20 / 40 / 60 / 80 / 100%` of Intellect
- 🔵 **NEW — Rapid Killing** — reduces Rapid Fire cooldown and empowers the next Shot after qualifying enemy deaths
- 🔵 **Improved Arcane Shot** can reduce Arcane Shot's cooldown by up to an additional **0.5 sec**
- Improved Arcane Shot does not reduce the cooldown of abilities sharing Arcane Shot's cooldown
- 🔵 **NEW — Lone Wolf** — increases all damage by **20%** while no pet is active
- 🔵 **Trueshot Aura** moved to row 4 as the **21-point milestone talent**
- 🔵 Lower-level Trueshot Aura ranks added
- 🔵 Trueshot Aura is **raid-wide**
- 🔵 **Mortal Shots** now requires **Careful Aim**
- 🔵 **NEW — Rapid Recuperation** — enables Spirit-based Mana regeneration while casting through Serpent Sting and Rapid Killing interactions
- 🔵 **Barrage** affects **Aimed Shot, Multi-Shot, and Volley**
- Rank 3: ~~15%~~ → **10%**
- 🔵 **NEW — Sniper Shot** — **31-point milestone talent**
- 🔵 ~~Improved Hunter's Mark~~ removed and its functionality made baseline
- 🔵 ~~Aimed Shot~~ removed as a talent and made baseline at level 20
- ~~Improved Scorpid Sting~~ removed

---

### Survival

- 🔵 **NEW — Improved Tracking** combines ~~Monster Slaying~~ and ~~Humanoid Slaying~~
- 🔵 Increases damage against the creature type currently being tracked
- 🔵 **Entrapment** now always triggers when a trap triggers
- 🔵 Additional points increase the root duration instead of proc chance
- 🔵 **Savage Strikes** now increases **all melee damage by 2 / 4%**
- 🔵 **Survivalist** moved from row 3 to row 2
- 🔵 **Improved Wing Clip** reaches its maximum **20% chance with 3 points**
- 🔵 **Surefooted** moved from row 4 to row 3
- 🔵 Surefooted Hit applies to **all attacks**
- 🔵 Surefooted reduces the duration of movement-impairing effects
- 🔵 ~~Trap Mastery~~ replaced by **Survival Tactics**
- 🔵 Survival Tactics affects both **Traps and Feign Death**
- 🔵 **NEW — Predator's Edge** — increases the **critical strike damage of melee abilities** and improves off-hand damage while dual-wielding
- 🔵 **Counterattack** moved to row 4 as the **16-point milestone talent**
- Counterattack deals weapon-based damage
- 🔵 **NEW — Resourcefulness** — reduces the Mana cost of Traps and melee abilities
- 🔵 Resourcefulness can activate from **melee and ranged ability critical strikes**
- 🔵 Resourcefulness does **not** activate from Traps
- 🔵 Resourcefulness reduces the Mana cost of **Strider Kick**
- 🔵 **NEW — Expose Prey** — melee and ranged attacks against the Hunter's Mark target can activate Mongoose Bite as though the Hunter dodged
- 🔵 **NEW — Survivalist's Discipline** — reduces the cooldown of Traps and Deterrence
- 🔵 **NEW — Strider Kick** — **21-point milestone talent**
- 🔵 Strider Kick increases movement speed by **30% for 3 sec**
- 🔵 Strider Kick can be used while **disarmed or without a Main Hand weapon**
- **Lightning Reflexes** grants **2% Agility per rank**
- 🔵 **NEW — Lacerating Strikes** — **31-point milestone talent**
- 🔵 Mongoose Bite causes a **21 sec Bleed** based on the Mongoose Bite hit
- 🔵 The Lacerating Strikes Bleed can **crit**
- 🔵 ~~Wyvern Sting~~, ~~Killer Instinct~~, and ~~Improved Feign Death~~ are removed and their functionality incorporated into **Resourcefulness**
- 🔵 ~~Monster Slaying~~ and ~~Humanoid Slaying~~ are removed and combined into **Improved Tracking**

---

## 🦖 Devilsaur Tooth

**Classic:**  
~~Your pet's next eligible attack is guaranteed to critically strike.~~

**WoW Forever:**  
Reduces the Mana cost of the next **Revive Pet** cast within **30 sec** by **100%**.

---

## 🛡️ Tier 1 Hunter Set Bonuses

- **2 Piece:** +1% attack speed and casting speed
- **3 Piece:** Reduces Frost Trap and Freezing Trap cooldowns by **3 sec**
- **4 Piece:** +36 Attack Power against Beasts
- **5 Piece:** Reduces Aimed Shot and Multi-Shot cooldowns by **1 sec**

---

## 🐛 Known Beta Bugs

- **Aspect of the Hawk Rank 6** currently grants **55 RAP**, breaking the expected rank progression
- **Hunter's Mark Rank 4** currently grants **71 RAP**, lower than Rank 3