# Copy-Paste Prompts for Claude Code

Use these prompts inside Claude Code after this kit is placed in the project folder.

## Prompt 1 — Read the kit

```text
Please read the entire gnarly-nutmeg-unreal-mcp-claude-kit folder before doing any coding or Unreal actions. Summarize the project goal, the MVP, the guardrails, and the first 5 tasks you recommend. Do not modify files yet.
```

## Prompt 2 — Create docs folder

```text
Create a Docs folder for this Unreal project if it does not exist. Add DEVLOG.md, BUILD_NOTES.md, MCP_NOTES.md, BUGS.md, and NEXT_STEPS.md. Use the kit instructions to seed the first DEVLOG entry. Do not touch Unreal Content yet.
```

## Prompt 3 — Inspect Unreal project

```text
Inspect the Unreal project structure and tell me whether this appears to be a valid Unreal Engine 5.8 project. Check the .uproject, Config folder, Content folder, and any existing Source folder. Do not make changes yet.
```

## Prompt 4 — MCP smoke test

```text
Using the Unreal MCP connection, perform a tiny reversible smoke test only: list the current level actors, create one simple actor named MCP_Test_Cube if supported, confirm it appears, then remove it after confirmation. Log the result in Docs/MCP_NOTES.md. Do not change gameplay assets yet.
```

## Prompt 5 — Create Content folder structure

```text
Create the recommended Content/GnarlyNutmeg folder structure from the kit. Use Unreal-safe folder names. Do not create gameplay Blueprints yet unless needed for folder creation. Log the changes in Docs/DEVLOG.md.
```

## Prompt 6 — Plan the first playable slice

```text
Using the kit, create a detailed implementation plan for the first playable Gnarly Nutmeg vertical slice in Unreal. Break it into small tasks I can approve one at a time: arena, player movement, ball physics, shooting, goal detection, nutmeg move, UI, polish. Do not implement yet.
```

## Prompt 7 — Build test arena

```text
Create the first test arena for Gnarly Nutmeg. Keep it simple: turf floor, boundary walls, one goal, player start, ball spawn point, basic lighting, and clear naming. Use placeholders only. Save the level as LVL_TestArena under Content/GnarlyNutmeg/Maps. Log changes in Docs/DEVLOG.md.
```

## Prompt 8 — Create soccer ball Blueprint

```text
Create BP_SoccerBall as a physics-enabled ball Blueprint. Use a simple sphere mesh placeholder. Configure collision and basic physics suitable for testing. Add a reset-to-spawn function if possible. Do not tune for perfection yet. Log changes.
```

## Prompt 9 — Add shooting mechanic

```text
Add the first basic shooting mechanic. The player should be able to charge a shot and release it to apply impulse to BP_SoccerBall if nearby. Keep it simple and testable. Add temporary debug output showing shot power. Log changes and tell me how to test.
```

## Prompt 10 — Add goal scoring

```text
Add BP_GoalTrigger and a simple scoring flow. When BP_SoccerBall overlaps the goal trigger, increment score, show a temporary GOAL message or print, play placeholder feedback if available, and reset the ball after a short delay. Log changes and tell me how to test.
```

## Prompt 11 — Add nutmeg move

```text
Add the first experimental nutmeg move. Place a BP_DefenderDummy obstacle. When the player presses the nutmeg input near the ball and defender, push the ball forward, slightly boost the player, award style points, and show a GNARLY message. Keep it arcade and fake-fun if needed. Log changes.
```

## Prompt 12 — Prepare for marketing clip

```text
Polish the prototype only enough to record a 15-30 second gameplay clip. Add simple camera shake, goal popup, crowd placeholder, ball trail or visual burst if available, and clean arena composition. Do not add new systems. Create Docs/MARKETING_CLIPS.md with 10 clip ideas.
```

## Prompt 13 — Compare Unreal vs Roblox path

```text
After the first playable slice is working, create a short comparison document: what Unreal does better for Gnarly Nutmeg, what Roblox does better, what was harder, and whether the project should continue in Unreal, Roblox, or both.
```
