# Contributing to awesome-antigravity-tools

[中文贡献指南 (Chinese)](CONTRIBUTING.zh-CN.md)

Thank you for contributing to **awesome-antigravity-tools**! We curate strictly **100% Google Antigravity-exclusive** engineering tools, IDE extensions, runtime hotfixes, and ACP gateways.

---

## 🎯 Inclusion Criteria (Strict Exclusivity Gate)

### ✅ What We Accept
- **Official CLI & SDKs**: First-party Google Antigravity CLI harnesses and language SDKs.
- **IDE Extensions & Cockpits**: VS Code / Antigravity IDE extensions and native desktop apps specifically built for Antigravity quota monitoring, HUDs, or account workflows.
- **Platform Fixes & Runtime Patches**: OS-level hotfixes, NTFS/symlink bridges, localization injectors, proxy injectors, and session database recovery tools targeting Antigravity bugs.
- **Dedicated Gateways, ACP Adapters & Migration Tooling**: Engineering utilities built around `agy acp`, Antigravity's `plugin.json` specification, and companion Google AI (Flow) media API gateways.

### ❌ What We Reject
- **Bare Markdown Prompt Collections (`SKILL.md`)** without executable engineering tooling.
- **Generic Multi-Agent Tools** designed for Claude Code / Cursor / Codex that merely mention Antigravity as one of many targets.
- **Region Bypassers & ToS-Risk OAuth Proxies** that extract embedded Google OAuth credentials, spoof private endpoints, or perform automated 429 multi-account rotation.
- **Closed-Source, Archived, or Unmaintained Projects** without clear installation documentation or working code.

---

## ⚡ One-File Pull Request Workflow (Zero Merge Conflicts)

**You only need to edit [`data/tools.json`](data/tools.json)** — you can even do it directly in GitHub's web editor!

1. Add or update your entry in [`data/tools.json`](data/tools.json) (validated against [`data/catalog.schema.json`](data/catalog.schema.json)).
   - **Do NOT edit generated files** (`README.md`, `README.zh-CN.md`, `COMPARISON.md`, `data/badges/*`, `data/exports/*`, `docs/*`).
   - Don't worry about alphabetical ordering or running Python scripts locally — PR CI runs an ephemeral sync preview to validate everything, and GitHub Actions automatically sorts `data/tools.json` and regenerates both READMEs and the web explorer right after merge.
2. Make sure:
   - `description_en` is 15–240 chars, starts uppercase, ends with `.`, and uses Markdown links `[label](https://...)` rather than bare URLs.
   - `description_zh` is 8–160 chars and ends with `。`.
3. Open a Pull Request!

### Optional: Local CLI Helper (for Maintainers)

```bash
python scripts/aat_cli.py add \
  --repo "owner/repo" \
  --category "ide-extensions-cockpits" \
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

Every day at 02:00 UTC, `.github/workflows/health-check.yml` audits every repository in `data/tools.json`:
- **0–100 Health Score**: Computed from freshness (45 pts), community stars (25 pts), license clarity (15 pts), and release/metadata signals (15 pts).
- **Retirement Rules**:
  - `DEAD` (404 / disabled): Immediate removal.
  - `ARCHIVED`: Automatically tagged `` `[Archived]` `` in generated READMEs and flagged for maintainer review.
  - `STALE` (>180 days) / `VERY_STALE` (>365 days): Flagged in `health_report.md` for deprecation review.

---

## 🏷️ Optional Badge for Featured Maintainers

```markdown
[![Awesome Antigravity Tools](https://img.shields.io/badge/Awesome-Antigravity--Tools-brightgreen?logo=google&logoColor=white)](https://github.com/wllzhang/awesome-antigravity-tools)
```
