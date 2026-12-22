# Repository Guidelines (`awesome-antigravity-tools`)

Curated, schema-validated, objectively ranked index, daily health audit engine, and interactive static web explorer for open-source engineering tools, extensions, runtime patches, and protocol gateways built for or with dedicated support for **Google Antigravity**.

## Curatorial & Engineering Rules

- **Objective Entry, Classification & Exit Gate (No ToS Policing, Multi-Tool Friendly, Zero Semantic Overlap Culling)**:
  - **Entry**: Include any open-source executable software that provides **dedicated, first-class support for Google Antigravity** (`agy`, `agy acp`, Antigravity Desktop/IDE, `plugin.json`, Enterprise Gateway, or companion Google Flow APIs) — both Antigravity-native tools and high-quality multi-IDE/multi-agent tools are welcome. Repositories must meet ALL objective mechanical thresholds: **`Stars >= 50`**, **`days_inactive <= 90`**, non-fork/non-archived, and non-null executable code `language` (not pure Markdown/HTML). Only two verifiable owner exemptions apply: `google-antigravity` / `google-deepmind` (first-party) and `wllzhang` (maintainer core fix). Do **not** police Google ToS/region policies or reject tools for overlapping features; rely on neutral disclaimers and deterministic ranking instead.
  - **Minimal Exclusions Gate**: Reject and record in `data/exclusions.json` ONLY objective non-engineering, unrelated, dead, or stale items:
    - `prompt-pack`: bare Markdown `SKILL.md` / prompt collections / doc-only guides with no executable engineering tooling.
    - `unrelated`: name collisions or repositories with no real/dropped Antigravity integration.
    - `pruned-stale`: archived repositories or repositories inactive `> 180` days.
    - `pruned-dead`: HTTP 404 or disabled repositories.
  - **First-Match 4-Category Decision Tree (1 → 2 → 3 → 4)**:
    1. `official` — `owner ∈ {google-antigravity, google-deepmind}` (enforced in code by `validate_catalog.py`).
    2. `acp-protocol-gateways` — external clients (Web/PWA/IM/TUI/Android), host adapters, or API/OAuth/MCP gateways bridging Antigravity or Google Flow to external apps/clients.
    3. `accounts-system-ops` — standalone multi-account managers/switchers, OS-level network/region/eligibility/runtime patchers, or OS filesystem fixes.
    4. `plugins-ui-extensions` — all other Antigravity Desktop/IDE/`agy` CLI plugins, themes, localization/RTL packs, statuslines, hooks, and quota/context dashboards.
  - **Deterministic Ranking & Derived `featured`**: Keep `data/tools.json` alphabetically sorted per category for clean diffs, while `generate_docs.py` ranks README categories by `(-stars, -health_score, name)`, displays Top 6 directly + folds overflow into `<details>`, and renders a Top 10 leaderboard. Do not hand-set `featured` in automated runs; `build_site.py` derives `featured` objectively (`official` + Top 2 by stars per other category).
  - **Exit (Hysteresis)**: Remove immediately on `DEAD` (404/disabled), `ARCHIVED`, `VERY_STALE` (`>180` days inactive), dropped Antigravity support (`unrelated`), or dropping below `Stars < 30` after 30 days in catalog (non-exempt; do **not** blacklist in `exclusions.json` so repos recovering to `>=50` stars can re-enter naturally). `STALE` (`>90` days) is flagged for observation.
- **Zero External Dependencies**: All Python tooling under `scripts/` uses the Python >=3.10 standard library only, and `docs/` uses zero-framework vanilla HTML/CSS/ES modules (`tests/test_web.mjs` runs via `node:test`).
- **One-Tool-One-File Source of Truth**: Canonical human-edited catalog sources live in `data/categories.json`, `data/tools/<id>.json` (one JSON file per tool; filename stem must match `id`), and `data/exclusions.json`. Never hand-edit assembled or derived files (`data/tools.json`, `README.md`, `README.zh-CN.md`, `COMPARISON.md`, `data/badges/*`, `data/exports/*`, `docs/catalog-bundle.json`, `docs/feed.xml`, `docs/sitemap.xml`, `docs/robots.txt`, `docs/llms.txt`, `docs/logo.svg`, `.github/ISSUE_TEMPLATE/submit_tool.yml` category dropdown).
- **Zero-Conflict Concurrent PR Workflow**: External PRs add or edit a single `data/tools/<id>.json` file (no local script run needed and zero conflicts across concurrent PRs). PR CI (`lint-and-links.yml`) validates `data/tools/*.json` + `data/exclusions.json` and runs an ephemeral `aat_cli.py sync` preview before tests and Markdown lint; on merge to `main`, `pages.yml` automatically assembles `data/tools.json`, commits regenerated artifacts (`[skip ci]`), and deploys GitHub Pages.

## Architecture Map

