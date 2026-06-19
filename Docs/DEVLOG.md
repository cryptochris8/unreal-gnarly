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

### 2026-06-19 (Penalty C) — Realistic projectile shot + live trajectory guide

- **Realistic shot:** `ShootBall` launches along the 3D aim (control rotation) × charge power, so aim-angle =
  height, charge = speed, gravity = a real parabola (power + arc coupled). Added a **+18° launch loft bias**
  so you aim *at* the goal, not the sky (pure look-direction needed steep sky-aim for an 11 m goal). Base lift 120.
- **Power tuned down** to ~1800–3200 (was 3000–5000, then 2200–3800) after "too strong / launches over the bar".
- **`DrawAimArc`** (live trajectory guide): while charging in penalty mode, draws the predicted parabola as
  yellow `Rendering|Debug|DrawDebugLine` segments from the ball, using the **same launch math** as the shot so
  it's truthful. Bends with aim, grows with charge. Driven from `DribbleControl`'s penalty branch (no EventGraph
  rewiring; gated on `bIsCharging`) → new `DrawAimArc` fn.
- **Playtested:** arc appears / bends with aim / grows with charge — confirmed great. Loft bias added to fix
  the sky-aiming ergonomics (pending feel confirm).
- **Notes:** guide is a pure parabola (ignores the ball's linear damping), so the real shot lands slightly
  shorter/lower — errs safe. `int × float` works in the DSL draw loop. `PredictProjectilePath` exists but its
  structs are clunky; manual kinematics was simpler. Loft bias (18°) + base lift (120) + power range are the tuning knobs.
- **Next:** confirm loft feel; then keeper v1 / result + streak HUD.

### 2026-06-19 (Penalty B) — Aim via look direction

- `ShootBall` now fires along the **control-rotation yaw** (where the camera/mouse points), not the fixed
  actor forward. Aim **L/C/R with the mouse**; the standing character doesn't rotate. Kept the +400 lift.
- DSL: `aimYaw = .yaw (Pawn|GetControlRotation :self (Pawn|GetController))` → `MakeRotator(0,yaw,0)` →
  `Math|Vector|GetForwardVector` → impulse `(aimFwd.x*power, aimFwd.y*power, 400)`.
- **Gotcha:** `GetControlRotation` resolves to the **Controller** overload → pass the controller via
  `Pawn|GetController` as the target, not self (self=pawn fails to compile).
- **Playtested: perfect** — shot goes exactly where the player looks, left through right.
- Horizontal-only for now (no high/low aim, no reticle). **Next:** keeper v1.

### 2026-06-18 (Ball fix) — Penalty ball scale restored to 0.36

- Repositioning the ball with a partial `set_actor_transform` reset its scale to 1.0 (~100 cm, looked huge).
  Restored to 0.36 (~36 cm). Always pass the full transform (location+rotation+scale).

### 2026-06-18 (PIVOT) — Penalty Challenge: scene + manager + dribble gate (Increment A)

- **Pivot decided (Chris):** build **Gnarly Nutmeg: Penalty Challenge** first (penalty/trick-shot loop),
  reusing ball physics + charge-shot; full arcade match deferred; defender preserved for a later Nutmeg Shot
  Challenge. Studied `gnarly-nutmeg-penalty-pivot-claude-kit/`; created `Docs/PENALTY_PIVOT_NOTES.md` (tracker).
- **Checkpoint** committed before pivot (`c64dcb0`).
- **`LVL_PenaltyChallenge`** (dup of LVL_TestArena, original preserved): ball → penalty spot (1350,0),
  PlayerStart → 200 cm behind facing the goal, defender instance removed.
- **Dribble gate:** `BP_GN_PlayerCharacter.bPenaltyMode` (default false) → `DribbleControl` early-outs so the
  penalty ball stays on the spot. New `EnablePenaltyMode()` fn.
- **`BP_PenaltyGameManager`** (new, `Blueprints/Gameplay`): BeginPlay enables penalty mode on the player;
  Tick auto-resets the ball when it settles (>1 s slow + >80 cm off spot). Placed in the level (`SettleTimer` var).
- **Reuse confirmed:** `ShootBall` gate = 300 cm (player is 200 cm from the ball → in range); goal detection +
  `ScoreGoal` + HUD all carry over. Charge → strike → goal → score → reset is a playable loop.
- **PIE smoke test:** compiles clean, runs with no runtime errors; scene verified (ball@1350 / player@1150 / goal@2450).
- **v1 limits:** no L/R aim yet (straight shots — standing char doesn't rotate), no keeper, no result/streak UI.
- **MCP notes:** level dup + actor reposition/remove via `SceneTools`/`ActorTools`; `CaptureViewport` needs ALL
  optional params supplied explicitly and returns inline base64 (decode to a PNG file to view).
- **Next:** Chris playtests shot FEEL (kit's #1 priority). Then Increment B = aim · C = keeper v1 · D = result/streak HUD.

### 2026-06-18 (M2) — Defender tackle/steal + player stun

- **Defender (`BP_DefenderAI`):** new var `NextTackleTime`; new `TryTackle()` fn wired into `EventTick`
  after the chase. Logic: if off-cooldown AND defender ≤200 cm of the ball AND the player is also ≤200 cm
  of the ball (i.e. dribbling it) → poke the ball **~1100 cm/s opposite the player's facing + 350 up**,
  call the player's `Stun(1.5)`, set a **2 s cooldown**, print "TACKLE!". Cross-object call =
  `Class|BPGNPlayerCharacter|Stun` (`:self` = player ref from `GetAllActorsOfClass`).
- **Player (`BP_GN_PlayerCharacter`):** new vars `bIsStunned` + `StunUntil`; new `Stun(Duration)` fn
  (set flag + `StunUntil = now + Duration`). `DribbleControl` now wrapped in `if (not stunned)` so a
  knocked-away ball isn't re-claimed during the stun. `StaminaTick` freezes `MaxWalkSpeed = 0` while
  stunned and restores (sprint?750:500) + clears the flag when `StunUntil` elapses.
- **PIE smoke test ✅:** "TACKLE!" fires on a ~2 s cadence (cooldown holds), **zero runtime errors**, the
  cross-object Stun call is clean. (Player spawns near the center ball, so the chasing defender reaches it
  and tackles the stationary player repeatedly — good automated proof. Real *feel* playtest is Chris's.)
- **MCP/DSL gotchas learned (important):** `read_graph_dsl` output is **lossy for write-back** — it emits
  `Utilities|Array|ForEachLoop` *as an expression* (a control-flow node → "unreachable code after branch"
  on write) and `(bind v <literal>)` (can't bind a var to a bare literal). Fix = rewrite those bodies
  cleanly (inline literals; compute per-element in the loop). Bool var accessors: the **writer** wants the
  canonical b-stripped `Variables|Default|GetIsX`/`SetIsX`, NOT the reader's `|GetbIsX`. `AddMovementInput`
  needs **keyword args** (`:WorldDirection`/`:ScaleValue`) or the vector binds into the `self` pin.
- **"TACKLE!" is a debug print** (useful feedback for now) — replace with proper juice in M4.
- **Next:** tune tackle feel with Chris (range / knock strength / stun length; maybe gate on facing); then
  expand to the 6-role AI table + difficulty tiers; pass. *(Player-side tackle deferred — only matters once
  the defender can carry the ball.)*

### 2026-06-18 (M2) — Defender tinted red (MI_DefenderRed)

- `MI_DefenderRed` (MaterialInstanceConstant from `M_FlatCol`, Base Color red) assigned to `BP_DefenderAI`'s
  `CharacterMesh0` override material 0 → defender visually distinct from the player.
- Caveat: if `M_FlatCol` lacks "used with skeletal mesh", the defender may show the default material (still
  distinct) — confirm in PIE; swap to a mannequin-based red MI if needed.
- Confirmed AI behavior good: chases the ball; when you dribble, it pressures you (the ball's at your feet).
- **Next:** real tackle/steal + difficulty tiers + expand to a lineup + pass.

### 2026-06-18 (M2) — Defender AI (chase)

- `BP_DefenderAI` (child of `BP_ThirdPersonCharacter` → inherits mannequin + movement): `autoPossessAI =
  PlacedInWorldOrSpawned` (AIController drives it). `EventTick` finds the ball (`GetAllActorsOfClass`) and
  `AddMovementInput` toward it (horizontal dir). Chases at default 500 (player sprints 750 to beat it).
- Placed `GN_Defender` at (1300, 0) between midfield and the +X goal. "Tackle" for now = physics bump
  (knocks the ball loose). Compiled + saved.
- **Caveat:** looks identical to the player (same mannequin) — will tint it. **Next:** visual distinction +
  proper tackle/steal + difficulty tiers + pass.

### 2026-06-18 (M1 DONE) — Match clock (HUD-derived)

- HUD: added a **TIME** countdown = `floor(clamp(180 − GetGameTimeinSeconds, 0))`, drawn top-center.
  Derived from game time — **no GameMode ticking/timer needed** (elegant: clock = duration − world time).
  End-of-match behavior (whistle, freeze) deferred to presentation.
- **M1 match loop complete (solo):** movement + sprint + stamina, controlled dribble, hold-charge shot,
  goal scoring, HUD (clock + charge meter + stamina bar + live score). All via MCP.
- **Pass moved to M2** (needs AI teammates to target). **Next: M2 — defender AI (chase + tackle) + difficulty.**

### 2026-06-18 (M1) — Stamina (drain/regen/gassed) + HUD bar

- `BP_GN_PlayerCharacter`: `Stamina` (float, default 100 via CDO) + `bIsSprinting`. `StaminaTick`
  (chained Tick → DribbleControl → StaminaTick): drains 25/s while sprinting, regens 15/s otherwise,
  clamps 0–100; at 0 forces walk (gassed) + clears the flag. `StartSprint` now gated on Stamina > 5.
  Removed the redundant `GetStamina` fn (HUD reads the var accessor `Class|BPGNPlayerCharacter|GetStamina`).
- HUD: yellow **stamina bar** (width = Stamina×4) under the charge meter. Compiled.
- **Next:** pass.

### 2026-06-18 (M1) — Sprint (Left Shift)

- `BP_GN_PlayerCharacter`: `StartSprint` (`SetMaxWalkSpeed` 750 via `GetCharacterMovement`) / `StopSprint`
  (500), wired to a `Input|KeyboardEvents|LeftShift` legacy event (Pressed→Start, Released→Stop) via the
  low-level node API. Walk 500 / sprint 750 (1.5×, the proven games' ratio). Compiled.
- **Next:** stamina (drain/regen + gassed slowdown + HUD stamina bar).

### 2026-06-18 (M1) — On-screen score (GameMode + HUD) — playtested ✅

- **GameMode** (`BP_ThirdPersonGameMode`): `Score` (int) + `ScoreGoal()` (Score++).
- **Ball** goal branch now: `ResetBall` + `GetGameMode` → cast `BP_ThirdPersonGameMode` → `ScoreGoal`
  (replaced the debug "GOAL!" print). Reset first because a cast terminates the exec flow.
- **HUD** (`BP_GN_HUD`) `DrawHUD`: added a `GOALS` label + the count via `GetGameMode` → cast → `GetScore`
  → `Utilities|String|ToString(Integer)` → `DrawText`. **Playtested — counter increments on goals.**
- **Visible M1 HUD done** (charge meter + live score). Cross-object reads work via `Class|<BP>|...` accessors.
- **Remaining M1:** sprint/stamina, pass, match clock.

### 2026-06-18 (M1) — Charge meter HUD (Canvas AHUD) — playtested ✅

- **`BP_GN_HUD`** (Canvas `AHUD`): `EventReceiveDrawHUD` → `GetPlayerPawn` → cast `BP_GN_PlayerCharacter` →
  `GetChargeFraction` → `DrawRect` background + green fill (width = frac×400) top-left. Set as
  `BP_ThirdPersonGameMode.HUDClass` (engine auto-spawns it). **Playtested — bar fills on hold.**
- **Player:** `bIsCharging` bool; `GetChargeFraction()` = clamp((now−ChargeStartTime)/1.5, 0, 1) while charging
  else 0; `StartCharge` sets true, `ReleaseShot` false.
- **Why Canvas AHUD (not UMG):** avoids overriding the player's inherited `BeginPlay`/input. Cross-object
  HUD→player call works via `Class|BPGNPlayerCharacter|GetChargeFraction` (`:self` = casted pawn). Colors via
  `Math|Color|MakeColor`. **DSL gotcha:** bool var `bIsCharging` → node name `GetIsCharging` (UE strips the `b`).
- **Next:** on-screen score (GameMode `Score` + ball→`ScoreGoal` + HUD `DrawText`).

### 2026-06-18 (M1) — HUD widget scaffold started (charge meter pending)

- Started `WBP_GN_HUD` (UserWidget + RootCanvas, compiled + saved) for the charge meter / score HUD.
- **Architecture decision pending:** UMG widget (player-driven — but `BP_GN_PlayerCharacter` inherits
  `BeginPlay` from the Third Person char, which sets up movement/look input; overriding it to spawn the
  widget risks breaking controls unless parent is called) **vs a Canvas `AHUD`** (engine-spawned via game
  mode HUDClass, reads charge each frame, draws the bar — no BeginPlay override). **Lean Canvas HUD.**
- Charge mechanic works by feel; the meter is visual feedback, deferred to a focused HUD batch.
- **Remaining M1:** HUD (charge meter + on-screen score), sprint/stamina, pass, match clock.

### 2026-06-18 (M1) — Hold-to-charge shot

- `BP_GN_PlayerCharacter`: added `ChargeStartTime` + `ShotPower` (float) vars. **LMB Pressed → `StartCharge`**
  (record `GetGameTimeinSeconds`); **Released → `ReleaseShot`** (charge = clamp(held/1.5, 0, 1); ShotPower =
  3000 + 2000×charge; → `ShootBall`). `ShootBall` now reads `ShotPower`. Tap ≈ 3000, full 1.5 s hold ≈ 5000 cm/s.
- Input rewired via low-level node API (deleted old Pressed→ShootBall; wired Pressed→StartCharge, Released→ReleaseShot). Clamp done inline with `select` (no clean clamp node). Compiled clean.
- **Next:** HUD (move score to GameMode + `WBP_GN_HUD` score/charge meter) + sprint.

### 2026-06-18 (M1) — Goal scoring + real shot power

- **Goal scoring:** `BP_SoccerBall` Tick point-in-box at the +X goal (x>2455, |y|<580, z<580) → on-screen
  "GOAL!" + `ResetBall`. Closes the core loop (same point-in-box approach both prior games use). Playtested.
- **Shot power:** `ShootBall` impulse 1200 → **3000 cm/s + 400 up arc** (bVelChange) to match the proven
  ~6×-sprint feel. Playtested.
- **Next:** hold-to-charge shot (3000→5000 by hold time) + real HUD score (move scoring to GameMode) + sprint.

### 2026-06-18 (Pivot) — Researched the 2 prior games; switched to blueprint-driven full-core build

- **Task:** Chris asked whether the Hytopia + Roblox Gnarly Nutmeg projects could be a baseline — not just
  for physics, but to design the WHOLE game and build broadly off proven models.
- **What worked:**
  - Confirmed NO code carried over (fresh rebuild; no TS/Lua in this repo). Our physics had been heuristic.
  - Researched both projects with **2 parallel agents** → full physics/gameplay/AI extraction (cited, units).
  - Synthesized **`Docs/GAME_BLUEPRINT.md`**: the entire core game designed from both proven builds
    (movement, ball, dribble, shot, pass, tackle, header, nutmeg+skills, AI roles+difficulty, match clock,
    goals, set pieces/penalties, camera, HUD, stadium, commentary) — proven params → UE cm + build/defer tags.
  - **Validation:** our `DribbleControl` (feedforward + P-control) is the *exact* algorithm the shipped Roblox
    build uses. Biggest gap: our shot ≈1.5× sprint; proven games ≈6× → must raise.
- **Scope decision (Chris):** "Full core game, defer the live-service meta." Re-scoped `NEXT_STEPS.md` to
  4 playable milestones (M1 match loop → M2 AI → M3 nutmeg/skills/set-pieces → M4 presentation). Updated
  CLAUDE.md §2/§3/§4/§13. Deferred: leaderboards/cosmetics/tournaments/accounts/progression/online/audio-pipelines/etc.
- **Cadence change:** build in bigger batches; check in at milestone boundaries, not every tweak.
- **Next best step:** M1 — ball tune + dribble upgrade + sprint/stamina + hold-to-charge shot + pass +
  goal scoring + match clock + HUD.

### 2026-06-18 (Phase 4) — Controlled dribble (ball stays at the player's feet)

- **Task attempted:** Make the ball stay with the player when moving (controlled dribble). Before this,
  contact just knocked the ball away (emergent physics only).
- **Files/assets changed:** BP_GN_PlayerCharacter (new `DribbleControl` fn + EventTick → DribbleControl wire).
- **What worked (playtested + tuned with Chris):**
  - `DribbleControl` (DSL fn, runs every Tick): for each `BP_SoccerBall` within ~250 uu moving slower than
    the shot threshold, steer it toward a point ~80 uu ahead of the player. Uses **velocity feedforward**
    (ball inherits the player's velocity) + P-correction (gain 6); preserves the ball's vertical velocity;
    skips fast balls so a shot still flies free.
  - Wired EventTick → `CallFunction|DribbleControl` via the low-level node API (additive — LMB→ShootBall intact).
- **Tuning journey:** v1 (P-control only) felt great walking, but at run speed the player overtook the ball →
  physics collision flung it → it exceeded the speed gate → detached. Fix = **feedforward** (ball matches
  player velocity, never overtaken). Then pulled carry distance 150 → **80 uu** so it rides near the feet.
- **What broke (and fixed):** run-speed detach → fixed via feedforward. (`Transformation|GetVelocity` = player velocity.)
- **Next best step:** Phase 5 goal scoring (uses `ResetBall`); or hold-to-charge shot.

### 2026-06-18 (Phase 4) — Shoot works; input binding done via pure MCP

- **Task attempted:** Phase 4 shot (Chris chose low-level MCP input wiring over a Python snippet).
- **Files/assets changed:** new `IA_Shoot` (placeholder, unused); new `BP_GN_PlayerCharacter` (child of
  BP_ThirdPersonCharacter) with `ShootBall` fn + LMB input event; `BP_ThirdPersonGameMode.DefaultPawnClass`
  → BP_GN_PlayerCharacter (level's WorldSettings uses that GM).
- **What worked (PLAYTESTED by Chris — LMB kicks the ball forward):**
  - `ShootBall` fn (DSL): GetActorForwardVector × 1200 → GetAllActorsOfClass(BP_SoccerBall) → for each →
    GetComponentByClass + cast → AddImpulse(bVelChange) ≈ 12 m/s forward kick.
  - **Input bound via low-level MCP:** `create_node(Input|MouseEvents|LeftMouseButton)` +
    `create_node(CallFunction|ShootBall)` + `connect_pins(Pressed→execute)`. Verified via get_node_infos
    AND by playtest.
- **KEY FINDING (resolves the earlier "input wall"):** input binding IS achievable purely via MCP — just
  NOT via the graph DSL (its top-level is event/fn → AddEvent only; IMC mapping arrays don't round-trip
  through ObjectTools). Workaround: author logic as a DSL function, then place the input event + a
  CallFunction node and `connect_pins` them. → **The entire UE build pipeline, incl. input, is MCP-doable.**
- **Limitations:** fixed power; no charge yet; no kick SFX (no audio assets in project).
- **Proximity gate ADDED + playtested:** `ShootBall` now kicks only balls within ~300 uu (~3 m) horizontally
  (squared X/Y distance check); far clicks do nothing, ~2 m kicks. (`write_graph_dsl` confirmed to *replace*
  a function body, not append.)
- **Next best step:** hold-to-charge power; then Phase 5 goal scoring (uses `ResetBall`).

### 2026-06-18 (Phase 3 done) — BP_SoccerBall reset logic via MCP graph DSL

- **Task attempted:** Ball reset + out-of-bounds reset (Chris approved). Authored Blueprint graph logic
  via MCP `write_graph_dsl` — the first exercise of MCP logic authoring.
- **Files/assets changed:** BP_SoccerBall (added `SpawnLocation` var, `ResetBall` fn, EventBeginPlay, EventTick).
- **What worked (MCP-first):**
  - `add_struct_variable` SpawnLocation (FVector); `add_function_graph` ResetBall.
  - `ResetBall` fn: SetActorLocation(SpawnLocation, teleport) → GetComponentByClass(StaticMeshComponent) →
    CastToStaticMeshComponent → SetPhysicsLinearVelocity(0) + SetPhysicsAngularVelocityinDegrees(0).
  - `EventBeginPlay`: SetSpawnLocation = GetActorLocation. `EventTick`: if loc.z < -300 → ResetBall.
  - `compile_blueprint` clean; saved. **MCP Blueprint logic authoring proven** (last unverified capability).
- **DSL lessons:** capture a cast output with explicit `(bind v (Cast...) (:then..) (:CastFailed))`, not the
  auto `_as_*` name; angular pin is `NewAngVel` (not `NewAngVelInDegrees`); component target pin is `self`;
  function-call node id = `CallFunction|ResetBall`; discover ids/pins via `find_node_types`/`get_node_type_pins`.
- **What broke (and fixed):** 2 `write_graph_dsl` errors (cast-output var name; angular-vel pin name) — both
  fixed by reading the error and correcting. No other issues.
- **Limitation:** the Z<-300 out-of-bounds check is a safety net, not normally triggered (ball is wall-contained).
  `ResetBall` is now a clean reusable API for Phase 5 (goal → reset) and a Phase 2 reset input.
- **Next best step:** Phase 4 — dribble nudge + charge-and-release shot (player-side input + impulse).

### 2026-06-18 (Phase 3 cont.) — Promoted ball to BP_SoccerBall asset

- **Task attempted:** Promote the placeholder to a reusable `BP_SoccerBall` Blueprint (Chris chose
  BP_SoccerBall + reset logic). Reset logic NOT yet added — see next step.
- **Files/assets changed:** new `/Game/GnarlyNutmeg/Blueprints/Ball/BP_SoccerBall`; LVL_TestArena
  (placeholder `GN_SoccerBall` removed, `BP_SoccerBall` instance `GN_Ball` placed); OFPA actors updated.
- **What worked (MCP-first):**
  - `BlueprintTools.create` BP_SoccerBall parented to **StaticMeshActor** (workaround for no add-component
    tool — it inherits `StaticMeshComponent0`).
  - Configured the CDO component via `ObjectTools.set_properties`: `staticMesh=/Engine/BasicShapes/Sphere.Sphere`,
    Movable, PhysicsActor, bSimulatePhysics, 2 kg, damping 0.5. Verified by read-back.
  - `compile_blueprint` → placed `BP_SoccerBall` instance (`GN_Ball`, scale 0.36) at center; removed placeholder; saved.
- **What broke:** none.
- **Key learning:** to give an MCP-authored Blueprint a mesh without an add-component tool, **parent it to a
  class that already has the component** (here StaticMeshActor) and set the inherited component on the CDO.
- **Next best step:** reset logic via graph DSL — member var `SpawnLocation`; EventBeginPlay captures it;
  `ResetBall` fn (teleport to spawn + zero linear/angular velocity); EventTick out-of-bounds (Z < floor →
  ResetBall). Note: ball is wall-contained, so reset isn't yet functionally triggered (Phase 5 goal / Phase 2
  input will call it). Have the DSL grammar; need `find_node_types`/`get_node_type_pins` for exact IDs.

### 2026-06-18 (Phase 3 start) — Kickable physics ball (GN_SoccerBall placeholder)

- **Task attempted:** Add a kickable ball (Phase 3, smallest fun first). Chris chose ball + dribble next.
- **Files/assets changed:** LVL_TestArena + OFPA actors. Added `GN_SoccerBall` (level placeholder).
- **What worked (MCP-first):**
  - Spawned `/Engine/BasicShapes/Sphere` as `GN_SoccerBall` at pitch center (0,0,60), scale 0.36 (~36 cm).
  - Enabled physics on its `StaticMeshComponent0` via `ObjectTools.set_properties`: `mobility=Movable`,
    `bodyInstance.bSimulatePhysics=true`, `collisionProfileName=PhysicsActor`, `objectType=ECC_WorldDynamic`,
    mass override 2 kg, linear/angular damping 0.5. Verified by read-back.
  - Recipe: discover the physics property path via `list_properties` + `get_properties` first (camelCase
    `bodyInstance` struct), then `set_properties` — worked first try. Reusable for future physics objects.
- **What broke:** none. (`bodyInstance` defaults have `bLockTranslation/bLockRotation=true`, but dOFMode
  "Default" = full 3D freedom, so the ball rolls; revisit only if it doesn't move in PIE.)
- **Decision/limitation:** This is a **level-instance placeholder**, not yet `BP_SoccerBall`. BlueprintTools
  has no "add component" tool and PrimitiveTools adds components to actor instances — so a proper
  `BP_SoccerBall` (carrying reset/dribble logic) is the next increment.
- **Next best step:** test in PIE (run into ball → rolls); promote to `BP_SoccerBall` + ball reset /
  out-of-bounds reset (Phase 3); then dribble nudge + charge shot (Phase 4).

### 2026-06-18 (Phase 1 cont.) — Arena greybox built (cleared platforms + pitch)

- **Task attempted:** Turn LVL_TestArena into a flat soccer pitch (Increment 2). Chris approved clearing
  the template greybox platforms.
- **Files/assets changed:** LVL_TestArena + its OFPA external actors (`Content/__External*__/GnarlyNutmeg/`).
  No content-browser assets deleted (only actor instances).
- **What worked (all MCP-first via `ProgrammaticToolset` batch scripts):**
  - Removed 54 greybox platform StaticMeshActors; kept `Floor` + lighting/sky + PlayerStart.
  - Spawned 8 greybox actors from `/Engine/BasicShapes/Cube`: `GN_TurfField` (5000×3000), 4 walls
    (`GN_Wall_{West,East,North,South}`, 100 thick × 400 tall), goal at +X end (`GN_Goal_{PostL,PostR,Crossbar}`,
    ~1200 wide × 600 tall).
  - Verified 8 `GN_` actors by label; `save_assets([])` saved the map + all dirty OFPA packages; focused
    the viewport on the pitch.
  - Learned `ProgrammaticToolset` (`execute_tool(name, json_str)` inside a `run()`); batched 54 deletes
    + 8 spawns in 2 scripts instead of 60+ round-trips. Reuse going forward.
- **What broke:** none.
- **Layout (UU, origin = center):** field X∈[−2500,2500], Y∈[−1500,1500]; turf top ~Z21; walls at
  x=±2550 / y=±1550 (100 thick, 400 tall); goal mouth at x≈2450 facing −X.
- **Next best step:** basic greybox materials (green turf, distinct walls/goal) so it reads as a pitch +
  is capture-worthy; then ball spawn point and Phase 3 ball. (Optional: validate MCP `CaptureViewport`
  return handling — it returns inline base64 PNG — before relying on it for clips.)

### 2026-06-18 (Phase 1 start) — Content structure + LVL_TestArena created via MCP

- **Task attempted:** Begin Phase 1 (arena). Create the `Content/GnarlyNutmeg` folder structure and a
  working test-arena level — MCP-first.
- **Files/assets changed:**
  - Created 14 content folders under `/Game/GnarlyNutmeg/` (Maps, Materials, Meshes, Blueprints/{Arena,
    Ball, Goals, Characters, Gameplay, UI}, Input, Data, Audio, VFX, Prototypes) via `AssetTools.create_folder`.
  - Created **`/Game/GnarlyNutmeg/Maps/LVL_TestArena`** by duplicating `Lvl_ThirdPerson`
    (`AssetTools.duplicate` → `save_assets` → `SceneTools.load_level`). On disk: `Content/GnarlyNutmeg/`
    plus OFPA actors under `Content/__ExternalActors__/GnarlyNutmeg/` and `__ExternalObjects__/GnarlyNutmeg/`.
- **What worked:**
  - All MCP-first — no Python needed. folder + duplicate + save + load all succeeded.
  - LVL_TestArena verified: `get_current_level` confirms it's loaded; `find_actors` shows full lighting
    (DirectionalLight/SkyLight/SkyAtmosphere/fog/cloud/PPV), `Floor`, `PlayerStart`, and the template's
    greybox platforms. World Partition level. Immediately playable (third-person character).
  - ThirdPerson template stayed **pristine in git** (the earlier cube test was net-zero; save = no diff).
- **What broke (and fix):** `load_level` refused while a level had unsaved changes ("save the level before
  loading it"). Fix: `save_assets` the dirty current level AND the freshly-duplicated target, then `load_level`.
- **Discrepancy found:** CLAUDE.md §3 says "Starter Content on" but **Starter Content is not installed**
  (no `/Game/StarterContent`). Only the Third Person template + `/Game/LevelPrototyping` greybox assets exist.
  → Greybox with LevelPrototyping materials/meshes + engine BasicShapes. (Doc fix pending.)
- **Next best step:** Increment 2 (needs approval — deletes template platforms): strip the greybox platforms,
  add a large flat turf field + 4 boundary walls + one goal box; then ball spawn point.

### 2026-06-18 (later) — MCP world-building VERIFIED; "no-spawn" claim retracted

- **Task attempted:** Confirm the live MCP connection and test whether MCP can actually build the world.
- **Files/assets changed:** `CLAUDE.md`, `Docs/MCP_NOTES.md`, `Docs/NEXT_STEPS.md`,
  `Docs/METHOD_unreal_mcp_game_dev.md`, `Docs/BOOTSTRAP_HANDOFF_PROMPT.md`, this `DEVLOG.md` — all
  corrected to the verified capability model. No game assets created (the round-trip cube was deleted).
- **What worked:**
  - Live MCP confirmed: `list_toolsets` → ~50 toolsets; `SceneTools.get_current_level` →
    `/Game/ThirdPerson/Lvl_ThirdPerson`.
  - **Actor spawn→delete round-trip PROVEN:** `add_to_scene_from_asset` (Engine cube) → `find_actors`
    (present) → `remove_from_scene` (`true`) → `find_actors` (`[]`). Level not saved → zero net change.
- **Correction (supersedes the entry below):** the earlier "no stock toolset spawns actors or creates
  assets" finding was **wrong** — it only inspected the C++ `EditorToolset`. With `AllToolsets` on, the
  Python **`editor_toolset.*`** family (`SceneTools`, `BlueprintTools`, `MaterialTools`,
  `StaticMeshTools`, `ObjectTools`, …) DOES spawn actors and create assets. Workflow updated to
  **MCP-first**, Python as fallback.
- **What broke:** First `call_tool` passed the fully-qualified tool name and failed ("Unknown tool");
  `tool_name` wants the **bare** name with `toolset_name` set separately. Retried OK.
- **Next best step:** Chris to confirm the MCP-first workflow shift, then exercise an asset-creation
  tool (e.g. `BlueprintTools` / `MaterialTools`) before the Phase 1 arena build.

### 2026-06-18 — MCP connected + capability mapped + workflow decided

- **Task attempted:** Enable the Unreal MCP plugin, connect it, and learn what it can actually do.
- **What worked:**
  - `Unreal MCP` (`ModelContextProtocol`) plugin enabled; server started via `ModelContextProtocol.StartServer`.
  - **Verified the live server** from the shell (`initialize` + `tools/list` + `call_tool`): HTTP MCP at `http://127.0.0.1:8000/mcp`, protocol `2025-06-18`, listening on 127.0.0.1:8000.
  - Created `.mcp.json` registering server `unreal`.
- **Key finding (reshapes the plan):** MCP tools are gated behind **toolset plugins** that are OFF by
  default (only `AgentSkillToolset` was active). The capability toolsets (`EditorToolset`, Physics,
  Niagara, UMG, GAS, …) ship as separate plugins. **No stock toolset spawns actors or creates assets** —
  so world-building must use **Unreal Python scripting**, not MCP. Full map in `Docs/MCP_NOTES.md`.
  **[CORRECTED — see the entry above (2026-06-18 later): this was based on an incomplete toolset view;
  MCP *can* spawn actors and create assets via the Python `editor_toolset.*` family.]**
- **Decisions (Chris):** (1) enable **AllToolsets** (full suite) — added to `.uproject`; (2) build via
  **Hybrid Python + MCP**. Updated CLAUDE.md, MCP_NOTES, NEXT_STEPS, METHOD, and BOOTSTRAP_HANDOFF_PROMPT
  to match; revised the smoke test to read-only EditorToolset checks.
- **Next best step:** Restart the editor (loads AllToolsets) → ensure MCP server running → restart Claude
  Code (loads `.mcp.json`) → paste `Docs/BOOTSTRAP_HANDOFF_PROMPT.md` → re-map toolsets + run smoke test.

### 2026-06-18 — UE 5.8 installed, project created, scaffold reconciled

- **Task attempted:** Get UE 5.8 installed and a real project created, then reconcile the pre-install scaffold around it.
- **Files/assets changed:**
  - Resolved Epic `II-E1003` install error (root cause: outdated VC++ runtime). Upgraded VC++ x64 redist `14.44.35211` → `14.50.35719` via UE's bundled `vc_redist.x64.exe`.
  - Project created in-editor: `GnarlyNutmegUE_MCP1` (Third Person / Blueprint / Starter Content on / Raytracing off) at `GnarlyNutmegUE_MCP1/`.
  - Retired the empty root-level `Content/` + `Config/` placeholder scaffold; moved its planned-asset map to `Docs/CONTENT_STRUCTURE_PLAN.md`.
  - Updated `CLAUDE.md`, `BUILD_NOTES.md`, `NEXT_STEPS.md` to the real project name/path and current state.
- **What worked:**
  - Engine extracted fully; editor launches and runs (verified responding, window titled `GnarlyNutmegUE_MCP1 - Unreal Editor`).
  - `II-E1003` was cosmetic (failed prereq step), not a broken engine — no reinstall needed.
- **What broke (and was fixed):**
  - `II-E1003` at 100% + VC++ "outdated" warning → fixed by installing the bundled redist (see `BUILD_NOTES.md` troubleshooting log).
  - "Launch did nothing" → just slow cold first-launch (shader compile + asset scan).
- **Note:** Deleted the abandoned first-attempt project folder `GnarlyNutmegUE_MCP/` (~133 MB) with Chris's OK.
- **MCP plugin discovery (2026-06-18):** Edit > Plugins (search "MCP") shows two **Experimental** Epic plugins:
  - **`Unreal MCP`** — *"Anthropic MCP (Model Context Protocol) server implementation for Unreal Engine."* → **This is the one to enable** (UE acts as the MCP server; Claude Code connects as client).
  - `MCP Client Toolset` — an adapter for UE to connect *out* to local/private MCP servers (UE as client). Not needed for our workflow.
- **Next best step:** Enable `Unreal MCP`, restart editor, find its server settings (port/address), then wire Claude Code to it and run the `MCP_Test_Cube` smoke test.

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
