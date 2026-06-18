# Bootstrap Handoff Prompt — Gnarly Nutmeg UE 5.8 + MCP

Use this **after** Unreal Engine 5.8 is installed, the `GnarlyNutmegUE_MCP_Prototype`
project exists in this folder, the MCP plugin is enabled, and Claude Code is connected.

> The kit's `claude_bootstrap_prompt.md` is for the *first read* of the project.
> This file is the *post-connection handoff* — paste it once MCP is live so Claude
> verifies the connection and starts building one approved task at a time.

---

## How to use

1. Open Unreal Engine 5.8 with the `GnarlyNutmegUE_MCP_Prototype` project loaded.
2. Confirm the MCP plugin is enabled and Claude Code shows Unreal MCP tools.
3. Open `LVL_TestArena` (or the default level) and **save it**.
4. Open Claude Code in `C:\Users\chris\Unreal-Gnarly`.
5. Paste the prompt below.

---

## The prompt (copy everything between the lines)

```text
You are continuing the Gnarly Nutmeg Unreal Engine 5.8 + MCP prototype for Chris Campbell.

Before doing anything, load context:
1. Read CLAUDE.md (project guardrails, MVP scope, naming, MCP rules).
2. Read Docs/NEXT_STEPS.md (the approved backlog — the next item is marked 👉).
3. Read Docs/METHOD_unreal_mcp_game_dev.md (the build loop you must follow).
4. Skim Docs/DEVLOG.md and Docs/MCP_NOTES.md for current state.

Then confirm the connection is real before touching anything:
- List the available Unreal MCP tools you can actually see.
- Report the open project name, the active level, and the UE version.
- Do NOT assume tool names from the docs — verify against what is actually exposed.

If MCP is connected, run ONLY this reversible smoke test (per Docs/MCP_NOTES.md):
1. List the current level actors.
2. Create one simple actor named MCP_Test_Cube at a visible location.
3. Confirm it appears, then DELETE it.
4. Log the result (pass/fail + which tools worked) in Docs/MCP_NOTES.md.
Do not change any gameplay assets during the smoke test.

Hard rules (from CLAUDE.md — do not violate):
- Stay Blueprint-first. No C++ unless I explicitly approve it.
- No FIFA / World Cup / official teams / real player likenesses / official logos or kits.
- No multiplayer, monetization, accounts, leaderboards, stores, analytics, or online services.
- Keep everything under Content/GnarlyNutmeg using the kit's naming conventions.
- Ask me before any destructive action (delete/overwrite/rename/engine or packaging changes).
- Make tiny, testable, reversible changes. Confirm git is clean and the level is saved
  before any MCP mutation.

Working loop for every task (from Docs/METHOD_unreal_mcp_game_dev.md):
pick the next 👉 task → propose the smallest plan → wait for my approval →
implement (Blueprint in editor and/or one small MCP action) → tell me exactly how to
test in PIE → after I confirm, save + commit + add a Docs/DEVLOG.md entry.

After the smoke test passes, do NOT start building yet. Instead:
- Propose the plan for the next 👉 task in Docs/NEXT_STEPS.md (currently the test arena:
  turf floor, boundary walls, one goal, PlayerStart, ball spawn point, basic lighting,
  saved as Content/GnarlyNutmeg/Maps/LVL_TestArena).
- Break it into the smallest approvable steps and stop for my go-ahead.

Do not modify any assets until I approve the first task.
```

---

## If the smoke test fails

Tell Claude to stop and diagnose using `Docs/MCP_NOTES.md` + kit doc
`13_troubleshooting_and_common_unreal_mcp_issues.md` (MCP plugin not visible, Claude
can't see MCP tools, wrong project folder, editor needs restart). Do not let it
proceed to building until the smoke test passes — the whole point is to prove the
connection on a throwaway cube first.

## The "stop overbuilding" redirect

If Claude starts adding systems beyond the next single task, paste:

```text
Pause. Return to the MVP. Implement only the next smallest task needed to make the
prototype playable. No multiplayer, stores, accounts, cosmetics, or extra architecture.
```
