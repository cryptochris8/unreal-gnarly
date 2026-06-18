# BUGS — Gnarly Nutmeg prototype

Bug + failure-case tracker. Seeded from the kit's "Failure cases to track."
These start as **watch** items (nothing reproduced yet — no playable build exists).
Update Status as items are observed/fixed: `watch` → `open` → `fixed` / `wontfix`.

## Watch list (seeded from acceptance/testing doc)

| ID | Date | Symptom | Repro | Status | Fix |
| --- | --- | --- | --- | --- | --- |
| B-01 | 2026-06-17 | Ball clips through wall | — (no build yet) | watch | — |
| B-02 | 2026-06-17 | Player launches ball too hard | — | watch | — |
| B-03 | 2026-06-17 | Ball gets stuck | — | watch | — |
| B-04 | 2026-06-17 | Goal triggers multiple times | — | watch | — |
| B-05 | 2026-06-17 | Input does not work (dead input) | — | watch | — |
| B-06 | 2026-06-17 | Nutmeg triggers from too far away | — | watch | — |
| B-07 | 2026-06-17 | Camera feels bad | — | watch | — |
| B-08 | 2026-06-17 | Performance drops / hitching | — | watch | — |
| B-09 | 2026-06-17 | MCP changes fail or desync | — | watch | — |

## Quick checks per failure case (from troubleshooting doc)

- **Ball won't move:** simulate physics on, collision on, not locked, mass/damping not extreme, impulse on correct component, not permanently sleeping.
- **Goal won't trigger:** trigger volume collision, generate overlap events on, ball profile overlaps trigger, class check correct, goal line volume actually inside the goal.
- **Nutmeg feels bad:** simplify — forward ball impulse + player boost + VFX streak + popup + sound + cooldown. Realism later.
- **Perf poor:** raytracing off, simple lighting, no large packs, lower scalability, placeholder meshes, close heavy apps.
- **MCP desync:** confirm Claude launched from project root, MCP config in correct location, restart Claude + editor, verify plugin/server running, check logs.

## How to add a bug

Add a new row with the next `B-##` ID, today's date, a one-line symptom, exact repro steps,
status, and the fix (or commit) once resolved.
