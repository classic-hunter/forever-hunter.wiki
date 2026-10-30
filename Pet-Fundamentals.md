# 🗯️ Growl and Threat

Growl generates threat on the target without dealing damage.

Conceptually:

> Existing Pet Threat + Growl Threat

Normal damage generally produces threat approximately in proportion to damage dealt, while Growl adds a separate threat amount directly to the pet.

---

## Growl Threat Values

Classic Growl uses fixed threat values by rank.

The current Forever implementation appears to generate more threat than the Classic values would predict, and **may be approximately doubled**, but this has not yet been verified cleanly.

Until controlled testing is complete, Growl should be treated as:

> Growl Threat = Unverified Flat Threat

Rather than assuming the Classic values are still exact.

### Testing Needed

To verify Growl threat:

1. establish the pet's threat before Growl
2. cast Growl without additional pet damage
3. compare when the target changes targets
4. repeat against a known competing threat value
5. test multiple Growl ranks if possible

If Growl consistently requires approximately twice the expected competing threat to be overcome, that would support the doubled-threat hypothesis.

See [[Hunter Testing Methodology]] for the general testing process.

---

## How Threat Works

Enemies maintain a threat table containing units that have generated threat against them.

Normal damage generally produces:

> 1 Damage ≈ 1 Threat

Growl adds threat directly to the pet's existing threat total.

Having the most threat does not always immediately cause the enemy to switch targets.

To pull aggro from the unit currently being attacked, another unit generally needs approximately:

> 110% of Current Target Threat while in Melee Range

or:

> 130% of Current Target Threat while outside Melee Range

This is based on the unit's distance from the enemy, not whether that unit is a melee or ranged class.

### Example

If the Hunter currently has:

> 1,000 Threat

and the pet is within melee range, the pet generally needs approximately:

> 1,000 × 1.10 = 1,100 Threat

to pull the target away.

Growl can help push the pet across that threshold.

---

## Growl and Focus Priority

Growl costs Focus, so leaving it on autocast competes with damaging abilities for the same resource pool.

Focus spent on Growl is Focus that cannot immediately be spent on:

- Bite
- Claw
- family abilities

This makes Growl useful when the pet needs to hold threat, but generally undesirable when another unit is intentionally tanking.