# Gnarly Nutmeg — Penalty Kick Pivot Kit for Claude Code

This kit is for Chris's existing Unreal Engine Gnarly Nutmeg project.

The project already has early work on:

- ball physics
- striking/shooting
- defender introduction
- arcade soccer interaction

The goal is **not to restart**. The goal is to pivot the current build into a focused, playable, quality-first penalty kick game loop.

## New primary direction

Build the first public-quality version of Gnarly Nutmeg as:

> **Gnarly Nutmeg: Penalty Challenge**

A stylized arcade penalty kick / trick-shot soccer game where the player aims, charges, strikes, beats the keeper, and eventually chains nutmeg-style moves into shots.

## Why this pivot is smart

A full soccer game is too large for the first Unreal version. A penalty kick game lets Chris polish the most important soccer systems first:

- ball strike feel
- aiming
- power
- curve/spin later
- goalkeeper reaction
- scoring feedback
- quick reset loop
- satisfying camera and celebration

## Claude Code's mission

Claude should inspect the existing project and preserve working systems. Then it should reorganize the game around a penalty-first loop.

Do not delete existing ball, striking, or defender work unless Chris approves.

## First playable target

The player should be able to:

1. start at a penalty spot
2. aim the shot
3. charge power
4. strike the ball
5. keeper dives or reacts
6. goal/save/miss is detected
7. score/streak updates
8. ball resets quickly
9. repeat immediately

## Gnarly Nutmeg twist

After the basic penalty loop works, add a second mode:

> **Nutmeg Shot Challenge** — beat a defender/dummy with a quick nutmeg touch, then shoot before the timer expires.

This keeps the Gnarly Nutmeg identity while making the first game achievable.
