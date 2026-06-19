# CLAUDE.md — Gnarly Nutmeg Unreal MCP Prototype

Persistent project memory. Read this before acting. Full detail lives in `gnarly-nutmeg-unreal-mcp-claude-kit/` — do not re-read the whole kit unless this file points you there.

## 1. Project

Experimental **Unreal Engine 5.8 + MCP** arcade-soccer **vertical slice** of **Gnarly Nutmeg**, an original arcade soccer concept previously explored in Hytopia and Roblox. This is a **fresh rebuild, NOT a port** — we recreate the smallest fun moment in UE, not every prior feature. Project name (as created): **`GnarlyNutmegUE_MCP1`** (the intended `_Prototype` suffix hit UE's name-length limit). The `.uproject` lives at **`GnarlyNutmegUE_MCP1/GnarlyNutmegUE_MCP1.uproject`** inside this repo root. Owner: **Chris Campbell** (Athlete Domains / AppalachAI Studios). It is a proof-of-work to test whether Claude Code + Unreal MCP accelerate UE dev and whether the game feels better in Unreal.

## 2. Golden rule

**PIVOT (2026-06-18): Build _Gnarly Nutmeg: Penalty Challenge_ first** — a focused, replayable penalty/trick-shot loop (aim → charge → strike → keeper → result → score/streak → quick reset), **reusing** the existing ball physics + charge-shot. Keep it always playable; tune by playtest. The full arcade match (below) is **deferred** behind the penalty game; the defender is **preserved** for a later Nutmeg Shot Challenge. Tracker: **`Docs/PENALTY_PIVOT_NOTES.md`**; kit: `gnarly-nutmeg-penalty-pivot-claude-kit/`.

_(Prior golden rule, now deferred: build the full core arcade-soccer match in playable milestones from `Docs/GAME_BLUEPRINT.md`. Still the long-term north star — after the penalty game proves the feel.)_

## 3. Current state (honest, as of 2026-06-18)

- **PIVOTED 2026-06-18 → penalty-first (`Gnarly Nutmeg: Penalty Challenge`).** See `Docs/PENALTY_PIVOT_NOTES.md`. Built `LVL_PenaltyChallenge` + `BP_PenaltyGameManager`; charge-strike + goal-detect + auto-reset is a playable repeated-shot loop. M1 (match loop) + partial M2 (defender chase/tackle/stun) were done before the pivot; the full match is now deferred. Next: aim, keeper v1, result/streak HUD.
- UE **5.8.0 installed** (CL 55116800). VC++ runtime upgraded to **14.50.35719** (the missing redist caused install error `II-E1003` — now resolved; see `Docs/BUILD_NOTES.md`).
- Project **created and open**: `GnarlyNutmegUE_MCP1` (Third Person, Blueprint, **Starter Content NOT installed** — only LevelPrototyping greybox + engine BasicShapes; no audio/VFX assets, Raytracing off). **Core assets now exist (M0 done):** `LVL_TestArena` (greybox pitch), `BP_SoccerBall` (physics + `ResetBall`), `BP_GN_PlayerCharacter` (controlled dribble + press-to-shoot). Playable: move → dribble → shoot. 9 commits.
- **Unreal MCP plugin ENABLED** (Epic `ModelContextProtocol`, Experimental). Streamable-HTTP server at **`http://127.0.0.1:8000/mcp`** (port 8000, path `/mcp`). Does **not** auto-start — start via console `ModelContextProtocol.StartServer` or Editor Prefs → *Model Context Protocol* → *Auto Start Server*. Project `.mcp.json` registers it as server `unreal`; **restart Claude Code** to load it.
- **`AllToolsets` enabled** in `.uproject` → exposes the full MCP toolset suite after editor restart. **Verified live 2026-06-18:** `list_toolsets` returns ~50 toolsets — the Python **`editor_toolset.*`** family (`SceneTools`, `AssetTools`, `BlueprintTools`, `MaterialTools`, `StaticMeshTools`, `PrimitiveTools`, `ObjectTools`, …) **plus** the C++ `EditorToolset` (selection/camera/PIE/screenshots) and domain suites (Physics, Niagara, UMG, GAS, Sequencer, …). **MCP CAN build the world here:** `SceneTools.add_to_scene_from_class` / `add_to_scene_from_asset` spawn actors, `remove_from_scene` deletes them. **Actor spawn→delete round-trip proven** (2026-06-18). Asset-creation tools (Blueprint/material/mesh/data-table, Niagara/UMG/Sequencer editing) are exposed but not yet exercised.
- **Workflow = MCP-first world-building** (updated 2026-06-18 after verifying spawn/create are exposed; supersedes the earlier "Hybrid because MCP can't build the world" premise): build arena/ball/goal/assets via the **MCP `editor_toolset.*` tools** where one exists; fall back to **Unreal Python editor scripting** only for operations MCP lacks; use **MCP** to inspect, run PIE, and capture clips; manual editor + Claude guidance for Blueprint *graph* logic and feel-tuning. See `Docs/MCP_NOTES.md` for the full capability map.
- A Roblox MCP server is present but is **unrelated** to this project — do not use it here.
- Repo root = `C:\Users\chris\Unreal-Gnarly` (git here, CLAUDE.md + Docs + kit here). Treat all MCP setup as experimental/unstable; verify against current Epic docs.

## 4. Scope — full core game (blueprint-driven)

**Decided 2026-06-18:** build the **full core arcade-soccer match** from the two proven prior games, in playable milestones; **defer the live-service meta** (§5). The complete design + proven tuning values live in **`Docs/GAME_BLUEPRINT.md`**; the milestone plan + status in **`Docs/NEXT_STEPS.md`**.

Core loop: **spawn → sprint to ball → dribble → nutmeg past defender → charge shot → score → feedback → reset.**

Core systems (all in scope — see blueprint for proven params): player movement + **sprint/stamina**; physics ball; **controlled dribble** (feedforward); **charge-and-release shot**; **pass**; **tackle**; **header**; **nutmeg + skill moves**; **role-based AI + difficulty tiers**; **match clock / halves / kickoff**; **goals + celebration**; **set pieces + penalties**; **HUD**; **dynamic camera**; **stadium + crowd + commentary**. Milestones: **M1** match loop · **M2** AI · **M3** nutmeg/skills/set-pieces · **M4** presentation.

## 5. Hard guardrails (DO NOT)

**No protected branding:** FIFA, World Cup, FIFA World Cup, official tournament logos, national team crests, real player likenesses, official stadium names, official kit designs, copyrighted mascots.

**No premature systems** (until the single-player fun loop is proven): multiplayer, monetization, accounts, leaderboards, cosmetics store, season pass, complex inventory, analytics SDK, online services, Steamworks, mobile builds. Also avoid early: Gameplay Ability System, AI behavior trees, replication, online subsystems.

**Allowed safer phrasings:** "global soccer summer", "international soccer season", "world soccer fever", "arcade soccer", "street soccer", "tournament-inspired arcade mode".

## 6. Ask-before list (require Chris's approval)

- Deleting assets
- Overwriting major Blueprints
- Changing project engine version
- Converting Blueprint project to C++
- Installing third-party plugins
- Importing large Marketplace/Fab packs
- Changing packaging settings
- Renaming the whole project

## 7. Workflow loop

1. Plan the smallest change.
2. Make the change.
3. Test in editor.
4. Save.
5. Commit (Git, after milestones).
6. Update `Docs/DEVLOG.md` (date, task, files/assets changed, what worked, what broke, next step).

Output style: clear steps, exact file paths, small diffs, test instructions, rollback instructions.

## 8. Naming conventions

| Prefix | Type |
|--------|------|
| `BP_`  | Blueprints / Characters |
| `WBP_` | Widgets |
| `M_`   | Materials |
| `MI_`  | Material instances |
| `IA_`  | Input actions |
| `IMC_` | Input mapping contexts |
| `LVL_` | Levels |
| `GM_`  | Game modes |
| `PC_`  | Player controllers |
| `DA_`  | Data assets |

Bad names to avoid: `NewBlueprint3`, `test2_final`, `copy_of_goal_REALFINAL`.

## 9. Where things live

- All game content under **`GnarlyNutmegUE_MCP1/Content/GnarlyNutmeg/`** (subfolders: `Blueprints/{Characters,Ball,Goals,Arena,Gameplay,UI}`, `Maps`, `Materials`, `Meshes`, `Audio`, `VFX`, `Data`, `Input`, `Prototypes`). These UE folders get created **in-editor / via MCP** during Phase 1 — see `Docs/CONTENT_STRUCTURE_PLAN.md` for the planned asset-per-folder map.
- **`Docs/`** at repo root: `DEVLOG.md`, `BUILD_NOTES.md`, `MCP_NOTES.md`, `MARKETING_CLIPS.md`, `BUGS.md`, `NEXT_STEPS.md`, `METHOD_unreal_mcp_game_dev.md`, `BOOTSTRAP_HANDOFF_PROMPT.md`, `CONTENT_STRUCTURE_PLAN.md`.

Planned asset list:
- `BP_GN_PlayerCharacter`, `BP_SoccerBall`, `BP_GoalTrigger`, `BP_ArenaBoundary`, `BP_DefenderDummy`
- `WBP_GN_HUD`
- `M_Turf_Prototype`, `M_Ball_Prototype`
- `LVL_TestArena`
- `IMC_GnarlyNutmeg`, `IA_Shoot`, `IA_Nutmeg`, `IA_Sprint`, `IA_ResetBall`

## 10. Blueprint-first

Stay in Blueprints. Use placeholders (mannequin, sphere ball, cone defender, box goal, basic turf). Use Enhanced Input. Only move to C++ when a system is **stable** and needs performance/architecture/formalized utilities — not before.

Future C++ classes (note only, not now): `AGNPlayerCharacter`, `AGNSoccerBall`, `AGNGoalTrigger`, `UGNScoreComponent`, `UGNBallInteractionComponent`.

## 11. MCP rules (corrected & verified 2026-06-18 against what UE 5.8 actually exposes)

With `AllToolsets` enabled, MCP here covers **inspection, navigation, PIE control, screenshot capture, domain config, AND world-building** (actor spawn/remove, level load, asset creation). Verified live; actor spawn→delete round-trip proven.

**Good MCP tasks (verified families):** Inspect/select/focus actors + camera get/set + Start/Stop PIE + capture viewport (`EditorToolset`). **Spawn/remove actors, load levels, manage outliner (`SceneTools`).** Create/edit Blueprints (`BlueprintTools`), materials (`MaterialTools`), meshes (`StaticMeshTools`), data tables, primitives; read/set object properties (`ObjectTools`). Niagara/UMG/GAS/Sequencer/Physics editing & config.

**Use Python only as a fallback** for operations no MCP tool exposes (or where a Python one-liner is genuinely simpler). The earlier claim that MCP "cannot spawn actors or create assets" was based on an incomplete toolset view (C++ `EditorToolset` only) and is **retracted** — the Python `editor_toolset.*` family provides these.

**Bad asks regardless:** "Build the entire game." / "Make it AAA." / "Create full multiplayer."
**Never** via MCP: mass deletes, whole-project C++ conversion, huge imports, packaging.
**Always before any mutating op (MCP or Python):** project under Git + current level saved + small/reversible.

## 12. Definition of done

Open the project, press Play, and within **30 seconds**: move, dribble, nutmeg, shoot, score, see score feedback, and record a 15–30s clip.

## 13. Pointers

- **PIVOT — penalty-first tracker: `Docs/PENALTY_PIVOT_NOTES.md`; kit: `gnarly-nutmeg-penalty-pivot-claude-kit/`. (Current focus.)**
- **Game design + proven tuning (master reference): `Docs/GAME_BLUEPRINT.md`.**
- **Proven prior games (design baseline, READ-ONLY — never modify):** Hytopia `C:\Users\chris\Hytopia-games\Gnarley` (TypeScript), Roblox `C:\Users\chris\Roblox-gnarly-nutmeg` (Luau).
- Live backlog / milestones: **`Docs/NEXT_STEPS.md`**.
- Full kit detail: **`gnarly-nutmeg-unreal-mcp-claude-kit/`** (do not modify the kit).
- Reusable methodology: **`Docs/METHOD_unreal_mcp_game_dev.md`**.
