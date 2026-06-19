# Shot Feel and Physics Tuning

## Main principle

Do not let raw physics control the entire game. Use assisted arcade physics.

The ball should feel consistent, readable, and satisfying.

## Shot components

A penalty strike should consider:

- aim direction
- shot power
- lift
- optional curve/spin later
- shot accuracy
- current difficulty

## First shot model

Use a simple impulse:

- forward direction based on aim
- power multiplier
- slight upward lift
- clamp max force

## Avoid these early problems

### Ball too floaty

Reduce lift or increase gravity effect/damping.

### Ball too heavy

Increase impulse or reduce mass.

### Ball slides forever

Increase linear damping/friction or reset after result.

### Ball launches out of world

Clamp max shot power.

### Shots feel random

Reduce physics chaos. Make shot direction/power more deterministic.

## Aim assist

A little aim assist is acceptable.

Possible aim assist:

- reticle snaps lightly to goal zones
- shot direction clamps within goal-facing cone
- weak shots trend center
- perfect power improves accuracy

## Shot zones

Divide the goal into zones:

- upper left
- lower left
- center
- upper right
- lower right

Use these zones for scoring, keeper saves, and bonus feedback.

## Power meter feel

Start simple:

- hold to charge from 0 to 100
- release to shoot
- optional “sweet spot” between 70-85

Result modifiers:

- underpowered: easier save
- perfect power: bonus/accuracy
- overpowered: risk high miss

## Future curve/spin

Do not add curve first unless striking is already good.

Later:

- hold left/right after shot to bend
- analog stick affects spin
- trick-shot mode allows curved shots around defender
