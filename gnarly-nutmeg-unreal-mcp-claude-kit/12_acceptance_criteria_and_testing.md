# Acceptance Criteria and Testing

## First build acceptance criteria

The prototype is acceptable when:

- Project opens in Unreal Engine 5.8.
- Main level is `LVL_TestArena`.
- Player spawns in arena.
- Player can move.
- Ball exists and responds to physics.
- Player can shoot ball.
- Goal detects ball.
- Score updates or prints clearly.
- Nutmeg move can be triggered.
- Ball can reset.
- The game can be played repeatedly without restarting editor.

## Test script

1. Open project.
2. Open `LVL_TestArena`.
3. Press Play.
4. Move player with WASD.
5. Run into ball.
6. Shoot ball.
7. Score goal.
8. Confirm goal feedback.
9. Press reset.
10. Try nutmeg move near defender dummy.
11. Confirm style feedback.
12. Repeat three times.

## Clip-readiness test

Can Chris record a short clip where the viewer understands:

- this is a soccer game
- the player controls the athlete
- there is a ball
- there is a goal
- a trick move happened
- the goal felt satisfying

If yes, the prototype is clip-ready.

## Failure cases to track

Log these in `Docs/BUGS.md`:

- ball clips through wall
- player launches ball too hard
- ball gets stuck
- goal triggers multiple times
- input does not work
- nutmeg triggers from too far away
- camera feels bad
- performance drops
- MCP changes fail or desync

## Performance target for prototype

Initial target:

- smooth Play-in-Editor experience
- no major hitching
- acceptable editor responsiveness

Do not optimize heavily until the loop is fun.

## Decision checkpoint

After the first playable prototype, decide:

- Continue Unreal version?
- Keep Roblox version as primary?
- Use Unreal mainly for cinematic clips?
- Build both: Roblox for audience, Unreal for premium/Steam path?
