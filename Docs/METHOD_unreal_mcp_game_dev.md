# METHOD — Making Games with Unreal Engine 5.8 + Claude Code + MCP

A reusable, repeatable playbook for taking ANY small game idea to a playable vertical
slice using **Unreal Engine 5.8**, **Claude Code**, and the **experimental Unreal MCP
plugin**.

**Running worked example:** *Gnarly Nutmeg* (an original arcade soccer prototype). The
example is used throughout to make each step concrete, but the METHOD itself is generic —
swap the game name, MVP, and signature mechanic and it works for any genre.

> **HONESTY NOTE — read first.** UE 5.8's MCP support is **new and experimental**. The
> exact plugin name, menu location, connection flow, and the names of individual MCP tools
> are **not assumed confirmed in this document**. Anywhere you see **[VERIFY IN EDITOR]**,
> you must confirm the real path against the live Unreal Editor and current Epic
> documentation/release notes before relying on it. MCP capabilities below are described
> *generically* (list actors, place actor, set transform, create material, edit Blueprint,
> run PIE, collect logs). Do not invent specific tool/API names as if they were confirmed.

---

## 1. Overview & Philosophy

The core idea: **build the smallest fun thing first, in tiny testable increments, and
capture a clip early.** Big-bang building (designing the whole game, then implementing it
all, then testing at the end) fails in Unreal because the editor is heavy, MCP is
experimental, and binary assets are easy to corrupt or desync. Small reversible steps mean
every change is testable, every failure is cheap to roll back, and momentum stays visible.

Principles:

1. **Tiny testable increments.** Each step changes one thing and is verified in
   Play-in-Editor (PIE) before moving on.
2. **Smallest-fun-thing-first.** Find the single interaction that makes the game feel
   alive (a ball you can kick; a block you can stack) and get it working before anything
   else. For *Gnarly Nutmeg* that is: move + kick a physics ball.
3. **Blueprint-first.** Start in Blueprints for fast iteration and visual debugging. Move
   to C++ only when a system is proven and needs performance or cleaner architecture.
4. **Placeholders before art.** Grey-box meshes, default materials, `Print String` instead
   of UI. Art and juice come last, only enough to make a clip.
5. **Capture a clip early.** A 15–30s recordable moment is the real definition of done. Aim
   for "clip-able" long before "polished."

**Why this loop beats big-bang building:** failures are isolated and reversible, the
project is always in a playable state, MCP is only ever asked to do small confirmable
things (so experimental flakiness is contained), and you can decide whether the idea is
worth continuing after a few hours instead of a few weeks.

---

## 2. Roles — Division of Labor

The **Unreal Editor is the source of truth for all binary assets** (`.uasset`, `.umap`,
Blueprints, materials, levels). Treat the human + editor as the authority; Claude/MCP are
assistants that must never silently overwrite that authority.

### Human (Chris) does, in-editor:
- Installs/updates the engine, plugins, and toolchain.
- Approves each task **one at a time** before it is implemented.
- Performs visual/interactive editor work that needs judgment: tuning physics feel, camera
  feel, dragging meshes, painting materials, animation.
- Presses **Play (PIE)** and judges whether it feels fun.
- **Saves the level/assets** and confirms binary state.
- Runs git (commits, rollbacks) — or explicitly asks Claude to.
- Is the final gate for anything destructive.

### Claude Code + MCP do:
- Read the kit/docs and **plan the smallest next reversible change**.
- Maintain text artifacts: `DEVLOG.md`, `BUILD_NOTES.md`, `MCP_NOTES.md`, `BUGS.md`,
  `NEXT_STEPS.md`, `CLAUDE.md`.
- Drive **small, specific, reversible MCP actions** when connected (place a placeholder
  actor, set a transform, create a material instance, list/inspect actors, edit a simple
  Blueprint node, run PIE, collect logs) — always after a clean git state and a saved
  level.
