# Blueprint and C++ Architecture Plan

## Starting approach

Blueprint-first.

Chris should not begin by creating a heavy C++ architecture. The goal is rapid learning and playable iteration.

## Initial Blueprint assets

### `BP_GN_PlayerCharacter`

Responsibilities:

- movement
- sprint
- camera
- detect nearby ball
- shoot input
- nutmeg input
- reset input

### `BP_SoccerBall`

Responsibilities:

- physics ball setup
- receive dribble nudges
- receive shot impulses
- reset to spawn
- broadcast events when scored/out of bounds if needed

### `BP_GoalTrigger`

Responsibilities:

- collision volume
- detect ball overlap
- notify score system
- trigger goal feedback

### `BP_DefenderDummy`

Responsibilities:

- static obstacle at first
- collision reference for nutmeg move
- later can become simple AI defender

### `BP_GN_GameMode`

Responsibilities:

- set default pawn/controller/HUD
- round/reset logic later

### `WBP_GN_HUD`

Responsibilities:

- score
- style points
- shot charge
- goal/nutmeg popups

## Event flow — first scoring version

1. Ball overlaps `BP_GoalTrigger`.
2. `BP_GoalTrigger` validates actor is `BP_SoccerBall`.
3. Goal event calls score update.
4. HUD updates.
5. Goal feedback plays.
6. Timer resets ball.

## Event flow — first shooting version

1. Player holds shoot input.
2. Shot charge increases up to max.
3. Player releases shoot.
4. If ball is nearby, apply impulse.
5. Reset charge.
6. Play kick sound.

## Event flow — first nutmeg version

1. Player presses nutmeg input.
2. Check cooldown.
3. Check ball is nearby.
4. Check defender dummy is in front or near path.
5. Apply forward/through impulse to ball.
6. Add player burst.
7. Award style points.
8. Play feedback.

## When to add C++ later

Only add C++ when:

- Blueprint graphs become too messy
- physics needs more control
- performance becomes poor
- repeated utility functions should be formalized
- input or data systems become larger

Potential future C++ classes:

- `AGNPlayerCharacter`
- `AGNSoccerBall`
- `AGNGoalTrigger`
- `UGNScoreComponent`
- `UGNBallInteractionComponent`

## Avoid premature systems

Do not add these yet:

- Gameplay Ability System
- complex AI behavior trees
- multiplayer replication
- online subsystems
- inventory systems
- cosmetic data stores

The first prototype needs joy, not architecture.
