<div align="right">
  <strong>简体中文</strong> · <a href="./README.en.md">English</a>
</div>

# 王忠武 · Congmoow

**跨平台桌面应用 / 系统工程 / AI 开发工具**

浙江水利水电学院 · 2027 届软件工程本科在读

专注构建本地优先、高性能、可验证的软件系统，从桌面交互与原生运行时，到可信数据与多语言服务架构。  
目前寻求 **客户端 / 桌面开发（Rust / C# / 跨平台）实习机会**。

`Rust` · `C# / .NET` · `TypeScript`

**[congmoow@gmail.com](mailto:congmoow@gmail.com)** · [Gmail 网页写信](https://mail.google.com/mail/?view=cm&fs=1&to=congmoow%40gmail.com) · **Open to Internships**

---

## 01 / 主力项目

### [MedProvenance](https://github.com/Congmoow/MedProvenance)

**医学影像数据集可信版本管理与溯源平台** · `ACTIVE DEVELOPMENT`

面向医学影像科研团队的桌面工作台与 Web 审阅门户，目标是精确追溯每次实验使用的数据版本、变更历史及完整性证明。

<a href="https://github.com/Congmoow/MedProvenance">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/medprovenance-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/medprovenance-light.svg" />
    <img src="./assets/medprovenance-light.svg" alt="MedProvenance 目标版本生命周期示意：工作区、暂存、冻结快照、核验与发布" width="100%" />
  </picture>
</a>

`C# / .NET 10` · `Avalonia 11` · `Rust` · `Next.js` · `PostgreSQL` · `Besu`

- **可信版本管理**：内容寻址、增量变更集、双层 Manifest 与 Merkle 证明，设计链下版本冻结与链上发布承诺解耦的流程。
- **双端协作**：规划 Avalonia 桌面科研工作台、Next.js Web 审阅门户及 DICOM / NIfTI 专业影像检视。
- **契约先行**：以 OpenAPI、SQL 约束与可重复验证作为实现基线。

**阶段性验证成果（2026-12-26 协议与基础设施基线）**

| ~40 MB → ~25 KB | 42 张表 | 12/12 · 15/15 |
| :--- | :--- | :--- |
| 100K prostatex 场景顶层清单体积，非总存储量 | 原生 PostgreSQL 建库与约束验证 | Rust 哈希引擎测试 · 合约测试通过 |

> **当前进度：** 契约、协议参考实现与验证基线已就绪；业务系统仍在开发准备阶段。图为目标设计，并非已上线界面。

[源码](https://github.com/Congmoow/MedProvenance) · [目标架构](https://github.com/Congmoow/MedProvenance/blob/main/docs/09-target-architecture-and-transition-plan.md) · [契约索引](https://github.com/Congmoow/MedProvenance/blob/main/docs/contracts/README.md) · [数据库验收](https://github.com/Congmoow/MedProvenance/blob/main/docs/reviews/2026-12-26-greenfield-native-pg.json) · [协议验证](https://github.com/Congmoow/MedProvenance/blob/main/docs/reviews/2026-12-26-d091-protocol-hashes.json)

---

## 02 / 代表作品

### [QuestPilot](https://github.com/Congmoow/QuestPilot)

**本地优先的 AI 题库与学习工作台** · `v2 Beta`

从 Electron v1.9 演进至 Tauri 2 + Rust 的长期项目，提供题库管理、流式 AI 辅助、记忆复习与本地学习分析。

<a href="https://github.com/Congmoow/QuestPilot">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Congmoow/QuestPilot/main/docs/images/dashboard-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Congmoow/QuestPilot/main/docs/images/dashboard-light.png" />
    <img src="https://raw.githubusercontent.com/Congmoow/QuestPilot/main/docs/images/dashboard-light.png" alt="QuestPilot 真实应用界面：学习分析看板" width="100%" />
  </picture>
</a>

`Rust 2024` · `Tauri 2` · `React 19` · `TypeScript` · `SQLite`

- 7 个 Rust Crate、tauri-specta 强类型 IPC 与 CI 契约检查，支持旧库迁移与应用内更新。
- Rust 安全代理、系统密钥管理、流式问答与可取消结构化导入；配套离线文档解析、FSRS-5 及 Typst 排版。
- 已有学习者用于课程复习与模拟机考，并基于项目进行二次开发。

[源码](https://github.com/Congmoow/QuestPilot) · [Tauri 2 Beta](https://github.com/Congmoow/QuestPilot/releases/tag/v2.0.0-beta.3) · [用户反馈](https://github.com/Congmoow/QuestPilot/issues/17)

### [FlowForge](https://github.com/Congmoow/FlowForge)

**跨平台节点式 AI 工作流编辑器** · `v0.1.0`

以 Avalonia 自绘画布、类型化端口与流式 DAG 运行时，将可视化编辑和可观察的节点执行结合起来。

<a href="https://github.com/Congmoow/FlowForge"><img src="https://raw.githubusercontent.com/Congmoow/FlowForge/main/docs/assets/flowforge-screenshot.png" alt="FlowForge 真实 Windows Release 压力画布与性能 HUD" width="100%" /></a>

`C#` · `.NET 8` · `Avalonia 11` · `ReactiveUI`

| 59.93 FPS | ~1.03 s | 3.07 ms |
| :--- | :--- | :--- |
| 1,000 节点实窗平均帧率 | 冷启动至窗口 Opened | 100 节点工作流加载中位数 |

- 自绘画布、视口剔除与 retained draw operations；Kahn DAG 调度、每边 Channel 和协作式取消。
- 可卸载插件隔离、系统密钥服务与版本化工作流格式。

以上为 Windows Release 特定场景实测，环境与原始数据见仓库报告。

[源码](https://github.com/Congmoow/FlowForge) · [下载](https://github.com/Congmoow/FlowForge/releases) · [视频演示](https://github.com/Congmoow/FlowForge/blob/main/docs/assets/flowforge-demo.mp4) · [性能证据](https://github.com/Congmoow/FlowForge/blob/main/docs/perf/fps-vs-node-count.html)

---

## 03 / 更多项目

| 项目 | 核心能力 |
| :--- | :--- |
| **[RepoMapper](https://github.com/Congmoow/RepoMapper)** | 本地 MCP 服务与 CLI，为 AI 编程助手提供增量更新的代码依赖图、符号搜索与变更影响分析。 `TypeScript` · `Node.js` · `MCP` |
| **[UniMart](https://github.com/Congmoow/UniMart)** | 契约驱动的校园交易系统，从 Node/Prisma 演进至 Go 服务与 Rust 图像处理，整合实时消息、搜索与可观测性。 `Go` · `Rust` · `React` · `PostgreSQL` |

---

## 04 / 工程能力

| 方向 | 技术体系 |
| :--- | :--- |
| 桌面与系统 | Rust · C# / .NET · Tauri · Avalonia |
| 前端与交互 | TypeScript · React · Next.js |
| 服务与数据 | Go · PostgreSQL · SQLite · Redis · Docker |
| 工程质量 | OpenAPI / JSON Schema · GitHub Actions · xUnit / Vitest · ADR |

以 **契约驱动、可验证性能、可持续架构演进与本地数据安全** 为工程实践主线，重视可复现的测试与真实的交付证据。
