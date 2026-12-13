# 贡献指南 (Contributing to awesome-antigravity-tools)

[English Guidelines](CONTRIBUTING.md)

感谢您向 **awesome-antigravity-tools** 提交或维护工具！本榜单坚持 **100% Google Antigravity 专有原生** 收录标准。

---

## 🎯 收录门槛（纯粹性原则）

### ✅ 欢迎收录
- **官方 CLI 与开发套件**：Google 官方维护的命令行工具、SDK 与原生插件。
- **IDE 扩展与专属控制台**：专为 Antigravity 打造的配额监控、上下文 HUD、主题增强与本地多账号管理工具。
- **平台补丁与底层运行时修复**：解决 Antigravity 客户端特定缺陷、多语言汉化、无 TUN 代理、Windows 联接兼容等问题的底层工程补丁。
- **专用网关、ACP 适配器与迁移工具**：围绕官方 `agy acp` 协议、原生 `plugin.json` 插件规范或 Google Flow 配套媒体网关研发的工程工具。

### ❌ 明确拒绝
- **纯 Markdown 提示词合集（`SKILL.md`）**：无独立可执行工程代码。
- **跨平台泛用工具贴牌**：为 Claude Code / Cursor / Codex 等多平台设计、仅顺带兼容 Antigravity 的通用工具。
- **地区绕过 / 高风控反代号池**：涉及地区资格解锁、二进制提取 Google OAuth 密钥或 429 自动跨账号轮换的工具。
- **闭源、已归档或缺乏基本使用文档的项目**。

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
     "category": "desktop-workbenches-themes",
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
   - `category` 可选值：`official-cli-sdks`、`desktop-workbenches-themes`、`localization-rtl`、`quota-context-telemetry`、`cli-terminal-hud`、`multi-account-managers`、`performance-workflow-plugins`、`acp-gateways-integrations`、`remote-control-im`、`network-fixes-utilities`。
   - `description_en`：15–240 字符，大写开头、英文句号 `.` 结尾；如含网址请写成 Markdown 链接 `[文本](https://...)`（不要写裸链接）。
   - `description_zh`：8–160 字符，以中文句号 `。` 结尾。
   - **请勿手动修改派生文件**（`data/tools.json`、`README.md`、`README.zh-CN.md`、`COMPARISON.md`、`data/badges/*`、`data/exports/*`、`docs/*`）。PR 阶段 CI 会自动虚拟聚合校验，**合并进 `main` 后 GitHub Actions 会自动聚合排序并同步中英文 README 与网页站点**。
4. 点击 **Propose changes** 发起 Pull Request 即可！

### 可选：使用本地 CLI（适合维护者）

```bash
python scripts/aat_cli.py add \
  --repo "owner/repo" \
  --category "desktop-workbenches-themes" \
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
- **清退规则**：404 / 禁用立即移除；已归档自动标注 `[Archived]`；长期停更在巡检报告中预警。

---

## 🏷️ 精选收录徽章（可选）

```markdown
[![Awesome Antigravity Tools](https://img.shields.io/badge/Awesome-Antigravity--Tools-brightgreen?logo=google&logoColor=white)](https://github.com/wllzhang/awesome-antigravity-tools)
```