- Give exact step-by-step **editor instructions** for work MCP can't or shouldn't do.
- Provide **test instructions and rollback instructions** with every change.

**Rule of thumb:** if it needs taste or touches lots of binary state, the human drives in
the editor. If it's repetitive, mechanical, inspectable, and reversible, MCP can help.

---

## 3. Phase A — Environment Setup (one-time)

Do this once per machine. Windows-first.

### A1. Install the toolchain
- **Unreal Engine 5.8** via Epic Games Launcher → Unreal Engine → Library. Launch once to
  confirm it opens.
- **Visual Studio 2022** with *Desktop development with C++* and *Game development with
  C++* workloads (needed later for any C++).
- **Git**, **Node.js**, and **Python** (Node/Python only if the MCP bridge/tooling requires
  them — **[VERIFY IN EDITOR]** what the plugin actually needs).
- **Claude Code**, installed and authenticated.

### A2. Create the project
- Template: **Games → Third Person**
- Type: **Blueprint** (Blueprint-first)
- Starter Content: **Yes**
- Raytracing: **Off** for the first test unless the machine is very strong
- Name: `<GameName>UE_MCP_Prototype` (example: `GnarlyNutmegUE_MCP_Prototype`)

Third Person gives an immediate controllable character, simple camera/movement testing, and
a conventional starting point that's easy to evolve.

### A3. Enable the MCP plugin — **[VERIFY IN EDITOR]**
1. In Unreal: **Edit → Plugins**.
2. Search for terms such as `MCP`, `Model Context Protocol`, `AI`, `LLM`.
3. Enable the **official** Unreal MCP plugin if present. **Do not substitute an unofficial
   plugin** without explicit approval.
4. Restart Unreal when prompted.
5. Look for plugin settings under Project Settings or Editor Settings.

If not visible: confirm the version is truly 5.8, restart the Epic launcher and editor,
check whether the plugin is marked **Experimental**, and check Epic's release
notes/documentation. **Do not invent a plugin location** — verify the real one.

### A4. Connect Claude Code
- Launch Claude Code from the **project root**, not inside engine folders.
- Configure the MCP connection in the correct location for the active client
  — **[VERIFY IN EDITOR]** the exact config path/flow against current docs.
- Confirm Claude can actually see MCP tools before trusting them.

### A5. Reversible MCP smoke test
Ask Claude (only after the level is saved and git is clean):
1. Read the open project state.
2. **List the current level actors.**
3. **Place one simple actor named `MCP_Test_Cube`** (if supported).
4. Confirm it appears in the editor.
5. **Delete `MCP_Test_Cube`** after confirming.
6. Log the result (and the *actual* MCP tool names observed) in `Docs/MCP_NOTES.md`.

### A6. Verification checklist
- [ ] UE 5.8 opens.
- [ ] VS2022 C++ workloads installed.
- [ ] Git / Node / Python present as required.
- [ ] Third Person Blueprint project created and named.
- [ ] MCP plugin enabled (name/location recorded) **[VERIFY IN EDITOR]**.
- [ ] Claude Code launched from project root.
- [ ] Claude can see MCP tools (real tool names recorded in `MCP_NOTES.md`).
- [ ] Smoke test passed: `MCP_Test_Cube` placed **and** deleted cleanly.
- [ ] No leftover test assets in the level.

---

## 4. Phase B — Project Hygiene

Unreal projects get messy fast. Keep everything for the prototype under one game folder.

### B1. Content folder structure
Create under `Content/<GameName>/` (example: `Content/GnarlyNutmeg/`):

```text
Content/<GameName>/
  Blueprints/
    Characters/   Ball/   Goals/   Arena/   Gameplay/   UI/
  Maps/
  Materials/
  Meshes/
  Audio/
  VFX/
  Data/
  Input/
  Prototypes/
```

