# Contributing to awesome-antigravity-tools

[中文贡献指南 (Chinese)](CONTRIBUTING.zh-CN.md)

Thank you for contributing to **awesome-antigravity-tools**! We curate strictly **100% Google Antigravity-exclusive** engineering tools, IDE extensions, runtime hotfixes, and ACP gateways.

---

## 🎯 Inclusion Criteria (Strict Exclusivity Gate)

### ✅ Objective Entry Gate (No Subjective Overlap Culling)
To keep curation transparent, reproducible, and free of subjective overlap debates, every repository is evaluated by **objective thresholds + verifiable code evidence**:
- **Community Traction**: At least **50 GitHub Stars** (only `google-antigravity` / `google-deepmind` first-party repos and maintainer core fixes are exempt).
- **Active Executable Software**: Pushed within the last **90 days**, non-fork, non-archived, with an executable primary code `language` (not pure Markdown/HTML) and clear installation instructions.
- **100% Antigravity-Exclusive**: Built specifically for Antigravity Desktop, IDE, `agy` CLI, `agy acp`, `plugin.json`, or companion Google Flow APIs — not a generic multi-agent tool targeting ≥2 competing coding agents equally (1-to-1 Antigravity host adapters such as Paseo/OpenCode/Pi plugins are welcome).
- **Ranked, Not Manually Deduplicated**: Any compliant tool meeting the 50★ bar is accepted; `README.md` ranks each category deterministically by GitHub stars and health score (showing Top 6 directly and folding the rest into `<details>`).

### ❌ What We Reject (Evidence-Mandatory)
- **Bare Markdown Prompt Collections (`SKILL.md`)** without executable engineering tooling.
- **Generic Multi-Agent Tools** designed equally for ≥2 competing agents (Claude Code / Cursor / Codex / Windsurf / Copilot) that merely mention Antigravity as one target.
- **Region Bypassers & ToS-Risk Proxies** with verifiable evidence of region/403 unlocking, binary Google OAuth credential extraction, private endpoint spoofing, automated 429 multi-account rotation, explicit ToS ban warnings, or stripping `agy`'s agent loop (`excludeDefaultComponents: true` / `enabledTools: []`) as a raw model proxy for external harnesses.
- **Closed-Source, Archived, or Unmaintained Projects** (`>90` days inactive at submission).

---

## ⚡ One-Tool-One-File PR Workflow (Zero Concurrent Merge Conflicts)

Every tool lives in its own small file under **`data/tools/<id>.json`**. You never touch `data/tools.json`, `README.md`, or any generated artifact — so **dozens of PRs can be open and merged concurrently with zero merge conflicts**!

### Fastest Way: Directly in GitHub Web UI

1. Open [`data/tools/`](data/tools/) and click **Add file → Create new file** (or edit an existing `data/tools/<id>.json`).
2. Name the file **`<id>.json`** (lowercase kebab-case matching the `"id"` field, e.g., `my-agy-tool.json`) and paste:

   ```json
   {
     "id": "my-agy-tool",
     "name": "my-agy-tool",
     "repo": "owner/my-agy-tool",
     "url": "https://github.com/owner/my-agy-tool",
     "category": "plugins-ui-extensions",
     "description_en": "Concise objective English description ending with a period.",
     "description_zh": "简明客观的中文描述，以中文句号结尾。",
     "exclusivity_reason_en": "Explain why it is built exclusively for Google Antigravity.",
     "exclusivity_reason_zh": "说明为何该项目 100% 专为 Google Antigravity 打造。",
     "platforms": ["Windows", "macOS", "Linux"],
     "tags": ["TypeScript", "CLI", "Plugin"],
     "install_hint": "npm install -g my-agy-tool",
     "added_at": "2026-12-14"
   }
   ```

3. Field rules:
   - `category` (First-Match Decision Tree 1 → 2 → 3 → 4):
     1. `official` — only `google-antigravity/*` and `google-deepmind/*` repositories (enforced by CI).
     2. `acp-protocol-gateways` — external clients (Web/PWA/IM/TUI), host integrations, or API gateways using `agy acp`, Enterprise Gateway (`genai`), or Google Flow APIs.
     3. `accounts-system-ops` — standalone multi-account switchers, OS-level proxy injectors, or OS filesystem runtime fixes.
     4. `plugins-ui-extensions` — all other Antigravity Desktop/IDE/`agy` CLI plugins, themes, localization/RTL packs, statuslines, hooks, and quota/context dashboards.
   - `description_en`: 15–240 chars, starts uppercase, ends with `.`, and uses Markdown links `[label](https://...)` rather than bare URLs.
   - `description_zh`: 8–160 chars, ends with `。`.
   - **Do NOT edit generated files** (`data/tools.json`, `README.md`, `README.zh-CN.md`, `COMPARISON.md`, `data/badges/*`, `data/exports/*`, `docs/*`). PR CI runs an ephemeral sync check automatically, and merging to `main` automatically aggregates everything and deploys GitHub Pages.
4. Click **Propose changes** and open your Pull Request!

### Optional: Local CLI Helper (for Maintainers)

```bash
python scripts/aat_cli.py add \
  --repo "owner/repo" \
  --category "plugins-ui-extensions" \
  --desc-en "Concise objective English description ending with a period." \
  --desc-zh "简明客观的中文描述，以中文句号结尾。" \
  --reason-en "Explain why it is built exclusively for Google Antigravity." \
  --reason-zh "说明为何该项目 100% 专为 Google Antigravity 打造。" \
  --platforms "Windows,macOS,Linux" \
  --tags "Rust,CLI,ACP"
```

### Or Submit via GitHub Issue

Prefer not to open a PR? Use our [Tool Submission Form](https://github.com/wllzhang/awesome-antigravity-tools/issues/new/choose).

---

## 🧹 Automated Health Check & Deprecation Policy

Every day at 02:00 UTC, `.github/workflows/health-check.yml` audits every curated repository:
- **0–100 Health Score**: Computed from freshness (45 pts), community stars (25 pts), license clarity (15 pts), and release/metadata signals (15 pts).
- **Retirement Rules (Objective + Hysteresis)**:
  - `DEAD` (404 / disabled), `ARCHIVED`, or newly verified policy violation: Immediate removal (logged in `data/exclusions.json`).
  - `STALE` (>90 days inactive): Flagged in `health_report.md` for observation.
  - `VERY_STALE` (>180 days inactive): Automatically queued for removal (`pruned-stale`).
  - **Star Floor Hysteresis**: Non-exempt entries falling below **30 Stars** (after 30 days in catalog) are removed without blacklisting so they can automatically re-enter if they reach **≥ 50 Stars** again.

---

## 🏷️ Optional Badge for Featured Maintainers

```markdown
[![Awesome Antigravity Tools](https://img.shields.io/badge/Awesome-Antigravity--Tools-brightgreen?logo=google&logoColor=white)](https://github.com/wllzhang/awesome-antigravity-tools)
```
