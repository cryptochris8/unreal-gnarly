# Asset, Input, and Physics Plan

## Asset philosophy

Use placeholder assets until the gameplay is fun.

Good placeholders:

- Unreal mannequin
- simple sphere ball
- cube/cone defender
- simple box goal
- basic turf material
- basic crowd/whistle audio

Do not spend hours on final art until the loop works.

## Visual identity direction

Eventually Gnarly Nutmeg should look:

- colorful
- slightly exaggerated
- arcade-like
- youth-friendly
- high-energy
- not realistic simulation

## Ball physics starting values

These will need tuning in Unreal.

Starting ideas:

- physics enabled
- moderate mass
- low angular damping
- modest linear damping
- high enough friction to avoid endless sliding
- collision profile that interacts with player, floor, walls, and goal trigger

Claude should tune by testing, not by assuming exact values.

## Dribble approach v1

The first dribble does not need to be perfect.

Simplest version:

- When player capsule contacts or nears ball, apply small impulse in player's forward direction.
- Limit impulse frequency with a short cooldown.
- Add slight ball magnet/assist only if necessary.

## Shoot approach v1

- Hold input to charge.
- Release input to apply impulse.
- Impulse direction = camera forward projected onto ground or player forward.
- Add upward component slightly for satisfying shot arc.
- Clamp power to avoid launching ball out of map.

## Nutmeg approach v1

Fake it if needed.

When nutmeg succeeds:

- ball gets a strong forward impulse
- player gets a short movement burst
- defender dummy is bypassed
- visual/audio feedback sells the move

The feel matters more than realism.

## Input setup

Use Enhanced Input if available in the Third Person template.

Suggested actions:

- `IA_Move`
- `IA_Look`
- `IA_Jump` if kept
- `IA_Sprint`
- `IA_Shoot`
- `IA_Nutmeg`
- `IA_ResetBall`

Suggested keyboard bindings:

- WASD: move
- Mouse: look
- Shift: sprint
- E or Left Mouse: shoot
- Space: nutmeg
- R: reset ball

## Sound placeholders

Add later from safe sources or generated assets:

- `SFX_Kick`
- `SFX_NutmegWhoosh`
- `SFX_GoalCheer`
- `SFX_Whistle`
- `SFX_UI_Popup`

## VFX placeholders

- trail behind ball on nutmeg
- burst at goal
- floating text “GNARLY!”
- confetti or ring pulse after goal