### B2. Naming conventions (Unreal-standard)
`BP_` Blueprints/Characters · `WBP_` Widgets · `M_` Materials · `MI_` Material instances ·
`IA_` Input actions · `IMC_` Input mapping contexts · `LVL_` Levels · `GM_` Game modes ·
`PC_` Player controllers · `DA_` Data assets.

Good: `BP_SoccerBall`, `BP_GoalTrigger`, `WBP_GN_HUD`, `M_Turf_Prototype`, `LVL_TestArena`.
Bad: `NewBlueprint3`, `test2_final`, `copy_of_goal_REALFINAL`.

### B3. Docs folder (outside Content)
```text
Docs/
  DEVLOG.md          # dated: task, files/assets changed, what worked, what broke, next step
  BUILD_NOTES.md     # environment, versions, setup decisions
  MCP_NOTES.md       # real MCP tool names, what works/doesn't, smoke-test results
  BUGS.md            # known issues + repro
  NEXT_STEPS.md      # ordered backlog of smallest-next tasks (the loop pulls from here)
  MARKETING_CLIPS.md # clip ideas (added near the end)
```

### B4. CLAUDE.md as encoded guardrails
Put a `CLAUDE.md` at the project root encoding the guardrails from Section 10 so every
future Claude session inherits them automatically: the DO-NOT-overbuild list, the
ask-before-destructive list, naming conventions, the build loop, and the MCP rules.

### B5. Git
```bash
git init
git add .
git commit -m "Initial <GameName> Unreal + MCP prototype setup"
```
Commit at each milestone: project created · MCP connected · movement working · core object
physics · scoring/win detection · UI · first playable slice. (This document **does not**
run git for you — these are the commands the human or session should run when asked.)

---

## 5. The Core Build Loop (repeat per feature)

This is the heartbeat. Run it once per smallest task. **One task at a time, approved before
implementation.**

1. **Pick the next smallest task** from `Docs/NEXT_STEPS.md`.
2. **Confirm preconditions:** `git status` is clean (or changes intentionally staged) **and**
   the current level is saved. Never start a change on a dirty/unsaved state.
3. **Claude plans the smallest reversible change** — what asset/actor, what MCP action vs
   editor action, and the rollback path. No implementation yet.
4. **Chris approves** that single task. (If not approved, re-plan smaller.)
5. **Implement:** Blueprint work in the editor (human) and/or one small MCP action
   (place actor, set transform, create material instance, edit a node, etc.).
6. **Test in PIE:** press Play, verify the one expected behavior.
7. **Save** the level and any changed assets in the editor.
8. **Commit** (when asked): `git add . && git commit -m "<task>"`.
9. **Update `DEVLOG.md`:** date, task, files/assets changed, what worked, what broke, next
   best step. If something broke, also log it in `BUGS.md`.

Then return to step 1. If a step fails, fix or roll back before advancing — never stack an
unverified change on top of another.

---

## 6. How to Drive MCP Well — and What It Actually Does (verified UE 5.8.0)

> ⭐ **Hard-won reality (verified live, June 2026).** UE 5.8's official `ModelContextProtocol`
> plugin is a **streamable-HTTP MCP server** (`http://127.0.0.1:8000/mcp` by default). But its
> capabilities are **NOT** what the early kit assumed. Read this before planning any MCP work.

### How the capability model really works
- The server exposes tools via **"toolsets"** (`UToolsetDefinition` classes registered in the
  **ToolsetRegistry**). With tool-search on (default), `tools/list` returns 3 meta-tools —
  `list_toolsets`, `describe_toolset`, `call_tool` — and the model discovers the rest on demand.
