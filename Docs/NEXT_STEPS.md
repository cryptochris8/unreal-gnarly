# NEXT_STEPS — Approve-one-at-a-time backlog

Ordered backlog mirroring the kit's rebuild order and MVP phases (Phase 0 → Phase 9).
Work **one step at a time** and get Chris's approval before moving on. Check items off as done.

> **Current state:** UE 5.8.0 installed, `GnarlyNutmegUE_MCP1` open, **Unreal MCP plugin enabled
> and connected** (`http://127.0.0.1:8000/mcp`). AllToolsets verified live (~50 toolsets); actor
> spawn→delete round-trip proven (2026-06-18). Phase 0 essentially complete — ready for Phase 1.

## Phase 0 — Project initialization
- [x] Install Unreal Engine 5.8 (resolved `II-E1003` VC++ runtime issue — see `Docs/BUILD_NOTES.md`).
- [x] Create UE 5.8 **Third Person Blueprint** project `GnarlyNutmegUE_MCP1` (Starter Content on, Raytracing off).
- [x] Git repository initialized at repo root `C:\Users\chris\Unreal-Gnarly`.
- [x] Scaffold reconciled: docs/CLAUDE.md/kit at repo root; project nested in `GnarlyNutmegUE_MCP1/`.
- [x] Enable the official Unreal MCP plugin (Epic `ModelContextProtocol`). Endpoint `http://127.0.0.1:8000/mcp`. MCP server verified live (initialize + tools/list OK).
- [x] **Decisions (2026-06-18):** enable **AllToolsets** (full experimental suite). Workflow updated to **MCP-first world-building** (Python as fallback) after verifying MCP can spawn/create — supersedes the earlier "Hybrid because MCP can't build the world" premise. `AllToolsets` added to `.uproject`.
- [x] Editor restarted with `AllToolsets` loaded; MCP server running. `list_toolsets` confirmed live (~50 toolsets: EditorToolset, editor_toolset.*, Physics, Niagara, UMG, GAS, Sequencer, …).
- [x] Claude Code restarted / connected — `unreal` MCP tools visible and responding.
- [x] **Smoke test PASSED** — actor spawn→delete round-trip via `SceneTools` (see `Docs/MCP_NOTES.md` results log). MCP world-building loop proven.
- [ ] (Optional) Enable **Python Editor Script Plugin** — only needed for the Python *fallback* path.
- [x] Create folder structure under `GnarlyNutmegUE_MCP1/Content/GnarlyNutmeg` (14 folders via MCP `AssetTools.create_folder`, 2026-06-18).

## Phase 1 — Arena
- [x] Create level `LVL_TestArena` (duplicated from `Lvl_ThirdPerson` via MCP → `/Game/GnarlyNutmeg/Maps/`; World Partition; lit + playable).
- [x] Add flat turf field, boundary walls, one goal *(greybox via MCP: `GN_TurfField`, `GN_Wall_*`×4, `GN_Goal_*` posts+crossbar; cleared 54 template platforms)*.
- [ ] 👉 Add ball spawn point + basic greybox materials (green turf / distinct walls+goal) so it reads as a pitch. *(PlayerStart inherited from base level.)*
- [x] Add simple lighting, sky/background, camera-friendly composition. *(Inherited: DirectionalLight/SkyLight/SkyAtmosphere/fog/cloud/PPV.)*

## Phase 2 — Player
- [ ] Use Third Person character as placeholder; tune movement speed.
- [ ] Add sprint; add basic soccer-facing camera feel; add reset input.

## Phase 3 — Ball
- [x] Create `BP_SoccerBall` with sphere mesh + physics *(parented to StaticMeshActor; instance `GN_Ball` placed at center; placeholder removed)*.
- [x] Tune mass, damping *(start values: 2 kg, linear/angular damping 0.5; restitution/friction via physics material later)*.
- [x] Add ball reset + out-of-bounds reset *(MCP graph DSL: `SpawnLocation` var + BeginPlay capture + `ResetBall` fn (teleport + zero velocity) + Tick Z<-300 safety net; compiles clean. Reusable `ResetBall` API for Phase 5.)*

## Phase 4 — Dribble and shoot
- [x] Controlled dribble *(`DribbleControl` on Tick — ball rides ~0.8 m ahead, keeps pace at run speed via velocity feedforward; playtested + tuned)*.
- [ ] 👉 Shoot input + **charge** — press-to-shoot + **near-ball gate** WORK & playtested (LMB → `ShootBall`, ~12 m/s forward, only within ~3 m). TODO: hold-to-charge power.
- [x] Apply impulse in player direction *(`AddImpulse`, bVelChange; kick SFX deferred — no audio assets)*.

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
