# 贡献指南 (Contributing to awesome-antigravity-tools)

[English Guidelines](CONTRIBUTING.md)

感谢您向 **awesome-antigravity-tools** 提交或维护工具！本榜单是以客观数据排行的 **Google Antigravity 生态开源工程工具目录**，欢迎专有原生工具及对 Antigravity 提供深度支持的高质量多平台工程工具。

---

## 🎯 收录标准（客观量化、包容优质多平台工具）

### ✅ 客观准入标准（不做主观重叠裁决、不代审平台条款）
为保证榜单长期稳定、客观透明、实用性强，所有项目均按 **客观硬阈值 + 实际工程集成** 评审：
- **社区热度门槛**：至少 **50 GitHub Stars**（仅 `google-antigravity` / `google-deepmind` 官方仓库与维护者核心修复豁免）。
- **活跃可执行工程**：近 **90 天内** 有真实代码推送、非 fork/archived、GitHub API 主语言非空且非纯 Markdown/HTML，具备可运行代码与安装说明。
- **具备专门的 Antigravity 工程支持**：面向 Antigravity 桌面端、IDE、`agy` CLI、`agy acp`、`plugin.json`、Enterprise Gateway 或配套 Google Flow API。**同时支持多款 IDE / Agent 的高质量仓库同样欢迎收录**（建议附加 `Multi-Agent` 或 `Multi-IDE` 标签便于筛选）。
- **中立索引与客观排行**：榜单仅作客观开源项目索引，不替上游平台做 ToS 执法审查，也不做主观同质化删减；README 内按 **Stars 降序（次序按健康分）** 自动排序，每个分类直接展示 Top 6，其余自动折叠进 `<details>`。

### ❌ 明确拒绝
- **纯 Markdown 提示词合集（`SKILL.md`）与纯文档指南**：无独立可执行工程代码（`prompt-pack`）。
- **与 Antigravity 无关或已移除支持的项目**：仅同名碰撞或已停止支持 Antigravity（`unrelated`）。
- **闭源、已归档、404 失效或超过 90 天未维护的项目**。

---

## ⚡ 一工具一文件提 PR（并发零冲突、免本地跑脚本）

每款工具独立存放在 **`data/tools/<id>.json`**，您完全不需要改动 `data/tools.json`、`README.md` 或任何生成文件——**即使同时开启几十个 PR 并连续合并，也 100% 零冲突**！

### 最快方式：直接在 GitHub 网页新建文件

1. 打开 [`data/tools/`](data/tools/) 目录，点击 **Add file → Create new file**（更新已有工具则直接编辑对应 `.json`）。
2. 文件名设为 **`<id>.json`**（与 JSON 内 `"id"` 字段一致，小写连字符格式，例如 `my-agy-tool.json`），填入以下模板：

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

3. 字段要求：
   - `category`（按 **1 → 2 → 3 → 4 先命中先归类** 确定性决策树）：
     1. `official`：仅限 `google-antigravity/*` 与 `google-deepmind/*` 官方仓库（CI 代码强校验）。
     2. `acp-protocol-gateways`：通过 `agy acp`、Enterprise Gateway（`genai`）或 Google Flow API 在外部对接的独立客户端（Web/PWA/IM/TUI）、宿主适配器与 API 网关。
     3. `accounts-system-ops`：独立运行的多账号凭据切换、系统网络代理注入或底层文件系统修复工具。
     4. `plugins-ui-extensions`：其余面向 Antigravity 桌面端、IDE 与 `agy` CLI 的原生插件、主题、汉化/RTL、状态栏、Hook 及配额/上下文监控看板。
   - `description_en`：15–240 字符，大写开头、英文句号 `.` 结尾；如含网址请写成 Markdown 链接 `[文本](https://...)`（不要写裸链接）。
   - `description_zh`：8–160 字符，以中文句号 `。` 结尾。
   - **请勿手动修改派生文件**（`data/tools.json`、`README.md`、`README.zh-CN.md`、`COMPARISON.md`、`data/badges/*`、`data/exports/*`、`docs/*`）。PR 阶段 CI 会自动虚拟聚合校验，**合并进 `main` 后 GitHub Actions 会自动聚合排序并同步中英文 README 与网页站点**。
4. 点击 **Propose changes** 发起 Pull Request 即可！

### 可选：使用本地 CLI（适合维护者）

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

### 或通过 GitHub Issue 提报

不方便提 PR 时，也可以直接填写 [工具提报表单](https://github.com/wllzhang/awesome-antigravity-tools/issues/new/choose)。

---

## 🧹 每日自动巡检与清退机制

每天 UTC 02:00（北京时间 10:00），`.github/workflows/health-check.yml` 会自动巡检所有收录仓库：
- **0–100 健康分**：由活跃度（45 分）、社区星标（25 分）、开源协议清晰度（15 分）与发布元数据（15 分）综合计算。
- **客观清退规则（含迟滞防抖）**：
  - `DEAD`（404 / 禁用）、`ARCHIVED`（作者归档）或已移除 Antigravity 支持：立即清退并记入 `data/exclusions.json`。
  - `STALE`（>90 天未更新）：标记观察预警。
  - `VERY_STALE`（>180 天未更新）：自动列为清退项（`pruned-stale`）。
  - **星标底线迟滞防抖**：非豁免条目收录满 30 天后若低于 **30 Stars**，移出主榜但**不拉黑**，未来涨回 **≥ 50 Stars** 时雷达会自动重新发现。

---

## 🏷️ 精选收录徽章（可选）

```markdown
[![Awesome Antigravity Tools](https://img.shields.io/badge/Awesome-Antigravity--Tools-brightgreen?logo=google&logoColor=white)](https://github.com/wllzhang/awesome-antigravity-tools)
```