- **Out of the box only `AgentSkillToolset` is registered** (skills CRUD — not editor ops).
- The real capability toolsets ship as **separate plugins** under
  `Engine/Plugins/Experimental/Toolsets/`, **disabled by default**. Enable them (individually, or
  via the **`AllToolsets`** aggregator) and restart the editor; they then appear over MCP.
  Available: `EditorToolset`, `PhysicsToolsets`, `NiagaraToolsets`, `UMGToolSet`, `GASToolsets`,
  `GameplayTagsToolset`, `StateTreeToolset`, `SemanticSearchToolset`, `PCGToolset`, `MVVMToolset`,
  `GameFeaturesToolset`, `DataRegistryToolset`, and more.
- **Server doesn't auto-start** unless `bAutoStartServer` is on; else run console
  `ModelContextProtocol.StartServer`.

### What MCP CAN do (e.g. `EditorToolset`)
- Inspect/select/focus actors (`GetVisibleActors`, `GetSelectedActors`, `SelectActors`, `FocusOnActors`)
- Get/set the camera (`GetCameraTransform`, `SetCameraTransform`); screen↔world coords
- **Run Play-in-Editor** (`StartPIE` / `StopPIE`)
- **Capture screenshots** (`CaptureViewport`, `CaptureEditorImage`, `CaptureAssetImage`) — great for clips
- Navigate the Content Browser, open asset editors, list open/selected assets, search CVars
- Domain config queries via Physics / Niagara / UMG / GameplayTags / GAS toolsets

### What MCP CAN do for world-building (corrected June 2026)
- The "no spawn / no create" claim once stated here was a **mistake** — it only inspected the C++
  `EditorToolset`. With `AllToolsets` on, the server also registers the Python **`editor_toolset.*`**
  family, which **spawns actors and creates assets**:
  - **`SceneTools`** — spawn (`add_to_scene_from_class` / `add_to_scene_from_asset`), `remove_from_scene`,
    `load_level`, `find_actors`, level instances, merge, world trace, outliner folders.
  - **`BlueprintTools`**, **`MaterialTools`** / **`MaterialInstanceTools`**, **`StaticMeshTools`**,
    **`PrimitiveTools`**, **`ObjectTools`** (get/set any UObject property), data tables, textures, etc.
- **Verified live (2026-06-18):** actor spawn→delete round-trip via `SceneTools` passed end-to-end.
  Asset-creation tools are exposed but not yet exercised. **Lesson:** enumerate the *full* live
  `list_toolsets` (including the Python `editor_toolset.*` family) before concluding a capability is absent.

### The MCP-first workflow in practice (updated June 2026)
- **MCP `editor_toolset.*`**: create the level, spawn arena/ball/goal actors, create Blueprint &
  material assets, set components/properties — directly, no human-run script needed.
- **MCP `EditorToolset`**: inspect the result, drive the camera, run PIE, capture screenshots, config.
- **Unreal Python (fallback)**: only for operations MCP lacks, or where a one-liner is simpler.
- **Manual editor + Claude guidance**: Blueprint *graph* logic and anything needing feel (physics
  tuning, camera, animation).

### Always
- Clean git + saved level before any mutation (Python or MCP). Keep actions small and reversible.
- **Never** (without explicit approval): mass-delete assets, convert to C++, import huge packs,
  edit engine files/plugins, or package builds.

> Re-verify per engine build — this is an Experimental plugin and the toolset surface may change.

---

## 7. Using Parallel Claude Agents

You can **fan out independent NON-editor work across multiple Claude agents**, but you must
**serialize all actual editor/MCP mutations through ONE session** to avoid asset desync and
conflicts. Two agents touching the same level or Blueprint will corrupt or clobber each
other's binary state.

### Safe to parallelize (text-only, no editor mutation)
- Documentation (DEVLOG/BUILD_NOTES/MCP_NOTES scaffolding)
- Planning and task breakdowns
- Marketing/clip copy and hype plans
- Research (engine features, plugin behavior, physics tuning references)
- Level-design specs and asset-naming plans

### Must stay serial (one session only)
- Any MCP action that mutates the project (place/transform/create/edit/delete).
- Any save of a level or asset.
- Anything that writes `.uasset`/`.umap`/binary state.

