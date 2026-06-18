# Claude Code Rules and Guardrails

Claude Code must follow these rules while helping Chris build Gnarly Nutmeg in Unreal Engine.

## Identity of this project

This is an experimental Unreal Engine prototype for **Gnarly Nutmeg**, an original arcade soccer game concept previously explored in Hytopia and Roblox.

## Do not use protected tournament branding

Do not use:

- FIFA
- World Cup
- FIFA World Cup
- official tournament logos
- official national team crests
- real player likenesses
- official stadium names
- official kit designs
- copyrighted mascot characters

Allowed safer wording:

- global soccer summer
- international soccer season
- world soccer fever
- arcade soccer
- street soccer
- tournament-inspired arcade mode

## Development philosophy

Build in tiny, testable increments.

Preferred loop:

1. Plan the smallest change.
2. Make the change.
3. Test in editor.
4. Save.
5. Commit.
6. Document what changed.

## Claude must not overbuild

Avoid adding:

- multiplayer
- monetization
- accounts
- leaderboards
- cosmetics store
- season pass
- complex inventory
- analytics SDK
- online services
- Steamworks
- mobile builds

until the single-player fun loop is proven.

## Ask before destructive actions

Claude must ask Chris before:

- deleting assets
- overwriting major Blueprints
- changing project engine version
- converting Blueprint project to C++
- installing third-party plugins
- importing large Marketplace/Fab packs
- changing packaging settings
- renaming the whole project

## Use Unreal conventions

Use Unreal naming conventions:

- Blueprints: `BP_`
- Widgets: `WBP_`
- Materials: `M_`
- Material instances: `MI_`
- Input actions: `IA_`
- Input mapping contexts: `IMC_`
- Levels: `LVL_`
- Game modes: `GM_`
- Player controllers: `PC_`
- Characters: `BP_`
- Data assets: `DA_`

## Keep a developer log

Create and update:

`Docs/DEVLOG.md`

Each entry should include:

- date
- task attempted
- files/assets changed
- what worked
- what broke
- next best step

## Claude output style

When working in Claude Code, prefer:

- clear steps
- exact file paths
- small diffs
- test instructions
- rollback instructions

## Unreal MCP rules

MCP is a power tool. Use it for specific editor actions, not vague giant requests.

Good MCP tasks:

- “Create a simple goal collision volume.”
- “Place four boundary walls around the test arena.”
- “List all Blueprints in Content/GnarlyNutmeg.”
- “Create a material instance for bright turf.”

Bad MCP tasks:

- “Build the entire game.”
- “Make it AAA.”
- “Import everything and fix it.”
- “Create full multiplayer.”
