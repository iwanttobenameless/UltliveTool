<div align="center">

# UltLive

**Unity runtime live editor**

Attach to a running Unity game (Mono / IL2CPP) to inspect and modify objects, invoke methods, apply patches, trace calls, edit scenes, and automate it all with Lua scripts — live.

[![Release](https://img.shields.io/github/v/release/iwanttobenameless/UltliveTool?style=flat-square&label=release)](https://github.com/iwanttobenameless/UltliveTool/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D6?style=flat-square)](#system-requirements)
[![Unity](https://img.shields.io/badge/Unity-Mono%20%7C%20IL2CPP-222222?style=flat-square)](#features)
[![.NET](https://img.shields.io/badge/.NET-8%20Desktop%20Runtime-512BD4?style=flat-square)](#system-requirements)

**[Download the latest version](https://github.com/iwanttobenameless/UltliveTool/releases/latest)** · [Issues](https://github.com/iwanttobenameless/UltliveTool/issues) · [Changelog](https://github.com/iwanttobenameless/UltliveTool/releases)

[简体中文](README.md) · **English**

</div>

> **Closed source**: UltLive is distributed as a closed-source tool. This repository only provides documentation and release downloads; it does not contain source code.

## What is UltLive

UltLive is a Windows desktop runtime editor for Unity games. It injects a payload into the game process so you can directly operate on managed and native objects — from the UI, or through MCP from an AI assistant:

- **Mono / IL2CPP dual backend**: no game source code or debug symbols required;
- **Live**: changed fields, invoked methods, patches, and traces take effect without restarting the game;
- **Saveable and automatable**: baking, Lua scripts, code generation, and MCP tools.

## Features

| Module | What it does |
| --- | --- |
| Dual backend | Supports both **Mono** and **IL2CPP** games, detected automatically; supports x64 and 32-bit (x86) IL2CPP games |
| Browsing & inspection | Browse image → class → method; inline expand and edit fields, properties, structs, arrays, and enums; object finder; multi-tab object inspector; references and reverse lookup |
| Live read/write | Rewrite static / instance fields, properties, and struct members directly; supports bool, integer, float, string, enum, object reference, array, and more |
| Method calls | Any method, optional arguments, 1–50 calls, main-thread pump or background thread, with results and elapsed time |
| Patching | Return constant, NOP, redirect to another method, byte hooks, Lua method-body replacement; the Patcher manages enable / disable / cancel in one place |
| Tracing | Capture arguments and callers; hit log, method coloring, call-rate chart; whole-class tracing and near-breakpoints |
| Memory & watch | Value scans, non-numeric scans (bytes / strings / pointers), pointer scans, memory read/write/restore; watch field changes; performance sampling |
| Scene editing | Add, remove, and edit objects and components in the live scene tree; three-pane layout + live viewport (shared texture, D3D11 / D3D12); position / rotation / scale gizmos |
| Lua scripting | Built-in MoonSharp sandbox (no file, registry, or process access); the `unity` API covers browsing, read/write, calls, patches, tracing, scenes, assets, and UI; script library, script packs, `.assets` resource packs, Lua windows, and `on_call` method-body hooks |
| Baking | Bake runtime patches, freezes, resource replacements, and Lua scripts into a copy of the game (Mono: IL patching, IL2CPP: machine-code patching) and get a copy that runs standalone without the tool |
| Dump & code generation | Export classes, fields, properties, and methods per image (txt / json / csv / cs); export this session's writes and patches as Lua, C#, or a BepInEx plugin |
| AI / MCP | Built-in MCP server `UltMcp.exe` with 296 tools, the `ultlive://lua/docs` resource, and prompts; automatic / UI-only / agent-only modes |
| Other | Multi-session, window docking, automatic workspace restore, game data inheritance, Chinese / English UI, automatic update check |

## Download & installation

Get the latest version from **[Releases](https://github.com/iwanttobenameless/UltliveTool/releases/latest)**:

| File | Description |
| --- | --- |
| `UltLiveTool.exe` | Main program, single-file build; requires the [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) |
| `UltMcp.exe` | Optional: MCP server for AI assistants |

1. Download it and move it to any folder.
2. Double-click `UltLiveTool.exe` to start.
3. If the .NET 8 Desktop Runtime is not installed, the program prompts at startup; install the runtime.

## Quick start

1. **Start the tool**: the window lists running applications that have a visible window (background services are not listed).
2. **Attach to the game**: find the game process and double-click it, or click "Attach and enter". Mono / IL2CPP is detected automatically.
3. **Get to work**: switch to the tab you need at the top:

   - **Tools**: image → class → method browsing; static fields, instance fields, and properties read/write; method calls; object finder and multi-tab inspector.
   - **Scripts**: Lua script library, editor, run and stop, API documentation export.
   - **Tracer**: manage traces, view the hit log and call rate.
   - **Patcher**: enable, disable, and cancel patches.
   - **Dumper**: export type information per image (txt / json / csv / cs).
   - **Scene editor**: three-pane layout (scene tree / live viewport / properties); move, rotate, and scale objects with the gizmo.
   - **And more**: ...

The top-right of the toolbar lets you switch processes or disconnect. By default all changes only apply to the running game process's memory — they are lost when the game restarts, and scene edits are lost when the scene changes or reloads. To keep changes, bake into a copy.

## Connecting AI assistants (MCP)

The tool ships with an MCP server, `UltMcp.exe` (stdio transport), exposing browsing, read/write, calls, patches, tracing, scenes, scans, and baking to MCP-capable AI clients.

- **DeepSeek Harness**: open "Settings → MCP access", click "Add to DeepSeek Harness", then restart DeepSeek Harness.
- **Other MCP clients**: configure `UltMcp.exe` as a stdio server, for example:

```json
{
  "mcpServers": {
    "ultlive": {
      "command": "C:\\path\\to\\UltMcp.exe",
      "args": []
    }
  }
}
```

The MCP mode in Settings decides how the server connects to the running tool: **Automatic** (drive the window when it is open, otherwise talk to the agent directly), **Window only** (front end, drives the window only), **Agent only** (back end, talks to the agent only; no window needed).

## System requirements

- Windows 10 / Windows 11 (x64)
- [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) (only the single-file `UltLiveTool.exe` needs it; the `full/` build does not)
- The tool needs the same or higher privileges as the target game
- Unity games only (Mono / IL2CPP); IL2CPP games must keep their `il2cpp_*` exports (kept by default in the vast majority of Unity games)

## Known limitations

- Patches, redirects, byte hooks, Lua method bodies, and traces share a method's entry bytes; only one of them can be active on a method at a time, and the tool reports the conflict.
- Trace stacks only resolve method addresses known to the tool; they are not fully symbolized call stacks.
- Heavy tracing, scanning, or scene operations occupy the game thread and hurt the frame rate; stop them when you are done.
- Games protected by kernel-level anti-cheat (PPL) cannot be attached to.
- 32-bit (x86) IL2CPP games do not support baking.
- After updating the tool, restart the game before attaching again (an old version's injected payload is not unloaded automatically).

## FAQ

**No window after launching?**
Startup writes each step to `ui-startup.log` (next to the exe, and also to `%LOCALAPPDATA%\UltLive\ui-startup.log`). Check the last line of the log first.

**Attach failed / access denied (error 5)?**
If the game runs as administrator, the tool must run as administrator too (at startup it offers "Restart as administrator"). Games protected by kernel-level anti-cheat cannot be attached to.

**Changes are gone after restarting the game?**
Runtime changes only live in the game's memory. To keep them, use bake or code generation.

**The game stutters while editing?**
Bulk operations intermittently use the game's main thread, so stuttering is normal.

**Update check failed?**
The tool periodically checks GitHub Releases. When the network is down or the release does not exist, a notice pops up in the top-left corner of the window and the tool keeps working.

**Where is data stored? How do I uninstall?**
Config and scripts live in `%APPDATA%\UltLive\`; logs and injected payloads live in writable locations such as `%LOCALAPPDATA%\UltLive\`. Delete the program folder and these two data folders to clean up.

## Updates

At startup the tool checks GitHub for the latest release:

- When a new version is found, a dialog offers "Update" (opens the release page in your browser), "Don't remind me today", or "Not now";
- When the check fails (network trouble, missing release, etc.), a notice pops up in the top-left corner of the window and the check retries later automatically.

## Usage notice

- UltLive is intended for **single-player games, your own programs, and local debugging**. Do not use it with online multiplayer games, to bypass anti-cheat, or to ruin fair play.
- Modifying a game may corrupt saves or crash it; you use this tool at your own risk.
- Respect the target game's terms of service and your local laws.

## Feedback & repository notes

- For bug reports and feature requests, use [Issues](https://github.com/iwanttobenameless/UltliveTool/issues) and include the game name, Unity runtime type (Mono / IL2CPP), and relevant logs.
- This repository only hosts compiled builds, documentation, and issue tracking; **the source code is not public**.
- Repackaging, redistribution, and commercial use are governed by the License below; keep the copyright and license notices when you redistribute.
- Changelogs and previous versions are on [Releases](https://github.com/iwanttobenameless/UltliveTool/releases).

## License

UltLive is released under the [MIT License](LICENSE). You may freely use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the software (including compiled builds), provided the copyright and license notices are kept in all copies.

Bundled third-party components (Newtonsoft.Json, MoonSharp, Gee.External.Capstone / Capstone, AvalonEdit, the .NET runtime, and others) remain under their own licenses; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) and the `licenses/` folder. Include those notices when you distribute compiled builds.