### Concrete mapping to this very project (4 agents)
1. **Scaffold agent** — create the `Docs/` and `Content/<GameName>/` structure, seed files.
2. **Docs agent** — write `DEVLOG.md` / `BUILD_NOTES.md` starter content.
3. **CLAUDE.md agent** — encode the guardrails into root `CLAUDE.md`.
4. **Method agent** — write this `METHOD_unreal_mcp_game_dev.md`.

All four produce **text only**, so they can run at once. The moment work moves to placing
actors or editing Blueprints in the live editor, collapse back to a **single serialized
MCP session**.

---

## 8. Generic Vertical-Slice Recipe (the reusable phase ladder)

Build a vertical slice by climbing this ladder one rung at a time. Each rung is its own pass
through the Section 5 loop. This ladder generalizes to most small action/arcade games.

| # | Rung | Generic goal | *Gnarly Nutmeg* mapping |
|---|------|--------------|--------------------------|
| 1 | **Arena** | A small bounded play space + lighting + player start | `LVL_TestArena`: turf, boundary walls, one goal, ball spawn, simple lighting |
| 2 | **Player** | A controllable pawn with tuned movement | Third Person char as placeholder; tune speed, add sprint + reset input |
| 3 | **Core object / physics** | The central physics object that defines the game | `BP_SoccerBall`: sphere mesh, simulate physics, tuned mass/damping/restitution/friction |
| 4 | **Core interaction** | The smallest fun interaction with that object | Dribble nudge on contact + charge-and-shoot impulse |
| 5 | **Win / score detection** | Detect the success condition and score it | `BP_GoalTrigger` overlap → increment score → reset ball after delay |
| 6 | **Reset loop** | Reliable replay without restarting the editor | Ball reset to spawn + out-of-bounds reset + `R` to reset |
| 7 | **Signature mechanic** | The one move that makes it memorable (fake-but-fun first) | Nutmeg: `BP_DefenderDummy` + nutmeg input → forward ball impulse + player burst + style points |
| 8 | **UI** | Minimal HUD for the core feedback | `WBP_GN_HUD`: score, style, shot charge, "GOAL!"/"GNARLY!" popups |
| 9 | **Juice / polish** | Just enough feel for a clip | Camera shake + brief slow-mo on goal, better turf material, crowd ambience |
| 10 | **Capture-ready** | Clean start, obvious scoring, recordable | "Press R to Reset" text, clean composition, record a 15–30s clip |

**Generalization:** for a stacking puzzle the core object is a block and win-detection is a
height/line check; for a kart game the core object is the vehicle and win-detection is a
checkpoint/lap. The rungs stay the same — only the nouns change. Always do fake-but-fun
versions of the signature mechanic first; realism is a later pass.

---

## 9. Definition of Done + Clip-Readiness Test

The slice is **done** when Chris can open the project, press Play, and **within 30 seconds**:
move · interact with the core object · trigger the signature mechanic · hit the win
condition · see clear feedback · and reset to do it again — repeatedly, without restarting
the editor.

**Clip-readiness test:** can Chris record a satisfying **15–30 second clip** where a viewer
understands what the game is, that the player is in control, what the goal/objective is,
that a signature move happened, and that succeeding *felt good*? For *Gnarly Nutmeg*: the
clip should make someone say *"That looks fun — what is that game?"* If yes, it's
clip-ready. Save 10 clip ideas to `Docs/MARKETING_CLIPS.md`.

---

## 10. Guardrails & Anti-Overbuild

Encode these in `CLAUDE.md` so every session inherits them.

### DO-NOT (scope) list — until the single-player fun loop is proven
No multiplayer · monetization · accounts · leaderboards · cosmetics store · season pass ·
complex inventory · analytics SDK · online services · Steamworks · mobile builds · Gameplay
Ability System · complex AI/behavior trees · replication.

