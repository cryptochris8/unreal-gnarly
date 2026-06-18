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
4. Run the `MCP_Test_Cube` smoke test below.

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
- **⚠️ No turnkey world-building tools.** The shipped toolsets do **not** include generic
  "spawn actor into level", "create Blueprint", or "create material" tools. So the kit's assumption
  that MCP would place actors / author Blueprints does **not** hold for stock UE 5.8.
  → World-building must come from the **editor directly** and/or **Python editor scripting**
  (`PythonScriptPlugin` is present; `unreal` Python API can spawn actors and create assets).
- **Likely workflow:** *hybrid* — MCP for inspect / select / camera / **PIE control** / **screenshot capture**
  (great for the clip goal) + domain config (Physics/Niagara/UMG/GameplayTags); **Python** for creating
  the arena, ball, goal, and other assets; manual Blueprint graph work where needed.

> Decision pending (see `Docs/NEXT_STEPS.md`): which toolset plugins to enable, and how much to
> lean on Python vs manual editor for world-building.

## Planned MCP setup sequence (from the kit)

1. **Install UE 5.8** and launch once to confirm it opens.
2. **Create the project** — Third Person / Blueprint-first / Starter Content on / Raytracing off / `GnarlyNutmegUE_MCP_Prototype`.
3. **Enable the MCP plugin** — Edit > Plugins, search `MCP`, `Model Context Protocol`, `AI`, `LLM`; enable the official plugin; restart editor; look for settings under Project/Editor Settings.
4. **Launch Claude Code from the project root** (not inside engine folders); confirm Unreal MCP tools are visible.
5. **MCP usage preconditions** — only operate after: project is under Git, current level is saved, task is understood, and the operation is small + reversible.
6. **Run the smoke test** (below).

## First smoke test — REVISED (read-only, no spawn tool exists)

The kit's original `MCP_Test_Cube` test assumed MCP could *place* an actor — but stock UE 5.8
has no actor-spawn tool (see capability section above). Revised reversible smoke test using
`EditorToolset` (requires that plugin enabled + editor restart):

1. `tools/list` → confirm `EditorToolset` tools are present.
2. `GetVisibleActors` / `GetSelectedActors` — read the current level (no mutation).
3. `GetCameraTransform`, then `SetCameraTransform` to nudge the view, then set it back (reversible).
4. `CaptureViewport` — grab a screenshot (proves we can capture clips later).
5. `StartPIE` then `StopPIE` — prove we can drive play-in-editor.

All read-only or trivially reversible. If these work, the MCP control loop is proven; world-building
then proceeds via Python/editor. (A true "spawn `MCP_Test_Cube`" test is only possible once we add
a spawn capability via Python or a custom toolset.)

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

## Results log (fill in once connected)

| Date | MCP action attempted | Tool/command used | Result | Reversible? | Notes |
| --- | --- | --- | --- | --- | --- |
| _pending_ | _UE 5.8 not installed; no Unreal MCP connected yet_ | — | — | — | — |
