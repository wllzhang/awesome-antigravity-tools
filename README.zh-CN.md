<!-- 由 scripts/generate_docs.py 基于 data/tools.json 自动生成 — 请勿直接手动编辑 -->

# Awesome Antigravity Tools (Google Antigravity 生态工程工具排行精选榜) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.zh-CN.md)
[![收录工具数](https://img.shields.io/badge/精选收录-102%20%E4%B8%AA%E5%B7%A5%E5%85%B7-4285F4.svg)](#目录)
[![每日健康巡检](https://github.com/wllzhang/awesome-antigravity-tools/actions/workflows/health-check.yml/badge.svg)](https://github.com/wllzhang/awesome-antigravity-tools/actions/workflows/health-check.yml)
[![巡检状态](https://img.shields.io/badge/巡检状态-97/102%20%E6%B4%BB%E8%B7%83%20%2895%25%29-brightgreen)](health_report.zh-CN.md)
[![Antigravity](https://img.shields.io/badge/Google-Antigravity-4285F4.svg?logo=google)](https://antigravity.google)

> 由 Schema 严格校验、按数据客观排行的 **Google Antigravity 开源工程工具目录**，涵盖原生插件、IDE 扩展、底层修复、多账号管理与协议网关（同样欢迎深度支持 Antigravity 的高质量多平台工具）。

[🌐 交互式网页目录](https://wllzhang.github.io/awesome-antigravity-tools/?lang=zh) · [📊 横向对比矩阵](COMPARISON.md) · [🤖 LLMs.txt](https://wllzhang.github.io/awesome-antigravity-tools/llms.txt) · [English Documentation](README.md) · [贡献指南](CONTRIBUTING.zh-CN.md) · [每日健康与清退报告](health_report.zh-CN.md) · [提交新工具](https://github.com/wllzhang/awesome-antigravity-tools/issues/new/choose)

---

## 🎯 收录原则：客观门槛、数据排行、可执行工程

本榜单聚焦**真实活跃的开源可执行工程软件**（过滤纯 `SKILL.md` 提示词合集与长期停更项目），对 Antigravity 原生工具及提供专门支持的高质量多平台工具一视同仁：
- **客观硬门槛**：`Stars ≥ 50`、近 `90` 天活跃推送、具备可执行代码主语言（仅官方 `google-antigravity`/`google-deepmind` 仓库及维护者核心修复豁免）。
- **确定性排行**：按 4 大客观架构分类组织，类内依据每日巡检数据（`scripts/health-check.py`）按 Stars 与健康分自动排序，默认展示 Top 6 并自动折叠后续项目。
- **中立索引声明**：本列表仅作客观开源项目索引，不代表 Google 官方背书；使用任何第三方工具前请自行评估安全性、兼容性及服务条款。

> **生态脉搏**：共收录 `102` 款工具（`4` 个分类）· 合计 `544.3k` Stars · `97/102` 活跃（`95.1%`）· 平均健康分：`90.3/100`（[完整巡检报告](health_report.zh-CN.md)）

---

## 目录

- [🏆 全生态热门 Top 10](#-全生态热门-top-10)
- [🚀 官方套件 (3)](#-官方套件)
- [🔌 外部协议客户端与 API 网关 (33)](#-外部协议客户端与-api-网关)
- [🛠️ 多账号与系统级运维 (20)](#️-多账号与系统级运维)
- [🧩 原生插件、界面扩展与遥测看板 (46)](#-原生插件界面扩展与遥测看板)
- [🏷️ 项目徽章 (Badge)](#️-项目徽章-badge)
- [🤝 参与贡献](#-参与贡献)

---

## 🏆 全生态热门 Top 10

按每日自动化巡检采集的 GitHub Stars 与健康分客观排序（完整排名见 [对比矩阵](COMPARISON.md) 与 [交互式网页](https://wllzhang.github.io/awesome-antigravity-tools/?lang=zh)）。

| # | 项目 | 分类 | Stars | 健康分 | 标签 |
| :---: | :--- | :--- | :---: | :---: | :--- |
| 1 | [DSH Go](https://github.com/ccch1mneyyy/dsh-Go) | 🔌 外部协议客户端与 API 网关 | ★87,901 | **100**/100 | `Dart` `Mobile` `ACP` |
| 2 | [CodeGraph](https://github.com/colbymchenry/codegraph) | 🧩 原生插件、界面扩展与遥测看板 | ★81,580 | **96**/100 | `TypeScript` `Rust` `MCP` |
| 3 | [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 🔌 外部协议客户端与 API 网关 | ★61,588 | **100**/100 | `Go` `Gateway` `Proxy` |
| 4 | [wshobson/agents](https://github.com/wshobson/agents) | 🧩 原生插件、界面扩展与遥测看板 | ★44,326 | **100**/100 | `Python` `Plugin` `Compiler` |
| 5 | [Antigravity-Manager](https://github.com/lbjlaq/Antigravity-Manager) | 🛠️ 多账号与系统级运维 | ★35,973 | **93**/100 | `Desktop` `Rust` `Tauri` |
| 6 | [9router](https://github.com/decolua/9router) | 🔌 外部协议客户端与 API 网关 | ★33,839 | **100**/100 | `JavaScript` `Gateway` `Proxy` |
| 7 | [Cockpit Tools](https://github.com/jlcodes99/cockpit-tools) | 🛠️ 多账号与系统级运维 | ★23,121 | **88**/100 | `Rust` `Multi-Account` `Multi-IDE` |
| 8 | [ARTEMIS](https://github.com/google/artemis) | 🧩 原生插件、界面扩展与遥测看板 | ★19,965 | **69**/100 | `Python` `Android` `MCP` |
| 9 | [opencode-antigravity-auth](https://github.com/NoeFabris/opencode-antigravity-auth) | 🔌 外部协议客户端与 API 网关 | ★11,200 | **91**/100 | `TypeScript` `OpenCode` `OAuth` |
| 10 | [pstack](https://github.com/backnotprop/pstack) | 🧩 原生插件、界面扩展与遥测看板 | ★10,545 | **100**/100 | `TypeScript` `Plugin` `Workflow` |

---

## 🚀 官方套件

由 Google 官方组织（`google-antigravity` 与 `google-deepmind`）直接发布的命令行工具、SDK 与原生插件。

- [antigravity-sdk-python](https://github.com/google-antigravity/antigravity-sdk-python) (`★4.9k`) - Google Antigravity 官方 Apache-2.0 Python SDK，用于以代码方式构建和编排 Antigravity AI 智能体。 `Official` `Python` `SDK`
- [antigravity-cli](https://github.com/google-antigravity/antigravity-cli) (`★4.0k`) - Google Antigravity 官方命令行工具（`agy`），将 Antigravity 的推理、执行与编排能力原生引入终端环境。 `Official` `CLI` `Terminal`
- [robotics-antigravity-plugin](https://github.com/google-deepmind/robotics-antigravity-plugin) (`★659`) - Google DeepMind 官方发布的 Antigravity 机器人插件套件，提供面向 MuJoCo 仿真与真机控制的智能体工作流与工具。 `Official` `DeepMind` `Python` `Robotics` `Plugin`

---

## 🔌 外部协议客户端与 API 网关

通过官方 `agy acp`、Enterprise Gateway（`genai`）或 Google Flow 接口在外部对接 Antigravity 的独立客户端（Web/PWA/IM）、宿主适配器（Paseo/OpenCode/Pi）与 API 网关。

- [DSH Go](https://github.com/ccch1mneyyy/dsh-Go) (`★87.9k`) - 跨平台移动端与桌面端编码代理客户端，支持本机运行或远程连接 Google Antigravity、Claude Code、Codex、DeepSeek Harness 及自定义 ACP 代理。 `Dart` `Mobile` `ACP` `Multi-Agent` `Remote`
- [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) (`★61.6k`) - 基于 Go 的多协议 API 网关，将 Antigravity、Codex、Claude Code、Grok Build 等封装为 OpenAI/Gemini/Claude 兼容接口服务。 `Go` `Gateway` `Proxy` `OAuth` `Multi-Agent`
- [9router](https://github.com/decolua/9router) (`★33.8k`) - 多平台 AI 编程网关，内置原生 Antigravity OAuth、配额追踪、429 限流保护与跨 40+ 模型提供商协议转换。 `JavaScript` `Gateway` `Proxy` `OAuth` `Multi-Agent`
- [opencode-antigravity-auth](https://github.com/NoeFabris/opencode-antigravity-auth) (`★11.2k`) - 面向 OpenCode 的 Google Antigravity OAuth 认证插件，支持在 OpenCode 中直接调用 Antigravity 提供的 Gemini 与 Claude 模型。 `TypeScript` `OpenCode` `OAuth` `Plugin`
- [AIClient2API](https://github.com/justlovemaki/AIClient2API) (`★9.1k`) - 自托管多协议 AI API 代理服务，将 Antigravity、Codex、Grok、Kiro 等客户端会话转换为 OpenAI、Claude 与 Gemini 兼容接口。 `JavaScript` `Gateway` `Proxy` `OAuth` `Multi-Agent`
- [Coucou](https://github.com/Louis-CFM/coucou) (`★7.8k`) - 跨平台桌面刘海与移动端伴侣应用，实时监控 Antigravity（agy）等多代理会话，支持从 Mac 刘海、桌面浮窗或手机锁屏一键审批命令。 `Swift` `Rust` `Hooks` `Companion` `Multi-Agent`

<details>
<summary>展开其余 27 个已验证项目（按 GitHub Stars 排序）</summary>

- [Agent Switch](https://github.com/sandbox-quantum/switch) (`★5.6k`) - 自托管多智能体协作平台，将 Antigravity、Claude Code、Codex 等编程智能体接入 Slack、Teams、Discord、Telegram 与 Mattermost 频道。 `Python` `TypeScript` `ACP` `ChatOps` `Multi-Agent`
- [antigravity-claude-proxy](https://github.com/badrisnarayanan/antigravity-claude-proxy) (`★4.1k`) - 基于 Antigravity Cloud Code 的 Anthropic 兼容 API 代理服务，将 Claude 与 Gemini 模型暴露给 Claude Code CLI 与 OpenClaw 使用。 `JavaScript` `Gateway` `Proxy` `Multi-Agent`
- [flow2api](https://github.com/TheSmallHanCat/flow2api) (`★3.3k`) - 面向 Google Flow（Veo 3.1、Nano Banana 与 Omni）的 OpenAI 与 Gemini 兼容 API 网关，支持多账号池负载均衡、Cookie 自动刷新、代理与 Web 管理后台。 `Python` `Docker` `Google-Flow` `Gateway`
- [Lody](https://github.com/LodyAI/Lody) (`★2.3k`) - 面向 Google Antigravity、Claude Code、Codex 与 ACP 编码代理的开源跨端工作台，支持桌面与移动端、并行 Git Worktree、本地优先同步与团队会话协作。 `TypeScript` `ACP` `Multi-Agent` `Worktree` `Remote`
- [agy-staff](https://github.com/keli-wen/agy-staff) (`★988`) - 跨智能体协作插件，支持在 Claude Code、OpenAI Codex、DeepSeek Harness、OpenCode 与 Pi 中调用官方 `agy` CLI 协同处理任务。 `JavaScript` `CLI` `Multi-Agent` `Orchestration`
- [Claw Orchestrator](https://github.com/Enderfga/claw-orchestrator) (`★682`) - 统一多引擎编程智能体运行时，支持编排 Antigravity、Claude Code、Codex、Grok Build 与 OpenCode，提供跨引擎并行扇出、会话接力与 ACP/MCP 支持。 `TypeScript` `ACP` `MCP` `Multi-Agent` `Orchestration`
- [Antigravity for Android](https://github.com/werdio325-png/antigravity-android) (`★521`) - 面向 Android ARM64 设备的独立 Google Antigravity 客户端与自主运行环境，支持在移动端本地运行与交互。 `JavaScript` `Android` `Mobile` `Client`
- [AGY-BYOM](https://github.com/minhdevtry/agy-byom) (`★497`) - 基于 Go 的本地无补丁模型网关，可将 OpenRouter、DeepSeek、Anthropic、ChatGPT 订阅、Ollama 与 vLLM 模型直接接入 Antigravity 模型选择器、Orchestrator 与 `/swarm`。 `Go` `Gateway` `Proxy` `BYOM` `CLI`
- [Vibex](https://github.com/vibex-ai/vibex) (`★425`) - 基于 Rust 与 GPUI 构建的跨端（桌面/终端/移动）多智能体工作台，通过 ACP 原生支持 Google Antigravity、Codex、Claude Code、OpenCode 等代理。 `Rust` `GPUI` `ACP` `Multi-Agent` `Client`
- [dsh-agy-link](https://github.com/amlyczz/dsh-agy-link) (`★375`) - 面向 DeepSeek Harness 的 Google Antigravity（`agy` CLI / ACP）双通道桥接插件，支持流式对话、思考过程、工具调用、用量统计与可视化多账号管理。 `TypeScript` `ACP` `Plugin` `Multi-Account`
- [Verre](https://github.com/EveningStudy/verre) (`★250`) - 轻量级原生 Rust 桌面前端（约 14 MB），统一管理 Google Antigravity、Claude Code、Codex、Cursor 等 22 款内置编程代理及任意 ACP 服务，支持移动端远程访问。 `Rust` `Tauri` `ACP` `Multi-Agent` `Remote`
- [Antigravity Link](https://github.com/cafeTechne/antigravity-link-extension) (`★233`) - 面向 Antigravity IDE 与 VS Code 的移动端伴侣扩展，支持在手机端镜像同步 AI 会话、发送指令、中止生成，并通过 9 个 MCP 工具或 OpenAPI 自动化控制。 `TypeScript` `MCP` `Mobile` `Remote` `OpenAPI`
- [porta](https://github.com/L1M80/porta) (`★225`) - 轻量级自托管 Google Antigravity 远程 Web 控制端与移动端 PWA 伴侣应用，基于 WebSocket 实时同步与操控本机会话。 `TypeScript` `Web` `Mobile` `PWA`
- [pi-antigravity-acp-provider](https://github.com/zacbemis/pi-antigravity-acp-provider) (`★153`) - 基于官方 `agy acp` 协议构建的原生扩展，将 Google Antigravity CLI 会话与模型无缝接入 Pi 编程智能体。 `TypeScript` `ACP` `Provider`
- [Wanda](https://github.com/robbin/wanda) (`★151`) - 本地共享记忆守护进程、Telegram 桥接与 ACP 代理中枢，原生支持 Google Antigravity CLI 及多后端个人智能体协作。 `TypeScript` `ACP` `Telegram` `Multi-Agent` `Remote`
- [agy-hakimipara](https://github.com/LeisureLake/agy-hakimipara) (`★147`) - 原生 Antigravity 客户端插件与 Sidecar 控制台，免 CLI 直连内置 Language Server 或切换 agy CLI，桥接 OneBot v11（QQ）、Telegram、Discord 与 B 站并支持跨端记忆与悬浮桌宠。 `JavaScript` `OneBot` `Sidecar` `MCP` `Plugin`
- [ACP-Ant](https://github.com/czg86389-hub/ACP-Ant) (`★134`) - 基于 Google 官方 Antigravity CLI ACP 协议构建的 OpenAI/Anthropic 兼容 API 服务，支持多账号独立代理与工具调用。 `Python` `ACP` `Gateway`
- [Antigravity Studio](https://github.com/yuzhiqiang1993/antigravity-studio) (`★117`) - 基于纯 Go 原生界面的 Google Antigravity 桌面网关（覆盖 App / IDE / CLI / VS Code），支持 34+ BYOK 无损上下文接入、Composer HUD 与精灵、账号密码本、独立浏览器及可选多号调度。 `Go` `Desktop` `Gateway` `BYOK` `MCP`
- [liftgate](https://github.com/acking-you/liftgate) (`★96`) - 专为 Antigravity 官方 `agy acp`（Agent Client Protocol）通道构建的原生 API 网关与 GPUI 桌面控制中心，免除任何账号池与封号风险。 `Rust` `GPUI` `Gateway`
- [antigravity-acp](https://github.com/shubzkothekar/antigravity-acp) (`★96`) - 基于 Bun 构建的 Google Antigravity `agy` CLI 专用 ACP 服务端，让任意支持 ACP 的编辑器能够实时流式驱动 `agy` 并回放历史会话。 `TypeScript` `Bun` `ACP` `Gateway`
- [opencode-antigravity-acp](https://github.com/system1970/opencode-antigravity-acp) (`★93`) - 面向 OpenCode 桌面端与 CLI 的插件，通过官方 agy acp stdio 协议接入 Antigravity 模型，支持 Code Mode、Pure ACP 与纯文本跨模型上下文交接。 `TypeScript` `ACP` `OpenCode` `Plugin` `MCP`
- [agy-bot](https://github.com/JerryXiong/agy-bot) (`★79`) - 严格基于官方 `agy acp --stdio` 与原生 Sidecar 构建的 Antigravity 内置多智能体 Telegram 风格 IM 工作台，支持常驻热会话、内联工具审批、独立 macOS 应用及 Tailscale 移动端 PWA。 `JavaScript` `ACP` `Plugin` `Sidecar` `PWA`
- [paseo-agy-acp](https://github.com/tiezbro/paseo-agy-acp) (`★79`) - 基于官方 `agy acp` 内核的 Apache-2.0 Paseo 适配器，支持与内置客户端共存登录第二个 Antigravity Pro 账号、模式映射与技能发现。 `TypeScript` `ACP` `Provider` `Multi-Account`
- [paseo-antigravity](https://github.com/robbin/paseo-antigravity) (`★78`) - 注重长会话稳定性的 Paseo 插件，封装官方 agy acp 命令行，提供可选 SSE 静默自动恢复、进程组清理与历史回放修复。 `TypeScript` `ACP` `Provider` `Paseo`
- [agy-bridge](https://github.com/sshahzaiib/agy-bridge) (`★76`) - 让 Claude Code 将大上下文重任务委派给 Google Antigravity CLI（`agy`）的 MCP 桥接服务，支持模型路由、故障回退、会话延续与输出截断。 `TypeScript` `MCP` `CLI` `Multi-Agent` `Bridge`
- [Zusia](https://github.com/firekern/zusia) (`★55`) - 面向 Zotero 7–11 的文献研读插件，将 PDF 阅读上下文直接接入 Google Antigravity（agy）、Claude Code、Codex、任意 ACP 代理或本地模型。 `JavaScript` `ACP` `Zotero` `Research`
- [agy-gyro](https://github.com/topjohnwu/agy-gyro) (`★52`) - 基于 Rust 构建的高性能本地 Antigravity Enterprise Gateway（`genai` 协议网关）、HTTP 429/5xx 自动重试代理与实时 Token 监控器。 `Rust` `Gateway` `Proxy` `Telemetry`

</details>

---

## 🛠️ 多账号与系统级运维

作用于账号凭据目录、系统网络代理或底层文件系统的独立运维工具，覆盖本地多账号隔离切换、Windows 免 TUN 代理注入与 NTFS 技能联接修复。

- [Antigravity-Manager](https://github.com/lbjlaq/Antigravity-Manager) (`★36.0k`) - 基于 Rust (Tauri v2) + React 构建的桌面级 Antigravity 账号管理与一键切换工具。 `Desktop` `Rust` `Tauri`
- [Cockpit Tools](https://github.com/jlcodes99/cockpit-tools) (`★23.1k`) - 基于 Rust 的通用 AI IDE 账号管理工具，重点支持 Antigravity IDE、Codex、GitHub Copilot、Windsurf、Kiro 与 Cursor，提供多账号切换、配额监控、自动唤醒与多开实例管理。 `Rust` `Multi-Account` `Multi-IDE` `Quota` `Desktop`
- [antigravity-proxy](https://github.com/yuaotian/antigravity-proxy) (`★7.0k`) - 专为 Antigravity 打造的 Windows 免 TUN 强制代理工具，基于 DLL 注入实现进程级 SOCKS5/HTTP 流量转发。 `Windows` `C++` `Proxy`
- [AntigravityManager](https://github.com/Draculabo/AntigravityManager) (`★2.7k`) - 面向 Antigravity Classic、Antigravity IDE 与 `agy` CLI 的多客户端账号管理桌面端，支持实时配额查看与无缝切换。 `Desktop` `TypeScript` `Quota`
- [AI Unlocker (confeden/Antigravity)](https://github.com/confeden/Antigravity) (`★2.6k`) - 跨平台 Rust 本地网络路由、DNS/代理与环境兼容工具，支持 Antigravity 2.0、IDE、CLI 及 VS Code 扩展免 VPN 配置并在客户端更新后自动恢复。 `Rust` `Network` `DNS` `Patch` `Desktop`
- [Open AG Patcher](https://github.com/trustybird/AvenCores-open-antigravity-patcher) (`★2.2k`) - 面向 Google Antigravity IDE 与 CLI 的开源 Python 运行时环境与准入检查修补工具。 `Python` `Patch` `CLI` `IDE`

<details>
<summary>展开其余 14 个已验证项目（按 GitHub Stars 排序）</summary>

- [loysger/Antigravity](https://github.com/loysger/Antigravity) (`★1.2k`) - 跨平台 Rust 启动器与网络兼容工具，支持在 Windows、macOS 与 Linux 上免 VPN 运行 Google Antigravity IDE、2.0 与 CLI。 `Rust` `Network` `Launcher` `Desktop`
- [Antigravity Cleaner](https://github.com/dalroot/antigravity-cleaner) (`★1.0k`) - 跨平台 Go 修复与网络工具，面向 Windows、macOS 与 Linux 上的 Google Antigravity 提供 HTTP 403/地区修补与免 TUN 直连代理注入。 `Go` `Proxy` `Patch` `CLI`
- [antigravity-hakimi](https://github.com/cli117/antigravity-hakimi) (`★1.0k`) - 面向 macOS Apple Silicon 的独立增强版 Antigravity 客户端构建工具，不改动原版应用，集成钥匙串多账号冷切、地区/CLI 适配、Remote SSH、配额监控与中文汉化。 `JavaScript` `macOS` `Multi-Account` `Patch` `Localization`
- [AGY Lab](https://github.com/Fanch-hui/agy-lab) (`★980`) - 独立隔离运行的本地 Antigravity 桌面版与 `agy-lab` CLI 环境，支持接入第三方 OpenAI 兼容模型与 ChatGPT 订阅、多账号切换及可选中文界面。 `JavaScript` `Desktop` `CLI` `Multi-Account` `BYOM`
- [agy-manager (eligibility-antigravity-patcher)](https://github.com/QNIX-Dev/eligibility-antigravity-patcher) (`★856`) - 跨平台 Python Antigravity 环境管理器（`agy-manager`），覆盖 CLI、Manager 与 IDE 的资格修补、多账号配置切换与配额监控。 `Python` `Multi-Account` `Patch` `Quota` `CLI`
- [Antigravity Bypass Russia](https://github.com/vezlin1/antigravity-bypass-russia) (`★785`) - 轻量级 Rust SmartDNS NRPT 与 SIMD 二进制补丁工具，支持在 Windows、macOS 与 Linux 上免 VPN 使用 Google Antigravity 与 Gemini。 `Rust` `Network` `DNS` `Patch`
- [AntiGravity-Unlocked](https://github.com/iliaoke/AntiGravity-Unlocked) (`★531`) - 零依赖 Node.js 跨平台 Google Antigravity 地区限制解锁工具，覆盖桌面端独立副本、agy CLI、VS Code 扩展及 Remote SSH / WSL2 后端。 `JavaScript` `CLI` `Patch` `Cross-Platform`
- [ParaGravity](https://github.com/edison-land/paragravity) (`★421`) - 无侵入原生 Python 命令行工具（`pgrav`），支持在 macOS 与 Windows 上以独立隔离沙箱窗口并行多开多个 Google Antigravity 账号。 `Python` `Multi-Account` `Sandbox` `CLI`
- [agy-switch](https://github.com/anglee0323/agy-switch) (`★328`) - 跨平台 Antigravity 多客户端账号切换与用量统计工具（桌面端、系统托盘与终端 CLI），支持桌面 App、`agy` CLI、IDE 与 VS Code 扩展凭据同步及低额度智能切号。 `Rust` `Tauri` `CLI` `Multi-Account` `Quota`
- [agy-auth](https://github.com/fikrilal/agy-auth) (`★185`) - 基于 Go 编写的轻量级命令行多账号管理工具，支持在 Google Antigravity CLI（`agy`）与桌面端之间快速切换登录身份。 `Go` `CLI` `Multi-Account`
- [agy-unlock](https://github.com/trustybird/agy-unlock) (`★123`) - 跨平台 Python 补丁工具，自动定位 Antigravity 2.0 `language_server`、`agy` CLI、IDE `main.js` 与桌面端 `app.asar` 并支持 `.agybak` 字节级无损回滚。 `Python` `Patch` `CLI` `Desktop`
- [Antigravity Bypass (MCP Tool Limit Patch)](https://github.com/Futureppo/antigravity_bypass) (`★92`) - 基于 Go 编写的 Antigravity MCP 工具数量上限补丁，将 IDE 与桌面端本地上限提升至 8,192，支持自动识别、备份与一键恢复。 `Go` `MCP` `Patch` `IDE` `Desktop`
- [agy-swap](https://github.com/aklkbqx/agy-swap) (`★84`) - 基于 Go 的终端多账号切换与实时配额控制台，覆盖 `agy` CLI 与 Antigravity IDE，支持查看 5 小时/周配额及受控自动切号接力。 `Go` `Multi-Account` `Quota` `TUI` `CLI`
- [antigravity-junction-skill-fix](https://github.com/wllzhang/antigravity-junction-skill-fix) - Windows 混合双模式技能桥接插件：全局技能（~/.gemini/config/skills）采用无损 skills.json 清单模式，工作区技能（.agents/skills）采用零污染外置状态 NTFS 硬链接模式，解决 Go 1.23+ 语言服务器忽略目录联接与符号链接的问题。 `Windows` `PowerShell` `NTFS` `Plugin`

</details>

---

## 🧩 原生插件、界面扩展与遥测看板

面向 Antigravity 桌面端、IDE 与 `agy` CLI 的原生插件（`plugin.json`/Hook）、主题工作台、多语言汉化与 RTL、CLI 状态栏及配额/上下文监控看板。

- [CodeGraph](https://github.com/colbymchenry/codegraph) (`★81.6k`) - 本地预索引代码知识图谱与 MCP 服务，支持自动检测并配置 Antigravity IDE，显著降低 Token 与工具调用开销。 `TypeScript` `Rust` `MCP` `Code-Graph` `Multi-Agent`
- [wshobson/agents](https://github.com/wshobson/agents) (`★44.3k`) - 多框架插件编译、校验与安装工程套件，内置原生 Antigravity CLI 适配器，自动生成 plugin.json、技能、子代理与 TOML 命令包。 `Python` `Plugin` `Compiler` `CLI` `Multi-Agent`
- [ARTEMIS](https://github.com/google/artemis) (`★20.0k`) - Google 开源的 Android 自动化与自主测试框架，支持一键安装 Antigravity MCP 服务以驱动真机测试与 Logcat 诊断。 `Python` `Android` `MCP` `Testing` `Multi-Agent`
- [pstack](https://github.com/backnotprop/pstack) (`★10.5k`) - 可直接通过 agy plugin install 安装的工程工作流插件与 TypeScript 工具集，内置 PR 监控 CLI、状态图校验、Worktree 审计与 Antigravity 适配层。 `TypeScript` `Plugin` `Workflow` `CLI` `Multi-Agent`
- [Antigravity-Chinese-Localization](https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization) (`★8.1k`) - `[Archived]` MIT 开源协议的 Antigravity IDE 一键中文汉化工具包，精准覆盖客户端界面与菜单词条。 `Localization` `JavaScript` `Patch`
- [agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) (`★7.6k`) - Antigravity 2.0 原生工作台增强插件，集成 13 语界面汉化、紧凑排版、上下文/缓存与双环额度监控、多账号切换、免 TUN 代理、SSH/WSL2 远端、离线 Office 预览及外部 Codex/Claude 子智能体。 `Desktop` `Plugin` `UX` `Telemetry` `Localization`

<details>
<summary>展开其余 40 个已验证项目（按 GitHub Stars 排序）</summary>

- [agy-fast](https://github.com/INK-Q/agy-fast) (`★6.7k`) - 面向 Google Antigravity（CLI、桌面端与 IDE）的零依赖合规本地 MCP 加速插件，显著降低对话轮次、Token 配额消耗与上传流量且不破坏原生 Diff。 `TypeScript` `MCP` `Plugin` `Performance`
- [obsidian-prism](https://github.com/RMvdesi/obsidian-prism) (`★6.5k`) - 专为 Google Antigravity 桌面端打造的原生光学界面套件，内置四套深浅棱镜主题、512K 呼吸上下文试管、推理档位滑块与像素桌宠。 `Desktop` `UI` `WebGL2` `Plugin` `JavaScript`
- [open-pstack (pstack-claude)](https://github.com/michael-denyer/pstack-claude) (`★6.0k`) - 多框架 pstack 工程移植版，内置原生 Antigravity 插件包、SessionStart 路由 Hook 与一键安装 CLI（open-pstack --only agy）。 `JavaScript` `TypeScript` `Plugin` `Hooks` `Multi-Agent`
- [vscode-antigravity-cockpit](https://github.com/jlcodes99/vscode-antigravity-cockpit) (`★4.9k`) - Antigravity 标杆级 VS Code 扩展，支持多模型配额实时监控、状态栏倒计时提示、多模型置顶及模型能力 HUD。 `VS Code` `TypeScript` `HUD`
- [antigravity-context-viewer](https://github.com/elvisc06/antigravity-context-viewer) (`★4.5k`) - 面向 Google Antigravity 2.x 的对话上下文与用量看板，支持实时上下文预算、5h/周模型额度圆环、生成速度与桌面/CLI 历史统计。 `Desktop` `CLI` `Context` `Quota` `JavaScript`
- [Antigravity-jailbreak](https://github.com/Minglink/Antigravity-jailbreak) (`★2.9k`) - 面向 Windows 平台 Google Antigravity 2.x 的开源可校验、可升级、可回滚规则与补丁套件。 `JavaScript` `Desktop` `Patch` `Plugin`
- [Antigravity-Hans](https://github.com/yuexps/Antigravity-Hans) (`★1.8k`) - 单文件 Go 开发的 Google Antigravity 与 Antigravity IDE 中文汉化工具，桌面端通过本机 CDP 实时翻译实现零改包保签名，IDE 端支持静态补丁与内置代理启动。 `Go` `Desktop` `IDE` `Localization` `Zero-Patch`
- [Antigravity Usage & Speed Monitor](https://github.com/yuhuan-dev/antigravity-usage-monitor) (`★1.4k`) - 零第三方 npm 依赖的本地监控套件，覆盖 Antigravity 2.0、IDE、VS Code 扩展与 CLI，实时追踪 Token 用量、上下文窗口、配额、生成速度（TPS）、首字耗时与子代理统计。 `JavaScript` `Quota` `Telemetry` `Context` `Plugin`
- [chuanban-antigravity-theme-patch](https://github.com/Anarcadia/chuanban-antigravity-theme-patch) (`★1.3k`) - 面向 Antigravity 桌面版的无侵入本地 CDP 运行时补丁，提供多套配色主题、字体混排优化、2,371 条中文界面汉化及本地 SQLite 只读 Token 统计，不修改 app.asar。 `Desktop` `Theme` `Localization` `CDP` `Telemetry`
- [opencode-quota](https://github.com/slkiser/opencode-quota) (`★1.3k`) - 零上下文污染的 OpenCode TUI 与桌面端配额和成本监控插件，统一追踪 Google Antigravity、Cursor、Copilot、OpenAI 等多平台用量。 `TypeScript` `OpenCode` `Quota` `Multi-Agent` `Plugin`
- [antigravity-codex-theme](https://github.com/nkjDSLcvanv/antigravity-codex-theme) (`★1.1k`) - 基于本地 CDP 注入的 Google Antigravity Desktop 2.0 增强插件，提供 Codex 昼夜主题、本机字体切换、5h/7d 模型额度面板、2100+ 中文汉化与实时会话统计。 `Desktop` `Theme` `Localization` `Quota` `CDP`
- [Context Attachment Manager (CAM)](https://github.com/chipfighter/context-attachment-manager) (`★1.0k`) - 本地多模态上下文管理插件，将重复上传的截图与生成图片压缩为短 ID 引用，支持 Google Antigravity App、Codex 与 Claude Code 显著降低上下文消耗。 `TypeScript` `Context` `MCP` `Multi-Agent` `Plugin`
- [antigravity-panel](https://github.com/n2ns/antigravity-panel) (`★987`) - 专为 Google Antigravity IDE 打造的配额监控与缓存管理面板，支持多模型额度、周限额与趋势统计。 `VS Code` `TypeScript` `Quota`
- [Antigravity-zh-CN](https://github.com/MIMICTE/Antigravity-zh-CN) (`★732`) - 基于 Python 编写的 Google Antigravity 桌面端开源简体中文汉化补丁工具。 `Python` `Localization` `Desktop` `Patch`
- [Antigravity BreakArmor](https://github.com/Dgkncn/antigravity-breakarmor) (`★674`) - 面向 Google Antigravity 桌面端的一键部署套件，集成精简规约（`GEMINI.md`）、三阶段生命周期钩子、自动更新冻结、异步健康悬浮窗与一键无损回滚。 `Python` `Hooks` `Desktop` `Patch` `Plugin`
- [Refined Antigravity](https://github.com/Silas-02/refined-antigravity) (`★661`) - 专为 Google Antigravity 桌面端打造的零依赖原生 Node.js 简体中文汉化方案，内置严格内容隔离防误译机制、可选上下文监控与一键无损还原。 `Desktop` `Localization` `Node.js` `Patch`
- [agy-capsule](https://github.com/Lumidarin/agy-capsule) (`★612`) - 嵌入 Antigravity 输入框底栏的悬浮胶囊 HUD（支持桌面端与独立 IDE 扩展），实时显示上下文占用、多模型配额、缓存状态与生成速度。 `Desktop` `HUD` `Quota` `Context` `JavaScript`
- [agy-context-dashboard](https://github.com/wycocoyu/agy-context-dashboard) (`★537`) - 面向 Antigravity Desktop 2.0、IDE 与 CLI 的上下文构成、Token 速率、缓存命中率与配额监控仪表盘，支持无侵入宿主界面汉化。 `Desktop` `Context` `Quota` `Localization` `Plugin`
- [Craft Flow](https://github.com/ZSeven-W/craft-flow) (`★490`) - 面向 Google Antigravity App 的 AI 原生创意工作室 MCP App 插件，调用 Google Flow 额度生成图像、视频与音乐预览，支持本地图层、SVG 文字与时间线剪辑。 `JavaScript` `MCP` `Google Flow` `Plugin` `Creative Studio`
- [antigravity-rtl](https://github.com/mmnaderi/antigravity-rtl) (`★474`) - 面向 Google Antigravity 桌面端与 IDE 的智能从右至左（RTL）双向排版与字体补丁，原生适配波斯语、阿拉伯语与希伯来语。 `Localization` `RTL` `JavaScript` `Patch`
- [Antigravity-agy-dart](https://github.com/zou172866/Antigravity-agy-dart) (`★454`) - Google Antigravity 原生性能优化插件，集成 KV 提示词缓存自动预热保活、FTS5 上下文降噪、实时上下文监控与崩溃会话恢复。 `JavaScript` `Plugin` `MCP` `Cache` `Context`
- [antigravity-chinese](https://github.com/yiheng8023/antigravity-chinese) (`★360`) - 基于 Node.js 的 Antigravity 桌面端与 VS Code 扩展中文本地化套件，提供 ASAR 与菜单补丁、Swarm 界面翻译、备份还原及词库漂移审计工具。 `Desktop` `Localization` `Node.js` `Patch` `VS Code`
- [antigrative-dashboard](https://github.com/ATtacK030130/antigrative-dashboard) (`★290`) - 嵌入 Antigravity 模型选择栏旁的极简 HUD 仪表条，实时显示吞吐速率、缓存命中率与上下文占用，悬停可查看 5 小时与周配额预测，支持桌面端、IDE 与 CLI。 `Desktop` `HUD` `Context` `Quota` `Plugin`
- [antigravity-langpack](https://github.com/CHANPAJN/antigravity-langpack) (`★264`) - 零 app.asar 修改的 Google Antigravity 原生多语言界面包（15 种离线语言、3,300+ 词条），一次安装即可在桌面端、IDE 与 VS Code 扩展每次自动更新后持久生效。 `Localization` `Desktop` `CDP` `VS Code` `JavaScript`
- [agy-max](https://github.com/wangbingnan136/agy-max) (`★262`) - 面向 Antigravity 2.0 的模块化工作台插件（macOS 实测，Win/Linux 未充分测试），集成 agy-fast 加速、53 周用量看板、双环额度监控、多语言汉化、光学主题、单窗口 SSH 远端工程与本地凭据库切换。 `Desktop` `Plugin` `Telemetry` `Quota` `SSH`
- [agy-beautify](https://github.com/hongyanmo/agy-beautify) (`★260`) - 面向 Antigravity 2.0 的 12 模块可插拔美化与监控套件，提供液态玻璃主题、双层插件冲突检测、Token/首字 TTFT 调用监控、Office 预览、自动压缩与免 TUN 代理启动器。 `Desktop` `Theme` `Plugin` `Telemetry` `Proxy`
- [agy-family](https://github.com/xy-tuoren/agy-family) (`★256`) - Google AI Pro/Ultra（Antigravity）家庭组透明用量看板，支持 Gemini 与 Claude 双池 5h/周限额独立核算及超额 0-Token 拦截提醒，仅上报纯数值零隐私泄露，支持 Cloudflare 与 Docker 部署。 `JavaScript` `Quota` `Telemetry` `Cloudflare` `Docker`
- [antigravity-plugin-context-mode](https://github.com/Domush/antigravity-plugin-context-mode) (`★255`) - 专为 Google Antigravity 打造的零依赖本地上下文压缩插件，自动拦截冗长终端输出、构建日志与大文件灌入历史会话，降低 90% 以上提示词 Token 膨胀。 `JavaScript` `Plugin` `Context` `Hooks` `Performance`
- [qiaomu-ui-learn-agy](https://github.com/joeseesun/qiaomu-ui-learn-agy) (`★247`) - 原生 Antigravity MCP App 侧边栏插件，内置 13,500+ 真实 UI 设计参考、62 个交互组件词典、44 种视觉风格体系与一键复刻 Prompt 工作台。 `TypeScript` `Plugin` `MCP` `UI-Design` `Desktop`
- [AGY Console (agy-monitor)](https://github.com/aishadiaodeqishui/agy-monitor) (`★237`) - Antigravity 全能控制台插件，集实时配额与上下文 HUD、省额度接力、透明壁纸、12 套输入框主题、AI 桌宠与多号切换于一体。 `JavaScript` `Quota` `Theme` `HUD` `Plugin`
- [Hagemi Pet for Antigravity](https://github.com/KCFindstr/hagemi-pet-agy) (`★221`) - 专为 Antigravity 桌面端打造的原生伴生桌宠插件，实时演绎智能体读写代码、执行命令与绘图动作，卡住待确认时主动招手提醒，并复用现有 Antigravity 模型对话。 `JavaScript` `Desktop` `Plugin` `Sidecar` `UX`
- [agy-powerline](https://github.com/wassim-azi/agy-powerline) (`★179`) - 零依赖的 Antigravity CLI（`agy`）Powerline 终端状态栏插件，支持 Gemini/Claude 配额消耗速率预警、上下文仪表、Git 组件与 22 套主题，官网 [agy-powerline.com](https://agy-powerline.com/) 提供文档与在线配置器。 `JavaScript` `CLI` `Statusline` `Quota` `Plugin`
- [agy-hud](https://github.com/franksde/agy-hud) (`★165`) - 专为 Google Antigravity CLI（`agy`）打造的终端状态栏 HUD 插件，实时展示上下文占用、模型配额余量、当前模型信息与智能体运行状态。 `TypeScript` `CLI` `HUD` `Quota` `Plugin`
- [TavernInAGY](https://github.com/FACK-ANTHROPEEC/Tavern-In-AGY) (`★163`) - 基于 Antigravity 官方原生插件（MCP Apps + Hooks + Custom Agents）构建的互动小说与角色扮演侧边栏，支持 SillyTavern 角色卡、QuickJS WASM 世界书与楼层 UI。 `TypeScript` `MCP` `Plugin` `Hooks` `UI`
- [AGY Claude Style](https://github.com/0DNANCY/agy-claude-style) (`★163`) - 基于原生插件与 CDP 无损注入的 Google Antigravity 增强插件，提供流体主题、全局字体工作坊、动态壁纸、Clawd 像素桌宠、多语言汉化与 Token HUD 遥测。 `JavaScript` `Theme` `Localization` `HUD` `Plugin`
- [agystack](https://github.com/jtaroreh/agystack) (`★160`) - 面向 Google Antigravity 的闭环工程工作流与蜂群编排插件，提供验证驱动 `/loop` 爬山优化、Cloud Run 并行 `/cloud-swarm`、PR 自动值守、对抗式评审及 `/deslop` 上下文隔离。 `Python` `Plugin` `Workflow` `Swarm` `Hooks`
- [agy-fast-rs](https://github.com/PyModel/agy-fast-rs) (`★140`) - 纯 Rust 单二进制 MCP 服务器与 Google Antigravity 插件，批量执行搜索、符号大纲、切片读取、多处原子编辑与检查且无需 Node.js。 `Rust` `MCP` `Plugin` `Performance`
- [agy-market](https://github.com/azwosile/agy-market) (`★139`) - 面向 Google Antigravity 的社区插件市场侧边栏与锁安全安装器，支持 SHA-256 校验、GitHub 链接预检安装与批量更新。 `Desktop` `Plugin` `Marketplace` `Sidecar` `CLI`
- [Antigravity-agy-cmd](https://github.com/zou172866/Antigravity-agy-cmd) (`★105`) - Google Antigravity 桌面端与 IDE 原生工作流插件，提供任务级多智能体自动路由、已批准计划自动派工 Boost、卡壳只读排查、防绕过审批守卫、Stop 钩子测试自动续跑及右侧面板。 `JavaScript` `Plugin` `Hooks` `Sidecar` `Workflow`
- [Antigravity Context Intelligence](https://github.com/souhhcong/antigravity-context-intelligence) (`★61`) - 面向 Antigravity Desktop 2.0、CLI 与 IDE 的上下文监控：10 类 Token 拆分、缓存命中率与未命中原因、自学习压缩阈值、会话成本与配额、4 标签页 agy TUI，默认遥测零额外 LLM Token。 `Plugin` `CLI` `Context` `Telemetry` `Statusline`

</details>

---

## 🏷️ 项目徽章 (Badge)

如果您的工具已被收录到本榜单，欢迎在您的 README 中展示收录徽章：

[![Awesome Antigravity Tools](https://img.shields.io/badge/Awesome-Antigravity--Tools-brightgreen?logo=google&logoColor=white)](https://github.com/wllzhang/awesome-antigravity-tools)

```markdown
[![Awesome Antigravity Tools](https://img.shields.io/badge/Awesome-Antigravity--Tools-brightgreen?logo=google&logoColor=white)](https://github.com/wllzhang/awesome-antigravity-tools)
```

---

## 🤝 参与贡献

欢迎提交您的专有工具！提 PR **只需在 [`data/tools/`](data/tools/) 下新增或修改对应的单个文件**（`data/tools/<工具id>.json`，并发 PR 零冲突、无需本地跑脚本），合并到 `main` 后 GitHub Actions 会自动聚合 `data/tools.json` 并同步中英文 README、徽章与交互式网页。

在提交前请阅读我们的 [贡献指南](CONTRIBUTING.zh-CN.md) 与 [行为准则](CODE_OF_CONDUCT.md)。
