# Pivot Brief — From Full Soccer Prototype to Penalty Challenge

## Decision

Pivot the current Unreal build toward a penalty kick / trick-shot soccer game first.

## New product focus

Instead of building full soccer immediately, build a compact arcade experience:

- penalty kicks
- trick shots
- keeper battles
- nutmeg-to-shot challenges
- streak scoring
- fast replayable rounds

## What changes

### Old direction

A broader soccer game with movement, defenders, ball handling, and maybe larger match play.

### New direction

A focused penalty game where every system supports one highly replayable loop:

> aim → charge → strike → keeper reacts → result → reward → reset

## Why now

Chris has already started the correct foundation:

- ball physics can become the core shot system
- striking can become the penalty kick mechanic
- defender work can become the future nutmeg challenge

This is the best moment to pivot because the project is still early enough to reshape without throwing away progress.

## Do not restart

Claude must not recommend starting a new project unless the current one is broken beyond repair.

First priority:

1. inspect existing Blueprints/assets
2. identify what works
3. preserve ball/striking/defender systems
4. create a clean penalty game mode around them

## Success definition

The pivot succeeds when the game is fun even with placeholders:

- player can take repeated penalty shots
- every shot has a clear result
- goalkeeper creates tension
- camera makes it look good
- score/streak motivates another try
- the loop resets quickly
