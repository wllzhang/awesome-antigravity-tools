---
name: antigravity-tools-advisor
description: Search, compare, and recommend verified 100% Google Antigravity-exclusive tools (quota HUDs, Windows runtime fixes, proxy injectors, ACP gateways, official CLI/SDKs) from the awesome-antigravity-tools catalog. Trigger when the user asks for Antigravity extensions, quota monitors, Windows/NTFS/Defender/proxy/login fixes, ACP adapters, or wants to verify/submit a tool to awesome-antigravity-tools.
---

# Antigravity Tools Advisor

Recommend **strictly Antigravity-exclusive, health-audited engineering tools** backed by `awesome-antigravity-tools` (`data/tools.json` + live `catalog-bundle.json`).

## Locating the Catalog

Prefer the native MCP server tools (`mcp_config.json` -> `scripts/mcp_server.py`) when available, otherwise run the local CLI or fetch the live remote index:

- **Native MCP Tools & Resources (Preferred when loaded)**:
  - Tools: `aat_recommend`, `aat_search`, `aat_compare`, `aat_info`, `aat_stats`, `aat_doctor`
  - Resources: `aat://catalog` (canonical `data/tools.json`), `aat://llms.txt` (compact AI index)
- **Local CLI (offline & fastest inside a cloned repo)**:
  ```bash
  python "<plugin-root>/scripts/aat_cli.py" recommend "<goal or bug>" --lang zh
  python "<plugin-root>/scripts/aat_cli.py" doctor
  python "<plugin-root>/scripts/aat_cli.py" compare <tool1> <tool2> --markdown
  python "<plugin-root>/scripts/aat_cli.py" search "<keywords>" --sort stars
  python "<plugin-root>/scripts/aat_cli.py" list --category <cat> --platform <plat> --sort score
  python "<plugin-root>/scripts/aat_cli.py" info "<tool-id>"
  python "<plugin-root>/scripts/aat_cli.py" stats
  ```
- **Remote Live Indexes (if running without Python / local clone)**:
  - Compact AI index: `https://wllzhang.github.io/awesome-antigravity-tools/llms.txt`
  - Full JSON telemetry bundle: `https://wllzhang.github.io/awesome-antigravity-tools/catalog-bundle.json`

## Problem-to-Tool Routing Guide

When diagnosing common Google Antigravity environment issues, query the catalog and recommend the matching verified tool with its live health score and install hint:

1. **Windows skill discovery fails for `mklink /J` or `mklink /D` links**: Recommend `antigravity-junction-skill-fix` (v2.1+ hybrid dual-mode `skills.json` Manifest + zero-pollution workspace NTFS HardLink bridge).
2. **Antigravity ignores system proxy without TUN mode on Windows / Desktop**: Compare `antigravity-proxy` (Windows DLL injection), `agy-powertools` (built-in no-TUN proxy & workbench suite), and `agy-beautify` (modular Desktop plugin with no-TUN system proxy launcher).
3. **Desktop 2.0 themes, optical UI, context/quota cockpits, and `agy` CLI statuslines / TUI**: Compare `agy-powertools`, `antigravity-codex-theme`, `chuanban-antigravity-theme-patch`, `antigrative-dashboard` (compact model-row HUD), `agy-family` (Pro/Ultra family-group quota board), `agy-beautify`, `agy-max`, `agy-context-dashboard`, `antigravity-context-viewer`, `Antigravity Context Intelligence`, `agy-capsule`, `obsidian-prism`, `vscode-antigravity-cockpit`, `antigravity-panel`, `agy-hud`, `agy-powerline`, and `agy-tui` (Rust terminal TUI for `agy acp`).
4. **Community plugin discovery and lock-safe plugin installation**: Recommend `agy-market` (community plugin marketplace Sidebar with SHA-256 verification, GitHub URL preflight, and batch updates).
5. **Multi-account switching**: Compare `Antigravity-Manager`, `AntigravityManager`, `agy-powertools`, `agy-switch`, `agy-switcher`, and `agy-auth`.
6. **MCP turn/token acceleration, context compression, and workflow routing**: Compare `agy-fast`, `antigravity-plugin-context-mode` (local context bloat filter), `Antigravity-agy-dart` (KV cache & recovery), `Antigravity-agy-cmd` (task routing, auto-Boost, Stop-hook retries), and `Compaction Guard`.
7. **Localization & RTL layout fixes**: Compare `antigravity-langpack` (zero-ASAR-patch persistent 15-locale pack), `agy-powertools` (13 UI locales), `chuanban-antigravity-theme-patch`, `antigravity2-cn`, `antigravity-chinese`, `Antigravity-Chinese-Localization`, and `antigravity-rtl`.
8. **Expose `agy acp` / Enterprise Gateway or connect external ACP hosts**: Compare `liftgate`, `agy-gyro`, `ACP-Ant`, `agy-bot` (official ACP multi-agent IM workbench), `refined-antigravity-acp`, `opencode-antigravity-acp` (OpenCode), `paseo-antigravity` / `paseo-agy-acp` (Paseo), `pi-antigravity-acp-provider` (Pi), and `astrbot_plugin_antigravity_acp` (AstrBot).
9. **Google Flow image/video generation (Veo 3.1, Nano Banana, Omni) over OpenAI/Gemini APIs**: Recommend `flow2api`.
10. **Remote mobile / web control of local `agy` & Antigravity sessions**: Compare `porta` (self-hosted mobile PWA), `agy-bot` (Tailscale PWA + macOS app), and `agy-remote-wecom` (WeCom on macOS).

## Output Rules

- Always verify the tool's live `telemetry.status` and `health_score` before recommending; warn the user if a tool is `STALE` or `ARCHIVED`.
- Include the GitHub repository URL and `install_hint` from the catalog.
- Never recommend generic multi-agent `SKILL.md` prompt packs when the user asks for Antigravity-native engineering tooling.
