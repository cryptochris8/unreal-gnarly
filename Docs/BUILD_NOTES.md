# BUILD_NOTES — Environment & build assumptions

Current state (2026-06-18): **UE 5.8.0 installed and project created.**
Project: **`GnarlyNutmegUE_MCP1`** at `C:\Users\chris\Unreal-Gnarly\GnarlyNutmegUE_MCP1\` (Third Person / Blueprint / Starter Content on / Raytracing off). EngineAssociation GUID `{E59F97F2-450C-5C57-0F4B-1C9C08E94088}`.

## Target build configuration

| Setting | Value |
| --- | --- |
| Engine | Unreal Engine **5.8** |
| Platform | Windows-first (Windows 10/11) |
| Template | Games > **Third Person** |
| Project type | **Blueprint**-first (C++ only later, if a system proves stable) |
| Starter Content | **On** |
| Raytracing | **Off** for first test (keep lighting simple) |
| Project name | `GnarlyNutmegUE_MCP1` (intended `_Prototype` suffix exceeded UE's name-length limit) |

### Why Third Person
- Immediate controllable character.
- Simplifies camera/movement testing.
- Conventional starting point for Claude + MCP.
- Easier to evolve into soccer dribbling than a blank project.

## Tooling confirmed present (probed 2026-06-17)

| Tool | Version | Status |
| --- | --- | --- |
| Git | 2.49.0.windows.1 | Present |
| Node.js | v24.15.0 | Present |
| Python | 3.13.7 | Present |

## Recommended for later (C++ phase)

- **Visual Studio 2022** with workloads:
  - *Desktop development with C++*
  - *Game development with C++*
- Only needed once a Blueprint system is converted to C++. Not required for the Blueprint-first MVP.
- Converting the Blueprint project to C++ is a guardrail item — **ask Chris before doing it.**

## Performance notes for first test

- Raytracing off.
- Keep lighting simple, avoid large asset packs, use placeholder meshes.
- Reduce editor scalability settings if hitching.
- Do not optimize heavily until the loop is fun.

## Install / setup checklist

- [x] Install **Unreal Engine 5.8.0** (Epic Games Launcher > Library). *(Reported `II-E1003` at 100% — see fix below; engine is fine.)*
- [x] Create `GnarlyNutmegUE_MCP1` (Third Person / Blueprint / Starter Content on / Raytracing off).
- [ ] Enable the official **Unreal MCP plugin** (Edit > Plugins), restart editor.
- [ ] Reconnect Claude Code so it can see Unreal MCP tools.
- [ ] (Later, if/when C++ is needed) Install **Visual Studio 2022** with the two C++ workloads above.

## Install troubleshooting log

### 2026-06-18 — `II-E1003` install error (RESOLVED)
- **Symptom:** Epic Launcher showed *Install Failed — Error Code II-E1003* at 100%. Later the editor warned: *"Visual C++ redistributable version 14.44.35211.0 is outdated. Please install version 14.50.35719.0 (or above)."*
- **Root cause:** UE 5.8 bundles VC++ runtime `14.50.35719`; machine had only `14.44.35211`. The Launcher's prerequisite-install step failed to upgrade it → `II-E1003`. The engine files themselves extracted completely (`ToolComplete.txt` present, full `Engine/` tree, `UnrealEditor.exe` present).
- **Fix:** Ran the bundled installer elevated: `Engine\Extras\Redist\en-us\vc_redist.x64.exe /install /quiet /norestart` → exit `3010` (success, restart to finalize). Registry now reports `v14.50.35719.00`. Editor launches and the warning clears after restart.
- **Note:** "Launch did nothing" was just slow first-launch (cold shader compile + asset-registry scan, ~60–90s with no visible window). A full reinstall was **not** needed.

> Ask Chris before: changing engine version, converting to C++, installing third-party plugins,
> importing large Marketplace/Fab packs, or changing packaging settings.
