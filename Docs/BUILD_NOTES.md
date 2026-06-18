# BUILD_NOTES — Environment & build assumptions

Honest current state (2026-06-17): **UE 5.8 is not installed yet** and **no `.uproject` exists**.
These are the target assumptions for when Chris sets the project up.

## Target build configuration

| Setting | Value |
| --- | --- |
| Engine | Unreal Engine **5.8** |
| Platform | Windows-first (Windows 10/11) |
| Template | Games > **Third Person** |
| Project type | **Blueprint**-first (C++ only later, if a system proves stable) |
| Starter Content | **On** |
| Raytracing | **Off** for first test (keep lighting simple) |
| Project name | `GnarlyNutmegUE_MCP_Prototype` |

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

## Pending install checklist

- [ ] Install **Unreal Engine 5.8** (Epic Games Launcher > Library); launch once to confirm.
- [ ] Create `GnarlyNutmegUE_MCP_Prototype` (Third Person / Blueprint / Starter Content on / Raytracing off).
- [ ] Enable the official **Unreal MCP plugin** (Edit > Plugins), restart editor.
- [ ] (Later, if/when C++ is needed) Install **Visual Studio 2022** with the two C++ workloads above.

> Ask Chris before: changing engine version, converting to C++, installing third-party plugins,
> importing large Marketplace/Fab packs, or changing packaging settings.
