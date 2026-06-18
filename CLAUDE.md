# CLAUDE.md — Gnarly Nutmeg Unreal MCP Prototype

Persistent project memory. Read this before acting. Full detail lives in `gnarly-nutmeg-unreal-mcp-claude-kit/` — do not re-read the whole kit unless this file points you there.

## 1. Project

Experimental **Unreal Engine 5.8 + MCP** arcade-soccer **vertical slice** of **Gnarly Nutmeg**, an original arcade soccer concept previously explored in Hytopia and Roblox. This is a **fresh rebuild, NOT a port** — we recreate the smallest fun moment in UE, not every prior feature. Project name (as created): **`GnarlyNutmegUE_MCP1`** (the intended `_Prototype` suffix hit UE's name-length limit). The `.uproject` lives at **`GnarlyNutmegUE_MCP1/GnarlyNutmegUE_MCP1.uproject`** inside this repo root. Owner: **Chris Campbell** (Athlete Domains / AppalachAI Studios). It is a proof-of-work to test whether Claude Code + Unreal MCP accelerate UE dev and whether the game feels better in Unreal.

## 2. Golden rule

**Build the smallest fun playable soccer moment first. Do not over-engineer.**

## 3. Current state (honest, as of 2026-06-18)

- UE **5.8.0 installed** (CL 55116800). VC++ runtime upgraded to **14.50.35719** (the missing redist caused install error `II-E1003` — now resolved; see `Docs/BUILD_NOTES.md`).
- Project **created and open**: `GnarlyNutmegUE_MCP1` (Third Person, Blueprint, Starter Content on, Raytracing off). Default UE third-person content is present; **no Gnarly Nutmeg game assets exist yet**.
- **Unreal MCP plugin ENABLED** (Epic `ModelContextProtocol`, Experimental). Streamable-HTTP server at **`http://127.0.0.1:8000/mcp`** (port 8000, path `/mcp`). Does **not** auto-start — start via console `ModelContextProtocol.StartServer` or Editor Prefs → *Model Context Protocol* → *Auto Start Server*. Project `.mcp.json` registers it as server `unreal`; **restart Claude Code** to load it.
- **`AllToolsets` enabled** in `.uproject` → exposes the full MCP toolset suite (EditorToolset, Physics, Niagara, UMG, GAS, …) after editor restart. **Key limitation:** stock toolsets have **no actor-spawn / asset-create tool** — MCP is for inspect / select / camera / **PIE** / **screenshot capture** / config, NOT world-building.
- **Workflow = Hybrid Python + MCP** (decided 2026-06-18): build arena/ball/goal/assets with **Unreal Python editor scripting**; use **MCP** to inspect, run PIE, and capture clips. See `Docs/MCP_NOTES.md` for the full capability map.
- A Roblox MCP server is present but is **unrelated** to this project — do not use it here.
- Repo root = `C:\Users\chris\Unreal-Gnarly` (git here, CLAUDE.md + Docs + kit here). Treat all MCP setup as experimental/unstable; verify against current Epic docs.

## 4. MVP scope (the only thing that matters now)

Core loop: **spawn → run to ball → dribble → nutmeg past defender → charge shot → score → feedback → reset.**

The 8 MVP items:
1. Third-person player movement + sprint + soccer-facing camera.
2. Physics soccer ball (nudge/dribble, reset, out-of-bounds reset).
3. Small arena: turf, boundary walls, one goal, player start, ball spawn.
4. Dribble nudge on ball contact.
5. Charge-and-release shot impulse.
6. Goal trigger detects ball, increments score, plays feedback, resets ball.
7. Simple nutmeg move (impulse + player burst + style points + VFX/audio).
8. HUD: score, style bonus, shot charge, GNARLY!/GOAL! popups.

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

## 11. MCP rules (corrected for what UE 5.8 actually exposes)

MCP = **inspection, navigation, PIE control, screenshot capture, and domain config** — **not** world-building.

**Good MCP tasks (supported by EditorToolset etc.):** "List/select/focus visible actors." / "Get or set the camera transform." / "Start/Stop PIE." / "Capture a viewport screenshot." / "Open the editor for asset X." / "Search CVars." / Physics/Niagara/UMG/GameplayTags config queries.

**NOT available via stock MCP (use Python/editor instead):** spawning actors into a level, creating Blueprints/materials/levels, importing meshes. Do these with **Unreal Python editor scripting** (`unreal` API) or by hand in the editor.

**Bad asks regardless:** "Build the entire game." / "Make it AAA." / "Create full multiplayer."
**Never** via MCP: mass deletes, whole-project C++ conversion, huge imports, packaging.
**Always before any mutating op (MCP or Python):** project under Git + current level saved + small/reversible.

## 12. Definition of done

Open the project, press Play, and within **30 seconds**: move, dribble, nutmeg, shoot, score, see score feedback, and record a 15–30s clip.

## 13. Pointers

- Full detail: **`gnarly-nutmeg-unreal-mcp-claude-kit/`** (do not modify the kit).
- Reusable methodology: **`Docs/METHOD_unreal_mcp_game_dev.md`** (being created separately).
- Live backlog: **`Docs/NEXT_STEPS.md`**.
