# Claude Code Copy-Paste Prompts for the Penalty Pivot

## Prompt 1 — Read pivot kit and inspect current project

```text
Please read the entire `gnarly-nutmeg-penalty-pivot-claude-kit` folder. Then inspect the current Unreal project without changing anything. I have already been working on ball physics, striking, and a defender. Create an Existing Systems Report that identifies the current ball, strike, defender, input, UI, and level assets. Do not modify files yet.
```

## Prompt 2 — Create checkpoint before pivot

```text
Before making pivot changes, help me create a safe checkpoint. Check git status. If this project is already a repo, stage and commit the current state with the message: "Checkpoint before penalty kick pivot". If it is not a repo, tell me the safest Git initialization steps before proceeding. Do not delete or rename assets.
```

## Prompt 3 — Create penalty mode plan from existing assets

```text
Using the pivot kit and the Existing Systems Report, create a specific plan to transform the current build into Gnarly Nutmeg: Penalty Challenge. Reuse the current ball physics, striking mechanic, and defender work where possible. Break the work into small tasks I can approve one at a time.
```

## Prompt 4 — Create or duplicate penalty level

```text
Create a new level called LVL_PenaltyChallenge or duplicate the current test level into that name. Set up a simple penalty scene: goal, penalty spot, ball spawn, player shot position, basic lighting, boundary/miss zones, and clear organization under Content/GnarlyNutmeg. Preserve the old level.
```

## Prompt 5 — Convert strike into penalty shot

```text
Convert the existing strike/shooting mechanic into a penalty shot flow. The player should aim, hold to charge power, release to strike the ball, and then wait for a result. Reuse the existing ball and striking code/Blueprints as much as possible. Add debug output for power and aim direction.
```

## Prompt 6 — Add result detection

```text
Add simple penalty result detection: goal, save placeholder if keeper exists, miss wide/high/out. Print the result clearly first before building polished UI. Make sure the ball resets after each result.
```

## Prompt 7 — Add goalkeeper v1

```text
Create a simple BP_Goalkeeper v1. It can be a placeholder mesh or mannequin. On shot release, the keeper should choose left, center, or right and move/dive to that zone. If the ball overlaps the active save area, result should be SAVED. Keep this simple and testable.
```

## Prompt 8 — Build HUD v1

```text
Create or update a simple penalty HUD showing score, streak, shot power, and result text. Connect it to the penalty game manager or current scoring system. Keep the UI functional before making it pretty.
```

## Prompt 9 — Preserve defender for Nutmeg Shot Challenge

```text
Take the existing defender work and preserve it for a second mode called Nutmeg Shot Challenge. Do not force the defender into the basic penalty mode. Create a plan for using the defender as an optional pre-shot obstacle that gives a style bonus if nutmegged before scoring.
```

## Prompt 10 — Polish for first clip

```text
Once the penalty loop works, add only enough polish to record a 15-30 second clip: camera shake, goal popup, save popup, crowd sound placeholder, ball trail or strike effect, and quick reset. Do not add new major systems.
```
