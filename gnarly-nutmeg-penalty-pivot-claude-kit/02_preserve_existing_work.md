# Preserve Existing Work

Claude must treat the current project as valuable.

## Existing systems to inspect and preserve

Look for existing assets related to:

- ball physics
- ball Blueprint
- strike/shoot input
- player character
- defender/dummy/AI
- arena or field level
- scoring or UI
- input mappings
- camera setup

## First action before changes

Claude should run an inspection pass and produce a report:

```text
Existing Systems Report
- Ball assets found:
- Strike/shooting assets found:
- Defender assets found:
- Input actions found:
- Levels found:
- UI assets found:
- What appears safe to reuse:
- What appears broken or incomplete:
- Recommended next step:
```

## Git safety

Before any pivot changes:

```bash
git status
git add .
git commit -m "Checkpoint before penalty kick pivot"
```

If the project is not yet using Git, initialize Git before major changes.

## Do not delete

Do not delete:

- existing ball Blueprint
- existing shooting logic
- existing defender Blueprint
- existing levels
- existing input files

Instead, duplicate or branch them if needed:

- `BP_SoccerBall` → keep as core ball
- `BP_Player` or existing character → adapt carefully
- `BP_Defender` → preserve for Nutmeg Shot Challenge
- existing arena → duplicate into `LVL_PenaltyChallenge`

## Rename only with caution

If names are messy, create new clean wrapper assets rather than breaking references.

Example:

- Keep existing `BP_Ball`.
- Create child or duplicate `BP_PenaltyBall` only if needed.
- Document why.
