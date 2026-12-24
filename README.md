<div align="center">

# UltLive

**Unity 运行时实时编辑器**

附加到正在运行的 Unity 游戏（Mono / IL2CPP），实时查看和修改对象、调用方法、打补丁、追踪调用、编辑场景，并用 Lua 脚本把这一切自动化。

[![Release](https://img.shields.io/github/v/release/iwanttobenameless/UltliveTool?style=flat-square&label=release)](https://github.com/iwanttobenameless/UltliveTool/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D6?style=flat-square)](#系统要求)
[![Unity](https://img.shields.io/badge/Unity-Mono%20%7C%20IL2CPP-222222?style=flat-square)](#功能特性)
[![.NET](https://img.shields.io/badge/.NET-8%20Desktop%20Runtime-512BD4?style=flat-square)](#系统要求)

**[下载最新版本](https://github.com/iwanttobenameless/UltliveTool/releases/latest)** · [问题反馈](https://github.com/iwanttobenameless/UltliveTool/issues) · [更新日志](https://github.com/iwanttobenameless/UltliveTool/releases)

**简体中文** · [English](README_EN.md)

</div>

> **闭源说明**：UltLive 以闭源方式分发。本仓库只提供使用说明与发行版下载，不包含源代码。

## UltLive 是什么

UltLive 是一个 Windows 桌面端的 Unity 游戏运行时编辑器。它把一段注入载荷加载进游戏进程，通过界面（或者通过 MCP 让 AI 助手）直接操作游戏里的托管对象和原生对象：

- **Mono / IL2CPP 双后端**：不需要游戏源代码，也不需要游戏提供调试符号；
- **实时生效**：改字段、调方法、打补丁、追踪调用之后，不用重启游戏；
- **可保存、可自动化**：支持烘焙、Lua 脚本、代码生成和 MCP 工具。

## 功能特性

| 模块 | 能做什么 |
| --- | --- |
| 双后端 | 同时支持 **Mono** 与 **IL2CPP** 游戏，自动识别；支持 x64 以及 32 位（x86）IL2CPP 游戏 |
| 浏览与检查 | 按镜像 → 类 → 方法浏览；字段、属性、结构体、数组、枚举内联展开与编辑；对象查找器；多标签对象检查器；引用关系与反向查找 |
| 实时读写 | 静态 / 实例字段、属性、结构体成员直接改写；支持布尔、整数、浮点、字符串、枚举、对象引用、数组等类型 |
| 方法调用 | 任意方法，参数可选，调用 1–50 次，支持主线程泵或后台线程，并显示结果与耗时 |
| 补丁 | 返回常量、NOP、重定向到另一方法、字节钩子、Lua 方法体替换；补丁器统一管理「启用 / 禁用 / 取消」 |
| 追踪 | 捕获参数与调用者；命中日志、方法染色、调用频率曲线；支持整类追踪与准断点 |
| 内存与监视 | 数值扫描、非数值扫描（字节 / 字符串 / 指针）、指针扫描、内存读改写与还原；监视字段变化；性能采样 |
| 场景编辑 | 运行时场景树增删改对象与组件；三栏视图 + 实时画面预览（共享纹理，支持 D3D11 / D3D12）；位置 / 旋转 / 缩放 Gizmo |
| Lua 脚本 | 内置 MoonSharp 沙箱（无文件、注册表、进程访问）；`unity` API 覆盖浏览、读写、调用、补丁、追踪、场景、资源与界面；支持脚本库、脚本包、`.assets` 资源包、Lua 窗口与 `on_call` 方法体钩子 |
| 烘焙 | 把运行期补丁、冻结、资源替换与 Lua 脚本固化到游戏副本（Mono 改 IL，IL2CPP 改机器码），生成可脱离工具独立运行的副本 |
| 转储与代码生成 | 按镜像导出类、字段、属性、方法（txt / json / csv / cs）；把本次会话的写入与补丁导出成 Lua、C# 或 BepInEx 插件 |
| AI / MCP | 内置 MCP 服务端 `UltMcp.exe`，提供 296 个工具、`ultlive://lua/docs` 资源与提示词；支持自动 / 纯前端 / 纯后端三种模式 |
| 其他 | 多会话、窗口贴靠、会话快照自动恢复、游戏数据继承、中英双语界面、自动检查更新 |

## 下载与安装

前往 **[Releases](https://github.com/iwanttobenameless/UltliveTool/releases/latest)** 下载最新版本：

| 文件 | 说明 |
| --- | --- |
| `UltLiveTool.exe` | 主程序，单文件版，需要 [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) |
| `UltMcp.exe` | 可选：MCP 服务端，供 AI 助手接入 |

1. 下载并移动到任意目录。
2. 双击 `UltLiveTool.exe` 启动。
3. 没有安装 .NET 8 Desktop Runtime 时，程序会在启动时提示；需安装运行库

## 快速上手

1. **启动工具**：窗口会列出当前拥有可见窗口的应用进程（后台服务不会出现在列表里）。
2. **附加游戏**：找到游戏进程，双击或点「附加并进入」。Mono / IL2CPP 会自动识别。
3. **开始操作**：在顶部切换到需要的功能页：

   - **工具**：镜像 → 类 → 方法浏览；静态字段、实例字段、属性读写；方法调用；对象查找器与多标签检查器。
   - **脚本**：Lua 脚本库、编辑器、运行与停止、API 文档导出。
   - **追踪器**：管理追踪，查看命中日志与调用频率。
   - **补丁器**：管理补丁的启用、禁用与取消。
   - **转储器**：按镜像导出类型信息（txt / json / csv / cs）。
   - **场景编辑**：三栏界面（场景树 / 实时画面 / 属性面板），用 Gizmo 移动、旋转、缩放对象。
   - **以及更多**: ...

工具栏右上角可以切换进程或断开连接。所有修改默认只作用于当前游戏进程的运行内存——重启游戏后失效，场景编辑的改动在切换场景或加载后失效；需要保留时请使用固化 / 烘焙。

## 接入 AI 助手（MCP）

工具自带 MCP 服务端 `UltMcp.exe`（stdio 传输），把浏览、读写、调用、补丁、追踪、场景、扫描、固化等能力暴露给支持 MCP 的 AI 客户端。

- **DeepSeek Harness**：打开「设置 → MCP 接入」，点击「一键接入 DeepSeek Harness」，然后重启 DeepSeek Harness 即可。
- **其他 MCP 客户端**：把 `UltMcp.exe` 配置为 stdio 服务端，例如：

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

「设置」里的 MCP 模式决定它如何连接正在运行的工具：**自动**（有窗口时驱动界面，否则直连 agent）、**纯前端**（只驱动窗口）、**纯后端**（只连 agent，不需要窗口）。

## 系统要求

- Windows 10 / Windows 11（x64）
- [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0)（仅单文件版 `UltLiveTool.exe` 需要；`full/` 版本不需要）
- 工具需要与目标游戏相同或更高的权限
- 仅支持 Unity 游戏（Mono / IL2CPP）；IL2CPP 游戏需保留 `il2cpp_*` 导出（绝大多数 Unity 游戏默认保留）

## 已知限制

- 补丁、重定向、字节钩子、Lua 方法体和追踪共用方法入口字节，同一方法同一时间只能使用其中一种，工具会提示冲突。
- 追踪堆栈只解析工具已知的方法地址，不是完整的符号化调用栈。
- 大量追踪、扫描或场景操作会占用游戏线程、影响帧率，用完建议及时停止。
- 带内核级反作弊（PPL 保护）的游戏无法附加。
- 32 位（x86）IL2CPP 游戏不支持固化 / 烘焙。
- 工具更新后，建议先重启游戏再重新附加（旧版本的注入载荷不会自动卸载）。

## 常见问题

**启动后看不到窗口？**
程序启动会把每一步写到 `ui-startup.log`（exe 同目录，同时写一份到 `%LOCALAPPDATA%\UltLive\ui-startup.log`）。先看日志最后一行。

**附加失败 / 拒绝访问（错误 5）？**
游戏以管理员身份运行时，工具也需要以管理员身份运行（启动时会提示「以管理员身份重启」）。带内核级反作弊的游戏无法附加。

**改完重启游戏就没了？**
运行期修改只在游戏内存里生效。需要保留请使用固化 / 烘焙或代码生成。

**改完时游戏卡顿？**
批量操作会间歇性占用游戏主线程，卡顿属正常现象。

**检查更新失败？**
工具会定期检查 GitHub Releases；网络不通或发行版不存在时，会在窗口左上角弹出提示，不影响使用。

**数据存在哪里？怎么卸载？**
配置与脚本等数据保存在 `%APPDATA%\UltLive\`，日志与注入载荷位于 `%LOCALAPPDATA%\UltLive\` 等可写目录。删除程序目录以及这两个数据目录即可清理。

## 更新

工具启动后会自动检查 GitHub 上的最新发行版：

- 发现新版本时弹窗提示，可以选择「更新」（在浏览器打开发行版页面）、「今天不要提醒我」或「暂不更新」；
- 检查失败（网络不畅、发行版不存在等）时在窗口左上角弹出提示，稍后自动重试。

## 使用须知

- UltLive 面向**单机游戏、自有程序与本地调试**。请勿用于在线多人游戏、绕过反作弊或破坏公平性的用途。
- 修改游戏可能造成存档损坏、游戏崩溃等问题，使用本工具的风险由使用者自行承担。
- 请遵守目标游戏的用户协议与当地法律法规。

## 反馈与仓库说明

- 问题反馈、功能建议请提交到 [Issues](https://github.com/iwanttobenameless/UltliveTool/issues)，并附上游戏名称、Unity 运行时类型（Mono / IL2CPP）和相关日志。
- 本仓库仅用于发布编译产物、使用文档与问题反馈，**源代码不公开**。
- 重新打包、再分发与商用均遵循下方「许可证」一节；再分发时请保留版权声明与许可证声明。
- 更新日志与历史版本见 [Releases](https://github.com/iwanttobenameless/UltliveTool/releases)。

## 许可证

UltLive 以 [MIT License](LICENSE) 发布。你可以自由使用、复制、修改、合并、发布、分发、再许可和/或销售本软件（包括编译产物），只需在副本中保留版权声明与许可证声明。

工具内打包的第三方组件（Newtonsoft.Json、MoonSharp、Gee.External.Capstone / Capstone、AvalonEdit、.NET 运行时等）遵循各自的许可证，详见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) 与 `licenses/` 目录。分发编译产物时请随附这些声明。