### Ask-before-destructive list — Claude must ask first
Deleting assets · overwriting major Blueprints · changing the engine version · converting
the project to C++ · installing third-party plugins · importing large Marketplace/Fab packs
· changing packaging settings · renaming the whole project.

### "Pause, return to MVP" redirect snippet (copy-paste when Claude overbuilds)
```text
Pause. Return to the MVP. Only implement the next smallest task needed to make the
prototype playable. Do not add multiplayer, stores, accounts, cosmetics, or complex
architecture.
```

### Branding guardrail (project-specific example — adapt per game)
For *Gnarly Nutmeg*, avoid protected tournament branding (e.g. FIFA, World Cup, official
logos/crests/kits, real player likenesses, real stadium names). Use safe wording like
"arcade soccer," "street soccer," "tournament-inspired arcade mode."

---

## 11. Troubleshooting Quick-Reference

| Symptom | First checks |
|---------|--------------|
| **MCP plugin not visible** | Confirm UE is truly 5.8; restart Epic launcher + editor; search Plugins for `MCP`/`Model Context Protocol`/`AI`/`Experimental`; enable Show Plugin/Engine Content; check Epic release notes. **[VERIFY IN EDITOR]** |
| **Claude can't see MCP tools** | Launch Claude Code from the correct project root; confirm MCP config is in the right location for the active client; restart Claude Code and the editor; verify the local server/plugin is running; check logs. |
| **Ball / core object won't move** | Simulate Physics enabled; collision enabled; not locked; mass/damping not extreme; impulse applied to the correct component; object not permanently sleeping; hit/overlap events configured. |
| **Goal / trigger won't fire** | Trigger volume collision settings; Generate Overlap Events enabled; object's collision profile overlaps the trigger; Blueprint checks the correct class; volume actually positioned inside the goal. |
| **Gameplay broken on open** | Open the correct level; check GameMode override, default pawn, input mapping context, player start; read PIE logs. |
| **Performance poor** | Disable raytracing; keep lighting simple; avoid large asset packs; lower editor scalability; use placeholder meshes; close other heavy apps. |
| **Signature mechanic feels bad** | Simplify to fake-but-satisfying first: forward impulse + player boost + VFX streak + text popup + sound + cooldown. Realism later. |
| **Need a rollback** | `git status` → `git diff` → `git restore <file>` → (only if changes are expendable and understood) `git reset --hard HEAD`. |

---

## 12. Reusing This Method for the Next Game

To fork this whole setup for a brand-new idea:

1. **Copy the structure** — duplicate `Docs/`, the `Content/<GameName>/` layout, `CLAUDE.md`,
   and this `METHOD_*.md` into the new project.
2. **Swap `<GameName>`** everywhere — folder names, project name `<NewGame>UE_MCP_Prototype`,
   naming prefixes' suffixes (e.g. `BP_<NG>_PlayerCharacter`).
3. **Rewrite the MVP** — define the new game's smallest-fun-thing, core object, win
   condition, and signature mechanic; rebuild `NEXT_STEPS.md` from the Section 8 ladder.
4. **Keep the guardrails and the loop unchanged** — the DO-NOT list, ask-before-destructive
   list, the Section 5 build loop, the MCP-driving rules, and the parallel-agent serialization
   rule carry over as-is.
5. **Re-verify MCP** — re-run the Section 3 smoke test (`MCP_Test_Cube` place + delete) and
   re-record the real MCP tool names in the new `MCP_NOTES.md`, since the experimental plugin
   may have changed. **[VERIFY IN EDITOR]**

The genre changes; the method doesn't.

---

*Reference kit (do not modify): `gnarly-nutmeg-unreal-mcp-claude-kit/` — see 02 (MCP setup),
03 (guardrails), 06 (task list), 07 (structure), 08 (architecture), 12 (acceptance), 13
(troubleshooting).*
