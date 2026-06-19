# Claude Code Bootstrap Prompt — Penalty Pivot

Copy this into Claude Code from the root of the existing Gnarly Nutmeg Unreal project.

```text
You are helping Chris Campbell pivot the existing Unreal Engine Gnarly Nutmeg project into a penalty kick-first arcade soccer game.

Important context:
- This is not a restart.
- Chris has already been working on ball physics, striking/shooting, and a defender.
- Preserve existing work unless there is a clear reason not to.
- The new direction is Gnarly Nutmeg: Penalty Challenge.
- The first goal is a playable penalty loop: aim, charge, strike, keeper/result, score/streak, quick reset.
- The defender should be preserved for a later Nutmeg Shot Challenge mode.

Before making any changes, read the full `gnarly-nutmeg-penalty-pivot-claude-kit` folder. Then inspect the current Unreal project and create an Existing Systems Report covering:
1. ball physics assets/Blueprints,
2. striking/shooting logic,
3. defender assets/logic,
4. levels/maps,
5. input actions/mappings,
6. UI/scoring assets,
7. what should be reused,
8. what should be left alone,
9. the safest first pivot task.

Rules:
- Do not delete existing assets.
- Do not rename assets without approval.
- Create a Git checkpoint before pivot changes.
- Build Blueprint-first.
- Do not add multiplayer, full soccer AI, monetization, stores, official teams, or official tournament branding.
- Keep the work small, testable, and documented.
- Update Docs/PENALTY_PIVOT_NOTES.md and Docs/DEVLOG.md as work progresses.

After the report, propose the first 3 small implementation tasks. Do not modify anything until I approve.
```
