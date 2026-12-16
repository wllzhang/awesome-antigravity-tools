<!-- AUTO-GENERATED FROM data/tools.json BY scripts/generate_docs.py — DO NOT EDIT DIRECTLY -->

# Awesome Antigravity Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Curated Tools](https://img.shields.io/badge/Curated-85%20Tools-4285F4.svg)](#contents)
[![Daily Health Audit](https://github.com/wllzhang/awesome-antigravity-tools/actions/workflows/health-check.yml/badge.svg)](https://github.com/wllzhang/awesome-antigravity-tools/actions/workflows/health-check.yml)
[![Repository Health](https://img.shields.io/badge/Health%20Audit-85/85%20Active%20%28100%25%29-brightgreen)](health_report.md)
[![Antigravity](https://img.shields.io/badge/Google-Antigravity-4285F4.svg?logo=google)](https://antigravity.google)

> A schema-validated, objectively ranked directory of **open-source engineering tools, IDE extensions, runtime patches, and gateways** built for — or offering dedicated first-class support for — Google Antigravity.

[🌐 Interactive Web Explorer](https://wllzhang.github.io/awesome-antigravity-tools/) · [📊 Comparison Matrix](COMPARISON.md) · [🤖 LLMs.txt](https://wllzhang.github.io/awesome-antigravity-tools/llms.txt) · [中文文档 (Chinese)](README.zh-CN.md) · [Contributing Guidelines](CONTRIBUTING.md) · [Daily Health Report](health_report.md) · [Submit a Tool](https://github.com/wllzhang/awesome-antigravity-tools/issues/new/choose)

---

## 🎯 Curation Principles: Objective, Ranked & Executable

Every repository listed here is **real, active, open-source executable software** with dedicated Google Antigravity support (both Antigravity-native tools and high-quality multi-IDE/multi-agent tools are welcome; bare `SKILL.md` prompt dumps and unmaintained repos are filtered out):
- **Objective Entry Gate**: `Stars ≥ 50`, active code push within `90` days, executable code language (official `google-antigravity`/`google-deepmind` repos and maintainer core fixes exempt).
- **Deterministic Ranking**: Categories follow a 4-tier architecture decision tree and rank projects automatically by daily GitHub stars and health score (`scripts/health-check.py`), showing Top 6 directly and folding overflow into `<details>`.
- **Neutral Third-Party Index**: Listing is purely objective and does not imply endorsement by Google. Users are responsible for reviewing each third-party tool's security, compatibility, and Terms of Service.

> **Ecosystem Pulse**: `85` curated tools across `4` categories · `162.7k` combined GitHub stars · `85/85` active (`100.0%`) · Avg Health Score: `90.9/100` ([Full Audit](health_report.md))

---

## Contents

- [Top 10 Ranked Tools](#-top-10-ranked-tools)
- [Official CLI & SDKs (3)](#-official-cli--sdks)
- [ACP Clients & Protocol Gateways (23)](#-acp-clients--protocol-gateways)
- [Multi-Account & System Runtime (19)](#️-multi-account--system-runtime)
- [Plugins, UI & Telemetry Extensions (40)](#-plugins-ui--telemetry-extensions)
- [Badge](#️-badge)
- [Contributing](#-contributing)

---

## 🏆 Top 10 Ranked Tools

Objectively ranked by daily GitHub stars and health score (see [Comparison Matrix](COMPARISON.md) and [Web Explorer](https://wllzhang.github.io/awesome-antigravity-tools/) for the full interactive index).

| # | Project | Category | Stars | Health | Tags |
| :---: | :--- | :--- | :---: | :---: | :--- |
| 1 | [Antigravity-Manager](https://github.com/lbjlaq/Antigravity-Manager) | 🛠️ Multi-Account & System Runtime | ★35,634 | **93**/100 | `Desktop` `Rust` `Tauri` |
| 2 | [Cockpit Tools](https://github.com/jlcodes99/cockpit-tools) | 🛠️ Multi-Account & System Runtime | ★21,676 | **88**/100 | `Rust` `Multi-Account` `Multi-IDE` |
| 3 | [opencode-antigravity-auth](https://github.com/NoeFabris/opencode-antigravity-auth) | 🔌 ACP Clients & Protocol Gateways | ★11,166 | **91**/100 | `TypeScript` `OpenCode` `OAuth` |
| 4 | [Antigravity-Chinese-Localization](https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization) | 🧩 Plugins, UI & Telemetry Extensions | ★7,027 | **100**/100 | `Localization` `JavaScript` `Patch` |
| 5 | [antigravity-proxy](https://github.com/yuaotian/antigravity-proxy) | 🛠️ Multi-Account & System Runtime | ★6,923 | **93**/100 | `Windows` `C++` `Proxy` |
| 6 | [agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) | 🧩 Plugins, UI & Telemetry Extensions | ★6,611 | **100**/100 | `Desktop` `Plugin` `UX` |
| 7 | [agy-fast](https://github.com/INK-Q/agy-fast) | 🧩 Plugins, UI & Telemetry Extensions | ★5,756 | **100**/100 | `TypeScript` `MCP` `Plugin` |
| 8 | [obsidian-prism](https://github.com/RMvdesi/obsidian-prism) | 🧩 Plugins, UI & Telemetry Extensions | ★5,718 | **100**/100 | `Desktop` `UI` `WebGL2` |
| 9 | [vscode-antigravity-cockpit](https://github.com/jlcodes99/vscode-antigravity-cockpit) | 🧩 Plugins, UI & Telemetry Extensions | ★4,884 | **87**/100 | `VS Code` `TypeScript` `HUD` |
| 10 | [antigravity-sdk-python](https://github.com/google-antigravity/antigravity-sdk-python) | 🚀 Official CLI & SDKs | ★4,604 | **97**/100 | `Official` `Python` `SDK` |

---

## 🚀 Official CLI & SDKs

First-party CLI harnesses, SDKs, and official plugins published directly by Google (`google-antigravity` and `google-deepmind`).

- [antigravity-sdk-python](https://github.com/google-antigravity/antigravity-sdk-python) (`★4.6k`) - Official Apache-2.0 Python SDK for building programmatic AI agents and workflows powered directly by Google Antigravity. `Official` `Python` `SDK`
- [antigravity-cli](https://github.com/google-antigravity/antigravity-cli) (`★3.7k`) - Official Antigravity CLI (`agy`) bringing the reasoning, execution, and orchestration capabilities of the Antigravity agent harness directly into the terminal. `Official` `CLI` `Terminal`
- [robotics-antigravity-plugin](https://github.com/google-deepmind/robotics-antigravity-plugin) (`★578`) - Official Google DeepMind Antigravity plugin suite providing Python tooling and workflows for MuJoCo simulation and real-world agentic robotics. `Official` `DeepMind` `Python` `Robotics` `Plugin`

---

## 🔌 ACP Clients & Protocol Gateways

External clients (Web/PWA/IM), host integrations (Paseo, OpenCode, Pi), and OpenAI/Anthropic/media API gateways connecting to Antigravity via `agy acp`, Enterprise Gateway (`genai`), or Google Flow APIs.

- [opencode-antigravity-auth](https://github.com/NoeFabris/opencode-antigravity-auth) (`★11.2k`) - OpenCode plugin enabling Google Antigravity OAuth authentication to access Antigravity Gemini and Claude models directly inside OpenCode. `TypeScript` `OpenCode` `OAuth` `Plugin`
- [antigravity-claude-proxy](https://github.com/badrisnarayanan/antigravity-claude-proxy) (`★4.1k`) - Anthropic-compatible API proxy backed by Antigravity Cloud Code exposing Claude and Gemini models for Claude Code CLI and OpenClaw. `JavaScript` `Gateway` `Proxy` `Multi-Agent`
- [flow2api](https://github.com/TheSmallHanCat/flow2api) (`★3.3k`) - OpenAI and Gemini compatible API gateway for Google Flow (Veo 3.1, Nano Banana, and Omni) featuring multi-account pooling, automatic cookie refresh, and proxy support. `Python` `Docker` `Google-Flow` `Gateway`
- [agy-staff](https://github.com/keli-wen/agy-staff) (`★976`) - Cross-agent orchestration plugin enabling Claude Code, OpenAI Codex, DeepSeek Harness, OpenCode, and Pi to delegate tasks to Google Antigravity CLI (`agy`). `JavaScript` `CLI` `Multi-Agent` `Orchestration`
- [Claw Orchestrator](https://github.com/Enderfga/claw-orchestrator) (`★665`) - Unified multi-engine coding agent runtime orchestrating Antigravity, Claude Code, Codex, Grok Build, and OpenCode with cross-engine fan-out, councils, session handoff, and ACP/MCP support. `TypeScript` `ACP` `MCP` `Multi-Agent` `Orchestration`
- [Antigravity for Android](https://github.com/werdio325-png/antigravity-android) (`★466`) - Standalone ARM64 Android client and autonomous freeform environment for running Google Antigravity natively on Android devices. `JavaScript` `Android` `Mobile` `Client`

<details>
<summary>Show 17 more verified tools (ranked by GitHub stars)</summary>

- [Vibex](https://github.com/vibex-ai/vibex) (`★389`) - Rust GPUI desktop, terminal, and mobile multi-agent workspace supporting Google Antigravity, Codex, Claude Code, OpenCode, Pi, and DeepSeek Harness via ACP. `Rust` `GPUI` `ACP` `Multi-Agent` `Client`
- [dsh-agy-link](https://github.com/amlyczz/dsh-agy-link) (`★337`) - DeepSeek Harness plugin bridging Google Antigravity (`agy` CLI / ACP) models with streaming chat, thinking output, tool calls, usage stats, and multi-account GUI management. `TypeScript` `ACP` `Plugin` `Multi-Account`
- [Antigravity Link](https://github.com/cafeTechne/antigravity-link-extension) (`★231`) - VS Code and Antigravity IDE extension providing a mobile companion to mirror AI sessions on phones, send prompts, stop generation, and automate via 9 MCP tools or OpenAPI. `TypeScript` `MCP` `Mobile` `Remote` `OpenAPI`
- [porta](https://github.com/L1M80/porta) (`★222`) - Self-hosted lightweight remote web interface and mobile PWA companion for controlling and monitoring local Google Antigravity sessions over WebSocket. `TypeScript` `Web` `Mobile` `PWA`
- [Verre](https://github.com/EveningStudy/verre) (`★178`) - Lightweight native Rust desktop UI (~14 MB) managing 22 built-in coding agents including Google Antigravity, Claude Code, Codex, and Cursor plus any ACP server with mobile remote access. `Rust` `Tauri` `ACP` `Multi-Agent` `Remote`
- [AGY-BYOM](https://github.com/minhdevtry/agy-byom) (`★174`) - Local Go gateway bringing OpenRouter, DeepSeek, Anthropic, ChatGPT subscriptions, Ollama, and vLLM models directly into Google Antigravity's model picker, Orchestrator, and `/swarm` without app patching. `Go` `Gateway` `Proxy` `BYOM` `CLI`
- [pi-antigravity-acp-provider](https://github.com/zacbemis/pi-antigravity-acp-provider) (`★148`) - First-class Agent Client Protocol (`agy acp`) provider extension bridging Google Antigravity CLI sessions and models natively into the Pi coding agent. `TypeScript` `ACP` `Provider`
- [ACP-Ant](https://github.com/czg86389-hub/ACP-Ant) (`★131`) - OpenAI and Anthropic compatible API server bridging Google's official Antigravity CLI over ACP with per-account proxy and tool-calling support. `Python` `ACP` `Gateway`
- [Wanda](https://github.com/robbin/wanda) (`★102`) - Local shared-brain daemon, Telegram bridge, and ACP proxy supporting Google Antigravity CLI alongside multi-backend personal coding agents. `TypeScript` `ACP` `Telegram` `Multi-Agent` `Remote`
- [antigravity-acp](https://github.com/shubzkothekar/antigravity-acp) (`★97`) - Bun-powered Agent Client Protocol (ACP) server wrapping Google Antigravity's `agy` CLI so ACP-compatible editors can drive `agy` with live streaming and history replay. `TypeScript` `Bun` `ACP` `Gateway`
- [paseo-agy-acp](https://github.com/tiezbro/paseo-agy-acp) (`★79`) - Apache-2.0 Paseo provider powered by the official `agy acp` kernel enabling dual Antigravity Pro account coexistence, mode mapping, admission queuing, and skill discovery. `TypeScript` `ACP` `Provider` `Multi-Account`
- [opencode-antigravity-acp](https://github.com/system1970/opencode-antigravity-acp) (`★79`) - OpenCode Desktop and CLI plugin connecting Antigravity models via the official agy acp stdio protocol with Code Mode MCP, Pure ACP opt-out, and plain-text cross-model handoff. `TypeScript` `ACP` `OpenCode` `Plugin` `MCP`
- [liftgate](https://github.com/acking-you/liftgate) (`★76`) - Run Antigravity as a local OpenAI Responses and Anthropic Messages gateway via official `agy acp` over stdio with native GPUI desktop and TUI controls. `Rust` `GPUI` `Gateway`
- [agy-bridge](https://github.com/sshahzaiib/agy-bridge) (`★74`) - MCP bridge enabling Claude Code to delegate large-context tasks to Google Antigravity CLI (`agy`) with model routing, fallback, session continuity, and output truncation. `TypeScript` `MCP` `CLI` `Multi-Agent` `Bridge`
- [paseo-antigravity](https://github.com/robbin/paseo-antigravity) (`★70`) - Stability-focused Paseo plugin wrapping the official agy acp CLI with SSE stall recovery, process-group cancellation cleanup, and history replay fixes. `TypeScript` `ACP` `Provider` `Paseo`
- [agy-gyro](https://github.com/topjohnwu/agy-gyro) (`★52`) - High-performance Rust local Antigravity Enterprise Gateway (`genai` wire protocol), transient HTTP 429/5xx retry proxy, and live token usage monitor. `Rust` `Gateway` `Proxy` `Telemetry`
- [agy-bot](https://github.com/JerryXiong/agy-bot) (`★50`) - Multi-agent Telegram-style IM workbench inside Antigravity powered strictly by official `agy acp --stdio` and native Sidecar, with warm resident sessions, inline tool approvals, macOS app, and Tailscale PWA. `JavaScript` `ACP` `Plugin` `Sidecar` `PWA`

</details>

---

## 🛠️ Multi-Account & System Runtime

Standalone local credential switchers, Windows non-TUN DLL proxy injectors, and OS-level filesystem runtime fixes operating around Antigravity processes.

- [Antigravity-Manager](https://github.com/lbjlaq/Antigravity-Manager) (`★35.6k`) - Native desktop account manager and one-click switcher for Antigravity built with Tauri v2 (Rust) and React. `Desktop` `Rust` `Tauri`
- [Cockpit Tools](https://github.com/jlcodes99/cockpit-tools) (`★21.7k`) - Universal Rust AI IDE account manager supporting Antigravity IDE, Codex, GitHub Copilot, Windsurf, Kiro, and Cursor with multi-account switching, quota monitoring, wake-up automation, and multi-instance management. `Rust` `Multi-Account` `Multi-IDE` `Quota` `Desktop`
- [antigravity-proxy](https://github.com/yuaotian/antigravity-proxy) (`★6.9k`) - Transparent Windows DLL-injection proxy utility that routes Antigravity process traffic through SOCKS5/HTTP proxies without requiring TUN mode. `Windows` `C++` `Proxy`
- [AntigravityManager](https://github.com/Draculabo/AntigravityManager) (`★2.7k`) - Desktop application for managing Google accounts across Antigravity Classic, Antigravity IDE, and `agy` CLI with real-time quota views. `Desktop` `TypeScript` `Quota`
- [AI Unlocker (confeden/Antigravity)](https://github.com/confeden/Antigravity) (`★2.4k`) - Cross-platform Rust local network routing, DNS/proxy setup, and environment compatibility utility supporting Antigravity 2.0, IDE, CLI, and VS Code extension without VPN. `Rust` `Network` `DNS` `Patch` `Desktop`
- [Open AG Patcher](https://github.com/trustybird/AvenCores-open-antigravity-patcher) (`★2.1k`) - Open-source Python runtime patcher targeting Google Antigravity IDE and CLI environment and eligibility checks. `Python` `Patch` `CLI` `IDE`

<details>
<summary>Show 13 more verified tools (ranked by GitHub stars)</summary>

- [loysger/Antigravity](https://github.com/loysger/Antigravity) (`★1.2k`) - Cross-platform Rust launcher and network compatibility tool for running Google Antigravity IDE, 2.0, and CLI without VPN across Windows, macOS, and Linux. `Rust` `Network` `Launcher` `Desktop`
- [antigravity-hakimi](https://github.com/cli117/antigravity-hakimi) (`★906`) - Standalone macOS Apple Silicon enhanced Antigravity Desktop builder with Keychain multi-account cold-switching, region/CLI/VS Code patching, Remote SSH adaptation, quota monitoring, and localization without modifying the official app. `JavaScript` `macOS` `Multi-Account` `Patch` `Localization`
- [AGY Lab](https://github.com/Fanch-hui/agy-lab) (`★866`) - Isolated local Antigravity Desktop and `agy-lab` CLI harness enabling third-party OpenAI-compatible models, ChatGPT sign-in, multi-account Google/ChatGPT switching, and optional Chinese UI. `JavaScript` `Desktop` `CLI` `Multi-Account` `BYOM`
- [Antigravity Cleaner](https://github.com/dalroot/antigravity-cleaner) (`★756`) - Cross-platform Go fixer, region/HTTP 403 patcher, and direct non-TUN proxy injector for Google Antigravity across Windows, macOS, and Linux. `Go` `Proxy` `Patch` `CLI`
- [agy-manager (eligibility-antigravity-patcher)](https://github.com/QNIX-Dev/eligibility-antigravity-patcher) (`★740`) - Cross-platform Python environment manager for Antigravity CLI, Manager, and IDE providing eligibility patching on Windows/Linux/macOS plus multi-account profile switching and quota monitoring. `Python` `Multi-Account` `Patch` `Quota` `CLI`
- [Antigravity Bypass Russia](https://github.com/vezlin1/antigravity-bypass-russia) (`★627`) - Lightweight Rust SmartDNS NRPT and SIMD binary patcher enabling no-VPN access to Google Antigravity and Gemini on Windows, macOS, and Linux. `Rust` `Network` `DNS` `Patch`
- [ParaGravity](https://github.com/edison-land/paragravity) (`★423`) - Native non-invasive Python CLI (`pgrav`) for running multiple Google Antigravity accounts side-by-side in independent isolated sandbox windows on macOS and Windows. `Python` `Multi-Account` `Sandbox` `CLI`
- [agy-switch](https://github.com/anglee0323/agy-switch) (`★320`) - Cross-platform Tauri desktop app, tray widget, and CLI synchronizing Antigravity accounts, quota-based smart switching, and token analytics across Desktop, CLI, and IDE. `Rust` `Tauri` `CLI` `Multi-Account` `Quota`
- [agy-auth](https://github.com/fikrilal/agy-auth) (`★161`) - Lightweight Go CLI utility for fast multi-account profile management and credential switching across Google Antigravity CLI (`agy`) and Desktop. `Go` `CLI` `Multi-Account`
- [agy-unlock](https://github.com/trustybird/agy-unlock) (`★107`) - Cross-platform Python patcher targeting Antigravity 2.0 `language_server`, `agy` CLI, IDE `main.js`, and Desktop `app.asar` with byte-exact `.agybak` rollback. `Python` `Patch` `CLI` `Desktop`
- [Antigravity Bypass (MCP Tool Limit Patch)](https://github.com/Futureppo/antigravity_bypass) (`★87`) - Go patcher raising local MCP tool count limits to 8,192 in Antigravity IDE and Desktop with automatic binary detection, backup, and rollback. `Go` `MCP` `Patch` `IDE` `Desktop`
- [agy-swap](https://github.com/aklkbqx/agy-swap) (`★81`) - Go terminal multi-account switcher and live quota console for `agy` CLI and Antigravity IDE showing 5-hour/weekly Gemini and Claude/GPT quotas with supervised auto-swap handoffs. `Go` `Multi-Account` `Quota` `TUI` `CLI`
- [antigravity-junction-skill-fix](https://github.com/wllzhang/antigravity-junction-skill-fix) - Hybrid dual-mode Windows skill bridge pairing non-destructive skills.json Manifest mode for global skills with zero-pollution NTFS HardLink mode and externalized state for workspace skills, fixing Go 1.23+ reparse-point skips. `Windows` `PowerShell` `NTFS` `Plugin`

</details>

---

## 🧩 Plugins, UI & Telemetry Extensions

Extensions, native `plugin.json`/hook suites, themes, localization/RTL packs, CLI statuslines, and quota/context dashboards built for Antigravity Desktop, IDE, and `agy` CLI.

- [Antigravity-Chinese-Localization](https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization) (`★7.0k`) - MIT-licensed one-click Chinese localization toolkit and UI translation patch tailored for Google Antigravity IDE. `Localization` `JavaScript` `Patch`
- [agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) (`★6.6k`) - Native workbench enhancement plugin for Antigravity 2.0 with 13 UI locales, compact layout, context/cache/quota telemetry, multi-account switching, no-TUN proxy, SSH/WSL2 support, Office preview, and external Codex/Claude subagents. `Desktop` `Plugin` `UX` `Telemetry` `Localization`
- [agy-fast](https://github.com/INK-Q/agy-fast) (`★5.8k`) - Zero-dependency, policy-compliant local MCP accelerator plugin for Google Antigravity (CLI, Desktop, and IDE) cutting agent turns, billable token quota, and upload traffic. `TypeScript` `MCP` `Plugin` `Performance`
- [obsidian-prism](https://github.com/RMvdesi/obsidian-prism) (`★5.7k`) - Optical UI suite for Google Antigravity Desktop featuring WebGL2 prism themes, damped-spring motion, a 512K context vial, reasoning slider, and pixel mascots. `Desktop` `UI` `WebGL2` `Plugin` `JavaScript`
- [vscode-antigravity-cockpit](https://github.com/jlcodes99/vscode-antigravity-cockpit) (`★4.9k`) - VS Code extension for real-time Antigravity model quota tracking, status bar countdowns, multi-model pinning, and capability HUDs. `VS Code` `TypeScript` `HUD`
- [antigravity2-cn](https://github.com/qqxpee/antigravity2-cn) (`★3.9k`) - Zero-dependency Simplified and Traditional Chinese localization injector for Antigravity 2.0 Desktop using syntax-verified atomic ASAR patching and Shadow DOM code isolation. `Desktop` `Localization` `Node.js` `Patch`

<details>
<summary>Show 34 more verified tools (ranked by GitHub stars)</summary>

- [antigravity-context-viewer](https://github.com/elviscjn-cjn/antigravity-context-viewer) (`★3.1k`) - Context window and token usage dashboard for Google Antigravity 2.x tracking real-time context budgets, 5h/weekly model quotas, generation speed, and CLI history. `Desktop` `CLI` `Context` `Quota` `JavaScript`
- [Antigravity-Hans](https://github.com/yuexps/Antigravity-Hans) (`★1.6k`) - Single-binary Go Chinese localization tool for Google Antigravity Desktop and Antigravity IDE using zero-ASAR-patch local CDP live translation to preserve official signatures, plus static IDE patch mode and proxy launcher. `Go` `Desktop` `IDE` `Localization` `Zero-Patch`
- [Antigravity Usage & Speed Monitor](https://github.com/yuhuan-dev/antigravity-usage-monitor) (`★1.2k`) - Zero-dependency local monitor for Antigravity 2.0, IDE, VS Code extension, and CLI tracking token usage, context windows, quotas, generation speed (TPS), TTFT, and subagent analytics. `JavaScript` `Quota` `Telemetry` `Context` `Plugin`
- [chuanban-antigravity-theme-patch](https://github.com/Anarcadia/chuanban-antigravity-theme-patch) (`★1.2k`) - Non-invasive loopback CDP runtime patch for Antigravity Desktop 2.0 adding theme presets, CJK/serif typography, 2,371 Chinese UI translations, and read-only SQLite token telemetry without modifying app.asar. `Desktop` `Theme` `Localization` `CDP` `Telemetry`
- [opencode-quota](https://github.com/slkiser/opencode-quota) (`★1.2k`) - OpenCode TUI and Desktop plugin tracking quota, token usage, and cost with zero context pollution across Google Antigravity, Cursor, Copilot, OpenAI, and more. `TypeScript` `OpenCode` `Quota` `Multi-Agent` `Plugin`
- [antigravity-codex-theme](https://github.com/nkjDSLcvanv/antigravity-codex-theme) (`★1.0k`) - Desktop 2.0 enhancement plugin for Google Antigravity adding Codex light/dark themes, local SFNT font selection, 5h/7d quota HUD, 2,100+ Chinese UI translations, and live session telemetry via CDP. `Desktop` `Theme` `Localization` `Quota` `CDP`
- [antigravity-panel](https://github.com/n2ns/antigravity-panel) (`★980`) - Quota monitor and cache manager for Google Antigravity IDE tracking Gemini, Claude, and GPT limits with usage trend analytics. `VS Code` `TypeScript` `Quota`
- [Antigravity-jailbreak](https://github.com/Minglink/Antigravity-jailbreak) (`★869`) - Versioned, reversible rule and patch system for Google Antigravity 2.x on Windows with verification tests, upgrades, and rollback. `JavaScript` `Desktop` `Patch` `Plugin`
- [Context Attachment Manager (CAM)](https://github.com/chipfighter/context-attachment-manager) (`★840`) - Local multimodal context manager replacing repeated screenshots and generated images with short IDs across Google Antigravity App, Codex, and Claude Code to reduce token bloat. `TypeScript` `Context` `MCP` `Multi-Agent` `Plugin`
- [Antigravity-zh-CN](https://github.com/MIMICTE/Antigravity-zh-CN) (`★744`) - Open-source Python Simplified Chinese localization patch for Google Antigravity Desktop on Windows. `Python` `Localization` `Desktop` `Patch`
- [antigravity-desktop-cn](https://github.com/Silas-02/antigravity-desktop-cn) (`★657`) - Zero-dependency native Node.js Simplified Chinese localization toolkit for Google Antigravity Desktop with strict content-isolation guards, optional context monitor, and one-click lossless restore. `Desktop` `Localization` `Node.js` `Patch`
- [agy-capsule](https://github.com/Lumidarin/agy-capsule) (`★528`) - Inline composer capsule HUD for Google Antigravity Desktop and Antigravity IDE displaying live context usage, model quotas, cache hit status, and generation speed. `Desktop` `HUD` `Quota` `Context` `JavaScript`
- [Antigravity BreakArmor](https://github.com/Dgkncn/antigravity-breakarmor) (`★513`) - One-click Antigravity Desktop deployment suite combining compact rules (`GEMINI.md`), 3-stage lifecycle hooks (`SessionStart`/`PreInvocation`), auto-update freeze, async health overlay, and lossless rollback. `Python` `Hooks` `Desktop` `Patch` `Plugin`
- [agy-context-dashboard](https://github.com/wycocoyu/agy-context-dashboard) (`★507`) - Antigravity Desktop 2.0, IDE, and CLI dashboard displaying 8-category context breakdown, token throughput, cache hit rate, 5-hour/weekly quotas, and optional non-invasive Chinese UI localization. `Desktop` `Context` `Quota` `Localization` `Plugin`
- [antigravity-rtl](https://github.com/mmnaderi/antigravity-rtl) (`★451`) - Smart Right-to-Left (RTL) layout and bidirectional typography patcher for Google Antigravity Desktop and Antigravity IDE supporting Persian, Arabic, and Hebrew. `Localization` `RTL` `JavaScript` `Patch`
- [Antigravity-agy-dart](https://github.com/zou172866/Antigravity-agy-dart) (`★416`) - Native Google Antigravity plugin combining automatic KV prompt-cache warm-up, SQLite FTS5 context compression, live context metering, and crashed session recovery. `JavaScript` `Plugin` `MCP` `Cache` `Context`
- [antigravity-chinese](https://github.com/yiheng8023/antigravity-chinese) (`★354`) - Node.js Chinese localization and lifecycle suite for Antigravity Desktop 2.0 and the VS Code extension, featuring ASAR/menu patching, Swarm UI translation, backup/restore, and drift audits. `Desktop` `Localization` `Node.js` `Patch` `VS Code`
- [antigrative-dashboard](https://github.com/ATtacK030130/antigrative-dashboard) (`★286`) - Compact inline HUD beside the Antigravity model selector showing token throughput, prompt cache hit rate, context occupancy, and hoverable 5-hour/weekly quotas across Desktop, IDE, and CLI. `Desktop` `HUD` `Context` `Quota` `Plugin`
- [agy-max](https://github.com/wangbingnan136/agy-max) (`★249`) - Modular Antigravity 2.0 plugin (macOS-tested; Win/Linux untested) combining agy-fast acceleration, 53-week token telemetry, dual-ring quota gauges, multilingual UI, Prism optics, SSH remote projects, and keyring switching. `Desktop` `Plugin` `Telemetry` `Quota` `SSH`
- [antigravity-langpack](https://github.com/CHANPAJN/antigravity-langpack) (`★229`) - Zero-ASAR-patch native UI localization pack (15 offline locales, 3,300+ entries) for Google Antigravity Desktop, IDE, and VS Code extension that survives Stable and Insiders auto-updates automatically. `Localization` `Desktop` `CDP` `VS Code` `JavaScript`
- [antigravity-plugin-context-mode](https://github.com/Domush/antigravity-plugin-context-mode) (`★228`) - Zero-dependency local-first context compression plugin for Google Antigravity that intercepts verbose terminal output, build logs, and large files to cut prompt token bloat by over 90%. `JavaScript` `Plugin` `Context` `Hooks` `Performance`
- [agy-beautify](https://github.com/hongyanmo/agy-beautify) (`★223`) - Modular Antigravity 2.0 plugin offering 12 toggleable modules: Liquid Glass/light/dark themes, dual-layer plugin conflict detection, Token/USD/TTFT call-log monitor, Office preview, auto-compact, and no-TUN system proxy launcher. `Desktop` `Theme` `Plugin` `Telemetry` `Proxy`
- [AGY Console (agy-monitor)](https://github.com/aishadiaodeqishui/agy-monitor) (`★213`) - All-in-one Antigravity console featuring live quota/context HUD, token handoff saver, transparent wallpapers, 12 glowing input styles, AI desktop pet, and multi-account switching. `JavaScript` `Quota` `Theme` `HUD` `Plugin`
- [qiaomu-ui-learn-agy](https://github.com/joeseesun/qiaomu-ui-learn-agy) (`★204`) - Native Antigravity MCP App side-pane plugin bundling 13,500+ real UI design references, 62 bilingual interactive component specimens, 44 visual style systems, and one-click Vibe Coding replication briefs. `TypeScript` `Plugin` `MCP` `UI-Design` `Desktop`
- [AGY Claude Style](https://github.com/0DNANCY/agy-claude-style) (`★162`) - Non-invasive CDP-injected Antigravity plugin adding fluid themes, typography controls, live wallpapers, pixel mascot Clawd, hooks guardrails, multilingual localization, and Token HUD. `JavaScript` `Theme` `Localization` `HUD` `Plugin`
- [agystack](https://github.com/jtaroreh/agystack) (`★156`) - Closed-loop agentic engineering plugin for Google Antigravity featuring verify-driven `/loop` hillclimbing, Google Cloud Run `/cloud-swarm` parallel fleets, `watch-pr` babysitting, adversarial diff reviews, and `/deslop` context isolation. `Python` `Plugin` `Workflow` `Swarm` `Hooks`
- [agy-hud](https://github.com/franksde/agy-hud) (`★145`) - Native terminal statusline HUD plugin for Google Antigravity CLI (`agy`) displaying real-time context consumption, model quota usage, active model info, and agent status. `TypeScript` `CLI` `HUD` `Quota` `Plugin`
- [agy-powerline](https://github.com/wassim-azi/agy-powerline) (`★138`) - Zero-dependency Powerline statusline plugin for Antigravity CLI (`agy`) with Gemini/Claude quota pacing, context meters, Git widgets, 22 themes, and configurator at [agy-powerline.com](https://agy-powerline.com/). `JavaScript` `CLI` `Statusline` `Quota` `Plugin`
- [agy-family](https://github.com/xy-tuoren/agy-family) (`★126`) - Transparent Google AI Pro/Ultra (Antigravity) family-group usage board tracking separate Gemini and Claude 5h/weekly quota pools with 0-token overage guards, numeric-only telemetry, and Cloudflare or Docker hosting. `JavaScript` `Quota` `Telemetry` `Cloudflare` `Docker`
- [agy-market](https://github.com/azwosile/agy-market) (`★118`) - Community plugin marketplace Sidebar panel and lock-safe installer for Google Antigravity with SHA-256 verification, GitHub URL preflight, and batch updates. `Desktop` `Plugin` `Marketplace` `Sidecar` `CLI`
- [Antigravity-agy-cmd](https://github.com/zou172866/Antigravity-agy-cmd) (`★97`) - Native Antigravity Desktop and IDE workflow plugin adding task-based multi-agent routing, automatic Boost dispatch, read-only stuck recovery, anti-bypass plan guards, Stop-hook test retries, and a sidecar panel. `JavaScript` `Plugin` `Hooks` `Sidecar` `Workflow`
- [TavernInAGY](https://github.com/FACK-ANTHROPEEC/Tavern-In-AGY) (`★87`) - Native Antigravity MCP Apps and lifecycle-hook sidebar plugin bringing SillyTavern character cards, QuickJS WASM WorldInfo, MVU state tracking, and floor UI into Antigravity. `TypeScript` `MCP` `Plugin` `Hooks` `UI`
- [Hagemi Pet for Antigravity](https://github.com/KCFindstr/hagemi-pet-agy) (`★86`) - Native Antigravity Desktop companion pet plugin and sidecar that animates live agent actions inside your window, waves when agents await input, and chats via your existing Antigravity models with zero extra API keys. `JavaScript` `Desktop` `Plugin` `Sidecar` `UX`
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
