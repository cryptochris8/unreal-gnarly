# NEXT_STEPS — Approve-one-at-a-time backlog

Ordered backlog mirroring the kit's rebuild order and MVP phases (Phase 0 → Phase 9).
Work **one step at a time** and get Chris's approval before moving on. Check items off as done.

> **Current state:** UE 5.8.0 installed, `GnarlyNutmegUE_MCP1` open, **Unreal MCP plugin
> enabled** (`http://127.0.0.1:8000/mcp`). Remaining Phase 0 gate: start the MCP server,
> then reconnect Claude Code so it sees the Unreal MCP tools.

## Phase 0 — Project initialization
- [x] Install Unreal Engine 5.8 (resolved `II-E1003` VC++ runtime issue — see `Docs/BUILD_NOTES.md`).
- [x] Create UE 5.8 **Third Person Blueprint** project `GnarlyNutmegUE_MCP1` (Starter Content on, Raytracing off).
- [x] Git repository initialized at repo root `C:\Users\chris\Unreal-Gnarly`.
- [x] Scaffold reconciled: docs/CLAUDE.md/kit at repo root; project nested in `GnarlyNutmegUE_MCP1/`.
- [x] Enable the official Unreal MCP plugin (Epic `ModelContextProtocol`). Endpoint `http://127.0.0.1:8000/mcp`. MCP server verified live (initialize + tools/list OK).
- [x] **Decisions made (2026-06-18):** enable **AllToolsets** (full experimental suite); build via **Hybrid Python + MCP**. `AllToolsets` added to `.uproject`.
- [ ] 👉 **NEXT (Chris, in editor):** **Restart the editor** so `AllToolsets` loads. Then ensure the MCP server is running (tick *Auto Start Server* in Editor Prefs → Model Context Protocol, or re-run `ModelContextProtocol.StartServer`). Optional: confirm by checking `list_toolsets` now shows EditorToolset/PhysicsToolsets/etc.
- [ ] **Restart Claude Code** in this folder so it loads `.mcp.json` and sees the `unreal` MCP tools.
- [ ] Run the **revised read-only smoke test** (EditorToolset: GetVisibleActors → camera get/set → CaptureViewport → Start/Stop PIE — see `Docs/MCP_NOTES.md`).
- [ ] Enable **Python Editor Script Plugin** (for the hybrid world-building path) if not already on.
- [ ] Create folder structure under `GnarlyNutmegUE_MCP1/Content/GnarlyNutmeg` (via Python / editor).

## Phase 1 — Arena
- [ ] Create level `LVL_TestArena`.
- [ ] Add flat turf field, boundary walls, one goal.
- [ ] Add player start + ball spawn point.
- [ ] Add simple lighting, sky/background, camera-friendly composition.

## Phase 2 — Player
- [ ] Use Third Person character as placeholder; tune movement speed.
- [ ] Add sprint; add basic soccer-facing camera feel; add reset input.

## Phase 3 — Ball
- [ ] Create `BP_SoccerBall` with sphere mesh; enable physics.
- [ ] Tune mass, damping, restitution, friction.
- [ ] Add ball reset + out-of-bounds reset.

## Phase 4 — Dribble and shoot
- [ ] Dribble nudge on player-ball contact.
- [ ] Add shoot input + charge shot variable.
- [ ] Apply impulse in camera/player direction; add kick sound placeholder + temporary debug line.

## Phase 5 — Goal scoring
- [ ] Create goal collision volume; detect ball crossing goal line.
- [ ] Increment score; trigger crowd sound + goal VFX placeholder; reset ball after delay.

## Phase 6 — Nutmeg move (fake-fun first)
- [ ] Add defender dummy/cone actor + nutmeg input.
- [ ] If ball + defender in range, apply forward ball impulse + slight player boost.
- [ ] Add style points, visual streak/popup, cooldown.

## Phase 7 — UI
- [ ] Create `WBP_HUD`: show score, style bonus, shot charge.
- [ ] Add "GNARLY!" pop-up on nutmeg and "GOAL!" pop-up on score.

## Phase 8 — Polish pass
- [ ] Camera shake + brief slow-mo on goal.
- [ ] Better turf material, goal net placeholder, crowd ambience, stadium lights, title screen placeholder.

## Phase 9 — Capture-ready version
- [ ] Clean level start; "Press R to Reset" text; make scoring obvious.
- [ ] Record a 15-30 second clip.
- [ ] Save clip ideas to `Docs/MARKETING_CLIPS.md`.

---

**Definition of done:** Chris opens the project, presses Play, and within 30 seconds can
move → dribble → nutmeg → shoot → score → see feedback → record a short clip.
