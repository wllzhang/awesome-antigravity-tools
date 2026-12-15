<!-- 由 scripts/generate_docs.py 基于 data/tools.json 自动生成 — 请勿直接手动编辑 -->

# Awesome Antigravity Tools (Antigravity 专有工程工具精选榜) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.zh-CN.md)
[![收录工具数](https://img.shields.io/badge/精选收录-68%20%E4%B8%AA%E5%B7%A5%E5%85%B7-4285F4.svg)](#目录)
[![每日健康巡检](https://github.com/wllzhang/awesome-antigravity-tools/actions/workflows/health-check.yml/badge.svg)](https://github.com/wllzhang/awesome-antigravity-tools/actions/workflows/health-check.yml)
[![巡检状态](https://img.shields.io/badge/巡检状态-68/68%20%E6%B4%BB%E8%B7%83%20%28100%25%29-brightgreen)](health_report.zh-CN.md)
[![Antigravity](https://img.shields.io/badge/Google-Antigravity-4285F4.svg?logo=google)](https://antigravity.google)

> 纯粹且极致：由 Schema 严格校验的精选目录，只收录 **100% 专为 Google Antigravity 设计研发** 的原生 IDE 扩展、底层系统补丁、运行时热修补与专用工程网关。

[🌐 交互式网页目录](https://wllzhang.github.io/awesome-antigravity-tools/?lang=zh) · [📊 横向对比矩阵](COMPARISON.md) · [🤖 LLMs.txt](https://wllzhang.github.io/awesome-antigravity-tools/llms.txt) · [English Documentation](README.md) · [贡献指南](CONTRIBUTING.zh-CN.md) · [每日健康与清退报告](health_report.zh-CN.md) · [提交新工具](https://github.com/wllzhang/awesome-antigravity-tools/issues/new/choose)

---

## 🎯 我们的纯粹性原则：严拒泛用充数，只收专有原生

当前 AI 编程领域的绝大多数 Awesome 列表充斥着两大臃肿噪音：
1. **纯 Markdown 提示词堆砌**（`SKILL.md`）：在 Claude Code、Cursor、Codex 间无差别通用，毫无工程壁垒；
2. **跨平台泛用工具贴牌**：原本为 Claude Code 或通用 LLM 开发，仅在 README 里贴一个“Antigravity”关键词引流。

**本项目坚决拒绝一切泛用充数。** 列表中收录的每一个项目，**其核心使命 100% 专为 Google Antigravity 而生**：
- 专为 Antigravity IDE、官方 CLI (`agy`) 或 `agy acp` 底层协议深度研发；
- 正面攻克 Antigravity 运行时的特定缺陷、系统级死锁或配额盲区；
- 由统一数据源 `data/tools.json` 驱动，每日自动执行健康度与活性巡检（`scripts/health-check.py`）。

> **生态脉搏**：共收录 `68` 款专有工具（`10` 个分类）· 合计 `105.3k` Stars · `68/68` 活跃（`100.0%`）· 平均健康分：`89.4/100`（[完整巡检报告](health_report.zh-CN.md)）

---

## 目录

- [🚀 官方套件 (3)](#-官方套件)
- [🎨 桌面工作台与主题 (9)](#-桌面工作台与主题)
- [🌐 多语言本地化与排版 (7)](#-多语言本地化与排版)
- [📊 配额与上下文监控 (9)](#-配额与上下文监控)
- [💻 CLI 终端状态栏与 TUI (5)](#-cli-终端状态栏与-tui)
- [👥 多账号管理与切换 (6)](#-多账号管理与切换)
- [⚡ 性能加速与工作流插件 (7)](#-性能加速与工作流插件)
- [🔌 ACP 网关与外部客户端集成 (13)](#-acp-网关与外部客户端集成)
- [📱 远程控制与 IM 协作 (5)](#-远程控制与-im-协作)
- [🔧 网络代理、底层修复与开发工具 (4)](#-网络代理底层修复与开发工具)
- [🏷️ 项目徽章 (Badge)](#️-项目徽章-badge)
- [🤝 参与贡献](#-参与贡献)

---

## 🚀 官方套件

由 Google 官方（`google-antigravity` 与 `google-deepmind`）维护的终端命令行工具、SDK 与官方原生插件。

- [antigravity-cli](https://github.com/google-antigravity/antigravity-cli) - Google Antigravity 官方命令行工具（`agy`），将 Antigravity 的推理、执行与编排能力原生引入终端环境。 `Official` `CLI` `Terminal`
- [antigravity-sdk-python](https://github.com/google-antigravity/antigravity-sdk-python) - Google Antigravity 官方 Apache-2.0 Python SDK，用于以代码方式构建和编排 Antigravity AI 智能体。 `Official` `Python` `SDK`
- [robotics-antigravity-plugin](https://github.com/google-deepmind/robotics-antigravity-plugin) - Google DeepMind 官方发布的 Antigravity 机器人插件套件，提供面向 MuJoCo 仿真与真机控制的智能体工作流与工具。 `Official` `DeepMind` `Python` `Robotics` `Plugin`

---

## 🎨 桌面工作台与主题

面向 Antigravity Desktop 2.0 的全能工作台增强插件、光学与 Codex 风格主题皮肤及社区插件市场。

- [agy-beautify](https://github.com/hongyanmo/agy-beautify) - 面向 Antigravity 2.0 的 12 模块可插拔美化与监控套件，提供液态玻璃主题、双层插件冲突检测、Token/首字 TTFT 调用监控、Office 预览、自动压缩与免 TUN 代理启动器。 `Desktop` `Theme` `Plugin` `Telemetry` `Proxy`
- [agy-market](https://github.com/azwosile/agy-market) - 面向 Google Antigravity 的社区插件市场侧边栏与锁安全安装器，支持 SHA-256 校验、GitHub 链接预检安装与批量更新。 `Desktop` `Plugin` `Marketplace` `Sidecar` `CLI`
- [agy-max](https://github.com/wangbingnan136/agy-max) - 面向 Antigravity 2.0 的模块化工作台插件（macOS 实测，Win/Linux 未充分测试），集成 agy-fast 加速、53 周用量看板、双环额度监控、多语言汉化、光学主题、单窗口 SSH 远端工程与本地凭据库切换。 `Desktop` `Plugin` `Telemetry` `Quota` `SSH`
- [agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) - Antigravity 2.0 原生工作台增强插件，集成 13 语界面汉化、紧凑排版、上下文/缓存与双环额度监控、多账号切换、免 TUN 代理、SSH/WSL2 远端、离线 Office 预览及外部 Codex/Claude 子智能体。 `Desktop` `Plugin` `UX` `Telemetry` `Localization`
- [antigravity-codex-theme](https://github.com/nkjDSLcvanv/antigravity-codex-theme) - 基于本地 CDP 注入的 Google Antigravity Desktop 2.0 增强插件，提供 Codex 昼夜主题、本机字体切换、5h/7d 模型额度面板、2100+ 中文汉化与实时会话统计。 `Desktop` `Theme` `Localization` `Quota` `CDP`
- [chuanban-antigravity-theme-patch](https://github.com/Anarcadia/chuanban-antigravity-theme-patch) - 面向 Antigravity 桌面版的无侵入本地 CDP 运行时补丁，提供多套配色主题、字体混排优化、2,371 条中文界面汉化及本地 SQLite 只读 Token 统计，不修改 app.asar。 `Desktop` `Theme` `Localization` `CDP` `Telemetry`
- [Hagemi Pet for Antigravity](https://github.com/KCFindstr/hagemi-pet-agy) - 专为 Antigravity 桌面端打造的原生伴生桌宠插件，实时演绎智能体读写代码、执行命令与绘图动作，卡住待确认时主动招手提醒，并复用现有 Antigravity 模型对话。 `JavaScript` `Desktop` `Plugin` `Sidecar` `UX`
- [obsidian-prism](https://github.com/RMvdesi/obsidian-prism) - 专为 Google Antigravity 桌面端打造的原生光学界面套件，内置四套深浅棱镜主题、512K 呼吸上下文试管、推理档位滑块与像素桌宠。 `Desktop` `UI` `WebGL2` `Plugin` `JavaScript`
- [qiaomu-ui-learn-agy](https://github.com/joeseesun/qiaomu-ui-learn-agy) - 原生 Antigravity MCP App 侧边栏插件，内置 13,500+ 真实 UI 设计参考、62 个交互组件词典、44 种视觉风格体系与一键复刻 Prompt 工作台。 `TypeScript` `Plugin` `MCP` `UI-Design` `Desktop`

---

## 🌐 多语言本地化与排版

面向 Antigravity 桌面端、IDE 与 VS Code 的零补丁多语言包、简繁中文汉化引擎及 RTL 双向文字排版补丁。

- [antigravity-chinese](https://github.com/yiheng8023/antigravity-chinese) - 基于 Node.js 的 Antigravity 桌面端与 VS Code 扩展中文本地化套件，提供 ASAR 与菜单补丁、Swarm 界面翻译、备份还原及词库漂移审计工具。 `Desktop` `Localization` `Node.js` `Patch` `VS Code`
- [Antigravity-Chinese-Localization](https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization) - MIT 开源协议的 Antigravity IDE 一键中文汉化工具包，精准覆盖客户端界面与菜单词条。 `Localization` `JavaScript` `Patch`
- [antigravity-desktop-cn](https://github.com/Silas-02/antigravity-desktop-cn) - 专为 Google Antigravity 桌面端打造的零依赖原生 Node.js 简体中文汉化方案，内置严格内容隔离防误译机制、可选上下文监控与一键无损还原。 `Desktop` `Localization` `Node.js` `Patch`
- [Antigravity-Hans](https://github.com/yuexps/Antigravity-Hans) - 单文件 Go 开发的 Google Antigravity 与 Antigravity IDE 中文汉化工具，桌面端通过本机 CDP 实时翻译实现零改包保签名，IDE 端支持静态补丁与内置代理启动。 `Go` `Desktop` `IDE` `Localization` `Zero-Patch`
- [antigravity-langpack](https://github.com/CHANPAJN/antigravity-langpack) - 零 app.asar 修改的 Google Antigravity 原生多语言界面包（15 种离线语言、3,300+ 词条），一次安装即可在桌面端、IDE 与 VS Code 扩展每次自动更新后持久生效。 `Localization` `Desktop` `CDP` `VS Code` `JavaScript`
- [antigravity-rtl](https://github.com/mmnaderi/antigravity-rtl) - 面向 Google Antigravity 桌面端与 IDE 的智能从右至左（RTL）双向排版与字体补丁，原生适配波斯语、阿拉伯语与希伯来语。 `Localization` `RTL` `JavaScript` `Patch`
- [antigravity2-cn](https://github.com/qqxpee/antigravity2-cn) - 专为 Antigravity 2.0 Electron 新架构打造的零依赖简繁中文汉化注入引擎，采用语法校验原子替换与 Shadow DOM 代码区严格隔离，支持一键无损还原。 `Desktop` `Localization` `Node.js` `Patch`

---

## 📊 配额与上下文监控

专注于 5 小时/周模型配额、上下文占用拆解、提示词缓存命中率、家庭组用量核算与重置追踪的监控面板与 HUD。

- [agy-capsule](https://github.com/Lumidarin/agy-capsule) - 嵌入 Antigravity 输入框底栏的悬浮胶囊 HUD（支持桌面端与独立 IDE 扩展），实时显示上下文占用、多模型配额、缓存状态与生成速度。 `Desktop` `HUD` `Quota` `Context` `JavaScript`
- [agy-context-dashboard](https://github.com/wycocoyu/agy-context-dashboard) - 面向 Antigravity Desktop 2.0、IDE 与 CLI 的上下文构成、Token 速率、缓存命中率与配额监控仪表盘，支持无侵入宿主界面汉化。 `Desktop` `Context` `Quota` `Localization` `Plugin`
- [agy-family](https://github.com/xy-tuoren/agy-family) - Google AI Pro/Ultra（Antigravity）家庭组透明用量看板，支持 Gemini 与 Claude 双池 5h/周限额独立核算及超额 0-Token 拦截提醒，仅上报纯数值零隐私泄露，支持 Cloudflare 与 Docker 部署。 `JavaScript` `Quota` `Telemetry` `Cloudflare` `Docker`
- [antigrative-dashboard](https://github.com/ATtacK030130/antigrative-dashboard) - 嵌入 Antigravity 模型选择栏旁的极简 HUD 仪表条，实时显示吞吐速率、缓存命中率与上下文占用，悬停可查看 5 小时与周配额预测，支持桌面端、IDE 与 CLI。 `Desktop` `HUD` `Context` `Quota` `Plugin`
- [Antigravity Context Intelligence](https://github.com/souhhcong/antigravity-context-intelligence) - 面向 Antigravity Desktop 2.0、CLI 与 IDE 的上下文监控：10 类 Token 拆分、缓存命中率与未命中原因、自学习压缩阈值、会话成本与配额、4 标签页 agy TUI，默认遥测零额外 LLM Token。 `Plugin` `CLI` `Context` `Telemetry` `Statusline`
- [antigravity-context-viewer](https://github.com/elviscjn-cjn/antigravity-context-viewer) - 面向 Google Antigravity 2.x 的对话上下文与用量看板，支持实时上下文预算、5h/周模型额度圆环、生成速度与桌面/CLI 历史统计。 `Desktop` `CLI` `Context` `Quota` `JavaScript`
- [antigravity-panel](https://github.com/n2ns/antigravity-panel) - 专为 Google Antigravity IDE 打造的配额监控与缓存管理面板，支持多模型额度、周限额与趋势统计。 `VS Code` `TypeScript` `Quota`
- [antigravity-resets](https://github.com/NileDD/antigravity-resets) - 专为 Google Antigravity 打造的全球配额重置实时遥测面板，提供正向秒表、26 周热力图、RSS/SVG 徽章与邮件重置提醒。 `TypeScript` `Astro` `Cloudflare` `Quota` `Telemetry`
- [vscode-antigravity-cockpit](https://github.com/jlcodes99/vscode-antigravity-cockpit) - Antigravity 标杆级 VS Code 扩展，支持多模型配额实时监控、状态栏倒计时提示、多模型置顶及模型能力 HUD。 `VS Code` `TypeScript` `HUD`

---

## 💻 CLI 终端状态栏与 TUI

专为官方 `agy` 终端命令行打造的 Powerline 状态栏、配额节奏指示器与交互式 TUI 前端。

- [agy-hud](https://github.com/franksde/agy-hud) - 专为 Google Antigravity CLI（`agy`）打造的终端状态栏 HUD 插件，实时展示上下文占用、模型配额余量、当前模型信息与智能体运行状态。 `TypeScript` `CLI` `HUD` `Quota` `Plugin`
- [agy-powerline](https://github.com/wassim-azi/agy-powerline) - 零依赖的 Antigravity CLI（`agy`）Powerline 终端状态栏插件，支持 Gemini/Claude 配额消耗速率预警、上下文仪表、Git 组件与 22 套主题，官网 [agy-powerline.com](https://agy-powerline.com/) 提供文档与在线配置器。 `JavaScript` `CLI` `Statusline` `Quota` `Plugin`
- [agy-tern](https://github.com/oktavsm/agy-tern) - 面向官方 agy acp CLI 的原生 Tern Surface Protocol 终端前端，提供行内原生 Diff、可折叠计划停靠栏、分组 /model 与 Orchestrator 选择器及交互式问答弹窗。 `TypeScript` `Tern` `TUI` `ACP` `CLI`
- [agy-tui](https://github.com/jswysnemc/agy-tui) - 基于 Rust 的官方 agy acp 终端 TUI 前端，提供 update_steps 追踪、ask_question 抽屉、transcript.jsonl 子代理监控与多套主题配色。 `Rust` `TUI` `ACP` `Terminal` `CLI`
- [Oh My Agy](https://github.com/liansishen/oh-my-agy) - 基于 Tern Surface Protocol 与官方 agy acp 构建的独立终端前端 CLI（oma），提供原生 Plan Review（/artifact）、蜂群实时看板、Orchestrator 三段式胶囊、内置 /todo 清单与中英双语界面。 `TypeScript` `Tern` `TUI` `ACP` `CLI`

---

## 👥 多账号管理与切换

支持跨 Antigravity 桌面端、IDE 与 `agy` CLI 的本地多账号凭据隔离、安全切号与同步管理工具。

- [agy-auth](https://github.com/fikrilal/agy-auth) - 基于 Go 编写的轻量级命令行多账号管理工具，支持在 Google Antigravity CLI（`agy`）与桌面端之间快速切换登录身份。 `Go` `CLI` `Multi-Account`
- [agy-switch](https://github.com/anglee0323/agy-switch) - 跨平台 Antigravity 多客户端账号切换与用量统计工具（桌面端、系统托盘与终端 CLI），支持桌面 App、`agy` CLI、IDE 与 VS Code 扩展凭据同步及低额度智能切号。 `Rust` `Tauri` `CLI` `Multi-Account` `Quota`
- [agy-switcher](https://github.com/ParsifalC/agy-switcher) - 面向 Google Antigravity Desktop 2.x 的纯本地 Swift CLI 多账号切换工具（macOS / Windows），零网络请求、无号池不分发，支持无损添号、Keychain/DPAPI 加密、事务回滚与跨设备迁移。 `Swift` `CLI` `Multi-Account` `Desktop` `Keychain`
- [Antigravity Account Manager](https://github.com/feiyuggg/antigravity-account-manager) - 跨平台 Electron 与 React 开发的 Google Antigravity 免重登多账号切换器，基于目录环境隔离与官方 `agy acp` 浏览器认证，绝不读取或提取 OAuth 令牌与密钥。 `TypeScript` `Electron` `Multi-Account` `ACP` `Desktop`
- [Antigravity-Manager](https://github.com/lbjlaq/Antigravity-Manager) - 基于 Rust (Tauri v2) + React 构建的桌面级 Antigravity 账号管理与一键切换工具。 `Desktop` `Rust` `Tauri`
- [AntigravityManager](https://github.com/Draculabo/AntigravityManager) - 面向 Antigravity Classic、Antigravity IDE 与 `agy` CLI 的多客户端账号管理桌面端，支持实时配额查看与无缝切换。 `Desktop` `TypeScript` `Quota`

---

## ⚡ 性能加速与工作流插件

原生提效引擎插件与生命周期钩子，涵盖 MCP 回合加速、KV 缓存保活、上下文压缩降噪、自动 Boost 路由与防压缩悬崖接力。

- [agy-fast](https://github.com/INK-Q/agy-fast) - 面向 Google Antigravity（CLI、桌面端与 IDE）的零依赖合规本地 MCP 加速插件，显著降低对话轮次、Token 配额消耗与上传流量且不破坏原生 Diff。 `TypeScript` `MCP` `Plugin` `Performance`
- [agystack](https://github.com/jtaroreh/agystack) - 面向 Google Antigravity 的闭环工程工作流与蜂群编排插件，提供验证驱动 `/loop` 爬山优化、Cloud Run 并行 `/cloud-swarm`、PR 自动值守、对抗式评审及 `/deslop` 上下文隔离。 `Python` `Plugin` `Workflow` `Swarm` `Hooks`
- [Antigravity-agy-cmd](https://github.com/zou172866/Antigravity-agy-cmd) - Google Antigravity 桌面端与 IDE 原生工作流插件，提供任务级多智能体自动路由、已批准计划自动派工 Boost、卡壳只读排查、防绕过审批守卫、Stop 钩子测试自动续跑及右侧面板。 `JavaScript` `Plugin` `Hooks` `Sidecar` `Workflow`
- [Antigravity-agy-dart](https://github.com/zou172866/Antigravity-agy-dart) - Google Antigravity 原生性能优化插件，集成 KV 提示词缓存自动预热保活、FTS5 上下文降噪、实时上下文监控与崩溃会话恢复。 `JavaScript` `Plugin` `MCP` `Cache` `Context`
- [antigravity-plugin-context-mode](https://github.com/Domush/antigravity-plugin-context-mode) - 专为 Google Antigravity 打造的零依赖本地上下文压缩插件，自动拦截冗长终端输出、构建日志与大文件灌入历史会话，降低 90% 以上提示词 Token 膨胀。 `JavaScript` `Plugin` `Context` `Hooks` `Performance`
- [antigravity-token-guard](https://github.com/zackruce/antigravity-token-guard) - 纯 Python 零依赖 5 层 Token 节省与提示词缓存保护管线，覆盖 Antigravity App、CLI、IDE 与 ACP，提供有界读取、Serena LSP 路由、前缀改写拦截与空闲压缩。 `Python` `Hooks` `Prompt Cache` `Context` `CLI`
- [Compaction Guard](https://github.com/Riho-He/antigravity-compaction-guard) - 纯 Python 3.9+ 标准库零依赖上下文守护与 SHA-256 固定版本 /handoff 接力插件，在 260k/300k 首字延迟悬崖与 30 分钟缓存失效前预警，支持崩溃安全会话对账与只读本地日志自测报告卡。 `Python` `Hooks` `Plugin` `Context` `Benchmark`

---

## 🔌 ACP 网关与外部客户端集成

基于官方 `agy acp` / Enterprise Gateway (`genai`) 协议构建的 API 网关、OpenCode/Paseo/Pi/AstrBot 外部宿主适配器及 Google Flow 配套媒体网关。

- [@fdkevin/paseo-agy-acp](https://github.com/fdkevin0/paseo-agy-acp) - MIT 协议的 Paseo 0.19+ 官方 agy acp 提供商插件，支持原生会话导入恢复、工具审批、时间线卡片、子代理 Brain 记录与 /usage 配额监控，可与内置提供商共存。 `TypeScript` `ACP` `Provider` `Paseo`
- [ACP-Ant](https://github.com/czg86389-hub/ACP-Ant) - 基于 Google 官方 Antigravity CLI ACP 协议构建的 OpenAI/Anthropic 兼容 API 服务，支持多账号独立代理与工具调用。 `Python` `ACP` `Gateway`
- [agy-gateway](https://github.com/shukoilab/agy-gateway) - 基于官方本地 `agy acp` 构建的无状态 TypeScript HTTP/SSE 网关，暴露 OpenAI 与 Anthropic 兼容接口，支持反向 MCP 工具续跑、哈希热会话复用与严格前缀 `session/resume`。 `TypeScript` `ACP` `Gateway` `OpenAI` `Anthropic`
- [agy-gyro](https://github.com/topjohnwu/agy-gyro) - 基于 Rust 构建的高性能本地 Antigravity Enterprise Gateway（`genai` 协议网关）、HTTP 429/5xx 自动重试代理与实时 Token 监控器。 `Rust` `Gateway` `Proxy` `Telemetry`
- [agy-remote-acp](https://github.com/022512db-netizen/agy-remote-acp) - 纯 Python 标准库零依赖远程无头 ACP 网关，通过标准 443 HTTPS/SSE 封装未修改官方 agy acp，内置反向本地代码沙箱桥（workpc MCP）、协议降噪与实时官方额度看板。 `Python` `ACP` `Remote` `Gateway` `Quota`
- [astrbot_plugin_antigravity_acp](https://github.com/sl251/astrbot_plugin_antigravity_acp) - 将官方 agy acp stdio 协议接入 AstrBot 的原生模型提供商插件，支持思考档位、MCP 工具调用、图像输入与 WebUI 运行监控面板。 `Python` `ACP` `Provider` `AstrBot` `Web`
- [flow2api](https://github.com/TheSmallHanCat/flow2api) - 面向 Google Flow（Veo 3.1、Nano Banana 与 Omni）的 OpenAI 与 Gemini 兼容 API 网关，支持多账号池负载均衡、Cookie 自动刷新、代理与 Web 管理后台。 `Python` `Docker` `Google-Flow` `Gateway`
- [liftgate](https://github.com/acking-you/liftgate) - 专为 Antigravity 官方 `agy acp`（Agent Client Protocol）通道构建的原生 API 网关与 GPUI 桌面控制中心，免除任何账号池与封号风险。 `Rust` `GPUI` `Gateway`
- [opencode-antigravity-acp](https://github.com/system1970/opencode-antigravity-acp) - 面向 OpenCode 桌面端与 CLI 的插件，通过官方 agy acp stdio 协议接入 Antigravity 模型，支持 Code Mode、Pure ACP 与纯文本跨模型上下文交接。 `TypeScript` `ACP` `OpenCode` `Plugin` `MCP`
- [paseo-agy-acp](https://github.com/tiezbro/paseo-agy-acp) - 基于官方 `agy acp` 内核的 Apache-2.0 Paseo 适配器，支持与内置客户端共存登录第二个 Antigravity Pro 账号、模式映射与技能发现。 `TypeScript` `ACP` `Provider` `Multi-Account`
- [paseo-antigravity](https://github.com/robbin/paseo-antigravity) - 注重长会话稳定性的 Paseo 插件，封装官方 agy acp 命令行，提供可选 SSE 静默自动恢复、进程组清理与历史回放修复。 `TypeScript` `ACP` `Provider` `Paseo`
- [pi-antigravity-acp-provider](https://github.com/zacbemis/pi-antigravity-acp-provider) - 基于官方 `agy acp` 协议构建的原生扩展，将 Google Antigravity CLI 会话与模型无缝接入 Pi 编程智能体。 `TypeScript` `ACP` `Provider`
- [refined-antigravity-acp](https://github.com/simonepri/refined-antigravity-acp) - 开箱即用的 Google Antigravity ACP 协议增强封装二进制，修复第三方 ACP 客户端接入时的兼容性边界问题。 `TypeScript` `ACP` `Wrapper`

---

## 📱 远程控制与 IM 协作

自托管移动端 PWA 伴侣、内置多智能体 Telegram 风格 IM 工作台及企微等远程会话控制桥接工具。

- [AGY Go](https://github.com/Kailian5922/agy-go) - 面向未修改官方 agy CLI 的免 Root Android 客户端与本机三态运行引擎（Appine Debian 13 / Bionic / PRoot），支持 SAF Host-FUSE 挂载、SSH 远程 ACP 与 Shizuku 虚拟屏 MCP 控机。 `Dart` `Android` `ACP` `SSH` `MCP`
- [agy-bot](https://github.com/JerryXiong/agy-bot) - 严格基于官方 `agy acp --stdio` 与原生 Sidecar 构建的 Antigravity 内置多智能体 Telegram 风格 IM 工作台，支持常驻热会话、内联工具审批、独立 macOS 应用及 Tailscale 移动端 PWA。 `JavaScript` `ACP` `Plugin` `Sidecar` `PWA`
- [agy-remote-wecom](https://github.com/lukeinx/agy-remote-wecom) - macOS 守护进程与生命周期 Hook 插件，通过企微智能机器人长连接（无需公网服务器）在手机企业微信遥控本机 Antigravity (agy) 终端会话与后台 agy acp 会话，支持会话切换与历史恢复、附件投递、模型/权限模式切换、工具审批卡片与产物回传。 `Node.js` `ACP` `WeCom` `Remote Control` `Hook Plugin`
- [porta](https://github.com/L1M80/porta) - 轻量级自托管 Google Antigravity 远程 Web 控制端与移动端 PWA 伴侣应用，基于 WebSocket 实时同步与操控本机会话。 `TypeScript` `Web` `Mobile` `PWA`
- [qq-bot-hakimi](https://github.com/hlulu123/qq-bot-hakimi) - 纯原生 Python 异步三进程 QQ 机器人，直连 NapCatQQ（OneBot v11）与官方 Antigravity CLI（`agy acp`），内置 SQLite 记忆引擎、19 项热重载插件、22 项细粒度权限与本地 Web 控制台。 `Python` `ACP` `QQ` `IM` `WebUI`

---

## 🔧 网络代理、底层修复与开发工具

攻克底层系统与运维痛点的工程工具，包括 Windows 免 TUN 代理注入、NTFS 联接/硬链接技能修复、MCP 诊断与原生插件转换脚手架。

- [antigravity-junction-skill-fix](https://github.com/wllzhang/antigravity-junction-skill-fix) - Windows 混合双模式技能桥接插件：全局技能（~/.gemini/config/skills）采用无损 skills.json 清单模式，工作区技能（.agents/skills）采用零污染外置状态 NTFS 硬链接模式，解决 Go 1.23+ 语言服务器忽略目录联接与符号链接的问题。 `Windows` `PowerShell` `NTFS` `Plugin`
- [antigravity-mcp-doctor](https://github.com/devloper961-maker/antigravity-mcp-doctor) - 零依赖 CLI：定位并校验 Antigravity MCP 配置，以真实 initialize/tools/list 握手实测每个服务器，并将 Cursor、Claude 与 VS Code 配置迁移为 mcp_config.json。 `Node.js` `CLI` `MCP` `Diagnostics` `Config`
- [antigravity-proxy](https://github.com/yuaotian/antigravity-proxy) - 专为 Antigravity 打造的 Windows 免 TUN 强制代理工具，基于 DLL 注入实现进程级 SOCKS5/HTTP 流量转发。 `Windows` `C++` `Proxy`
- [antigravity-skill-porter](https://github.com/Pranav-Nexus/antigravity-skill-porter) - 专门用于将外部技能代码适配并打包为规范 Antigravity 原生插件（自动补全 `plugin.json` 与生命周期配置）的转换脚手架。 `CLI` `Converter` `Plugin`

---

## 🏷️ 项目徽章 (Badge)

如果您的工具已被收录到本榜单，欢迎在您的 README 中展示收录徽章：

[![Awesome Antigravity Tools](https://img.shields.io/badge/Awesome-Antigravity--Tools-brightgreen?logo=google&logoColor=white)](https://github.com/wllzhang/awesome-antigravity-tools)

```markdown
[![Awesome Antigravity Tools](https://img.shields.io/badge/Awesome-Antigravity--Tools-brightgreen?logo=google&logoColor=white)](https://github.com/wllzhang/awesome-antigravity-tools)
```

---

## 🤝 参与贡献

欢迎提交您的专有工具！提 PR **只需在 [`data/tools/`](data/tools/) 下新增或修改对应的单个文件**（`data/tools/<工具id>.json`，并发 PR 零冲突、无需本地跑脚本），合并到 `main` 后 GitHub Actions 会自动聚合 `data/tools.json` 并同步中英文 README、徽章与交互式网页。

在提交前请阅读我们的 [贡献指南](CONTRIBUTING.zh-CN.md) 与 [行为准则](CODE_OF_CONDUCT.md)。
