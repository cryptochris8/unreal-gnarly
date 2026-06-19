# Blueprint Architecture for Penalty Mode

## Recommended Blueprints

### `BP_PenaltyGameManager`

Responsibilities:

- manage current shot state
- track score/streak
- receive result events
- reset ball/player/keeper
- start next shot

Shot states:

- `Ready`
- `Aiming`
- `Charging`
- `ShotInProgress`
- `ResultPending`
- `ResultShown`
- `Resetting`

### Existing ball Blueprint

Use existing ball Blueprint if possible.

Responsibilities:

- physics movement
- receive shot impulse
- reset to penalty spot
- notify when stopped/out/result if needed

Add only what is necessary:

- `ResetToPenaltySpot()`
- `ApplyPenaltyStrike(Direction, Power, Lift, Spin)`
- optional `LastShotPower`
- optional `LastShotDirection`

### Player character / shooter

Responsibilities:

- aim input
- charge input
- release shot
- trigger shot request to ball/game manager

Do not let the player run around too much in v1. For penalty mode, it is okay to lock the player to a shot spot or limited movement.

### `BP_Goalkeeper`

Responsibilities:

- idle at center
- choose/save direction
- dive or move left/center/right
- expose save collision
- reset to center

First version can be a mannequin, capsule, cube, or simple character.

### `BP_GoalTrigger`

Responsibilities:

- detect successful goal
- notify game manager

### `BP_MissZone`

Responsibilities:

- detect ball leaving scoring area
- notify miss/wide/high

### `WBP_PenaltyHUD`

Responsibilities:

- score
- streak
- power meter
- aim indicator
- result text
- optional difficulty/mode

## Event flow

### Shot

1. Player presses and holds shoot.
2. Game state changes to `Charging`.
3. Power meter increases.
4. Player releases shoot.
5. Direction and power are sent to ball.
6. Ball receives impulse.
7. Keeper chooses reaction.
8. Game state changes to `ShotInProgress`.

### Result

1. Goal trigger, keeper collision, or miss zone detects result.
2. Result is sent to `BP_PenaltyGameManager`.
3. Score/streak updates.
4. HUD shows result.
5. Feedback plays.
6. Short delay.
7. Manager resets ball and keeper.
8. State returns to `Ready`.

## Avoid for now

Do not add:

- full match GameState
- network replication
- team rosters
- full soccer AI
- possession system
- stamina system
- fouls/cards
- multiplayer

Penalty mode must stay lean.
