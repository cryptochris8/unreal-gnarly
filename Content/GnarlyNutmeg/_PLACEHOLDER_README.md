# Gnarly Nutmeg - Content Skeleton (PLACEHOLDER)

This folder tree is a **pre-created skeleton** for the *Gnarly Nutmeg Unreal MCP
Prototype* (Unreal Engine 5.8). It was scaffolded **before** Unreal Engine was
installed, so it currently contains only empty placeholder folders (each kept in
git via a `.gitkeep` file).

## Read this first

- **Real assets are created inside the Unreal Editor**, not by hand. This is a
  **Blueprint-first** prototype (per the kit setup guide): build with Blueprints
  for fast iteration, and only move to C++ once a system proves stable.
- **Nothing in this tree should be hand-edited as a binary.** Unreal assets
  (`.uasset`, `.umap`) are binary files authored by the editor (or via the MCP
  workflow). Do not attempt to create or edit them as text.
- The `.gitkeep` files are placeholders only. They will be deleted/ignored once
  real assets land in each folder.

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

Keep everything for this prototype under `Content/GnarlyNutmeg/` so it stays
easy to find.
