# Gnarly Nutmeg — Unreal Engine + MCP + Claude Code Starter Kit

This folder is designed to be dropped into a brand-new project folder so Claude Code can read the instructions and help Chris begin an experimental Unreal Engine build of **Gnarly Nutmeg**.

## Primary goal

Build a small Unreal Engine 5.8 experimental vertical slice of Gnarly Nutmeg using Claude Code and Unreal Engine's MCP workflow.

This is **not** a full production game yet. This is a proof-of-work experiment to answer:

1. Can Claude Code + Unreal MCP accelerate Unreal development for Chris?
2. Can Gnarly Nutmeg feel better in Unreal than it did in Hytopia/Roblox?
3. Can the project produce attractive soccer gameplay clips quickly while global soccer attention is high?

## Recommended project name

`GnarlyNutmegUE_MCP_Prototype`

## How to use this kit

1. Create a new local folder, for example:
   - `C:\Users\Chris\Projects\GnarlyNutmegUE_MCP_Prototype`
2. Put this entire kit folder inside that project folder.
3. Open Claude Code in the project folder.
4. Start with the file:
   - `claude_bootstrap_prompt.md`
5. Ask Claude Code to read the full kit before making changes.
6. Create a fresh Unreal Engine 5.8 project separately, then let Claude help structure, configure, and document it.

## Important position

Start with Gnarly Nutmeg because it is already proven conceptually, soccer timing is strong, and the MVP can be small:

- one player
- one ball
- one small arena
- one goalkeeper or target goal
- one shot mechanic
- one nutmeg/power move
- one scoreboard
- one polished replay/celebration moment

Avoid trying to recreate the full Hytopia or Roblox version on day one.

## Current technology assumption

Epic announced Unreal Engine 5.8 with an **Experimental MCP plugin** that allows models such as Claude to connect to Unreal Engine projects and understand/operate within Unreal workflows. Because it is experimental, all MCP setup should be treated as unstable and verified against the latest Epic documentation and launcher/plugin UI.

## Golden rule

Claude should help Chris build the smallest fun playable soccer moment first. Do not over-engineer.
