<!-- AUTO-GENERATED FROM data/tools.json BY scripts/generate_docs.py — DO NOT EDIT DIRECTLY -->

# Awesome Antigravity Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Curated Tools](https://img.shields.io/badge/Curated-50%20Tools-4285F4.svg)](#contents)
[![Daily Health Audit](https://github.com/wllzhang/awesome-antigravity-tools/actions/workflows/health-check.yml/badge.svg)](https://github.com/wllzhang/awesome-antigravity-tools/actions/workflows/health-check.yml)
[![Repository Health](https://img.shields.io/badge/Health%20Audit-50/50%20Active%20%28100%25%29-brightgreen)](health_report.md)
[![Antigravity](https://img.shields.io/badge/Google-Antigravity-4285F4.svg?logo=google)](https://antigravity.google)

> A strictly curated, schema-validated directory of **100% native, dedicated tools, IDE extensions, runtime hotfixes, and engineering gateways** built exclusively for Google Antigravity.

[🌐 Interactive Web Explorer](https://wllzhang.github.io/awesome-antigravity-tools/) · [📊 Comparison Matrix](COMPARISON.md) · [🤖 LLMs.txt](https://wllzhang.github.io/awesome-antigravity-tools/llms.txt) · [中文文档 (Chinese)](README.zh-CN.md) · [Contributing Guidelines](CONTRIBUTING.md) · [Daily Health Report](health_report.md) · [Submit a Tool](https://github.com/wllzhang/awesome-antigravity-tools/issues/new/choose)

---

## 🎯 Our Manifesto: Strictly Antigravity-Exclusive

Most "awesome" lists in the AI agent space are flooded with two types of noise:
1. **Generic Markdown prompt dumps** (`SKILL.md`) that work identically across Claude Code, Cursor, and Codex.
2. **Generic multi-agent tools** that were designed for other platforms and merely slapped "Antigravity" onto their tags.

**This repository rejects all generic padding.** Every single project curated here is **100% dedicated to Google Antigravity**:
- Built specifically for the Antigravity IDE, CLI (`agy`), or `agy acp` protocol.
- Directly fixes critical Antigravity bugs, OS runtime limitations, or telemetry blind spots.
- Verified daily by our automated health audit (`scripts/health-check.py`) and backed by a single-source-of-truth JSON catalog (`data/tools.json`).

> **Ecosystem Pulse**: `50` curated tools across `4` categories · `105.1k` combined GitHub stars · `50/50` active (`100.0%`) · Avg Health Score: `91.8/100` ([Full Audit](health_report.md))

---

## Contents

- [Top 10 Ranked Tools](#-top-10-ranked-tools)
- [Official CLI & SDKs (3)](#-official-cli--sdks)
- [ACP Clients & Protocol Gateways (10)](#-acp-clients--protocol-gateways)
- [Multi-Account & System Runtime (6)](#️-multi-account--system-runtime)
- [Plugins, UI & Telemetry Extensions (31)](#-plugins-ui--telemetry-extensions)
- [Badge](#️-badge)
- [Contributing](#-contributing)

---

## 🏆 Top 10 Ranked Tools

Objectively ranked by daily GitHub stars and health score (see [Comparison Matrix](COMPARISON.md) and [Web Explorer](https://wllzhang.github.io/awesome-antigravity-tools/) for the full interactive index).

| # | Project | Category | Stars | Health | Tags |
| :---: | :--- | :--- | :---: | :---: | :--- |
| 1 | [Antigravity-Manager](https://github.com/lbjlaq/Antigravity-Manager) | 🛠️ Multi-Account & System Runtime | ★35,595 | **93**/100 | `Desktop` `Rust` `Tauri` |
| 2 | [antigravity-proxy](https://github.com/yuaotian/antigravity-proxy) | 🛠️ Multi-Account & System Runtime | ★6,919 | **93**/100 | `Windows` `C++` `Proxy` |
| 3 | [Antigravity-Chinese-Localization](https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization) | 🧩 Plugins, UI & Telemetry Extensions | ★6,867 | **100**/100 | `Localization` `JavaScript` `Patch` |
| 4 | [agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) | 🧩 Plugins, UI & Telemetry Extensions | ★6,482 | **100**/100 | `Desktop` `Plugin` `UX` |
| 5 | [agy-fast](https://github.com/INK-Q/agy-fast) | 🧩 Plugins, UI & Telemetry Extensions | ★5,664 | **100**/100 | `TypeScript` `MCP` `Plugin` |
| 6 | [obsidian-prism](https://github.com/RMvdesi/obsidian-prism) | 🧩 Plugins, UI & Telemetry Extensions | ★5,643 | **100**/100 | `Desktop` `UI` `WebGL2` |
| 7 | [vscode-antigravity-cockpit](https://github.com/jlcodes99/vscode-antigravity-cockpit) | 🧩 Plugins, UI & Telemetry Extensions | ★4,885 | **87**/100 | `VS Code` `TypeScript` `HUD` |
| 8 | [antigravity-sdk-python](https://github.com/google-antigravity/antigravity-sdk-python) | 🚀 Official CLI & SDKs | ★4,591 | **97**/100 | `Official` `Python` `SDK` |
| 9 | [antigravity2-cn](https://github.com/qqxpee/antigravity2-cn) | 🧩 Plugins, UI & Telemetry Extensions | ★3,850 | **100**/100 | `Desktop` `Localization` `Node.js` |
| 10 | [antigravity-cli](https://github.com/google-antigravity/antigravity-cli) | 🚀 Official CLI & SDKs | ★3,717 | **84**/100 | `Official` `CLI` `Terminal` |

---

## 🚀 Official CLI & SDKs

First-party CLI harnesses, SDKs, and official plugins published directly by Google (`google-antigravity` and `google-deepmind`).

- [antigravity-sdk-python](https://github.com/google-antigravity/antigravity-sdk-python) (`★4.6k`) - Official Apache-2.0 Python SDK for building programmatic AI agents and workflows powered directly by Google Antigravity. `Official` `Python` `SDK`
- [antigravity-cli](https://github.com/google-antigravity/antigravity-cli) (`★3.7k`) - Official Antigravity CLI (`agy`) bringing the reasoning, execution, and orchestration capabilities of the Antigravity agent harness directly into the terminal. `Official` `CLI` `Terminal`
- [robotics-antigravity-plugin](https://github.com/google-deepmind/robotics-antigravity-plugin) (`★575`) - Official Google DeepMind Antigravity plugin suite providing Python tooling and workflows for MuJoCo simulation and real-world agentic robotics. `Official` `DeepMind` `Python` `Robotics` `Plugin`

---

## 🔌 ACP Clients & Protocol Gateways

External clients (Web/PWA/IM), host integrations (Paseo, OpenCode, Pi), and OpenAI/Anthropic/media API gateways connecting to Antigravity via `agy acp`, Enterprise Gateway (`genai`), or Google Flow APIs.

- [flow2api](https://github.com/TheSmallHanCat/flow2api) (`★3.3k`) - OpenAI and Gemini compatible API gateway for Google Flow (Veo 3.1, Nano Banana, and Omni) featuring multi-account pooling, automatic cookie refresh, and proxy support. `Python` `Docker` `Google-Flow` `Gateway`
- [porta](https://github.com/L1M80/porta) (`★222`) - Self-hosted lightweight remote web interface and mobile PWA companion for controlling and monitoring local Google Antigravity sessions over WebSocket. `TypeScript` `Web` `Mobile` `PWA`
- [pi-antigravity-acp-provider](https://github.com/zacbemis/pi-antigravity-acp-provider) (`★147`) - First-class Agent Client Protocol (`agy acp`) provider extension bridging Google Antigravity CLI sessions and models natively into the Pi coding agent. `TypeScript` `ACP` `Provider`
- [ACP-Ant](https://github.com/czg86389-hub/ACP-Ant) (`★131`) - OpenAI and Anthropic compatible API server bridging Google's official Antigravity CLI over ACP with per-account proxy and tool-calling support. `Python` `ACP` `Gateway`
- [opencode-antigravity-acp](https://github.com/system1970/opencode-antigravity-acp) (`★79`) - OpenCode Desktop and CLI plugin connecting Antigravity models via the official agy acp stdio protocol with Code Mode MCP, Pure ACP opt-out, and plain-text cross-model handoff. `TypeScript` `ACP` `OpenCode` `Plugin` `MCP`
- [paseo-agy-acp](https://github.com/tiezbro/paseo-agy-acp) (`★79`) - Apache-2.0 Paseo provider powered by the official `agy acp` kernel enabling dual Antigravity Pro account coexistence, mode mapping, admission queuing, and skill discovery. `TypeScript` `ACP` `Provider` `Multi-Account`

<details>
<summary>Show 4 more verified tools (ranked by GitHub stars)</summary>

- [liftgate](https://github.com/acking-you/liftgate) (`★75`) - Run Antigravity as a local OpenAI Responses and Anthropic Messages gateway via official `agy acp` over stdio with native GPUI desktop and TUI controls. `Rust` `GPUI` `Gateway`
- [paseo-antigravity](https://github.com/robbin/paseo-antigravity) (`★69`) - Stability-focused Paseo plugin wrapping the official agy acp CLI with SSE stall recovery, process-group cancellation cleanup, and history replay fixes. `TypeScript` `ACP` `Provider` `Paseo`
- [agy-gyro](https://github.com/topjohnwu/agy-gyro) (`★52`) - High-performance Rust local Antigravity Enterprise Gateway (`genai` wire protocol), transient HTTP 429/5xx retry proxy, and live token usage monitor. `Rust` `Gateway` `Proxy` `Telemetry`
- [agy-bot](https://github.com/JerryXiong/agy-bot) (`★50`) - Multi-agent Telegram-style IM workbench inside Antigravity powered strictly by official `agy acp --stdio` and native Sidecar, with warm resident sessions, inline tool approvals, macOS app, and Tailscale PWA. `JavaScript` `ACP` `Plugin` `Sidecar` `PWA`

</details>

---

## 🛠️ Multi-Account & System Runtime

Standalone local credential switchers, Windows non-TUN DLL proxy injectors, and OS-level filesystem runtime fixes operating around Antigravity processes.

- [Antigravity-Manager](https://github.com/lbjlaq/Antigravity-Manager) (`★35.6k`) - Native desktop account manager and one-click switcher for Antigravity built with Tauri v2 (Rust) and React. `Desktop` `Rust` `Tauri`
- [antigravity-proxy](https://github.com/yuaotian/antigravity-proxy) (`★6.9k`) - Transparent Windows DLL-injection proxy utility that routes Antigravity process traffic through SOCKS5/HTTP proxies without requiring TUN mode. `Windows` `C++` `Proxy`
- [AntigravityManager](https://github.com/Draculabo/AntigravityManager) (`★2.7k`) - Desktop application for managing Google accounts across Antigravity Classic, Antigravity IDE, and `agy` CLI with real-time quota views. `Desktop` `TypeScript` `Quota`
- [agy-switch](https://github.com/anglee0323/agy-switch) (`★318`) - Cross-platform Tauri desktop app, tray widget, and CLI synchronizing Antigravity accounts, quota-based smart switching, and token analytics across Desktop, CLI, and IDE. `Rust` `Tauri` `CLI` `Multi-Account` `Quota`
- [agy-auth](https://github.com/fikrilal/agy-auth) (`★160`) - Lightweight Go CLI utility for fast multi-account profile management and credential switching across Google Antigravity CLI (`agy`) and Desktop. `Go` `CLI` `Multi-Account`
- [antigravity-junction-skill-fix](https://github.com/wllzhang/antigravity-junction-skill-fix) - Hybrid dual-mode Windows skill bridge pairing non-destructive skills.json Manifest mode for global skills with zero-pollution NTFS HardLink mode and externalized state for workspace skills, fixing Go 1.23+ reparse-point skips. `Windows` `PowerShell` `NTFS` `Plugin`

---

## 🧩 Plugins, UI & Telemetry Extensions

Extensions, native `plugin.json`/hook suites, themes, localization/RTL packs, CLI statuslines, and quota/context dashboards built for Antigravity Desktop, IDE, and `agy` CLI.

- [Antigravity-Chinese-Localization](https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization) (`★6.9k`) - MIT-licensed one-click Chinese localization toolkit and UI translation patch tailored for Google Antigravity IDE. `Localization` `JavaScript` `Patch`
- [agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) (`★6.5k`) - Native workbench enhancement plugin for Antigravity 2.0 with 13 UI locales, compact layout, context/cache/quota telemetry, multi-account switching, no-TUN proxy, SSH/WSL2 support, Office preview, and external Codex/Claude subagents. `Desktop` `Plugin` `UX` `Telemetry` `Localization`
- [agy-fast](https://github.com/INK-Q/agy-fast) (`★5.7k`) - Zero-dependency, policy-compliant local MCP accelerator plugin for Google Antigravity (CLI, Desktop, and IDE) cutting agent turns, billable token quota, and upload traffic. `TypeScript` `MCP` `Plugin` `Performance`
- [obsidian-prism](https://github.com/RMvdesi/obsidian-prism) (`★5.6k`) - Optical UI suite for Google Antigravity Desktop featuring WebGL2 prism themes, damped-spring motion, a 512K context vial, reasoning slider, and pixel mascots. `Desktop` `UI` `WebGL2` `Plugin` `JavaScript`
- [vscode-antigravity-cockpit](https://github.com/jlcodes99/vscode-antigravity-cockpit) (`★4.9k`) - VS Code extension for real-time Antigravity model quota tracking, status bar countdowns, multi-model pinning, and capability HUDs. `VS Code` `TypeScript` `HUD`
- [antigravity2-cn](https://github.com/qqxpee/antigravity2-cn) (`★3.9k`) - Zero-dependency Simplified and Traditional Chinese localization injector for Antigravity 2.0 Desktop using syntax-verified atomic ASAR patching and Shadow DOM code isolation. `Desktop` `Localization` `Node.js` `Patch`

<details>
<summary>Show 25 more verified tools (ranked by GitHub stars)</summary>

- [antigravity-context-viewer](https://github.com/elviscjn-cjn/antigravity-context-viewer) (`★3.1k`) - Context window and token usage dashboard for Google Antigravity 2.x tracking real-time context budgets, 5h/weekly model quotas, generation speed, and CLI history. `Desktop` `CLI` `Context` `Quota` `JavaScript`
- [Antigravity-Hans](https://github.com/yuexps/Antigravity-Hans) (`★1.5k`) - Single-binary Go Chinese localization tool for Google Antigravity Desktop and Antigravity IDE using zero-ASAR-patch local CDP live translation to preserve official signatures, plus static IDE patch mode and proxy launcher. `Go` `Desktop` `IDE` `Localization` `Zero-Patch`
- [chuanban-antigravity-theme-patch](https://github.com/Anarcadia/chuanban-antigravity-theme-patch) (`★1.2k`) - Non-invasive loopback CDP runtime patch for Antigravity Desktop 2.0 adding theme presets, CJK/serif typography, 2,371 Chinese UI translations, and read-only SQLite token telemetry without modifying app.asar. `Desktop` `Theme` `Localization` `CDP` `Telemetry`
- [antigravity-codex-theme](https://github.com/nkjDSLcvanv/antigravity-codex-theme) (`★1.0k`) - Desktop 2.0 enhancement plugin for Google Antigravity adding Codex light/dark themes, local SFNT font selection, 5h/7d quota HUD, 2,100+ Chinese UI translations, and live session telemetry via CDP. `Desktop` `Theme` `Localization` `Quota` `CDP`
- [antigravity-panel](https://github.com/n2ns/antigravity-panel) (`★980`) - Quota monitor and cache manager for Google Antigravity IDE tracking Gemini, Claude, and GPT limits with usage trend analytics. `VS Code` `TypeScript` `Quota`
- [antigravity-desktop-cn](https://github.com/Silas-02/antigravity-desktop-cn) (`★656`) - Zero-dependency native Node.js Simplified Chinese localization toolkit for Google Antigravity Desktop with strict content-isolation guards, optional context monitor, and one-click lossless restore. `Desktop` `Localization` `Node.js` `Patch`
- [agy-capsule](https://github.com/Lumidarin/agy-capsule) (`★525`) - Inline composer capsule HUD for Google Antigravity Desktop and Antigravity IDE displaying live context usage, model quotas, cache hit status, and generation speed. `Desktop` `HUD` `Quota` `Context` `JavaScript`
- [agy-context-dashboard](https://github.com/wycocoyu/agy-context-dashboard) (`★511`) - Antigravity Desktop 2.0, IDE, and CLI dashboard displaying 8-category context breakdown, token throughput, cache hit rate, 5-hour/weekly quotas, and optional non-invasive Chinese UI localization. `Desktop` `Context` `Quota` `Localization` `Plugin`
- [antigravity-rtl](https://github.com/mmnaderi/antigravity-rtl) (`★452`) - Smart Right-to-Left (RTL) layout and bidirectional typography patcher for Google Antigravity Desktop and Antigravity IDE supporting Persian, Arabic, and Hebrew. `Localization` `RTL` `JavaScript` `Patch`
- [Antigravity-agy-dart](https://github.com/zou172866/Antigravity-agy-dart) (`★410`) - Native Google Antigravity plugin combining automatic KV prompt-cache warm-up, SQLite FTS5 context compression, live context metering, and crashed session recovery. `JavaScript` `Plugin` `MCP` `Cache` `Context`
- [antigravity-chinese](https://github.com/yiheng8023/antigravity-chinese) (`★356`) - Node.js Chinese localization and lifecycle suite for Antigravity Desktop 2.0 and the VS Code extension, featuring ASAR/menu patching, Swarm UI translation, backup/restore, and drift audits. `Desktop` `Localization` `Node.js` `Patch` `VS Code`
- [antigrative-dashboard](https://github.com/ATtacK030130/antigrative-dashboard) (`★287`) - Compact inline HUD beside the Antigravity model selector showing token throughput, prompt cache hit rate, context occupancy, and hoverable 5-hour/weekly quotas across Desktop, IDE, and CLI. `Desktop` `HUD` `Context` `Quota` `Plugin`
- [agy-max](https://github.com/wangbingnan136/agy-max) (`★245`) - Modular Antigravity 2.0 plugin (macOS-tested; Win/Linux untested) combining agy-fast acceleration, 53-week token telemetry, dual-ring quota gauges, multilingual UI, Prism optics, SSH remote projects, and keyring switching. `Desktop` `Plugin` `Telemetry` `Quota` `SSH`
- [antigravity-langpack](https://github.com/CHANPAJN/antigravity-langpack) (`★228`) - Zero-ASAR-patch native UI localization pack (15 offline locales, 3,300+ entries) for Google Antigravity Desktop, IDE, and VS Code extension that survives Stable and Insiders auto-updates automatically. `Localization` `Desktop` `CDP` `VS Code` `JavaScript`
- [antigravity-plugin-context-mode](https://github.com/Domush/antigravity-plugin-context-mode) (`★224`) - Zero-dependency local-first context compression plugin for Google Antigravity that intercepts verbose terminal output, build logs, and large files to cut prompt token bloat by over 90%. `JavaScript` `Plugin` `Context` `Hooks` `Performance`
- [agy-beautify](https://github.com/hongyanmo/agy-beautify) (`★217`) - Modular Antigravity 2.0 plugin offering 12 toggleable modules: Liquid Glass/light/dark themes, dual-layer plugin conflict detection, Token/USD/TTFT call-log monitor, Office preview, auto-compact, and no-TUN system proxy launcher. `Desktop` `Theme` `Plugin` `Telemetry` `Proxy`
- [qiaomu-ui-learn-agy](https://github.com/joeseesun/qiaomu-ui-learn-agy) (`★202`) - Native Antigravity MCP App side-pane plugin bundling 13,500+ real UI design references, 62 bilingual interactive component specimens, 44 visual style systems, and one-click Vibe Coding replication briefs. `TypeScript` `Plugin` `MCP` `UI-Design` `Desktop`
- [agystack](https://github.com/jtaroreh/agystack) (`★157`) - Closed-loop agentic engineering plugin for Google Antigravity featuring verify-driven `/loop` hillclimbing, Google Cloud Run `/cloud-swarm` parallel fleets, `watch-pr` babysitting, adversarial diff reviews, and `/deslop` context isolation. `Python` `Plugin` `Workflow` `Swarm` `Hooks`
- [agy-hud](https://github.com/franksde/agy-hud) (`★141`) - Native terminal statusline HUD plugin for Google Antigravity CLI (`agy`) displaying real-time context consumption, model quota usage, active model info, and agent status. `TypeScript` `CLI` `HUD` `Quota` `Plugin`
- [agy-powerline](https://github.com/wassim-azi/agy-powerline) (`★136`) - Zero-dependency Powerline statusline plugin for Antigravity CLI (`agy`) with Gemini/Claude quota pacing, context meters, Git widgets, 22 themes, and configurator at [agy-powerline.com](https://agy-powerline.com/). `JavaScript` `CLI` `Statusline` `Quota` `Plugin`
- [agy-market](https://github.com/azwosile/agy-market) (`★117`) - Community plugin marketplace Sidebar panel and lock-safe installer for Google Antigravity with SHA-256 verification, GitHub URL preflight, and batch updates. `Desktop` `Plugin` `Marketplace` `Sidecar` `CLI`
- [agy-family](https://github.com/xy-tuoren/agy-family) (`★111`) - Transparent Google AI Pro/Ultra (Antigravity) family-group usage board tracking separate Gemini and Claude 5h/weekly quota pools with 0-token overage guards, numeric-only telemetry, and Cloudflare or Docker hosting. `JavaScript` `Quota` `Telemetry` `Cloudflare` `Docker`
- [Antigravity-agy-cmd](https://github.com/zou172866/Antigravity-agy-cmd) (`★95`) - Native Antigravity Desktop and IDE workflow plugin adding task-based multi-agent routing, automatic Boost dispatch, read-only stuck recovery, anti-bypass plan guards, Stop-hook test retries, and a sidecar panel. `JavaScript` `Plugin` `Hooks` `Sidecar` `Workflow`
- [Hagemi Pet for Antigravity](https://github.com/KCFindstr/hagemi-pet-agy) (`★84`) - Native Antigravity Desktop companion pet plugin and sidecar that animates live agent actions inside your window, waves when agents await input, and chats via your existing Antigravity models with zero extra API keys. `JavaScript` `Desktop` `Plugin` `Sidecar` `UX`
- [Antigravity Context Intelligence](https://github.com/souhhcong/antigravity-context-intelligence) (`★54`) - Antigravity Desktop 2.0, CLI, and IDE context monitor with a 10-category token breakdown, cache hit rate and miss causes, learned compaction thresholds, session cost and quota, and a 4-tab agy TUI, using 0 extra LLM tokens. `Plugin` `CLI` `Context` `Telemetry` `Statusline`

</details>

---

## 🏷️ Badge

If your tool is featured in this list, add this badge to your README:

[![Awesome Antigravity Tools](https://img.shields.io/badge/Awesome-Antigravity--Tools-brightgreen?logo=google&logoColor=white)](https://github.com/wllzhang/awesome-antigravity-tools)

```markdown
[![Awesome Antigravity Tools](https://img.shields.io/badge/Awesome-Antigravity--Tools-brightgreen?logo=google&logoColor=white)](https://github.com/wllzhang/awesome-antigravity-tools)
```

---

## 🤝 Contributing

Contributions are welcome! To submit or update a tool, add or edit a single file in [`data/tools/`](data/tools/) (`data/tools/<your-tool-id>.json`) and open a Pull Request — zero merge conflicts across concurrent PRs, and GitHub Actions automatically assembles `data/tools.json`, both READMEs, badges, and the web explorer on merge.

Please read our [Contributing Guidelines](CONTRIBUTING.md) and [Code of Conduct](CODE_OF_CONDUCT.md) before submitting a pull request or issue.
