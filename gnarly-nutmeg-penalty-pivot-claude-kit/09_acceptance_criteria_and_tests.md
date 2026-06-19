# Acceptance Criteria and Tests

## Pivot acceptance criteria

The penalty pivot is successful when:

- existing ball physics are reused or consciously replaced with documentation
- existing striking mechanic becomes a penalty shot
- a new or duplicated penalty level exists
- player can take repeated shots
- each shot produces a result
- result resets the ball
- score/streak update
- goalkeeper v1 exists or is planned clearly
- defender work is preserved for Nutmeg Shot Challenge

## Manual test script

1. Open `LVL_PenaltyChallenge`.
2. Press Play.
3. Confirm player starts at or near shot position.
4. Confirm ball starts at penalty spot.
5. Aim left/right/center.
6. Hold shoot to charge.
7. Release shoot.
8. Confirm ball travels toward goal.
9. Confirm result is detected.
10. Confirm score/streak update.
11. Confirm ball resets.
12. Repeat 5 shots without restarting editor.

## Shot quality test

Take 10 shots and track:

- How many felt controllable?
- How many were too weak/strong?
- Did aim matter?
- Did power matter?
- Did the result feel fair?
- Did reset happen quickly?

## Keeper test

Take 10 shots with goalkeeper v1:

- keeper moves after shot
- keeper can save
- keeper does not save everything
- keeper does not ignore obvious saves
- player understands why shot was saved/missed/scored

## Clip-readiness test

The game is clip-ready if a viewer can understand within 5 seconds:

- this is a soccer penalty game
- the player is aiming/shooting
- the keeper is trying to save
- goal/save/miss is obvious
- it looks fun enough to try again
