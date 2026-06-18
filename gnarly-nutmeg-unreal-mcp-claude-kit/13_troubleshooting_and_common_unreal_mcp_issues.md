# Troubleshooting and Common Unreal MCP Issues

## MCP plugin not visible

Try:

- verify Unreal Engine version is 5.8
- restart Epic Games Launcher
- restart Unreal Editor
- search Plugins for MCP / Model Context Protocol / AI / Experimental
- enable “Show Plugin Content” and “Show Engine Content” if relevant
- check Epic release notes or documentation

## Claude cannot see MCP tools

Try:

- confirm Claude Code is launched from the correct project folder
- confirm MCP config is in the correct location for the active client
- restart Claude Code
- restart Unreal Editor
- verify local server/plugin is running if required
- check logs

## Unreal project opens but gameplay does not work

Try:

- open the correct level
- check GameMode override
- check default pawn
- check input mapping context
- check player start
- check PIE logs

## Ball does not move

Check:

- simulate physics enabled
- collision enabled
- ball is not locked
- mass/damping not extreme
- impulse is applied to the correct component
- ball is not sleeping permanently
- hit/overlap events configured correctly

## Goal does not trigger

Check:

- trigger volume collision settings
- generate overlap events enabled
- ball collision profile overlaps trigger
- code/Blueprint checks correct class
- goal line volume is actually positioned inside goal

## Nutmeg feels bad

Simplify.

First make it fake but satisfying:

- ball impulse forward
- player boost forward
- VFX streak
- text popup
- sound effect
- cooldown

Realism can come later.

## Performance is poor

Try:

- disable raytracing
- keep lighting simple
- avoid large asset packs
- reduce editor scalability settings
- use simple placeholder meshes
- close other heavy apps

## Claude overbuilds

Stop and redirect:

```text
Pause. Return to the MVP. Only implement the next smallest task needed to make the prototype playable. Do not add multiplayer, stores, accounts, cosmetics, or complex architecture.
```

## Need a rollback

Use Git:

```bash
git status
git diff
git restore <file>
git reset --hard HEAD
```

Only use destructive rollback if Chris understands it will discard uncommitted changes.
