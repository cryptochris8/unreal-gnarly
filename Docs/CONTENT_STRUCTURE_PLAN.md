# Gnarly Nutmeg — Content Structure Plan

The **target** content layout for the *Gnarly Nutmeg* prototype, to be created
inside **`GnarlyNutmegUE_MCP1/Content/GnarlyNutmeg/`** during Phase 1. The early
empty-placeholder scaffold was retired once the real UE project (`GnarlyNutmegUE_MCP1`)
was created — this doc preserves the planned asset-per-folder map.

## Read this first

- **Real assets are created inside the Unreal Editor (or via MCP)**, not by hand.
  This is a **Blueprint-first** prototype: build with Blueprints for fast
  iteration, and only move to C++ once a system proves stable.
- **Nothing here should be hand-edited as a binary.** Unreal assets (`.uasset`,
  `.umap`) are binary files authored by the editor. Do not create or edit them as text.
- UE only shows folders in the Content Browser once they contain an asset, so
  create each folder in-editor as you add its first asset (don't pre-make empty dirs).

## Planned assets per subfolder

Drawn from the kit's "Recommended initial assets" list
(`07_unreal_project_structure.md`):

| Folder | Planned asset(s) |
| --- | --- |
| `Blueprints/Characters/` | `BP_GN_PlayerCharacter` |
| `Blueprints/Ball/` | `BP_SoccerBall` |
| `Blueprints/Goals/` | `BP_GoalTrigger` |
| `Blueprints/Arena/` | `BP_ArenaBoundary` |
| `Blueprints/Gameplay/` | `BP_DefenderDummy` |
| `Blueprints/UI/` | `WBP_GN_HUD` |
| `Maps/` | `LVL_TestArena` |
| `Materials/` | `M_Turf_Prototype`, `M_Ball_Prototype` |
| `Meshes/` | imported/prototype static meshes (ball, arena, goals) |
| `Audio/` | SFX / music cues (kick, goal, whistle) |
| `VFX/` | Niagara systems (goal celebration, dust, trails) |
| `Data/` | DataAssets / DataTables (tuning, gameplay config) |
| `Input/` | `IMC_GnarlyNutmeg`, `IA_Shoot`, `IA_Nutmeg`, `IA_Sprint`, `IA_ResetBall` |
| `Prototypes/` | throwaway experiments / scratch assets |

## Naming convention

Follow the kit's conventions:

- Good: `BP_SoccerBall`, `BP_GoalTrigger`, `WBP_GN_HUD`, `M_Turf_Prototype`, `LVL_TestArena`
- Bad: `NewBlueprint3`, `test2_final`, `soccerthing`, `copy_of_goal_REALFINAL`

Keep everything for this prototype under `GnarlyNutmegUE_MCP1/Content/GnarlyNutmeg/`
so it stays easy to find and separate from the default Third Person template content.
