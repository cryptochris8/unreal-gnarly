# Unreal Engine 5.8 + MCP Setup Guide for Claude Code

## Purpose

This guide gives Claude Code the starting assumptions and setup sequence for helping Chris experiment with Unreal Engine 5.8 and the new MCP workflow.

## Important warning

Unreal Engine MCP support is new and experimental. Claude must verify the exact current setup steps against the installed Unreal Engine 5.8 editor, Epic documentation, and plugin UI before assuming a command or config path is final.

Do not invent a plugin location if the official plugin name, menu location, or setup flow differs from this guide.

## Machine context

Chris is working on Windows and has a capable gaming laptop/desktop workflow. Assume Windows-first instructions.

Recommended baseline:

- Windows 10/11
- Epic Games Launcher
- Unreal Engine 5.8 installed
- Visual Studio 2022 with Desktop development with C++ and Game development with C++ workloads
- Git installed
- Node.js installed if Claude/MCP tooling requires it
- Python installed if the MCP bridge or helper tooling requires it
- Claude Code installed and authenticated

## Step 1 — Install Unreal Engine 5.8

1. Open Epic Games Launcher.
2. Go to Unreal Engine > Library.
3. Install Unreal Engine 5.8.
4. Launch once to confirm it opens.

## Step 2 — Create a new Unreal project

Recommended first project:

- Template: Games > Third Person
- Project type: Blueprint first
- Starter content: Yes
- Raytracing: Off for first test unless machine performance is excellent
- Project name: `GnarlyNutmegUE_MCP_Prototype`

Why Third Person:

- gives an immediate controllable character
- simplifies camera/movement testing
- gives Claude a conventional starting point
- easier to evolve into soccer dribbling than a blank project

## Step 3 — Enable Unreal MCP plugin

Inside Unreal Engine 5.8:

1. Go to Edit > Plugins.
2. Search for terms such as:
   - `MCP`
   - `Model Context Protocol`
   - `AI`
   - `LLM`
3. Enable the official Unreal Engine MCP plugin if available.
4. Restart Unreal when prompted.
5. Look for plugin settings under Project Settings or Editor settings.

If the plugin is not visible:

- Confirm Unreal version is truly 5.8.
- Restart the Epic launcher.
- Check whether the plugin is marked Experimental.
- Check Epic documentation/release notes.
- Do not substitute an unofficial plugin unless Chris explicitly approves.

## Step 4 — Connect Claude Code carefully

Claude Code should be used in the project root, not randomly inside engine folders.

Recommended folder layout:

```text
GnarlyNutmegUE_MCP_Prototype/
  GnarlyNutmegUE_MCP_Prototype.uproject
  Content/
  Config/
  Source/                 # only if C++ is enabled later
  Docs/
  claude-kit/
```

Claude should first read:

- `README.md`
- `01_decision_brief_start_with_gnarly_nutmeg.md`
- `03_claude_code_rules_and_guardrails.md`
- `06_mvp_vertical_slice_task_list.md`
- `11_copy_paste_prompts_for_claude_code.md`

## Step 5 — MCP usage rules

Claude may use MCP to inspect or manipulate Unreal only after:

1. The Unreal project is backed up or under Git.
2. The current level has been saved.
3. Claude understands the requested task.
4. The operation is small and reversible.

MCP should initially be used for:

- listing project assets
- checking level actors
- placing simple actors
- setting transforms
- creating simple materials
- creating or editing basic Blueprint assets
- running Play-in-Editor tests if supported
- collecting logs/errors

MCP should not initially be used for:

- mass deleting assets
- converting the whole project to C++
- importing huge asset packs
- rewriting major systems
- changing engine files
- modifying plugins
- packaging builds
- automated marketplace purchases

## Step 6 — Git/version control

Before major work:

```bash
git init
git add .
git commit -m "Initial Unreal project setup for Gnarly Nutmeg MCP prototype"
```

Use commits after each milestone:

- project created
- MCP connected
- movement working
- ball physics working
- goal scoring working
- UI working
- first playable vertical slice

## Step 7 — First MCP smoke test

After setup, ask Claude Code to do a tiny reversible MCP test:

1. Read the open Unreal project state.
2. List level actors.
3. Create or place one simple cube named `MCP_Test_Cube`.
4. Save the level.
5. Delete the cube after confirming the test worked.

If that works, proceed to the prototype.

## Step 8 — Keep Blueprint-first

Start with Blueprints because:

- faster iteration
- easier debugging in editor
- easier for Chris to inspect visually
- lower setup friction

Move to C++ only when a system proves stable and needs performance or cleaner architecture.

## Step 9 — Expected early friction

Expect issues with:

- plugin setup
- MCP connection paths
- permissions
- Claude tool visibility
- Unreal editor needing restart
- Blueprint graph editing limitations
- asset references
- Play-in-Editor automation

Treat those as part of the experiment, not failure.
