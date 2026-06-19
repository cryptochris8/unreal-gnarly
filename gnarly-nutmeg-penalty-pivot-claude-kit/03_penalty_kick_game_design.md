# Penalty Kick Game Design

## Working title

**Gnarly Nutmeg: Penalty Challenge**

## Core loop

1. Ball is placed on penalty spot.
2. Player aims shot.
3. Player charges power.
4. Player strikes ball.
5. Goalkeeper reacts.
6. Result is detected: Goal / Save / Miss / Post.
7. Score and streak update.
8. Crowd/UI/camera feedback plays.
9. Ball resets quickly.
10. Player tries again.

## First mode — Penalty Practice

Simple repeated shots.

Goal:

- perfect the ball feel
- perfect the strike mechanic
- test aim/power UI
- build confidence in the loop

Rules:

- unlimited shots
- score increments on goals
- streak increments on consecutive goals
- miss/save breaks streak

## Second mode — Keeper Challenge

Add goalkeeper behavior.

Keeper v1:

- random dive left, center, or right
- dive triggers after strike
- save if ball overlaps keeper save zone

Keeper v2:

- difficulty-based reaction delay
- reads shot direction imperfectly
- more likely to save weak/central shots

Keeper v3:

- personality styles
- aggressive keeper
- patient keeper
- trickable keeper

## Third mode — Nutmeg Shot Challenge

Use the existing defender work.

Flow:

1. defender/dummy stands between player and ball or near shooting lane
2. player performs nutmeg touch
3. successful nutmeg grants bonus
4. player must shoot before short timer expires
5. goal after nutmeg earns style multiplier

This keeps the Gnarly Nutmeg name meaningful.

## Shot outcomes

Possible shot results:

- Goal
- Save
- Miss wide
- Miss high
- Post / crossbar
- Perfect corner
- Nutmeg bonus goal

## Scoring v1

- Goal: +100
- Perfect corner: +50 bonus
- Streak bonus: +25 per streak level
- Nutmeg bonus: +75
- Save/miss: streak resets

## First UI

- score
- streak
- shot power meter
- aim reticle
- result text: GOAL / SAVED / MISS / GNARLY
- next shot countdown or instant reset

## Feel target

The player should think:

> “One more shot.”

That matters more than realism.
