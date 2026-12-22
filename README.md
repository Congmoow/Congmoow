<div align="right">
  <strong>简体中文</strong> · <a href="./README.en.md">English</a>
</div>

## 你好，我是王忠武（Congmoow）

2027 届软件工程本科在读（浙江水利水电学院），正在寻找 **客户端 / 桌面开发（Rust / C# / 跨平台）** 实习机会。  
专注构建 **本地优先桌面应用**、**高性能交互编辑器** 与 **AI 研发工具链**，同时具备多语言全栈与后端契约协作能力，重视渲染性能、架构演进与可验证的工程质量。

<p>
  <img src="https://img.shields.io/badge/Rust-171717?style=flat&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/C%23%20%2F%20.NET_8-171717?style=flat&logo=dotnet&logoColor=8B68FF" alt="C# / .NET 8" />
  <img src="https://img.shields.io/badge/TypeScript-171717?style=flat&logo=typescript&logoColor=3178C6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tauri_2-171717?style=flat&logo=tauri&logoColor=24C8D8" alt="Tauri 2" />
  <img src="https://img.shields.io/badge/Avalonia_UI-171717?style=flat&logo=avaloniaui&logoColor=C084FC" alt="Avalonia UI" />
  <img src="https://img.shields.io/badge/React-171717?style=flat&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/SQLite-171717?style=flat&logo=sqlite&logoColor=44A8E0" alt="SQLite" />
  <img src="https://img.shields.io/badge/Go-171717?style=flat&logo=go&logoColor=00ADD8" alt="Go" />
  <img src="https://img.shields.io/badge/Docker-171717?style=flat&logo=docker&logoColor=2496ED" alt="Docker" />
</p>

📫 [congmoow@gmail.com](mailto:congmoow@gmail.com) · 💼 Open to Internships

---

### 主力项目

#### [QuestPilot](https://github.com/Congmoow/QuestPilot) — 本地优先 AI 题库与学习工作台 · [Releases](https://github.com/Congmoow/QuestPilot/releases)

> `Rust 2024` · `Tauri 2` · `React 19` · `TypeScript` · `SQLite (sqlx WAL)` · `Vercel AI SDK` · `Typst`

持续迭代投入最深的代表作，由早期 Electron 版本（v1.9）完整重构演进为单二进制 **Tauri 2 + Rust** 桌面工作台，支持旧库无损迁移与 GitHub Releases 应用内自动更新：
- **模块化 Rust 内核与强类型 IPC**：拆分为 7 个职责清晰的 Rust Crate（`qp-domain` 到 `qp-mcp`），通过 `tauri-specta` 自动生成前后端类型绑定并接入 CI 零漂移校验，前端严控 `< 250 KB gzip` 首包预算。
- **纵深安全与流式 AI 引擎**：通过 Rust 安全代理结合 OS Keyring 隔离注入多配置 API 密钥（零明文落盘 + 同源 SSRF 校验），配合 Vercel AI SDK 实现流式问答、结构化流式导入、实时中止取消及原生 Windows Shell 集成。
- **纯离线文档与学习闭环**：纯 Rust 解析 Word / PDF / Excel 文档，集成 FSRS-5 间隔重复、BLAKE3 与语义混合去重、嵌入式 Typst 离线试卷排版，以及可供外部 Agent 调用的本地 HTTP MCP 服务。

---

### 其他代表项目

| 项目 | 简介与核心工程亮点 | 关键技术 |
| :--- | :--- | :--- |
| **[FlowForge](https://github.com/Congmoow/FlowForge)** | **跨平台节点式可视化 AI 工作流编辑器**（[Releases](https://github.com/Congmoow/FlowForge/releases)）。自绘画布引入视口剔除与增量绘制，Windows Release 实窗 1,000 节点压测平均 **59.9 FPS**（冷启动 ~1.03s，100 节点加载中位数 3.07ms）；Core 层基于 Kahn 拓扑排序与每边独立 `Channel` 实现流式 DAG 调度与有界背压；支持 `AssemblyLoadContext` 隔离的可卸载插件、DPAPI/系统密钥链适配与完整 ADR 文档。 | `C#` `.NET 8` `Avalonia 11` `ReactiveUI` `xUnit` |
| **[RepoMapper](https://github.com/Congmoow/RepoMapper)** | **面向 AI Coding Agent 的本地代码结构 MCP 服务器与 CLI**。零 API Key、零源码上传，本地构建 TS/JS/Python/Go 依赖图并借 `chokidar` 增量刷新；提供 12 个 stdio MCP 工具（上下文、符号检索、扇入/扇出、核心 Hub、变更影响面与最短依赖链），支持一键接入 Claude Code、Cursor 与 Codex。 | `TypeScript` `Node.js` `MCP` `CLI` `Vitest` |
| **[UniMart](https://github.com/Congmoow/UniMart)** | **校园二手交易平台（多语言后端架构重构）**。将早期 `Node/Prisma` 课程实训项目重构为契约驱动的多语言系统（`OpenAPI 3.0` + `JSON Schema` 生成 TS/Go 类型）：Go REST API（`chi`/`pgx`）、Go WebSocket 网关（Redis Pub/Sub）、Meilisearch 搜索同步与 Go+Rust 异步图片压缩（AVIF/WebP），落地双 Token 吊销、版本化 SQL 迁移及 Docker 全链路回归。 | `Go` `TypeScript` `React` `Rust` `PostgreSQL` `Redis` `Docker` |

---

### 工程实践

- **客户端性能与体验边界**：关注渲染帧率、冷启动与包体预算（如 `Avalonia` 视口虚拟化实窗压测 1,000 节点 ~60 FPS、`Tauri 2` 单二进制交付与 `< 250 KB gzip` 前端首包预算）。
- **跨语言契约与平滑演进**：以 `tauri-specta`、`OpenAPI`、`JSON Schema` 作为单一事实源，配合分层解耦与 `GitHub Actions` 零漂移门禁，保障长期重构与无损数据迁移。
- **本地安全与可验证质量**：实践 OS 密钥链隔离（DPAPI / Keyring）、SSRF 与路径穿越防护、`SQLite WAL` 快照安全、可卸载插件隔离，并配套单测、`proptest`、`Playwright` E2E、Docker 回归与 ADR 架构决策文档。
