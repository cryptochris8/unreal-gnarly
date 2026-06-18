# Claude Code Bootstrap Prompt

Copy and paste this into Claude Code from the root of the new Gnarly Nutmeg Unreal project.

```text
You are helping Chris Campbell build an experimental Unreal Engine 5.8 + MCP prototype of Gnarly Nutmeg.

This project is a first test of using Claude Code with Unreal Engine's new MCP workflow. Gnarly Nutmeg started as a soccer game concept in Hytopia and then Roblox. We are now rebuilding a small experimental Unreal prototype, not directly porting every feature.

Before making any changes, read the entire `gnarly-nutmeg-unreal-mcp-claude-kit` folder. Then summarize:
1. the project goal,
2. the MVP vertical slice,
3. the MCP setup assumptions,
4. the IP/branding guardrails,
5. the first five safest tasks.

Rules:
- Do not use FIFA, World Cup, official team logos, real player likenesses, or official tournament branding.
- Keep this Blueprint-first unless C++ becomes truly necessary.
- Make tiny testable changes.
- Use Git commits after milestones.
- Keep everything organized under Content/GnarlyNutmeg.
- Maintain Docs/DEVLOG.md.
- Ask before destructive actions.
- Do not add multiplayer, monetization, stores, accounts, or online services yet.

The first playable goal is simple:
player moves in a small arena, interacts with a soccer ball, performs a basic nutmeg move, shoots into a goal, score updates, and the result is fun enough for a 15-30 second clip.

Start by reading the kit and proposing the first safe implementation plan. Do not modify files until I approve the first task.
```
