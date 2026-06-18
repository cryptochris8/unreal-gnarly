# MCP_NOTES — Unreal MCP experiment log

## Current state (2026-06-18)

- **Plugin enabled:** Epic's official **`ModelContextProtocol`** plugin (Experimental), at
  `…/UE_5.8/Engine/Plugins/Experimental/ModelContextProtocol`. Shown in Plugins as **"Unreal MCP"**.
  (The other hit, "MCP Client Toolset", is unrelated — that makes UE a *client* of other MCP servers. Leave it OFF.)
- **Transport:** streamable **HTTP** via Unreal's built-in HTTP server, bound to localhost.
- **Endpoint (defaults, confirmed in plugin source `ModelContextProtocol.h`):**
  **`http://127.0.0.1:8000/mcp`** — port `8000`, path `/mcp`.
- **Server start:** `bAutoStartServer` defaults to **false**, so the HTTP server does **not**
  start on its own. Start it one of two ways:
  - **Per session now:** open the editor console (backtick `` ` `` or Output Log Cmd box) and run
    **`ModelContextProtocol.StartServer`** (optional `ModelContextProtocol.StartServer 8000`).
  - **Persistently:** Editor Preferences → *Model Context Protocol* → *Server* → tick
    **Auto Start Server**, then restart the editor (starts at module load).
  - CLI override available: `-ModelContextProtocolPort=N`.
- **Confirm listening:** editor log line `LogModelContextProtocol: Starting MCP server on port 8000`.
- **Tool model:** `bEnableToolSearch=true` (default) → `tools/list` exposes 3 meta-tools
  (`list_toolsets`, `describe_toolset`, `call_tool`); the model discovers/dispatches the rest on demand.
- **Claude Code side:** project **`.mcp.json`** at repo root points `unreal` → the endpoint above
  (`type: http`). Claude Code must be **restarted** to pick up a new `.mcp.json` server.
- A **Roblox MCP** (`Roblox_Studio`) is also present but is **unrelated** — do not use it here.

> Unreal MCP is Experimental. The plugin/menu/flow may change between UE builds — re-verify against
> the installed editor and Epic docs. Settings are stored per-project in `EditorPerProjectUserSettings`.

## Connect Claude Code (one-time)

1. In the editor, **start the MCP server** (console `ModelContextProtocol.StartServer`, or Auto Start + restart).
2. `.mcp.json` (already created) registers the `unreal` HTTP server at `http://127.0.0.1:8000/mcp`.
3. **Restart Claude Code** in this folder so it loads the new MCP server, then verify it lists the Unreal MCP tools.
4. Run the spawn round-trip smoke test below.

Alternative to `.mcp.json`: `claude mcp add --transport http unreal http://127.0.0.1:8000/mcp`

## ⭐ Capability reality — how UE 5.8 MCP actually works (verified 2026-06-18)

Investigated live against the running server (real `initialize` / `tools/list` / `call_tool`).

- **Tools are exposed via "toolsets."** The MCP server surfaces whatever `UToolsetDefinition`
  classes are registered in the **ToolsetRegistry**. Out of the box, only **`AgentSkillToolset`**
  is registered (4 tools: list/get/create/update "AgentSkills" — instruction assets, *not* editor ops).
- **The real capability toolsets ship as separate plugins** under
  `Engine/Plugins/Experimental/Toolsets/`, **disabled by default**. Enabling a toolset plugin
  registers its tools, which then appear via MCP after an editor restart. Available toolsets include:
  `EditorToolset`, `PhysicsToolsets`, `NiagaraToolsets`, `UMGToolSet`, `GASToolsets`,
  `GameplayTagsToolset`, `GameFeaturesToolset`, `StateTreeToolset`, `SemanticSearchToolset`,
  `PCGToolset`, `MVVMToolset`, `DataRegistryToolset`, `AnimationAssistantToolset`,
  `SlateInspectorToolset`, `PluginToolset`, `ConfigSettingsToolset`, `WorldConditionsToolset`,
  `AIModuleToolset`, `ConversationToolset`, `DataflowAgent`, `AutomationTestToolset`.
  **`AllToolsets`** is an aggregator that enables all of them (EditorOnly, Experimental).
- **`EditorToolset`** (most relevant) exposes: `GetSelectedActors`, `SelectActors`, `GetVisibleActors`,
  `FocusOnActors`, `GetCameraTransform`/`SetCameraTransform`, `CaptureViewport`/`CaptureEditorImage`
  (screenshots), `ScreenCoordsToWorld`/`WorldPosToScreenCoords`, `GetContentBrowserPath`/`SetContentBrowserPath`,
  `OpenEditorForAsset`/`GetOpenAssets`/`GetSelectedAssets`/`SelectAssets`, `SearchCVars`,
  **`StartPIE`/`StopPIE`**.
- **✅ World-building tools ARE available (corrected 2026-06-18).** The earlier "no spawn / no create"
  conclusion only looked at the C++ `EditorToolset` (which indeed just *selects* actors). With
  `AllToolsets` on, the server also registers the **Python `editor_toolset.*` family**, which DOES
  spawn actors and create assets:
  - **`SceneTools`** — `add_to_scene_from_class`, `add_to_scene_from_asset` (spawn), `remove_from_scene`
    (delete), `load_level`, `get_current_level`, `find_actors`, `create_level_instance`, `merge_actors`,
    `trace_world`, outliner folder ops.
  - **`AssetTools`**, **`BlueprintTools`**, **`MaterialTools`** / **`MaterialInstanceTools`**,
    **`StaticMeshTools`** / **`SkeletalMeshTools`**, **`TextureTools`**, **`DataTableTools`** /
    **`CurveTableTools`** / **`DataAssetTools`** / **`StringTableTools`**, **`PrimitiveTools`**
    (add primitive geometry to actors), **`ObjectTools`** (list/get/set any UObject property).
  - Plus domain editing suites: Niagara (full system editing), UMG (widget trees), GAS, PCG,
    Sequencer/animation, Physics assets, GameplayTags, ConfigSettings, plugins, Slate UI automation.
- **Workflow (updated 2026-06-18): MCP-first.** Build via MCP `editor_toolset.*` tools where one exists;
  fall back to **Unreal Python** (`unreal` API) only for gaps; manual Blueprint *graph* work + Claude
  guidance for logic and feel. MCP also drives inspect / camera / **PIE** / **screenshot capture** + config.

> Decision (2026-06-18): **AllToolsets enabled**; **MCP-first world-building**, Python as fallback.
> Capability and the actor spawn→delete round-trip verified live — see the results log below.

## Planned MCP setup sequence (from the kit)

1. **Install UE 5.8** and launch once to confirm it opens.
2. **Create the project** — Third Person / Blueprint-first / Starter Content on / Raytracing off / `GnarlyNutmegUE_MCP_Prototype`.
3. **Enable the MCP plugin** — Edit > Plugins, search `MCP`, `Model Context Protocol`, `AI`, `LLM`; enable the official plugin; restart editor; look for settings under Project/Editor Settings.
4. **Launch Claude Code from the project root** (not inside engine folders); confirm Unreal MCP tools are visible.
5. **MCP usage preconditions** — only operate after: project is under Git, current level is saved, task is understood, and the operation is small + reversible.
6. **Run the smoke test** (below).

## First smoke test — PASSED (actor spawn→delete round-trip, 2026-06-18)

The kit's original `MCP_Test_Cube` idea — spawn an actor via MCP — turned out to be **possible after
all** (the earlier "no spawn tool" revision was wrong). Verified live via `SceneTools`:

1. `list_toolsets` → ~50 toolsets present (EditorToolset, editor_toolset.*, Physics, Niagara, …). ✅
2. `get_current_level` → `/Game/ThirdPerson/Lvl_ThirdPerson` (read live project state). ✅
3. `add_to_scene_from_asset` (`/Engine/BasicShapes/Cube`, name `MCP_RoundTripTest_Cube`) → created
   `StaticMeshActor_UAID_…` in PersistentLevel. ✅
4. `find_actors` "MCP_RoundTripTest" → returned the spawned actor (confirmed in world). ✅
5. `remove_from_scene` → `true`; `find_actors` again → `[]` (clean). Level not saved → zero net change. ✅

The MCP build+inspect loop is proven. Read-only `EditorToolset` checks (GetVisibleActors, camera
get/set, CaptureViewport, Start/Stop PIE) remain useful for inspection/clip capture but are no longer
the *only* option — MCP can mutate the world directly.

> Gotcha: `call_tool` wants the **bare** `tool_name` (e.g. `get_current_level`) with `toolset_name`
> passed separately. Passing the fully-qualified `editor_toolset.toolsets.scene.SceneTools.get_current_level`
> as `tool_name` fails with "Unknown tool".

## Good MCP tasks (use it for these)

- "Create a simple goal collision volume."
- "Place four boundary walls around the test arena."
- "List all Blueprints in `Content/GnarlyNutmeg`."
- "Create a material instance for bright turf."
- List project assets / check level actors / set transforms / place simple actors / collect logs.

## Bad MCP tasks (do NOT use it for these)

- "Build the entire game." / "Make it AAA." / "Import everything and fix it." / "Create full multiplayer."
- Mass-deleting assets, converting the whole project to C++, importing huge asset packs,
  rewriting major systems, changing engine files, modifying plugins, packaging builds,
  automated marketplace purchases.

## Results log

| Date | MCP action attempted | Tool/command used | Result | Reversible? | Notes |
| --- | --- | --- | --- | --- | --- |
| 2026-06-18 | List toolsets | `list_toolsets` | ✅ ~50 toolsets | n/a | EditorToolset + editor_toolset.* + Physics/Niagara/UMG/GAS/Sequencer/… |
| 2026-06-18 | Read current level | `SceneTools.get_current_level` | ✅ `/Game/ThirdPerson/Lvl_ThirdPerson` | n/a | Live project state |
| 2026-06-18 | Spawn cube | `SceneTools.add_to_scene_from_asset` | ✅ StaticMeshActor created | yes | `/Engine/BasicShapes/Cube` at (0,0,300) |
| 2026-06-18 | Confirm present | `SceneTools.find_actors` | ✅ found 1 | n/a | name contains "MCP_RoundTripTest" |
| 2026-06-18 | Delete cube | `SceneTools.remove_from_scene` | ✅ `true` | — | round-trip cleanup |
| 2026-06-18 | Confirm gone | `SceneTools.find_actors` | ✅ `[]` | n/a | level clean; not saved → no net change |
