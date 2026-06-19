# Keeper and Defender Design

## Goalkeeper v1

The keeper does not need advanced AI at first.

### Keeper zones

Create three logical save zones:

- Left
- Center
- Right

On shot release:

- choose one zone randomly
- move/dive toward that zone
- if ball overlaps the active save area, result = Save

## Keeper tuning

Variables:

- reaction delay
- dive speed
- save radius
- chance to guess correctly
- recovery time

Difficulty levels:

### Easy

- slower reaction
- smaller save zone
- more random guesses

### Normal

- moderate reaction
- balanced save zone

### Hard

- faster reaction
- larger save zone
- better read on weak/central shots

## Defender role after pivot

The defender should not be part of basic penalty mode at first.

Use defender for the Gnarly mode:

### Nutmeg Shot Challenge

- defender starts near ball or between shooter and lane
- player triggers nutmeg move
- if successful, player gets bonus and short shot window
- defender can block if player waits too long

## Defender v1 behavior

Keep simple:

- stationary dummy
- collision obstacle
- target for nutmeg move

## Defender v2 behavior

- slow side-to-side movement
- blocks straight shot lane
- creates timing challenge

## Defender v3 behavior

- lunges after delay
- reacts to player aim
- forces quick shot

## Do not make defender too smart early

A frustrating defender will hurt the penalty loop. The defender should add style and challenge, not complexity.
