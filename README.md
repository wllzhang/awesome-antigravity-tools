<!-- AUTO-GENERATED FROM data/tools.json BY scripts/generate_docs.py — DO NOT EDIT DIRECTLY -->

# Awesome Antigravity Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Curated Tools](https://img.shields.io/badge/Curated-68%20Tools-4285F4.svg)](#contents)
[![Daily Health Audit](https://github.com/wllzhang/awesome-antigravity-tools/actions/workflows/health-check.yml/badge.svg)](https://github.com/wllzhang/awesome-antigravity-tools/actions/workflows/health-check.yml)
[![Repository Health](https://img.shields.io/badge/Health%20Audit-68/68%20Active%20%28100%25%29-brightgreen)](health_report.md)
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

> **Ecosystem Pulse**: `68` curated tools across `10` categories · `105.3k` combined GitHub stars · `68/68` active (`100.0%`) · Avg Health Score: `89.4/100` ([Full Audit](health_report.md))

---

## Contents

- [Official CLI & SDKs (3)](#-official-cli--sdks)
- [Desktop Workbenches & Themes (9)](#-desktop-workbenches--themes)
- [Localization & RTL Patches (7)](#-localization--rtl-patches)
- [Quota, Context & Usage Telemetry (9)](#-quota-context--usage-telemetry)
- [CLI Statuslines & TUI (5)](#-cli-statuslines--tui)
- [Multi-Account Managers (6)](#-multi-account-managers)
- [Performance, Context & Workflow (7)](#-performance-context--workflow)
- [ACP Gateways & Client Integrations (13)](#-acp-gateways--client-integrations)
- [Remote Control & IM Workbenches (5)](#-remote-control--im-workbenches)
- [Proxy, System Fixes & Utilities (4)](#-proxy-system-fixes--utilities)
- [Badge](#️-badge)
- [Contributing](#-contributing)

---

## 🚀 Official CLI & SDKs

First-party command-line harnesses, SDKs, and official plugins maintained by Google (`google-antigravity` and `google-deepmind`) for terminal workflows and programmatic agent orchestration.

- [antigravity-cli](https://github.com/google-antigravity/antigravity-cli) - Official Antigravity CLI (`agy`) bringing the reasoning, execution, and orchestration capabilities of the Antigravity agent harness directly into the terminal. `Official` `CLI` `Terminal`
- [antigravity-sdk-python](https://github.com/google-antigravity/antigravity-sdk-python) - Official Apache-2.0 Python SDK for building programmatic AI agents and workflows powered directly by Google Antigravity. `Official` `Python` `SDK`
- [robotics-antigravity-plugin](https://github.com/google-deepmind/robotics-antigravity-plugin) - Official Google DeepMind Antigravity plugin suite providing Python tooling and workflows for MuJoCo simulation and real-world agentic robotics. `Official` `DeepMind` `Python` `Robotics` `Plugin`

---

## 🎨 Desktop Workbenches & Themes

All-in-one Antigravity Desktop 2.0 enhancement plugins, optical and Codex-style UI themes, typography tweaks, and community plugin marketplaces.

- [agy-beautify](https://github.com/hongyanmo/agy-beautify) - Modular Antigravity 2.0 plugin offering 12 toggleable modules: Liquid Glass/light/dark themes, dual-layer plugin conflict detection, Token/USD/TTFT call-log monitor, Office preview, auto-compact, and no-TUN system proxy launcher. `Desktop` `Theme` `Plugin` `Telemetry` `Proxy`
- [agy-market](https://github.com/azwosile/agy-market) - Community plugin marketplace Sidebar panel and lock-safe installer for Google Antigravity with SHA-256 verification, GitHub URL preflight, and batch updates. `Desktop` `Plugin` `Marketplace` `Sidecar` `CLI`
- [agy-max](https://github.com/wangbingnan136/agy-max) - Modular Antigravity 2.0 plugin (macOS-tested; Win/Linux untested) combining agy-fast acceleration, 53-week token telemetry, dual-ring quota gauges, multilingual UI, Prism optics, SSH remote projects, and keyring switching. `Desktop` `Plugin` `Telemetry` `Quota` `SSH`
- [agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) - Native workbench enhancement plugin for Antigravity 2.0 with 13 UI locales, compact layout, context/cache/quota telemetry, multi-account switching, no-TUN proxy, SSH/WSL2 support, Office preview, and external Codex/Claude subagents. `Desktop` `Plugin` `UX` `Telemetry` `Localization`
- [antigravity-codex-theme](https://github.com/nkjDSLcvanv/antigravity-codex-theme) - Desktop 2.0 enhancement plugin for Google Antigravity adding Codex light/dark themes, local SFNT font selection, 5h/7d quota HUD, 2,100+ Chinese UI translations, and live session telemetry via CDP. `Desktop` `Theme` `Localization` `Quota` `CDP`
- [chuanban-antigravity-theme-patch](https://github.com/Anarcadia/chuanban-antigravity-theme-patch) - Non-invasive loopback CDP runtime patch for Antigravity Desktop 2.0 adding theme presets, CJK/serif typography, 2,371 Chinese UI translations, and read-only SQLite token telemetry without modifying app.asar. `Desktop` `Theme` `Localization` `CDP` `Telemetry`
- [Hagemi Pet for Antigravity](https://github.com/KCFindstr/hagemi-pet-agy) - Native Antigravity Desktop companion pet plugin and sidecar that animates live agent actions inside your window, waves when agents await input, and chats via your existing Antigravity models with zero extra API keys. `JavaScript` `Desktop` `Plugin` `Sidecar` `UX`
- [obsidian-prism](https://github.com/RMvdesi/obsidian-prism) - Optical UI suite for Google Antigravity Desktop featuring WebGL2 prism themes, damped-spring motion, a 512K context vial, reasoning slider, and pixel mascots. `Desktop` `UI` `WebGL2` `Plugin` `JavaScript`
- [qiaomu-ui-learn-agy](https://github.com/joeseesun/qiaomu-ui-learn-agy) - Native Antigravity MCP App side-pane plugin bundling 13,500+ real UI design references, 62 bilingual interactive component specimens, 44 visual style systems, and one-click Vibe Coding replication briefs. `TypeScript` `Plugin` `MCP` `UI-Design` `Desktop`

---

## 🌐 Localization & RTL Patches

Zero-ASAR-patch multilingual UI packs, Simplified and Traditional Chinese localization engines, and Right-to-Left (RTL) bidirectional layout patches for Antigravity Desktop, IDE, and VS Code.

- [antigravity-chinese](https://github.com/yiheng8023/antigravity-chinese) - Node.js Chinese localization and lifecycle suite for Antigravity Desktop 2.0 and the VS Code extension, featuring ASAR/menu patching, Swarm UI translation, backup/restore, and drift audits. `Desktop` `Localization` `Node.js` `Patch` `VS Code`
- [Antigravity-Chinese-Localization](https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization) - MIT-licensed one-click Chinese localization toolkit and UI translation patch tailored for Google Antigravity IDE. `Localization` `JavaScript` `Patch`
- [antigravity-desktop-cn](https://github.com/Silas-02/antigravity-desktop-cn) - Zero-dependency native Node.js Simplified Chinese localization toolkit for Google Antigravity Desktop with strict content-isolation guards, optional context monitor, and one-click lossless restore. `Desktop` `Localization` `Node.js` `Patch`
- [Antigravity-Hans](https://github.com/yuexps/Antigravity-Hans) - Single-binary Go Chinese localization tool for Google Antigravity Desktop and Antigravity IDE using zero-ASAR-patch local CDP live translation to preserve official signatures, plus static IDE patch mode and proxy launcher. `Go` `Desktop` `IDE` `Localization` `Zero-Patch`
- [antigravity-langpack](https://github.com/CHANPAJN/antigravity-langpack) - Zero-ASAR-patch native UI localization pack (15 offline locales, 3,300+ entries) for Google Antigravity Desktop, IDE, and VS Code extension that survives Stable and Insiders auto-updates automatically. `Localization` `Desktop` `CDP` `VS Code` `JavaScript`
- [antigravity-rtl](https://github.com/mmnaderi/antigravity-rtl) - Smart Right-to-Left (RTL) layout and bidirectional typography patcher for Google Antigravity Desktop and Antigravity IDE supporting Persian, Arabic, and Hebrew. `Localization` `RTL` `JavaScript` `Patch`
- [antigravity2-cn](https://github.com/qqxpee/antigravity2-cn) - Zero-dependency Simplified and Traditional Chinese localization injector for Antigravity 2.0 Desktop using syntax-verified atomic ASAR patching and Shadow DOM code isolation. `Desktop` `Localization` `Node.js` `Patch`

---

## 📊 Quota, Context & Usage Telemetry

Dedicated HUDs, dashboards, and IDE extensions tracking 5-hour/weekly model quotas, context window breakdowns, prompt cache hit rates, family-group pools, and reset cycles.

- [agy-capsule](https://github.com/Lumidarin/agy-capsule) - Inline composer capsule HUD for Google Antigravity Desktop and Antigravity IDE displaying live context usage, model quotas, cache hit status, and generation speed. `Desktop` `HUD` `Quota` `Context` `JavaScript`
- [agy-context-dashboard](https://github.com/wycocoyu/agy-context-dashboard) - Antigravity Desktop 2.0, IDE, and CLI dashboard displaying 8-category context breakdown, token throughput, cache hit rate, 5-hour/weekly quotas, and optional non-invasive Chinese UI localization. `Desktop` `Context` `Quota` `Localization` `Plugin`
- [agy-family](https://github.com/xy-tuoren/agy-family) - Transparent Google AI Pro/Ultra (Antigravity) family-group usage board tracking separate Gemini and Claude 5h/weekly quota pools with 0-token overage guards, numeric-only telemetry, and Cloudflare or Docker hosting. `JavaScript` `Quota` `Telemetry` `Cloudflare` `Docker`
- [antigrative-dashboard](https://github.com/ATtacK030130/antigrative-dashboard) - Compact inline HUD beside the Antigravity model selector showing token throughput, prompt cache hit rate, context occupancy, and hoverable 5-hour/weekly quotas across Desktop, IDE, and CLI. `Desktop` `HUD` `Context` `Quota` `Plugin`
- [Antigravity Context Intelligence](https://github.com/souhhcong/antigravity-context-intelligence) - Antigravity Desktop 2.0, CLI, and IDE context monitor with a 10-category token breakdown, cache hit rate and miss causes, learned compaction thresholds, session cost and quota, and a 4-tab agy TUI, using 0 extra LLM tokens. `Plugin` `CLI` `Context` `Telemetry` `Statusline`
- [antigravity-context-viewer](https://github.com/elviscjn-cjn/antigravity-context-viewer) - Context window and token usage dashboard for Google Antigravity 2.x tracking real-time context budgets, 5h/weekly model quotas, generation speed, and CLI history. `Desktop` `CLI` `Context` `Quota` `JavaScript`
- [antigravity-panel](https://github.com/n2ns/antigravity-panel) - Quota monitor and cache manager for Google Antigravity IDE tracking Gemini, Claude, and GPT limits with usage trend analytics. `VS Code` `TypeScript` `Quota`
- [antigravity-resets](https://github.com/NileDD/antigravity-resets) - Bilingual global quota reset telemetry dashboard for Google Antigravity with live stopwatch, 26-week heatmap, RSS/SVG badge, and email alerts. `TypeScript` `Astro` `Cloudflare` `Quota` `Telemetry`
- [vscode-antigravity-cockpit](https://github.com/jlcodes99/vscode-antigravity-cockpit) - VS Code extension for real-time Antigravity model quota tracking, status bar countdowns, multi-model pinning, and capability HUDs. `VS Code` `TypeScript` `HUD`

---

## 💻 CLI Statuslines & TUI

Native terminal statuslines, Powerline quota pacing meters, and rich TUI frontends built exclusively for the official `agy` CLI and `agy acp`.

- [agy-hud](https://github.com/franksde/agy-hud) - Native terminal statusline HUD plugin for Google Antigravity CLI (`agy`) displaying real-time context consumption, model quota usage, active model info, and agent status. `TypeScript` `CLI` `HUD` `Quota` `Plugin`
- [agy-powerline](https://github.com/wassim-azi/agy-powerline) - Zero-dependency Powerline statusline plugin for Antigravity CLI (`agy`) with Gemini/Claude quota pacing, context meters, Git widgets, 22 themes, and configurator at [agy-powerline.com](https://agy-powerline.com/). `JavaScript` `CLI` `Statusline` `Quota` `Plugin`
- [agy-tern](https://github.com/oktavsm/agy-tern) - Native Tern Surface Protocol terminal frontend for the official agy acp CLI featuring inline native diffs, pinned Plan dock, grouped /model and Orchestrator pickers, and ACP follow-up modals. `TypeScript` `Tern` `TUI` `ACP` `CLI`
- [agy-tui](https://github.com/jswysnemc/agy-tui) - Rust terminal TUI frontend for the official agy acp CLI featuring update_steps tracking, ask_question drawers, transcript.jsonl subagent monitoring, and theme customization. `Rust` `TUI` `ACP` `Terminal` `CLI`
- [Oh My Agy](https://github.com/liansishen/oh-my-agy) - Standalone Tern Surface Protocol CLI frontend (oma) for official agy acp featuring native Plan Review (/artifact), Swarm Board overview, Orchestrator 3-pill selector, built-in /todo HUD, and bilingual en/zh-CN UI. `TypeScript` `Tern` `TUI` `ACP` `CLI`

---

## 👥 Multi-Account Managers

Desktop apps, tray utilities, and local Keychain/DPAPI CLIs for managing and switching Google accounts cleanly across Antigravity Desktop, IDE, and `agy` CLI.

- [agy-auth](https://github.com/fikrilal/agy-auth) - Lightweight Go CLI utility for fast multi-account profile management and credential switching across Google Antigravity CLI (`agy`) and Desktop. `Go` `CLI` `Multi-Account`
- [agy-switch](https://github.com/anglee0323/agy-switch) - Cross-platform Tauri desktop app, tray widget, and CLI synchronizing Antigravity accounts, quota-based smart switching, and token analytics across Desktop, CLI, and IDE. `Rust` `Tauri` `CLI` `Multi-Account` `Quota`
- [agy-switcher](https://github.com/ParsifalC/agy-switcher) - Pure-local Swift CLI for switching Google Antigravity Desktop 2.x accounts (macOS & Windows) with zero network calls, non-revoking add, Keychain/DPAPI vaults, transactional rollback, and encrypted export/import. `Swift` `CLI` `Multi-Account` `Desktop` `Keychain`
- [Antigravity Account Manager](https://github.com/feiyuggg/antigravity-account-manager) - Cross-platform Electron and React zero-relogin account switcher for Google Antigravity using isolated environments and official `agy acp` browser authentication with zero credential or token extraction. `TypeScript` `Electron` `Multi-Account` `ACP` `Desktop`
- [Antigravity-Manager](https://github.com/lbjlaq/Antigravity-Manager) - Native desktop account manager and one-click switcher for Antigravity built with Tauri v2 (Rust) and React. `Desktop` `Rust` `Tauri`
- [AntigravityManager](https://github.com/Draculabo/AntigravityManager) - Desktop application for managing Google accounts across Antigravity Classic, Antigravity IDE, and `agy` CLI with real-time quota views. `Desktop` `TypeScript` `Quota`

---

## ⚡ Performance, Context & Workflow

Native Antigravity plugins and lifecycle hooks that cut prompt token bloat, keep KV prompt caches warm, guard against compaction cliffs, and automate multi-agent routing and retries.

- [agy-fast](https://github.com/INK-Q/agy-fast) - Zero-dependency, policy-compliant local MCP accelerator plugin for Google Antigravity (CLI, Desktop, and IDE) cutting agent turns, billable token quota, and upload traffic. `TypeScript` `MCP` `Plugin` `Performance`
- [agystack](https://github.com/jtaroreh/agystack) - Closed-loop agentic engineering plugin for Google Antigravity featuring verify-driven `/loop` hillclimbing, Google Cloud Run `/cloud-swarm` parallel fleets, `watch-pr` babysitting, adversarial diff reviews, and `/deslop` context isolation. `Python` `Plugin` `Workflow` `Swarm` `Hooks`
- [Antigravity-agy-cmd](https://github.com/zou172866/Antigravity-agy-cmd) - Native Antigravity Desktop and IDE workflow plugin adding task-based multi-agent routing, automatic Boost dispatch, read-only stuck recovery, anti-bypass plan guards, Stop-hook test retries, and a sidecar panel. `JavaScript` `Plugin` `Hooks` `Sidecar` `Workflow`
- [Antigravity-agy-dart](https://github.com/zou172866/Antigravity-agy-dart) - Native Google Antigravity plugin combining automatic KV prompt-cache warm-up, SQLite FTS5 context compression, live context metering, and crashed session recovery. `JavaScript` `Plugin` `MCP` `Cache` `Context`
- [antigravity-plugin-context-mode](https://github.com/Domush/antigravity-plugin-context-mode) - Zero-dependency local-first context compression plugin for Google Antigravity that intercepts verbose terminal output, build logs, and large files to cut prompt token bloat by over 90%. `JavaScript` `Plugin` `Context` `Hooks` `Performance`
- [antigravity-token-guard](https://github.com/zackruce/antigravity-token-guard) - Zero-dependency Python 5-layer token-saving and prompt-cache protection pipeline for Antigravity App, CLI, IDE, and ACP with bounded reads, Serena LSP routing, prefix-edit guards, and idle compaction. `Python` `Hooks` `Prompt Cache` `Context` `CLI`
- [Compaction Guard](https://github.com/Riho-He/antigravity-compaction-guard) - Zero-dependency Python 3.9+ context watchdog and SHA-256 revision-pinned /handoff relay preventing 300k+ TTFT cliffs and 30m+ KV-cache drops, with crash-safe ConversationService reconciliation and a local log benchmark. `Python` `Hooks` `Plugin` `Context` `Benchmark`

---

## 🔌 ACP Gateways & Client Integrations

Compliant OpenAI/Anthropic API gateways, Enterprise Gateway (`genai`) proxies, external ACP host providers (OpenCode, Paseo, Pi, AstrBot), and companion Google Flow media gateways.

- [@fdkevin/paseo-agy-acp](https://github.com/fdkevin0/paseo-agy-acp) - MIT-licensed Paseo 0.19+ plugin connecting native agy acp sessions, tool approvals, rich timeline cards, subagent Brain transcripts, and /usage quota telemetry alongside the built-in provider. `TypeScript` `ACP` `Provider` `Paseo`
- [ACP-Ant](https://github.com/czg86389-hub/ACP-Ant) - OpenAI and Anthropic compatible API server bridging Google's official Antigravity CLI over ACP with per-account proxy and tool-calling support. `Python` `ACP` `Gateway`
- [agy-gateway](https://github.com/shukoilab/agy-gateway) - Stateless TypeScript HTTP/SSE gateway exposing official local `agy acp` through OpenAI Chat Completions and Anthropic Messages APIs with Reverse-MCP tool resume, warm worker hashing, and strict-prefix session resume. `TypeScript` `ACP` `Gateway` `OpenAI` `Anthropic`
- [agy-gyro](https://github.com/topjohnwu/agy-gyro) - High-performance Rust local Antigravity Enterprise Gateway (`genai` wire protocol), transient HTTP 429/5xx retry proxy, and live token usage monitor. `Rust` `Gateway` `Proxy` `Telemetry`
- [agy-remote-acp](https://github.com/022512db-netizen/agy-remote-acp) - Zero-dependency Python HTTPS/SSE remote headless ACP gateway, reverse sandboxed local workspace bridge (workpc MCP), protocol noise filter, and official quota/usage dashboard wrapping unmodified agy acp. `Python` `ACP` `Remote` `Gateway` `Quota`
- [astrbot_plugin_antigravity_acp](https://github.com/sl251/astrbot_plugin_antigravity_acp) - AstrBot native model provider plugin bridging the official agy acp stdio protocol with thinking levels, MCP tool calls, vision input, and a WebUI diagnostics panel. `Python` `ACP` `Provider` `AstrBot` `Web`
- [flow2api](https://github.com/TheSmallHanCat/flow2api) - OpenAI and Gemini compatible API gateway for Google Flow (Veo 3.1, Nano Banana, and Omni) featuring multi-account pooling, automatic cookie refresh, and proxy support. `Python` `Docker` `Google-Flow` `Gateway`
- [liftgate](https://github.com/acking-you/liftgate) - Run Antigravity as a local OpenAI Responses and Anthropic Messages gateway via official `agy acp` over stdio with native GPUI desktop and TUI controls. `Rust` `GPUI` `Gateway`
- [opencode-antigravity-acp](https://github.com/system1970/opencode-antigravity-acp) - OpenCode Desktop and CLI plugin connecting Antigravity models via the official agy acp stdio protocol with Code Mode MCP, Pure ACP opt-out, and plain-text cross-model handoff. `TypeScript` `ACP` `OpenCode` `Plugin` `MCP`
- [paseo-agy-acp](https://github.com/tiezbro/paseo-agy-acp) - Apache-2.0 Paseo provider powered by the official `agy acp` kernel enabling dual Antigravity Pro account coexistence, mode mapping, admission queuing, and skill discovery. `TypeScript` `ACP` `Provider` `Multi-Account`
- [paseo-antigravity](https://github.com/robbin/paseo-antigravity) - Stability-focused Paseo plugin wrapping the official agy acp CLI with SSE stall recovery, process-group cancellation cleanup, and history replay fixes. `TypeScript` `ACP` `Provider` `Paseo`
- [pi-antigravity-acp-provider](https://github.com/zacbemis/pi-antigravity-acp-provider) - First-class Agent Client Protocol (`agy acp`) provider extension bridging Google Antigravity CLI sessions and models natively into the Pi coding agent. `TypeScript` `ACP` `Provider`
- [refined-antigravity-acp](https://github.com/simonepri/refined-antigravity-acp) - Drop-in refined Google Antigravity ACP binary wrapper resolving protocol compatibility quirks for external ACP clients. `TypeScript` `ACP` `Wrapper`

---

## 📱 Remote Control & IM Workbenches

Self-hosted mobile PWAs, Telegram-style multi-agent IM sidecars, and messaging bridges for monitoring and controlling local Antigravity sessions from anywhere.

- [AGY Go](https://github.com/Kailian5922/agy-go) - Rootless Android client and on-device runtime for the unmodified official agy CLI via Appine Debian 13, Native Bionic, or PRoot Ubuntu with SAF Host-FUSE workspaces, SSH remote ACP, and Shizuku MCP phone control. `Dart` `Android` `ACP` `SSH` `MCP`
- [agy-bot](https://github.com/JerryXiong/agy-bot) - Multi-agent Telegram-style IM workbench inside Antigravity powered strictly by official `agy acp --stdio` and native Sidecar, with warm resident sessions, inline tool approvals, macOS app, and Tailscale PWA. `JavaScript` `ACP` `Plugin` `Sidecar` `PWA`
- [agy-remote-wecom](https://github.com/lukeinx/agy-remote-wecom) - Control local Antigravity (agy) terminal and background agy acp sessions from WeCom on macOS over an outbound WebSocket connection, with session resume, attachments, model/mode switching, and tool-approval cards. `Node.js` `ACP` `WeCom` `Remote Control` `Hook Plugin`
- [porta](https://github.com/L1M80/porta) - Self-hosted lightweight remote web interface and mobile PWA companion for controlling and monitoring local Google Antigravity sessions over WebSocket. `TypeScript` `Web` `Mobile` `PWA`
- [qq-bot-hakimi](https://github.com/hlulu123/qq-bot-hakimi) - Native Python 3.9+ three-process async QQ assistant bridging NapCatQQ (OneBot v11) to official Antigravity CLI (`agy acp`), with SQLite FTS5 Memory Engine V3, 19 hot-reloadable plugins, 22 granular permissions, and a local Web console. `Python` `ACP` `QQ` `IM` `WebUI`

---

## 🔧 Proxy, System Fixes & Utilities

Targeted OS-level runtime fixes and developer utilities covering Windows non-TUN DLL proxies, NTFS junction/hardlink skill discovery bridges, MCP diagnostics, and plugin migration.

- [antigravity-junction-skill-fix](https://github.com/wllzhang/antigravity-junction-skill-fix) - Hybrid dual-mode Windows skill bridge pairing non-destructive skills.json Manifest mode for global skills with zero-pollution NTFS HardLink mode and externalized state for workspace skills, fixing Go 1.23+ reparse-point skips. `Windows` `PowerShell` `NTFS` `Plugin`
- [antigravity-mcp-doctor](https://github.com/devloper961-maker/antigravity-mcp-doctor) - Zero-dependency CLI that finds every Antigravity MCP config, validates it, live-probes servers with a real initialize/tools/list handshake, and migrates Cursor, Claude and VS Code configs into mcp_config.json. `Node.js` `CLI` `MCP` `Diagnostics` `Config`
- [antigravity-proxy](https://github.com/yuaotian/antigravity-proxy) - Transparent Windows DLL-injection proxy utility that routes Antigravity process traffic through SOCKS5/HTTP proxies without requiring TUN mode. `Windows` `C++` `Proxy`
- [antigravity-skill-porter](https://github.com/Pranav-Nexus/antigravity-skill-porter) - CLI tool specifically adapting, wrapping, and validating external skills into native Antigravity plugins with `plugin.json` and tool name mapping. `CLI` `Converter` `Plugin`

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
