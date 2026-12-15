# 贡献指南 (Contributing to awesome-antigravity-tools)

[English Guidelines](CONTRIBUTING.md)

感谢您向 **awesome-antigravity-tools** 提交或维护工具！本榜单坚持 **100% Google Antigravity 专有原生** 收录标准。

---

## 🎯 收录门槛（纯粹性原则）

### ✅ 客观准入标准（不做主观重叠裁决）
为保证榜单长期稳定、客观透明、零扯皮，所有项目均按 **客观硬阈值 + 可验证源码证据** 评审：
- **社区热度门槛**：至少 **50 GitHub Stars**（仅 `google-antigravity` / `google-deepmind` 官方仓库与维护者核心修复豁免）。
- **活跃可执行工程**：近 **90 天内** 有真实代码推送、非 fork/archived、GitHub API 主语言非空且非纯 Markdown/HTML，并具备清晰安装说明。
- **100% Antigravity 专有**：专为 Antigravity 桌面端、IDE、`agy` CLI、`agy acp`、`plugin.json` 或 Google Flow API 构建；不将 ≥2 个竞品 Agent 列为对等主目标（专做单一宿主的 1 对 1 适配器如 Paseo/OpenCode/Pi 插件允许收录）。
- **按排行展示，不主观去重**：只要合规且达到 50★ 门槛即客观收录；README 内按 **Stars 降序（次序按健康分）** 自动排序，每个分类直接展示 Top 6，其余自动折叠进 `<details>`。

### ❌ 明确拒绝（必须有可核查代码/文档证据）
- **纯 Markdown 提示词合集（`SKILL.md`）**：无独立可执行工程代码。
- **跨平台泛用工具贴牌**：将 Claude Code / Cursor / Codex / Windsurf 等 ≥2 个竞品 Agent 作为对等主目标的通用工具。
- **地区绕过 / 高风控反代号池**：在代码或 README 中存在地区/403 资格解锁、提取二进制 OAuth 密钥、伪造私有接口、429 自动轮换号池、明确封号警告，或通过 `excludeDefaultComponents: true` / `enabledTools: []` 剥离 `agy` 原生循环作外部裸模型后端。
- **闭源、已归档或超过 90 天未维护的项目**。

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
  - `DEAD`（404 / 禁用）、`ARCHIVED`（作者归档）或新出现可验证违规：立即清退并记入 `data/exclusions.json`。
  - `STALE`（>90 天未更新）：标记观察预警。
  - `VERY_STALE`（>180 天未更新）：自动列为清退项（`pruned-stale`）。
  - **星标底线迟滞防抖**：非豁免条目收录满 30 天后若低于 **30 Stars**，移出主榜但**不拉黑**，未来涨回 **≥ 50 Stars** 时雷达会自动重新发现。

---

## 🏷️ 精选收录徽章（可选）

```markdown
[![Awesome Antigravity Tools](https://img.shields.io/badge/Awesome-Antigravity--Tools-brightgreen?logo=google&logoColor=white)](https://github.com/wllzhang/awesome-antigravity-tools)
```
