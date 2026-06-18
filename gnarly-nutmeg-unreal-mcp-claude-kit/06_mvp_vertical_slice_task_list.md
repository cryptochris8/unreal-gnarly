# MVP Vertical Slice Task List

## Goal

Create a playable Unreal Engine prototype where the player can:

1. move around a small soccer arena
2. interact with a ball
3. shoot into a goal
4. perform a basic nutmeg move
5. score points
6. record a fun short clip

## Phase 0 — Project initialization

- [ ] Create Unreal Engine 5.8 Third Person Blueprint project.
- [ ] Name project `GnarlyNutmegUE_MCP_Prototype`.
- [ ] Create Git repository.
- [ ] Create folder structure under `Content/GnarlyNutmeg`.
- [ ] Create `Docs/DEVLOG.md`.
- [ ] Enable official MCP plugin if available.
- [ ] Perform MCP smoke test with reversible actor placement.

## Phase 1 — Arena

- [ ] Create level `LVL_TestArena`.
- [ ] Add flat turf field.
- [ ] Add boundary walls.
- [ ] Add one goal.
- [ ] Add player start.
- [ ] Add ball spawn point.
- [ ] Add simple lighting.
- [ ] Add sky/background.
- [ ] Add camera-friendly composition.

## Phase 2 — Player

- [ ] Use Third Person character as placeholder.
- [ ] Tune movement speed.
- [ ] Add sprint.
- [ ] Add basic soccer-facing camera feel.
- [ ] Add reset input.

## Phase 3 — Ball

- [ ] Create `BP_SoccerBall`.
- [ ] Add sphere mesh.
- [ ] Enable physics.
- [ ] Tune mass, damping, restitution, friction.
- [ ] Add simple ball reset.
- [ ] Add ball out-of-bounds reset.

## Phase 4 — Dribble and shoot

- [ ] Add dribble nudge when player contacts ball.
- [ ] Add shoot input.
- [ ] Add charge shot variable.
- [ ] Apply impulse to ball in camera/player direction.
- [ ] Add kick sound placeholder.
- [ ] Add shot debug line temporarily.

## Phase 5 — Goal scoring

- [ ] Create goal collision volume.
- [ ] Detect ball crossing goal line.
- [ ] Increment score.
- [ ] Trigger crowd sound placeholder.
- [ ] Add goal VFX placeholder.
- [ ] Reset ball after short delay.

## Phase 6 — Nutmeg move

First implementation can be simple and fake-fun.

- [ ] Add defender dummy/cone actor.
- [ ] Add nutmeg input.
- [ ] If ball and defender are in range, apply forward ball impulse.
- [ ] Move/boost player forward slightly.
- [ ] Add style points.
- [ ] Add visual streak/popup.
- [ ] Add cooldown.

## Phase 7 — UI

- [ ] Create `WBP_HUD`.
- [ ] Show score.
- [ ] Show style bonus.
- [ ] Show shot charge.
- [ ] Show “GNARLY!” pop-up on nutmeg.
- [ ] Show “GOAL!” pop-up on score.

## Phase 8 — Polish pass

- [ ] Add camera shake on goal.
- [ ] Add brief slow motion on goal.
- [ ] Add better turf material.
- [ ] Add goal net placeholder.
- [ ] Add crowd ambience.
- [ ] Add stadium lights.
- [ ] Add title screen placeholder.

## Phase 9 — Capture-ready version

- [ ] Make a clean level start.
- [ ] Add “Press R to Reset” text.
- [ ] Make scoring obvious.
- [ ] Record 15-30 second clip.
- [ ] Save clip ideas to `Docs/MARKETING_CLIPS.md`.

## Definition of done for the experiment

The first experiment is done when Chris can open the project, press Play, and within 30 seconds:

- move
- dribble
- nutmeg
- shoot
- score
- see score feedback
- record a short clip
