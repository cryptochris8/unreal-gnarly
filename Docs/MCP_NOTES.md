# MCP_NOTES — Unreal MCP experiment log

## Current state (2026-06-17) — honest

- **No Unreal MCP server is connected.** The official Unreal MCP plugin requires UE 5.8,
  which is **not installed yet**.
- A **Roblox MCP** (`Roblox_Studio`) is present in this Claude Code session, but it is
  **unrelated** to this Unreal project and must not be used for Gnarly Nutmeg Unreal work.
- All MCP steps below are **pending Chris installing UE 5.8, creating the project, and
  enabling + connecting the Unreal MCP plugin.**

> Unreal MCP support is new and experimental. Verify exact setup steps against the
> installed UE 5.8 editor, Epic docs, and the plugin UI before assuming a command or
> config path is final. Do not substitute an unofficial plugin without Chris's approval.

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
