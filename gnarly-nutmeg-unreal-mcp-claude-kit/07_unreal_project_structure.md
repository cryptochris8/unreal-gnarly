# Unreal Project Structure

## Content folder layout

Create this structure in Unreal's Content Browser:

```text
Content/
  GnarlyNutmeg/
    Blueprints/
      Characters/
      Ball/
      Goals/
      Arena/
      Gameplay/
      UI/
    Maps/
    Materials/
    Meshes/
    Audio/
    VFX/
    Data/
    Input/
    Prototypes/
```

## Recommended initial assets

```text
Content/GnarlyNutmeg/Maps/LVL_TestArena
Content/GnarlyNutmeg/Blueprints/Characters/BP_GN_PlayerCharacter
Content/GnarlyNutmeg/Blueprints/Ball/BP_SoccerBall
Content/GnarlyNutmeg/Blueprints/Goals/BP_GoalTrigger
Content/GnarlyNutmeg/Blueprints/Arena/BP_ArenaBoundary
Content/GnarlyNutmeg/Blueprints/Gameplay/BP_DefenderDummy
Content/GnarlyNutmeg/UI/WBP_GN_HUD
Content/GnarlyNutmeg/Materials/M_Turf_Prototype
Content/GnarlyNutmeg/Materials/M_Ball_Prototype
Content/GnarlyNutmeg/Input/IMC_GnarlyNutmeg
Content/GnarlyNutmeg/Input/IA_Shoot
Content/GnarlyNutmeg/Input/IA_Nutmeg
Content/GnarlyNutmeg/Input/IA_Sprint
Content/GnarlyNutmeg/Input/IA_ResetBall
```

## Docs folder layout

Outside Unreal Content, create:

```text
Docs/
  DEVLOG.md
  BUILD_NOTES.md
  MCP_NOTES.md
  MARKETING_CLIPS.md
  BUGS.md
  NEXT_STEPS.md
```

## Why this structure matters

Unreal projects become messy quickly. Claude should keep everything for this prototype under `Content/GnarlyNutmeg` so Chris can find it easily.

## Naming convention examples

Good:

- `BP_SoccerBall`
- `BP_GoalTrigger`
- `WBP_GN_HUD`
- `M_Turf_Prototype`
- `LVL_TestArena`

Bad:

- `NewBlueprint3`
- `test2_final`
- `soccerthing`
- `copy_of_goal_REALFINAL`
