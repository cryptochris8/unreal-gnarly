# DEVLOG — Gnarly Nutmeg (Unreal Engine 5.8 prototype)

## How to use this log

A running developer log for the Gnarly Nutmeg Unreal prototype. Add a new entry at
the **top** of the Entries section each working session. Keep entries short and honest.

Each entry uses this format:

- **Date**
- **Task attempted**
- **Files/assets changed**
- **What worked**
- **What broke**
- **Next best step**

Golden rule (from the kit): build the smallest fun playable soccer moment first. Do not over-engineer.

---

## Entries

### 2026-06-17 — Project scaffolding + docs

- **Task attempted:** Review the starter kit and scaffold the bare project structure, Docs, and CLAUDE.md for the Gnarly Nutmeg Unreal experiment.
- **Files/assets changed:**
  - Reviewed (read-only, not modified) `gnarly-nutmeg-unreal-mcp-claude-kit/` — README, design brief, MVP task list, guardrails, acceptance/testing, MCP setup, marketing plan, troubleshooting.
  - Created project skeleton: `Config/`, `Content/`, `Docs/`, `.gitignore`.
  - Created `Docs/` documentation set via parallel agents: `DEVLOG.md`, `BUILD_NOTES.md`, `MCP_NOTES.md`, `BUGS.md`, `NEXT_STEPS.md`, `MARKETING_CLIPS.md`.
  - Created `CLAUDE.md` at project root.
- **What worked:**
  - Kit fully read and used to seed accurate docs.
  - Environment probed: `git 2.49.0`, `node v24.15.0`, `python 3.13.7` all present.
  - Doc set generated and grounded in the kit's guardrails and MVP order.
- **What broke (honest current state):**
  - **Unreal Engine 5.8 is NOT installed yet.** No `.uproject` exists.
  - **No Unreal MCP server is connected.** Only a Roblox MCP (`Roblox_Studio`) is present, which is unrelated to this project.
  - Therefore no editor work, no actor placement, and no MCP smoke test could be performed. All editor/MCP steps are **pending Chris installing UE 5.8 and connecting MCP**.
- **Next best step:** Chris does the manual install steps that can't be automated yet:
  1. Install Unreal Engine 5.8 via Epic Games Launcher; launch once to confirm it opens.
  2. Create a new project: **Games > Third Person**, **Blueprint**-first, **Starter Content: On**, **Raytracing: Off**, name `GnarlyNutmegUE_MCP_Prototype`.
  3. Enable the official Unreal MCP plugin (Edit > Plugins, search `MCP` / `Model Context Protocol`), restart editor.
  4. Reconnect Claude Code from the project root so it can see the Unreal MCP tools.
  5. Then paste `Docs/BOOTSTRAP_HANDOFF_PROMPT.md` to verify the connection, run the reversible `MCP_Test_Cube` smoke test (see `Docs/MCP_NOTES.md`), and begin Phase 1.