- `data/` — Canonical per-tool sources (`categories.json`, `tools/<id>.json`), schema (`catalog.schema.json`), rejected repository ledger (`exclusions.json`), assembled catalog (`tools.json`), live telemetry (`health_snapshot.json`, `health_history.json`), Shields.io JSON badges (`badges/`), and exports (`exports/tools.csv`, `exports/catalog.jsonld`).
- `scripts/` — Zero-dependency tooling:
  - `aat_cli.py`: Maintainer CLI (`list`, `search`, `recommend`, `compare`, `doctor`, `info`, `stats`, `add`, `remove`, `sync`, `verify`).
  - `validate_catalog.py`: Per-tool directory assembler, schema & filename-id validator, exclusions zero-overlap linter, and sync checker (`--fix-order`, `--check-sync`, `--strict-warnings`).
  - `health-check.py`: GitHub REST API health scorer (0–100), 90-day history tracker, and bilingual audit report generator (`health_report.md`, `health_report.zh-CN.md`).
  - `discover_candidates.py`: On-demand local GitHub radar scoring emerging Antigravity-exclusive repositories while filtering `data/exclusions.json`, archived/fork/disabled repos, star/inactivity thresholds, and penalizing prompt dumps or missing descriptions.
  - `generate_docs.py`, `generate_badges.py`, `export_catalog.py`, `build_site.py`, `parse_submission.py`: Deterministic artifact generators and submission parser.
- `docs/` — GitHub Pages static web explorer (`index.html`, `app.js`, `catalog-logic.js`, `insights.js`, `styles.css`) plus generated bundles (`catalog-bundle.json`, `llms.txt`, `feed.xml`, `sitemap.xml`, `robots.txt`, `logo.svg`).
- `.github/workflows/` — 3 focused CI workflows:
  - `lint-and-links.yml`: PR/push per-tool catalog validation, ephemeral sync preview, unit/web tests, Markdown lint, and link check.
  - `pages.yml`: On `main` push, assembles `data/tools.json`, auto-syncs derived artifacts (committing `[skip ci]` if changed), and deploys `docs/` to GitHub Pages.
  - `health-check.yml`: Daily 02:00 UTC health/star/dead-link audit, artifact refresh, and GitHub Pages deploy.
- `tests/` — Offline Python (`test_tooling.py`, `test_site_artifacts.py`) and Node.js (`test_web.mjs`) test suites.

## Canonical Commands

```bash
# Assemble data/tools.json from data/tools/*.json and sync all derived artifacts locally (auto-run on merge)
python scripts/aat_cli.py sync

# Strict schema + exclusions zero-overlap + assembled catalog & artifact sync verification
python scripts/aat_cli.py verify --check-sync --strict-warnings

# Refresh live GitHub telemetry snapshot + 90-day history
python scripts/health-check.py --use-gh-cli

# Run full test suites
python -m unittest discover -s tests -v
node --check docs/catalog-logic.js && node --check docs/insights.js && node --check docs/app.js
node --test tests/test_web.mjs
```

## Active Rules & Docs Index

- **Sole authority**: Treat this `AGENTS.md` and the paths indexed here as the sole authority. Never read `_archive/` or unindexed legacy docs as execution guidance.
- **Contributor guides & schema**: `CONTRIBUTING.md`, `CONTRIBUTING.zh-CN.md`, `data/catalog.schema.json`.
- **Lint & CI configs**: `.markdownlint-cli2.yaml`, `.github/workflows/lint-and-links.yml`, `.github/workflows/pages.yml`, `.github/workflows/health-check.yml`.

## Key CI & Contract Invariants

- **DOM & i18n Parity (`tests/test_site_artifacts.py`)**: Every `document.getElementById("...")` in `docs/app.js` must exist in `docs/index.html`, and every `data-i18n="..."` attribute in `docs/index.html` must exist in both `I18N.en` and `I18N.zh` inside `docs/app.js`. All frontend DOM updates must remain free of `innerHTML` / `outerHTML` / `insertAdjacentHTML`.
- **Per-Tool Catalog & Exclusions Integrity (`scripts/validate_catalog.py`)**: Every `data/tools/<id>.json` filename stem must match its `id`; `description_en` must be 15–240 chars starting uppercase and ending with `.` (no promotional hyperbole or bare URLs); `description_zh` must be 8–160 chars ending with `。`; `data/exclusions.json` must maintain zero overlap with active tools.
- **Workflow Contracts (`.github/workflows/`)**: Any new generated artifact emitted by `build_site.py`, `generate_docs.py`, `generate_badges.py`, or `export_catalog.py` must be staged in both `pages.yml` and `health-check.yml`, and `pages.yml` must also stage `data/tools.json`.

## Non-Goals

- Do not reintroduce ToS/region policing or reject tools for semantic feature overlap.
- Do not add external Python dependencies under `scripts/` or frontend frameworks/build steps under `docs/`.
- Do not hand-edit assembled or generated artifacts (`data/tools.json`, `README*.md`, `COMPARISON.md`, `data/badges/*`, `data/exports/*`, `docs/catalog-bundle.json`, feeds/sitemaps).
