# Unreal Implementation Plan for the Pivot

## Phase 0 — Inspect and checkpoint

- [ ] Check Git status.
- [ ] Commit current project state.
- [ ] Inspect existing ball physics Blueprint.
- [ ] Inspect existing strike mechanic.
- [ ] Inspect existing defender.
- [ ] Identify active level.
- [ ] Create `Docs/PENALTY_PIVOT_NOTES.md`.

## Phase 1 — Create penalty level

- [ ] Duplicate or create level `LVL_PenaltyChallenge`.
- [ ] Add goal.
- [ ] Add penalty spot marker.
- [ ] Add ball spawn point.
- [ ] Add player shot position.
- [ ] Add basic stadium/arena framing.
- [ ] Add out-of-bounds volumes.

## Phase 2 — Convert strike mechanic into penalty shot

- [ ] Use existing strike logic if it works.
- [ ] Add aim direction.
- [ ] Add power charge.
- [ ] Clamp shot power.
- [ ] Add shot cooldown/state.
- [ ] Add ball reset after result.

## Phase 3 — Shot result detection

- [ ] Add goal trigger.
- [ ] Add miss zones: wide/high/out.
- [ ] Add post/crossbar detection later if easy.
- [ ] Add result manager Blueprint.
- [ ] Print/debug result first.
- [ ] Then connect to UI.

## Phase 4 — Goalkeeper v1

- [ ] Create `BP_Goalkeeper` placeholder.
- [ ] Add three save zones: left, center, right.
- [ ] On shot, choose random dive direction.
- [ ] Move/animate keeper placeholder into save zone.
- [ ] Detect save if ball overlaps keeper/save collision.
- [ ] Add simple save feedback.

## Phase 5 — UI v1

- [ ] Create or update HUD.
- [ ] Show score.
- [ ] Show streak.
- [ ] Show shot power.
- [ ] Show result text.
- [ ] Add quick reset prompt.

## Phase 6 — Defender becomes Nutmeg Shot Challenge

- [ ] Preserve existing defender work.
- [ ] Add defender/dummy to optional challenge mode.
- [ ] Add nutmeg trigger before shot.
- [ ] Award bonus if nutmeg happens before goal.
- [ ] Add timer pressure.

## Phase 7 — Polish pass

- [ ] Camera shake on goal/post/save.
- [ ] Slow motion on perfect corner.
- [ ] Ball trail on strong shot.
- [ ] Net ripple placeholder.
- [ ] Crowd cheer/save groan.
- [ ] Result popup.
- [ ] Replay-style camera later.

## Phase 8 — Clip-ready build

- [ ] Create clean test sequence.
- [ ] Record 15-30 second clips.
- [ ] Add `Docs/MARKETING_CLIPS.md`.
- [ ] Compare before/after pivot.
