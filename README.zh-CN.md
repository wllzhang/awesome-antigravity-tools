<!-- 由 scripts/generate_docs.py 基于 data/tools.json 自动生成 — 请勿直接手动编辑 -->

# Awesome Antigravity Tools (Antigravity 专有工程工具精选榜) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.zh-CN.md)
[![收录工具数](https://img.shields.io/badge/精选收录-50%20%E4%B8%AA%E5%B7%A5%E5%85%B7-4285F4.svg)](#目录)
[![每日健康巡检](https://github.com/wllzhang/awesome-antigravity-tools/actions/workflows/health-check.yml/badge.svg)](https://github.com/wllzhang/awesome-antigravity-tools/actions/workflows/health-check.yml)
[![巡检状态](https://img.shields.io/badge/巡检状态-50/50%20%E6%B4%BB%E8%B7%83%20%28100%25%29-brightgreen)](health_report.zh-CN.md)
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

> **生态脉搏**：共收录 `50` 款专有工具（`4` 个分类）· 合计 `105.8k` Stars · `50/50` 活跃（`100.0%`）· 平均健康分：`91.8/100`（[完整巡检报告](health_report.zh-CN.md)）

---

## 目录

- [🏆 全生态热门 Top 10](#-全生态热门-top-10)
- [🚀 官方套件 (3)](#-官方套件)
- [🔌 外部协议客户端与 API 网关 (10)](#-外部协议客户端与-api-网关)
- [🛠️ 多账号与系统级运维 (6)](#️-多账号与系统级运维)
- [🧩 原生插件、界面扩展与遥测看板 (31)](#-原生插件界面扩展与遥测看板)
- [🏷️ 项目徽章 (Badge)](#️-项目徽章-badge)
- [🤝 参与贡献](#-参与贡献)

---

## 🏆 全生态热门 Top 10

按每日自动化巡检采集的 GitHub Stars 与健康分客观排序（完整排名见 [对比矩阵](COMPARISON.md) 与 [交互式网页](https://wllzhang.github.io/awesome-antigravity-tools/?lang=zh)）。

| # | 项目 | 分类 | Stars | 健康分 | 标签 |
| :---: | :--- | :--- | :---: | :---: | :--- |
| 1 | [Antigravity-Manager](https://github.com/lbjlaq/Antigravity-Manager) | 🛠️ 多账号与系统级运维 | ★35,632 | **93**/100 | `Desktop` `Rust` `Tauri` |
| 2 | [Antigravity-Chinese-Localization](https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization) | 🧩 原生插件、界面扩展与遥测看板 | ★7,025 | **100**/100 | `Localization` `JavaScript` `Patch` |
| 3 | [antigravity-proxy](https://github.com/yuaotian/antigravity-proxy) | 🛠️ 多账号与系统级运维 | ★6,922 | **93**/100 | `Windows` `C++` `Proxy` |
| 4 | [agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) | 🧩 原生插件、界面扩展与遥测看板 | ★6,607 | **100**/100 | `Desktop` `Plugin` `UX` |
| 5 | [agy-fast](https://github.com/INK-Q/agy-fast) | 🧩 原生插件、界面扩展与遥测看板 | ★5,756 | **100**/100 | `TypeScript` `MCP` `Plugin` |
| 6 | [obsidian-prism](https://github.com/RMvdesi/obsidian-prism) | 🧩 原生插件、界面扩展与遥测看板 | ★5,717 | **100**/100 | `Desktop` `UI` `WebGL2` |
| 7 | [vscode-antigravity-cockpit](https://github.com/jlcodes99/vscode-antigravity-cockpit) | 🧩 原生插件、界面扩展与遥测看板 | ★4,884 | **87**/100 | `VS Code` `TypeScript` `HUD` |
| 8 | [antigravity-sdk-python](https://github.com/google-antigravity/antigravity-sdk-python) | 🚀 官方套件 | ★4,604 | **97**/100 | `Official` `Python` `SDK` |
| 9 | [antigravity2-cn](https://github.com/qqxpee/antigravity2-cn) | 🧩 原生插件、界面扩展与遥测看板 | ★3,867 | **100**/100 | `Desktop` `Localization` `Node.js` |
| 10 | [antigravity-cli](https://github.com/google-antigravity/antigravity-cli) | 🚀 官方套件 | ★3,739 | **84**/100 | `Official` `CLI` `Terminal` |

---

## 🚀 官方套件

由 Google 官方组织（`google-antigravity` 与 `google-deepmind`）直接发布的命令行工具、SDK 与原生插件。

- [antigravity-sdk-python](https://github.com/google-antigravity/antigravity-sdk-python) (`★4.6k`) - Google Antigravity 官方 Apache-2.0 Python SDK，用于以代码方式构建和编排 Antigravity AI 智能体。 `Official` `Python` `SDK`
- [antigravity-cli](https://github.com/google-antigravity/antigravity-cli) (`★3.7k`) - Google Antigravity 官方命令行工具（`agy`），将 Antigravity 的推理、执行与编排能力原生引入终端环境。 `Official` `CLI` `Terminal`
- [robotics-antigravity-plugin](https://github.com/google-deepmind/robotics-antigravity-plugin) (`★578`) - Google DeepMind 官方发布的 Antigravity 机器人插件套件，提供面向 MuJoCo 仿真与真机控制的智能体工作流与工具。 `Official` `DeepMind` `Python` `Robotics` `Plugin`

---

## 🔌 外部协议客户端与 API 网关

通过官方 `agy acp`、Enterprise Gateway（`genai`）或 Google Flow 接口在外部对接 Antigravity 的独立客户端（Web/PWA/IM）、宿主适配器（Paseo/OpenCode/Pi）与 API 网关。

- [flow2api](https://github.com/TheSmallHanCat/flow2api) (`★3.3k`) - 面向 Google Flow（Veo 3.1、Nano Banana 与 Omni）的 OpenAI 与 Gemini 兼容 API 网关，支持多账号池负载均衡、Cookie 自动刷新、代理与 Web 管理后台。 `Python` `Docker` `Google-Flow` `Gateway`
- [porta](https://github.com/L1M80/porta) (`★222`) - 轻量级自托管 Google Antigravity 远程 Web 控制端与移动端 PWA 伴侣应用，基于 WebSocket 实时同步与操控本机会话。 `TypeScript` `Web` `Mobile` `PWA`
- [pi-antigravity-acp-provider](https://github.com/zacbemis/pi-antigravity-acp-provider) (`★148`) - 基于官方 `agy acp` 协议构建的原生扩展，将 Google Antigravity CLI 会话与模型无缝接入 Pi 编程智能体。 `TypeScript` `ACP` `Provider`
- [ACP-Ant](https://github.com/czg86389-hub/ACP-Ant) (`★131`) - 基于 Google 官方 Antigravity CLI ACP 协议构建的 OpenAI/Anthropic 兼容 API 服务，支持多账号独立代理与工具调用。 `Python` `ACP` `Gateway`
- [paseo-agy-acp](https://github.com/tiezbro/paseo-agy-acp) (`★79`) - 基于官方 `agy acp` 内核的 Apache-2.0 Paseo 适配器，支持与内置客户端共存登录第二个 Antigravity Pro 账号、模式映射与技能发现。 `TypeScript` `ACP` `Provider` `Multi-Account`
- [opencode-antigravity-acp](https://github.com/system1970/opencode-antigravity-acp) (`★79`) - 面向 OpenCode 桌面端与 CLI 的插件，通过官方 agy acp stdio 协议接入 Antigravity 模型，支持 Code Mode、Pure ACP 与纯文本跨模型上下文交接。 `TypeScript` `ACP` `OpenCode` `Plugin` `MCP`

<details>
<summary>展开其余 4 个已验证项目（按 GitHub Stars 排序）</summary>

- [liftgate](https://github.com/acking-you/liftgate) (`★76`) - 专为 Antigravity 官方 `agy acp`（Agent Client Protocol）通道构建的原生 API 网关与 GPUI 桌面控制中心，免除任何账号池与封号风险。 `Rust` `GPUI` `Gateway`
- [paseo-antigravity](https://github.com/robbin/paseo-antigravity) (`★70`) - 注重长会话稳定性的 Paseo 插件，封装官方 agy acp 命令行，提供可选 SSE 静默自动恢复、进程组清理与历史回放修复。 `TypeScript` `ACP` `Provider` `Paseo`
- [agy-gyro](https://github.com/topjohnwu/agy-gyro) (`★52`) - 基于 Rust 构建的高性能本地 Antigravity Enterprise Gateway（`genai` 协议网关）、HTTP 429/5xx 自动重试代理与实时 Token 监控器。 `Rust` `Gateway` `Proxy` `Telemetry`
- [agy-bot](https://github.com/JerryXiong/agy-bot) (`★50`) - 严格基于官方 `agy acp --stdio` 与原生 Sidecar 构建的 Antigravity 内置多智能体 Telegram 风格 IM 工作台，支持常驻热会话、内联工具审批、独立 macOS 应用及 Tailscale 移动端 PWA。 `JavaScript` `ACP` `Plugin` `Sidecar` `PWA`

</details>

---

## 🛠️ 多账号与系统级运维

作用于账号凭据目录、系统网络代理或底层文件系统的独立运维工具，覆盖本地多账号隔离切换、Windows 免 TUN 代理注入与 NTFS 技能联接修复。

- [Antigravity-Manager](https://github.com/lbjlaq/Antigravity-Manager) (`★35.6k`) - 基于 Rust (Tauri v2) + React 构建的桌面级 Antigravity 账号管理与一键切换工具。 `Desktop` `Rust` `Tauri`
- [antigravity-proxy](https://github.com/yuaotian/antigravity-proxy) (`★6.9k`) - 专为 Antigravity 打造的 Windows 免 TUN 强制代理工具，基于 DLL 注入实现进程级 SOCKS5/HTTP 流量转发。 `Windows` `C++` `Proxy`
- [AntigravityManager](https://github.com/Draculabo/AntigravityManager) (`★2.7k`) - 面向 Antigravity Classic、Antigravity IDE 与 `agy` CLI 的多客户端账号管理桌面端，支持实时配额查看与无缝切换。 `Desktop` `TypeScript` `Quota`
- [agy-switch](https://github.com/anglee0323/agy-switch) (`★319`) - 跨平台 Antigravity 多客户端账号切换与用量统计工具（桌面端、系统托盘与终端 CLI），支持桌面 App、`agy` CLI、IDE 与 VS Code 扩展凭据同步及低额度智能切号。 `Rust` `Tauri` `CLI` `Multi-Account` `Quota`
- [agy-auth](https://github.com/fikrilal/agy-auth) (`★161`) - 基于 Go 编写的轻量级命令行多账号管理工具，支持在 Google Antigravity CLI（`agy`）与桌面端之间快速切换登录身份。 `Go` `CLI` `Multi-Account`
- [antigravity-junction-skill-fix](https://github.com/wllzhang/antigravity-junction-skill-fix) - Windows 混合双模式技能桥接插件：全局技能（~/.gemini/config/skills）采用无损 skills.json 清单模式，工作区技能（.agents/skills）采用零污染外置状态 NTFS 硬链接模式，解决 Go 1.23+ 语言服务器忽略目录联接与符号链接的问题。 `Windows` `PowerShell` `NTFS` `Plugin`

---

## 🧩 原生插件、界面扩展与遥测看板

面向 Antigravity 桌面端、IDE 与 `agy` CLI 的原生插件（`plugin.json`/Hook）、主题工作台、多语言汉化与 RTL、CLI 状态栏及配额/上下文监控看板。

- [Antigravity-Chinese-Localization](https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization) (`★7.0k`) - MIT 开源协议的 Antigravity IDE 一键中文汉化工具包，精准覆盖客户端界面与菜单词条。 `Localization` `JavaScript` `Patch`
- [agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) (`★6.6k`) - Antigravity 2.0 原生工作台增强插件，集成 13 语界面汉化、紧凑排版、上下文/缓存与双环额度监控、多账号切换、免 TUN 代理、SSH/WSL2 远端、离线 Office 预览及外部 Codex/Claude 子智能体。 `Desktop` `Plugin` `UX` `Telemetry` `Localization`
- [agy-fast](https://github.com/INK-Q/agy-fast) (`★5.8k`) - 面向 Google Antigravity（CLI、桌面端与 IDE）的零依赖合规本地 MCP 加速插件，显著降低对话轮次、Token 配额消耗与上传流量且不破坏原生 Diff。 `TypeScript` `MCP` `Plugin` `Performance`
- [obsidian-prism](https://github.com/RMvdesi/obsidian-prism) (`★5.7k`) - 专为 Google Antigravity 桌面端打造的原生光学界面套件，内置四套深浅棱镜主题、512K 呼吸上下文试管、推理档位滑块与像素桌宠。 `Desktop` `UI` `WebGL2` `Plugin` `JavaScript`
- [vscode-antigravity-cockpit](https://github.com/jlcodes99/vscode-antigravity-cockpit) (`★4.9k`) - Antigravity 标杆级 VS Code 扩展，支持多模型配额实时监控、状态栏倒计时提示、多模型置顶及模型能力 HUD。 `VS Code` `TypeScript` `HUD`
- [antigravity2-cn](https://github.com/qqxpee/antigravity2-cn) (`★3.9k`) - 专为 Antigravity 2.0 Electron 新架构打造的零依赖简繁中文汉化注入引擎，采用语法校验原子替换与 Shadow DOM 代码区严格隔离，支持一键无损还原。 `Desktop` `Localization` `Node.js` `Patch`

<details>
<summary>展开其余 25 个已验证项目（按 GitHub Stars 排序）</summary>

- [antigravity-context-viewer](https://github.com/elviscjn-cjn/antigravity-context-viewer) (`★3.1k`) - 面向 Google Antigravity 2.x 的对话上下文与用量看板，支持实时上下文预算、5h/周模型额度圆环、生成速度与桌面/CLI 历史统计。 `Desktop` `CLI` `Context` `Quota` `JavaScript`
- [Antigravity-Hans](https://github.com/yuexps/Antigravity-Hans) (`★1.6k`) - 单文件 Go 开发的 Google Antigravity 与 Antigravity IDE 中文汉化工具，桌面端通过本机 CDP 实时翻译实现零改包保签名，IDE 端支持静态补丁与内置代理启动。 `Go` `Desktop` `IDE` `Localization` `Zero-Patch`
- [chuanban-antigravity-theme-patch](https://github.com/Anarcadia/chuanban-antigravity-theme-patch) (`★1.2k`) - 面向 Antigravity 桌面版的无侵入本地 CDP 运行时补丁，提供多套配色主题、字体混排优化、2,371 条中文界面汉化及本地 SQLite 只读 Token 统计，不修改 app.asar。 `Desktop` `Theme` `Localization` `CDP` `Telemetry`
- [antigravity-codex-theme](https://github.com/nkjDSLcvanv/antigravity-codex-theme) (`★1.0k`) - 基于本地 CDP 注入的 Google Antigravity Desktop 2.0 增强插件，提供 Codex 昼夜主题、本机字体切换、5h/7d 模型额度面板、2100+ 中文汉化与实时会话统计。 `Desktop` `Theme` `Localization` `Quota` `CDP`
- [antigravity-panel](https://github.com/n2ns/antigravity-panel) (`★980`) - 专为 Google Antigravity IDE 打造的配额监控与缓存管理面板，支持多模型额度、周限额与趋势统计。 `VS Code` `TypeScript` `Quota`
- [antigravity-desktop-cn](https://github.com/Silas-02/antigravity-desktop-cn) (`★657`) - 专为 Google Antigravity 桌面端打造的零依赖原生 Node.js 简体中文汉化方案，内置严格内容隔离防误译机制、可选上下文监控与一键无损还原。 `Desktop` `Localization` `Node.js` `Patch`
- [agy-capsule](https://github.com/Lumidarin/agy-capsule) (`★527`) - 嵌入 Antigravity 输入框底栏的悬浮胶囊 HUD（支持桌面端与独立 IDE 扩展），实时显示上下文占用、多模型配额、缓存状态与生成速度。 `Desktop` `HUD` `Quota` `Context` `JavaScript`
- [agy-context-dashboard](https://github.com/wycocoyu/agy-context-dashboard) (`★507`) - 面向 Antigravity Desktop 2.0、IDE 与 CLI 的上下文构成、Token 速率、缓存命中率与配额监控仪表盘，支持无侵入宿主界面汉化。 `Desktop` `Context` `Quota` `Localization` `Plugin`
- [antigravity-rtl](https://github.com/mmnaderi/antigravity-rtl) (`★451`) - 面向 Google Antigravity 桌面端与 IDE 的智能从右至左（RTL）双向排版与字体补丁，原生适配波斯语、阿拉伯语与希伯来语。 `Localization` `RTL` `JavaScript` `Patch`
- [Antigravity-agy-dart](https://github.com/zou172866/Antigravity-agy-dart) (`★416`) - Google Antigravity 原生性能优化插件，集成 KV 提示词缓存自动预热保活、FTS5 上下文降噪、实时上下文监控与崩溃会话恢复。 `JavaScript` `Plugin` `MCP` `Cache` `Context`
- [antigravity-chinese](https://github.com/yiheng8023/antigravity-chinese) (`★354`) - 基于 Node.js 的 Antigravity 桌面端与 VS Code 扩展中文本地化套件，提供 ASAR 与菜单补丁、Swarm 界面翻译、备份还原及词库漂移审计工具。 `Desktop` `Localization` `Node.js` `Patch` `VS Code`
- [antigrative-dashboard](https://github.com/ATtacK030130/antigrative-dashboard) (`★286`) - 嵌入 Antigravity 模型选择栏旁的极简 HUD 仪表条，实时显示吞吐速率、缓存命中率与上下文占用，悬停可查看 5 小时与周配额预测，支持桌面端、IDE 与 CLI。 `Desktop` `HUD` `Context` `Quota` `Plugin`
- [agy-max](https://github.com/wangbingnan136/agy-max) (`★249`) - 面向 Antigravity 2.0 的模块化工作台插件（macOS 实测，Win/Linux 未充分测试），集成 agy-fast 加速、53 周用量看板、双环额度监控、多语言汉化、光学主题、单窗口 SSH 远端工程与本地凭据库切换。 `Desktop` `Plugin` `Telemetry` `Quota` `SSH`
- [antigravity-langpack](https://github.com/CHANPAJN/antigravity-langpack) (`★229`) - 零 app.asar 修改的 Google Antigravity 原生多语言界面包（15 种离线语言、3,300+ 词条），一次安装即可在桌面端、IDE 与 VS Code 扩展每次自动更新后持久生效。 `Localization` `Desktop` `CDP` `VS Code` `JavaScript`
- [antigravity-plugin-context-mode](https://github.com/Domush/antigravity-plugin-context-mode) (`★228`) - 专为 Google Antigravity 打造的零依赖本地上下文压缩插件，自动拦截冗长终端输出、构建日志与大文件灌入历史会话，降低 90% 以上提示词 Token 膨胀。 `JavaScript` `Plugin` `Context` `Hooks` `Performance`
- [agy-beautify](https://github.com/hongyanmo/agy-beautify) (`★223`) - 面向 Antigravity 2.0 的 12 模块可插拔美化与监控套件，提供液态玻璃主题、双层插件冲突检测、Token/首字 TTFT 调用监控、Office 预览、自动压缩与免 TUN 代理启动器。 `Desktop` `Theme` `Plugin` `Telemetry` `Proxy`
- [qiaomu-ui-learn-agy](https://github.com/joeseesun/qiaomu-ui-learn-agy) (`★204`) - 原生 Antigravity MCP App 侧边栏插件，内置 13,500+ 真实 UI 设计参考、62 个交互组件词典、44 种视觉风格体系与一键复刻 Prompt 工作台。 `TypeScript` `Plugin` `MCP` `UI-Design` `Desktop`
- [agystack](https://github.com/jtaroreh/agystack) (`★156`) - 面向 Google Antigravity 的闭环工程工作流与蜂群编排插件，提供验证驱动 `/loop` 爬山优化、Cloud Run 并行 `/cloud-swarm`、PR 自动值守、对抗式评审及 `/deslop` 上下文隔离。 `Python` `Plugin` `Workflow` `Swarm` `Hooks`
- [agy-hud](https://github.com/franksde/agy-hud) (`★145`) - 专为 Google Antigravity CLI（`agy`）打造的终端状态栏 HUD 插件，实时展示上下文占用、模型配额余量、当前模型信息与智能体运行状态。 `TypeScript` `CLI` `HUD` `Quota` `Plugin`
- [agy-powerline](https://github.com/wassim-azi/agy-powerline) (`★138`) - 零依赖的 Antigravity CLI（`agy`）Powerline 终端状态栏插件，支持 Gemini/Claude 配额消耗速率预警、上下文仪表、Git 组件与 22 套主题，官网 [agy-powerline.com](https://agy-powerline.com/) 提供文档与在线配置器。 `JavaScript` `CLI` `Statusline` `Quota` `Plugin`
- [agy-family](https://github.com/xy-tuoren/agy-family) (`★126`) - Google AI Pro/Ultra（Antigravity）家庭组透明用量看板，支持 Gemini 与 Claude 双池 5h/周限额独立核算及超额 0-Token 拦截提醒，仅上报纯数值零隐私泄露，支持 Cloudflare 与 Docker 部署。 `JavaScript` `Quota` `Telemetry` `Cloudflare` `Docker`
- [agy-market](https://github.com/azwosile/agy-market) (`★118`) - 面向 Google Antigravity 的社区插件市场侧边栏与锁安全安装器，支持 SHA-256 校验、GitHub 链接预检安装与批量更新。 `Desktop` `Plugin` `Marketplace` `Sidecar` `CLI`
- [Antigravity-agy-cmd](https://github.com/zou172866/Antigravity-agy-cmd) (`★97`) - Google Antigravity 桌面端与 IDE 原生工作流插件，提供任务级多智能体自动路由、已批准计划自动派工 Boost、卡壳只读排查、防绕过审批守卫、Stop 钩子测试自动续跑及右侧面板。 `JavaScript` `Plugin` `Hooks` `Sidecar` `Workflow`
- [Hagemi Pet for Antigravity](https://github.com/KCFindstr/hagemi-pet-agy) (`★86`) - 专为 Antigravity 桌面端打造的原生伴生桌宠插件，实时演绎智能体读写代码、执行命令与绘图动作，卡住待确认时主动招手提醒，并复用现有 Antigravity 模型对话。 `JavaScript` `Desktop` `Plugin` `Sidecar` `UX`
- [Antigravity Context Intelligence](https://github.com/souhhcong/antigravity-context-intelligence) (`★54`) - 面向 Antigravity Desktop 2.0、CLI 与 IDE 的上下文监控：10 类 Token 拆分、缓存命中率与未命中原因、自学习压缩阈值、会话成本与配额、4 标签页 agy TUI，默认遥测零额外 LLM Token。 `Plugin` `CLI` `Context` `Telemetry` `Statusline`

</details>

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
