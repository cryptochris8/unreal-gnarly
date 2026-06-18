# Migration Notes — From Hytopia and Roblox to Unreal Engine

## Purpose

This document tells Claude Code how to think about moving Gnarly Nutmeg from Hytopia/Roblox concepts into Unreal Engine without trying to copy the old project directly.

## Do not attempt a direct port

Hytopia, Roblox, and Unreal use different assumptions.

The goal is not to translate every script line-by-line. The goal is to preserve the fun idea and rebuild the best version in Unreal.

## What to preserve from Hytopia

Likely Hytopia strengths:

- fast prototype mentality
- blocky/simple readability
- arcade power-ups
- easy-to-understand game rules
- compact arena design
- quick restart loop

Preserve these as design values, not code.

## What to preserve from Roblox

Likely Roblox strengths:

- fast casual gameplay
- kid-friendly readability
- easy controls
- collectible/upgrade potential
- strong short-session design
- simple monetization possibilities later

Preserve the accessibility and fun, not the platform-specific systems.

## What Unreal should add

Unreal should add:

- better lighting
- stronger camera feel
- more satisfying ball physics
- cinematic goal moments
- higher-quality character movement
- better materials and VFX
- trailer-quality clips

## Mapping old concepts to Unreal

| Old concept | Unreal equivalent |
|---|---|
| Hytopia world/arena | Unreal Level `LVL_TestArena` |
| Hytopia entities | Unreal Actors / Blueprints |
| Roblox scripts | Blueprints first, C++ later |
| Roblox parts | Static Mesh Actors |
| Roblox UI | UMG Widget Blueprints |
| Roblox player controller | Player Controller + Character Blueprint |
| Power-ups | Actor Components or Gameplay Ability-like system later |
| Game rounds | GameMode + GameState |
| Collectibles | Data Assets later |
| Store/cosmetics | Not in first prototype |

## Rebuild order

1. Arena
2. Player movement
3. Ball physics
4. Dribble contact
5. Shoot impulse
6. Goal detection
7. Reset loop
8. Nutmeg move
9. Score UI
10. Juice/polish
11. Record clip

## What not to migrate yet

Do not migrate yet:

- full roster
- online play
- avatar skins
- economy
- seasonal system
- multiplayer networking
- backend
- ad monetization
- purchases

## Naming continuity

Keep the brand:

- Gnarly Nutmeg
- nutmeg move
- arcade soccer
- trick shot
- highlight goal

But avoid anything that sounds officially connected to real tournaments.

## Suggested Unreal identity

This Unreal build can be described internally as:

> Gnarly Nutmeg Unreal MCP Prototype — an experimental arcade soccer vertical slice rebuilt from Chris's Hytopia and Roblox versions to test Unreal Engine 5.8 and Claude Code MCP workflows.
