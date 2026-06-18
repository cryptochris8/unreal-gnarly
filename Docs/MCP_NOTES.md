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

## Planned MCP setup sequence (from the kit)

1. **Install UE 5.8** and launch once to confirm it opens.
2. **Create the project** — Third Person / Blueprint-first / Starter Content on / Raytracing off / `GnarlyNutmegUE_MCP_Prototype`.
3. **Enable the MCP plugin** — Edit > Plugins, search `MCP`, `Model Context Protocol`, `AI`, `LLM`; enable the official plugin; restart editor; look for settings under Project/Editor Settings.
4. **Launch Claude Code from the project root** (not inside engine folders); confirm Unreal MCP tools are visible.
5. **MCP usage preconditions** — only operate after: project is under Git, current level is saved, task is understood, and the operation is small + reversible.
6. **Run the smoke test** (below).

## First reversible smoke test — `MCP_Test_Cube`

Do this before any prototype work, to prove the connection is safe and reversible:

1. Read the open Unreal project state.
2. List level actors.
3. Create/place one simple cube named **`MCP_Test_Cube`**.
4. Save the level.
5. Delete the cube after confirming the test worked.

If that works cleanly, proceed to the MVP phases (see `Docs/NEXT_STEPS.md`).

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
