# Bootstrap Handoff Prompt — Gnarly Nutmeg UE 5.8 + MCP

Paste this into a **freshly restarted Claude Code** session (in `C:\Users\chris\Unreal-Gnarly`)
once the editor has been restarted with `AllToolsets` loaded and the MCP server is running.

> The kit's `claude_bootstrap_prompt.md` is for the *first read*. This file is the
> *post-connection handoff* — it verifies the live MCP toolset surface and starts building
> one approved task at a time via the MCP-first workflow (Python as fallback).

---

## Pre-flight (do these first, in order)

1. In the editor (`GnarlyNutmegUE_MCP1`): confirm it restarted with **AllToolsets** enabled.
2. Ensure the **MCP server is running** — Editor Prefs → *Model Context Protocol* → tick
   **Auto Start Server**, or run console `ModelContextProtocol.StartServer`. Confirm log
   `Starting MCP server on port 8000`.
3. Save the current level.
4. **Restart Claude Code** in `C:\Users\chris\Unreal-Gnarly` so it loads `.mcp.json`; approve
   the `unreal` MCP server when prompted.
5. Paste the prompt below.

---

## The prompt (copy everything between the lines)

```text
You are continuing the Gnarly Nutmeg Unreal Engine 5.8 + MCP prototype for Chris Campbell.
Project: GnarlyNutmegUE_MCP1 (the .uproject is in that subfolder; repo/Claude root is the parent).

Before doing anything, load context:
1. Read CLAUDE.md (guardrails, MVP scope, naming, corrected MCP rules, MCP-first workflow).
2. Read Docs/MCP_NOTES.md (the verified UE 5.8 MCP capability map — toolsets + verified spawn/create).
3. Read Docs/NEXT_STEPS.md (approved backlog — next item marked 👉).
4. Skim Docs/DEVLOG.md and Docs/METHOD_unreal_mcp_game_dev.md.

Verify the live connection before touching anything:
- Call the MCP meta-tools: list_toolsets, then describe_toolset for EditorToolset.
- Report which toolsets are now registered and the project name / active level / UE version.
- Do NOT assume tool names from the docs — verify against what is actually exposed now that
  AllToolsets is enabled.

Then run this reversible smoke test (per Docs/MCP_NOTES.md):
1. SceneTools.get_current_level (read live project state).
2. SceneTools.add_to_scene_from_asset (/Engine/BasicShapes/Cube) -> find_actors to confirm ->
   remove_from_scene -> find_actors again to confirm clean (do NOT save the level).
3. EditorToolset CaptureViewport (prove screenshot capture — needed for the clip goal).
4. StartPIE then StopPIE (prove we can drive play-in-editor).
Log pass/fail + which tools worked in Docs/MCP_NOTES.md results table.

Hard rules (from CLAUDE.md — do not violate):
- Blueprint-first for gameplay. Build assets MCP-first (editor_toolset.* tools); use Unreal Python
  only as a fallback for gaps. No C++ unless I explicitly approve it.
- MCP CAN spawn actors and create assets here (verified) — use SceneTools / BlueprintTools /
  MaterialTools / etc. for world-building, plus EditorToolset for inspect / camera / PIE / screenshot / config.
- No FIFA / World Cup / official teams / real player likenesses / official logos or kits.
- No multiplayer, monetization, accounts, leaderboards, stores, analytics, or online services.
- Keep game content under GnarlyNutmegUE_MCP1/Content/GnarlyNutmeg using the naming conventions.
- Ask before destructive actions (delete/overwrite/rename/engine/packaging/plugins).
- Tiny, testable, reversible changes. Confirm git is clean + level saved before any mutation.

Working loop (from Docs/METHOD_unreal_mcp_game_dev.md):
pick the next 👉 task → propose the smallest plan → wait for my approval → implement
(Python script and/or Blueprint and/or one MCP action) → tell me exactly how to test in PIE →
after I confirm, save + commit + add a Docs/DEVLOG.md entry.

After the smoke test passes, do NOT start building yet. Instead:
- (Optional) Confirm the Python Editor Script Plugin is enabled — only needed for the Python fallback path.
- Propose the plan for the next 👉 task (Phase 1 test arena: turf floor, boundary walls, one goal,
  PlayerStart, ball spawn point, basic lighting; level saved as
  GnarlyNutmegUE_MCP1/Content/GnarlyNutmeg/Maps/LVL_TestArena), broken into smallest approvable
  steps, and stop for my go-ahead.

Do not modify any assets until I approve the first task.
```

---

## If the smoke test fails

Stop and diagnose using `Docs/MCP_NOTES.md` + kit doc `13_troubleshooting_and_common_unreal_mcp_issues.md`
(common causes: MCP server not started, editor not restarted after enabling AllToolsets, Claude Code
not restarted to load `.mcp.json`, wrong project folder). Don't proceed to building until the
read-only smoke test passes.

## The "stop overbuilding" redirect

If Claude starts adding systems beyond the next single task, paste:

```text
Pause. Return to the MVP. Implement only the next smallest task needed to make the
prototype playable. No multiplayer, stores, accounts, cosmetics, or extra architecture.
```
