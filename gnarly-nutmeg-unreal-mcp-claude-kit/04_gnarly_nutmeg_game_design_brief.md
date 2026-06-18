# Gnarly Nutmeg Game Design Brief

## Working title

**Gnarly Nutmeg**

## Genre

Arcade soccer action game.

## Tone

Fast, colorful, exaggerated, funny, skill-based, clip-worthy.

## Elevator pitch

Gnarly Nutmeg is an arcade soccer game where players chain dribbles, nutmegs, shots, and power moves in small arenas to score stylish goals and create highlight moments.

## First Unreal prototype pitch

A single-player training arena where the player dribbles a ball, performs one nutmeg move around a defender dummy, shoots into a goal, and triggers a satisfying goal celebration.

## Core fantasy

“I just pulled off a ridiculous soccer move and scored a highlight-reel goal.”

## Core loop for prototype

1. Spawn in small arena.
2. Run to ball.
3. Dribble toward obstacle/defender.
4. Trigger nutmeg move.
5. Charge and release shot.
6. Score goal.
7. Hear crowd/announcer reaction.
8. Scoreboard updates.
9. Reset for another attempt.

## MVP mechanics

### Movement

- Third-person player movement
- Sprint
- Smooth turn control
- Camera follows player

### Ball

- Physics ball
- Ball can be nudged/dribbled
- Ball can be shot toward goal
- Ball can reset if out of bounds

### Nutmeg move

First version can be simple:

- player presses a button near the ball and obstacle
- ball gets a forward impulse through/around a defender dummy
- player gets a short burst forward
- VFX/audio feedback plays
- style points awarded

### Goal

- collision volume detects ball crossing goal line
- scoreboard increments
- goal celebration sound plays
- short camera shake or slow-mo moment
- reset ball to kickoff point

### Score/style

Prototype scoring:

- Goal: +100
- Nutmeg before goal: +50
- Quick goal bonus: +25

## Controls — first pass

Keyboard/mouse:

- WASD: move
- Mouse: camera
- Shift: sprint
- Space: nutmeg/special move
- Left mouse or E: charge/release shot
- R: reset ball

Controller later:

- Left stick: move
- Right stick: camera
- RT: shoot
- A/X: nutmeg
- B/Circle: reset/trick

## Visual style

Start simple:

- stylized turf field
- small arena walls
- exaggerated goal
- bright ball
- simple character mannequin or placeholder athlete
- bold UI
- particle pop on nutmeg/goal

Avoid realism early. Fun > realism.

## Audio style

Use placeholders first:

- ball kick thump
- crowd cheer
- whistle
- announcer sting
- UI blip

## MVP camera

Default third-person camera is acceptable at first.

Later improve:

- slightly lower soccer broadcast/action angle
- dynamic goal camera
- replay shot after scoring

## Stretch ideas after MVP

Only after first playable slice:

- 1v1 defender AI
- goalkeeper
- timed challenge mode
- combo meter
- multiple arenas
- unlockable characters
- replay clips
- online leaderboard
- local multiplayer
- Roblox-style quick match
- Steam demo
