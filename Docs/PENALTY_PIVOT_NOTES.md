# PENALTY_PIVOT_NOTES — Gnarly Nutmeg: Penalty Challenge

Living tracker for the **penalty-kick pivot** (decided 2026-06-18). Supersedes the full-match plan in
`Docs/NEXT_STEPS.md` (preserved, deferred). Kit reference: `gnarly-nutmeg-penalty-pivot-claude-kit/`.

## Direction
Build **Gnarly Nutmeg: Penalty Challenge** first — a focused, replayable loop:
**aim → charge → strike → keeper reacts → result (goal/save/miss) → score/streak → quick reset → repeat.**
Reuse the existing ball physics + charge-shot. Defender preserved for a later **Nutmeg Shot Challenge**.
Full arcade match deferred. Guardrails unchanged (no multiplayer/full match AI/monetization/official branding).

## Existing systems reused (don't delete)
- `BP_SoccerBall` — physics + `ResetBall` (to spawn = penalty spot) + goal point-in-box detection. As-is.
- `BP_GN_PlayerCharacter` — charge-shot (`StartCharge`/`ReleaseShot`/`ShootBall`: hold LMB → power 3000–5000,
  fwd + 400 up, **300 cm strike gate**). Reused as the penalty strike. Dribble/sprint/stamina/stun remain but
  **dribble is gated off in penalty mode**.
- `BP_ThirdPersonGameMode` (`Score`) + `BP_GN_HUD` (charge meter + score). Reused; extend w/ streak + result.
- `BP_DefenderAI` (+`MI_DefenderRed`) — preserved untouched; instance removed from the penalty level.

## Penalty scene — `LVL_PenaltyChallenge`
Duplicated from `LVL_TestArena` (original preserved). Layout (UU, +X = toward goal):
- Ball / penalty spot: **(1350, 0, 60)** — ~11 m from the goal line (goal mouth x≈2455, |y|<580, z<580).
- PlayerStart: **(1150, 0)**, yaw 0 (faces goal); 200 cm behind the ball (inside the 300 cm strike gate).
- Defender instance removed. `BP_PenaltyGameManager` placed.

## Done — Increment A (2026-06-18)
- **Dribble disabled in penalty mode** via `bPenaltyMode` gate in `DribbleControl` → ball stays on the spot.
- **`BP_PenaltyGameManager`** (`Blueprints/Gameplay`): BeginPlay enables penalty mode on the player;
  Tick **auto-resets** the ball when it settles (>1 s slow + >80 cm off spot). Goals auto-reset already.
- Charge → strike → goal-detect → score → reset = **playable repeated-shot loop**.
- PIE smoke test: compiles clean, no runtime errors; scene placement verified.

## Done — Increment B (2026-06-19)
- ✅ **Aim via look direction:** `ShootBall` fires along the control-rotation yaw (where the camera/mouse
  points) instead of the fixed actor forward. Aim **L/C/R with the mouse**; the standing character doesn't
  rotate. Kept the +400 lift. **Playtested perfect.** Still horizontal-only (no high/low aim; no reticle).

## Next increments
- **C — Keeper v1:** `BP_Goalkeeper` at goal center; on a struck shot pick L/C/R + dive; save = ball overlaps
  keeper (deflect → no goal). The thing to beat with the now-working aim. *(Optional alongside: an aim reticle
  + high/low aim.)*
- **C — Keeper v1:** `BP_Goalkeeper` — idle center, on strike pick L/C/R + dive, save = ball overlaps save zone.
- **D — Result + HUD:** detect GOAL / SAVE / MISS (wide/high), streak counter, `WBP_PenaltyHUD`
  (score, streak, power, result text GOAL/SAVED/MISS/GNARLY).
- **Tuning:** goal is wide (~11.6 m → trim toward ~7–8 m); shot up-arc fixed at 400 (make power-scaled).
- **Later:** Nutmeg Shot Challenge (reuse the defender); camera polish; VFX/SFX; clip.

## Key facts / gotchas
- `bPenaltyMode` (default false; manager sets true on BeginPlay) gates `DribbleControl`. LVL_TestArena
  has no manager → full dribble behavior preserved.
- Penalty spot (1350,0) is hardcoded in the manager's settle/reset check — update if the spot moves.
- `ShootBall` gate = 300 cm (dist²<90000); player is 200 cm away → in range.
- **`ActorTools.set_actor_transform` resets unspecified fields to identity** (despite the "don't change"
  doc) — always pass full location+rotation+scale. This silently reset the ball scale 0.36→1.0 (looked
  huge); fixed by re-setting scale 0.36. Ball size is on the level instance, not the BP.
