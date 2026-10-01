# ♾️ WoW Forever Hunter Changes
Documented Hunter and pet changes found in **WoW Forever** compared with standard WoW Classic.

Current findings are based on beta client data, in-game testing, and official Blizzard class updates.

## 🔎 Verification Note
A 🔵 marks information **explicitly confirmed by Blizzard** in official WoW Forever class updates or deep-dive material.

Unmarked information comes from beta client data, tooltips, or in-game testing.

## 📑 Table of Contents
- [✨ New Hunter Abilities](#-new-hunter-abilities)
- [🏹 Hunter Ability Changes](#-hunter-ability-changes)
- [🪤 Trap Changes](#-trap-changes)
- [⚙️ Hunter Mechanics](#️-hunter-mechanics)
- [🆕 Hunter Races](#-hunter-races)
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

## ✨ New Hunter Abilities

### NEW — Summon Hawk
- 🔵 New **16-point Beast Mastery milestone talent**
- 🔵 Deals instant damage and summons a Hawk to attack the current target for **18 sec**
- 🔵 Up to **2 Hawks** can be active at once
- 🔵 Shares cooldown with **Arcane Shot**
- Rank 1 is granted by the talent; later ranks are learned from the trainer

**Damage:**
- Rank 1 — Talent
- Rank 2 — **58**
- Rank 3 — **96**
- Rank 4 — **119**

### NEW — Sniper Shot
- 🔵 New **31-point Marksmanship milestone talent**
- 🔵 Requires **Trueshot Aura**
- 🔵 **4 sec cast**
- 🔵 **15 sec cooldown**
- 🔵 Base range of **45 yd**
- 🔵 Increases the range of your **next 3 Shots by 10 yd**
- Rank 1 is granted by the talent; later ranks are learned from the trainer

**Bonus Damage:**
- Rank 1 — Talent
- Rank 2 — **225**
- Rank 3 — **295**

### NEW — Strider Kick
- 🔵 New **21-point Survival milestone talent**
- 🔵 Instant weapon-damage attack
- 🔵 Increases movement speed by **30% for 3 sec**
- Deals **100% melee weapon damage**
- **8 sec cooldown**
- Requires a melee weapon

## 🏹 Hunter Ability Changes

### Aimed Shot
- 🔵 ~~Talent ability~~ → baseline ability learned at **level 20** for all Hunters
- Cast time reduced from ~~3 sec~~ to **2 sec**
- 🔵 Shares cooldown with **Multi-Shot**

**Classic Bonus Damage:** `70 / 125 / 200 / 330 / 460 / 600`  
**Forever Bonus Damage:** `20 / 34 / 55 / 89 / 125 / 166`

### Arcane Shot
- 🔵 No longer shares a cooldown with **Aimed Shot**
- Now scales with **10% of Ranged Attack Power**
- Classic Spell Power scaling removed

**Classic Base Damage:** `13 / 21 / 33 / 59 / 83 / 115 / 145 / 183`  
**Forever Base Damage:** `20 / 26 / 39 / 65 / 94 / 134 / 170 / 217`

### Serpent Sting
- Now scales with **15% RAP** over the full duration
- Each tick gains **3% RAP**
- Ticks can **crit** using ranged Crit
- DoT damage is **dynamic** and does not snapshot Attack Power
- Changes to RAP while active affect subsequent ticks
- Classic Spell Power scaling removed

**Classic Total Base Damage:** `20 / 40 / 80 / 140 / 210 / 290 / 385 / 490 / 555`  
**Forever Total Base Damage:** `10 / 30 / 60 / 110 / 170 / 240 / 320 / 415 / 555`

### Damage over Time
- Damage-over-time effects can now **crit**
- Hunter DoTs use **ranged Crit**
- DoTs dynamically recalculate damage instead of snapshotting Attack Power

### Raptor Strike
- Bonus damage progression changed
- Rank 1 Mana cost reduced from ~~15~~ to **10 Mana**
- Tooltip explicitly uses **melee weapon damage + bonus damage**

**Classic Bonus Damage:** `5 / 11 / 21 / 34 / 50 / 80 / 110 / 140`  
**Forever Bonus Damage:** `5 / 11 / 21 / 30 / 35 / 40 / 55 / 70`

### Mongoose Bite
Changed from flat damage to:

`Melee Weapon Damage + Bonus Damage`

**Classic Flat Damage:** `25 / 45 / 75 / 115`  
**Forever Bonus Damage:** `15 / 22 / 37 / 57`

### Multi-Shot
- 🔵 Now shares a cooldown with **Aimed Shot**
- ~~Ranks 2–5~~ removed
- Now has **one rank**
- ~~Instant~~ → **0.5 sec cast**
- Cooldown reduced from ~~10 sec~~ to **6 sec**
- Costs **13.9% base Mana**

### Scorpid Sting
- 🔵 ~~Reduces Strength and Agility~~ → reduces target **chance to hit by 2%**
- ~~Ranks 2–4~~ removed
- Now has **one rank**
- Duration is **20 sec**
- Costs **9% base Mana**

### Volley
- ~~1 min cooldown~~ removed
- Damage increased
- Likely scales with Attack Power, coefficient currently **TBD**

**Classic Damage per Tick:** `50 / 65 / 80`  
**Forever Damage per Tick:** `70 / 91 / 112`

### Rapid Fire
- ~~Increases ranged attack speed by 40%~~
- Now increases **ranged and melee attack speed by 40% for 15 sec**

### Viper Sting
- Now has a **15 sec cooldown**

### Aspect of the Beast
- 🔵 Now also grants **melee Attack Power**
- Expanded from **1 rank to 4 ranks**
- Still makes the Hunter untrackable

**Melee AP:** `50 / 70 / 90 / 110`

### Aspect of the Monkey
- Now has a **100 yd aura range**
- The aura range allows the pet to benefit from the Aspect

### Eyes of the Beast
- 🔵 **Improved Eyes of the Beast** has been removed as a talent and its functionality is now baseline
- Duration increased from ~~1 min~~ to **2 min**

### Disengage
- 🔵 Threat reduction effect has been **doubled**
- 🔵 Disengage disables auto-attack

### Feign Death
Feign Death still lasts up to **360 sec**. If it is not cancelled before the full duration expires, the Hunter **actually dies**.

## 🪤 Trap Changes
- 🔵 Traps can now be placed **in combat**
- 🔵 Trap cooldowns increased from ~~15 sec~~ to **30 sec**
- 🔵 **Fire-based and Frost-based traps have separate cooldowns**
- 🔵 Traps are still placed at the **Hunter's location**

### Known Trap Bug
- Fire and Frost traps currently cannot both remain active at the same time despite their independent cooldowns and tooltip wording indicating that one of each should be allowed

## ⚙️ Hunter Mechanics

### Auto Shot During Casts
- Auto Shot can fire while the Hunter is casting another spell with a cast time
- Cast-time abilities no longer necessarily block Auto Shot from firing

### Auto Shot Retry Timer
- The hidden **Auto Shot retry timer still exists**
- Retry behavior remains consistent with [[Shot Mechanics]]

### Melee and Ranged Swing Interaction
- Melee attacks currently **reset the ranged swing timer**
- This significantly affects melee weaving
- It is currently unclear whether this behavior is intended

## 🆕 Hunter Races
WoW Forever expands Hunter availability to additional races.

- **NEW — Human Hunters**
- **NEW — Skyborne Hunters**

## 🧬 Racial Changes

### Weapon Specialization
New Weapon Specialization racial Crit bonuses apply to:

- **Melee Crit**
- **Spell Crit**

They do **not** grant ranged Crit.

Pets benefit from the applicable racial Crit bonus.

## 🐺 Pet Stat Scaling
- 🔵 Pets now gain increased stats based on their Hunter's gear
- **Stamina:** 1 player Stamina gives the pet **2 Health**
- **Armor:** Pet gains **30% of player Armor**
- **Attack Power:** Pet gains **10% of the player's highest Attack Power source**
- **Critical Strike:** Pet gains **100% of the player's Crit chance**
- Pets benefit from applicable **racial Crit bonuses**

## ⚡ Pet Focus Regeneration
- ~~Focus regenerates in periodic ticks of about 25.5 Focus every 5.2 sec~~
- Focus regeneration is now **continuous**
- Pets regenerate **100 Focus over 10 sec**, or **10 Focus per second**
- This is roughly **double** the Classic Focus regeneration rate

## 😊 Pet Happiness
- Pet happiness now decays **much slower**
- Exact decay rate is still being determined

### Happiness Meter
😞 `0–350`  |  😐 `351–700`  |  😊 `701–1050`

## 💪 Pet Buffs
- 🔵 Pets can no longer receive player buffs that increase their stats

## 🐾 Pet Attack Speed and Damage
- Pets can have **different base attack speeds**
- Individual pets may have different attack speeds
- Pet damage is currently **not normalized by attack speed**
- It is unclear whether the lack of normalization is intended
- Pets despawn at approximately **100 yd** from the Hunter

## 🐺 Pet Family and Ability Changes
- 🔵 **Foxes** are a new pet family
- 🔵 Every pet family can now learn either **Bite or Claw**, and some can learn both
- 🔵 Every pet family can now learn either **Dash or Dive**
- 🔵 Every pet family now has one ability unique to that family

### Bat — Sonic Blast
- 🔵 Deals damage and applies a **spellcasting slow**

### Bear — Swipe
- 🔵 Damaging attack that hits **3 targets**
- Hits 3 nearby enemies for **4 / 9 / 12 / 17 / 21 damage**
- **20 Focus, 5 sec cooldown**

### Bird of Prey — Mine!
- 🔵 Owl has been renamed **Bird of Prey**
- 🔵 Deals damage and **disarms** the target
- Damage: **11 / 15 / 22 / 35 / 44**
- Disarms for **4 sec**
- Ranks learned at **10 / 20 / 30 / 40 / 50**
- **20 Focus, 60 sec cooldown**

### Boar — Charge
- 🔵 Charges to and **immobilizes** the target
- 🔵 Grants Attack Power for the pet's next attack

### Carrion Bird — Demoralizing Screech
- 🔵 Deals damage to nearby enemies and reduces their **melee Attack Power**
- ~~Screech~~ renamed **Demoralizing Screech**
- Existing values remain unchanged

### Cat — Prowl
- 🔵 Grants Stealth and increases the damage of the next attack from Stealth

### Crab — Pinch
- 🔵 Deals damage and slows the target's movement
- Damage: **20 / 34 / 44 / 73 / 95**
- Slows movement by **50% for 9 sec**
- **50 Focus, 30 sec cooldown**

### Crocolisk — Dismember
- 🔵 Deals damage and reduces healing received by **50%**
- Damage: **12 / 19 / 28 / 42 / 54**
- Healing reduction lasts **10 sec**
- **35 Focus, 6 sec cooldown**

### Fox — Trickster's Dance
- 🔵 Increases pet Dodge chance and attack speed for **12 sec**
- Increases Dodge by **50%**
- Increases attack speed by **30%**
- Single rank learned at **level 20**
- **10 Focus, 3 min cooldown**

### Gorilla — Thunderstomp
- 🔵 Deals damage to enemies in an area
- New Rank 4 at **level 60**
- Rank 4 deals **132 Nature damage within 8 yards**
- **60 Focus, 60 sec cooldown**

### Hyena — Tendon Rip
- 🔵 Applies a movement slow and a Bleed
- Damage: **12 / 21 / 27 / 45 / 60 over 9 sec**
- Slows movement by **50% for 9 sec**
- **25 Focus, 30 sec cooldown**

### Raptor — Savage Rend
- 🔵 Applies a Bleed
- Damage: **30 / 54 / 72 / 120 / 156 over 18 sec**
- **50 Focus, 60 sec cooldown**

### Scorpid — Scorpid Poison
- 🔵 Stacking damage-over-time ability

### Spider — Web
- 🔵 Immobilizes the target and deals damage over time
- Damage: **12 / 20 / 28 / 40 / 52 Nature damage over 4 sec**
- **20 Focus, 40 sec cooldown**

### Tallstrider — Dust Cloud
- 🔵 Reduces the target's Armor
- Armor reduction: **65 / 175 / 285 / 395 / 505 for 30 sec**
- **10 Focus, no cooldown**

### Turtle — Shell Shield
- 🔵 Reduces damage taken and attack speed for **12 sec**

### Wind Serpent — Lightning Breath
- 🔵 **20 yd ranged** damaging attack

### Wolf — Furious Howl
- 🔵 Now increases party members' **melee Attack Power**
- **Classic:** ~~Increases the damage of the next physical attack for the wolf and nearby party members~~
- Rank 1 grants **10 melee Attack Power for 1 min**

**Core Hounds** retain **Lava Breath** from Season of Discovery.

## 🌳 Talent Changes
- 🔵 Forever retains the Classic-style **11, 21, and 31-point milestone talents**
- 🔵 Each talent tree now also has a new **16-point milestone talent**

### Beast Mastery
- 🔵 ~~Improved Aspect of the Hawk~~ replaced by **Deadly Aspects**, which can grant ranged attack speed from Auto Shot while Aspect of the Hawk is active or melee attack speed from melee attacks while Aspect of the Beast is active
- 🔵 **Endurance Training** now incorporates ~~Thick Hide~~ and grants pet Health and Armor
- 🔵 **NEW — Focused Fire** — increases all damage dealt by the Hunter and pet while the pet is active
- 🔵 **Improved Aspect of the Monkey** now grants twice as much Dodge and gives the pet **half of the Aspect's benefit**
- **Improved Aspect of the Monkey** reduced from **5 ranks to 3**
- 🔵 **Pathfinding** moved from row 3 to row 2
- **Bestial Swiftness** no longer specifies outdoors only
- 🔵 **Unleashed Fury** pet damage benefit reduced slightly and now also affects Hawk summons
- Rank 1 reduced from ~~4%~~ to **3%**
- 🔵 **Improved Mend Pet** also reduces Mend Pet Mana cost
- 🔵 **Ferocity** pet Crit bonus reduced and now also affects Hawk summons
- Rank 1 reduced from ~~3%~~ to **2% Crit**
- **Spirit Bond** Rank 2 changes from ~~2% every 10 sec~~ to **1% every 5 sec**
- 🔵 **NEW — Summon Hawk** — new **16-point milestone talent**
- 🔵 **Intimidation** now requires **Bestial Swiftness** and gives the pet's next attack **+100% Crit chance**
- **Bestial Discipline** also allows part of the Hunter's Mana regeneration to continue while casting
- 🔵 ~~Improved Eyes of the Beast~~ removed; its functionality is now baseline
- 🔵 ~~Thick Hide~~ removed and merged into **Endurance Training**

### Marksmanship
- 🔵 **Hawk Eye** moved from row 3 to row 1
- 🔵 ~~Lethal Shots~~ replaced by **Lethal Attacks**, moved from row 2 to row 1 and now increases Crit chance with **all attacks**
- 🔵 ~~Improved Serpent Sting~~ replaced by **Improved Stings**, moved from row 4 to row 2
- 🔵 **Improved Stings** increases Serpent Sting damage, shortens Viper Sting cooldown, and increases Scorpid Sting duration
- 🔵 **Efficiency** moved from row 1 to row 2 and now affects Stings and melee abilities in addition to Shots
- Rank 5 increased from ~~10%~~ to **15% Mana reduction**
- 🔵 **NEW — Careful Aim** — grants melee and ranged Attack Power equal to **20 / 40 / 60 / 80 / 100% of Intellect**
- 🔵 **NEW — Rapid Killing** — reduces Rapid Fire cooldown and empowers the next Shot when an enemy is killed or dies while affected by Serpent Sting
- 🔵 **Improved Arcane Shot** can reduce Arcane Shot's cooldown by up to an additional **0.5 sec**
- Improved Arcane Shot does not reduce abilities sharing Arcane Shot's cooldown
- 🔵 **NEW — Lone Wolf** — **20% increased damage with all attacks** while no pet is active
- 🔵 **Trueshot Aura** moved from row 7 to row 4 and is now the **21-point milestone talent**
- 🔵 New lower-level Trueshot Aura ranks have been added; otherwise the effect is unchanged
- 🔵 **Mortal Shots** now requires **Careful Aim**
- 🔵 **NEW — Rapid Recuperation** — requires Rapid Killing and grants Spirit-based Mana regeneration while casting after hitting with Serpent Sting, with a stronger effect during Rapid Killing
- 🔵 **Barrage** damage bonus reduced and now applies to **Aimed Shot, Multi-Shot, and Volley**
- Rank 3 reduced from ~~15%~~ to **10%**
- 🔵 **NEW — Sniper Shot** — new **31-point milestone talent** requiring Trueshot Aura
- 🔵 ~~Improved Hunter's Mark~~ removed and its functionality made baseline
- 🔵 ~~Aimed Shot~~ removed as a talent and made baseline at level 20
- ~~Improved Scorpid Sting~~ removed

### Survival
- 🔵 **NEW — Improved Tracking** combines ~~Monster Slaying~~ and ~~Humanoid Slaying~~ and increases damage against the creature type currently being tracked
- **Deflection** now gives **2% Parry per rank**
- 🔵 **Entrapment** now always triggers when a trap triggers; additional points increase the root duration instead of the proc chance
- 🔵 **Savage Strikes** redesigned from increasing Raptor Strike and Mongoose Bite damage by ~~10 / 20%~~ to increasing **all melee damage by 2 / 4%**
- 🔵 **Survivalist** moved from row 3 to row 2
- 🔵 **Improved Wing Clip** now reaches its maximum **20% chance with 3 talent points**
- 🔵 **Surefooted** moved from row 4 to row 3
- 🔵 Surefooted Hit now applies to **all attacks**
- 🔵 Surefooted now reduces the duration of movement-impairing effects instead of increasing their chance to miss
- 🔵 ~~Trap Mastery~~ replaced by **Survival Tactics**, which also increases the chance for Feign Death to hit
- 🔵 **NEW — Predator's Edge** — increases melee critical strike damage and off-hand damage while dual-wielding
- 🔵 **Counterattack** moved from row 5 to row 4 and is now the **16-point milestone talent**
- **Counterattack** now deals weapon-based damage
- 🔵 **NEW — Resourcefulness** — reduces Mana cost of Traps and melee abilities and gives critical strikes a chance to allow Spirit-based Mana regeneration while casting
- 🔵 **NEW — Expose Prey** — melee and ranged attacks against your Hunter's Mark target can activate Mongoose Bite as if you had dodged
- 🔵 **NEW — Survivalist's Discipline** — reduces the cooldown of Traps and Deterrence
- 🔵 **NEW — Strider Kick** — new **21-point milestone talent**
- **Lightning Reflexes** reduced from **3% to 2% Agility per rank**
- 🔵 **NEW — Lacerating Strikes** — new **31-point milestone talent**; Mongoose Bite causes a **21 sec Bleed** based on the strength of the Mongoose Bite hit
- 🔵 ~~Wyvern Sting~~, ~~Killer Instinct~~, and ~~Improved Feign Death~~ are removed and their functionality incorporated into **Resourcefulness**
- 🔵 ~~Monster Slaying~~ and ~~Humanoid Slaying~~ are removed and combined into **Improved Tracking**

## 🦖 Devilsaur Tooth
**Classic:** ~~Your pet's next eligible attack is guaranteed to critically strike.~~

**WoW Forever:** Reduces the Mana cost of your next **Revive Pet** cast within **30 sec** by **100%**.

## 🛡️ Tier 1 Hunter Set Bonuses
- **2 Piece:** +1% attack speed and casting speed
- **3 Piece:** Reduces Frost Trap and Freezing Trap cooldowns by **3 sec**
- **4 Piece:** +36 Attack Power against Beasts
- **5 Piece:** Reduces Aimed Shot and Multi-Shot cooldowns by **1 sec**

## 🐛 Known Beta Bugs
- **Aspect of the Hawk Rank 6** currently shows **55 RAP**, breaking the expected rank progression; reported as a bug
- **Hunter's Mark Rank 4** currently shows **71 RAP**, lower than Rank 3; reported as a bug
- **Fire and Frost traps** currently cannot both remain active despite their independent cooldowns and tooltip wording indicating that one of each should be allowed