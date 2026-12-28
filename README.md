<div align="right"><strong>简体中文</strong> · <a href="./README.en.md">English</a></div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/monogram-card-compact-dark.svg" />
  <img src="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/monogram-card-compact-light.svg" width="100%" alt="Congmoow · 王忠武 · 桌面与系统工程 · 2027 届软件工程本科生 · 寻找实习" />
</picture>

## 关于我 · Profile

你好，我是王忠武，浙江水利水电学院 2027 届软件工程本科生。

我喜欢把复杂的软件问题做成可长期使用的工具：将 QuestPilot 从 Electron 迁移到 Tauri + Rust，为 FlowForge 的自绘画布做千节点实窗性能测试，也在 MedProvenance 中研究如何让医学影像数据的版本和来源可验证。

**方向：** Rust、C#/.NET、跨平台桌面与系统工程 · **寻找：** 客户端开发实习

[联系我：congmoow@gmail.com](mailto:congmoow@gmail.com) · [Gmail 网页写信](https://mail.google.com/mail/?view=cm&fs=1&to=congmoow%40gmail.com)

---

## 当前主力 · Now Building

### [MedProvenance](https://github.com/Congmoow/MedProvenance) · `ACTIVE DEVELOPMENT`

**上个月那次研究实验，究竟使用了哪一版影像与标注？**

MedProvenance 希望为医学影像科研团队提供可核验的数据版本管理，让实验所依赖的数据、变更和完整性证明能够追溯到具体版本。

`C# / .NET 10` · `Avalonia 11` · `Rust` · `Next.js` · `PostgreSQL` · `Besu`

**当前阶段：** 协议、契约参考实现与基础设施验证基线已完成（Stage 0 / D-091）；影像导入、审阅等业务功能尚待实现。

| [40 MB → 25 KB](https://github.com/Congmoow/MedProvenance/blob/main/docs/05-decision-log.md) | [42 张表](https://github.com/Congmoow/MedProvenance/blob/main/docs/reviews/2026-12-26-greenfield-native-pg.json) | [12/12 · 15/15](https://github.com/Congmoow/MedProvenance/blob/4e5b8a8508a24bac6800f0d582ffed316d88257a/docs/04-research-design-and-open-questions.md#L810-L813) |
| :---: | :---: | :---: |
| 100K 场景顶层清单 | 原生 PostgreSQL 基线 | Rust 哈希引擎 · 合约测试 |

<a href="https://github.com/Congmoow/MedProvenance"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/medprovenance-dark.svg" /><img src="./assets/medprovenance-light.svg" width="100%" alt="MedProvenance 目标版本生命周期：工作区、暂存、提交、发布与验证" /></picture></a>

<sub>2026-12-26 阶段性验证：100K prostatex 场景的顶层清单压缩并非总存储量缩减；上图为目标流程，不是已上线界面。</sub>

[架构与过渡计划](https://github.com/Congmoow/MedProvenance/blob/main/docs/09-target-architecture-and-transition-plan.md) · [接口契约](https://github.com/Congmoow/MedProvenance/blob/main/docs/contracts/README.md) · [项目仓库](https://github.com/Congmoow/MedProvenance)

---

## 精选作品 · Selected Work

### [QuestPilot](https://github.com/Congmoow/QuestPilot) · `WINDOWS BETA`

本地优先的 AI 学习工作台，将桌面运行时从 Electron 迁移至 Tauri 2 + Rust，集成离线文档解析、流式 AI 与 FSRS 复习。

**工程亮点：** 已发布 v2.0.0-beta.4 Windows x64 预览安装包与校验文件。

<a href="https://github.com/Congmoow/QuestPilot"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Congmoow/QuestPilot/main/docs/images/dashboard-dark.png" /><img src="https://raw.githubusercontent.com/Congmoow/QuestPilot/main/docs/images/dashboard-light.png" alt="QuestPilot 实际学习分析看板" width="78%" /></picture></a>

[下载预览版](https://github.com/Congmoow/QuestPilot/releases/tag/v2.0.0-beta.4) · [项目仓库](https://github.com/Congmoow/QuestPilot)

### [FlowForge](https://github.com/Congmoow/FlowForge) · `DESKTOP ENGINEERING`

跨平台节点式 AI 工作流编辑器，基于 Avalonia 自绘画布与流式 DAG 运行时。

**工程亮点：** Windows 实窗千节点压测：历史 Release 构建（`7764672`）平均 59.93 FPS；v0.2.0-preview（.NET 11 / Avalonia 12）本地实测平均 64.38 FPS。

<a href="https://github.com/Congmoow/FlowForge"><img src="https://raw.githubusercontent.com/Congmoow/FlowForge/main/docs/assets/flowforge-screenshot.png" alt="FlowForge 实际节点工作流画布" width="78%" /></a>

[发布记录](https://github.com/Congmoow/FlowForge/releases) · [历史构建性能证据](https://github.com/Congmoow/FlowForge/blob/main/docs/perf/fps-vs-node-count.html) · [预览版实测](https://github.com/Congmoow/FlowForge/blob/main/docs/perf/desktop-preview.md)

### [RepoWeft](https://github.com/Congmoow/RepoWeft) · `AGENT SKILL`

面向 AI 编程助手的本地代码导航 Skill，由 CLI 和持久化结构索引驱动，提供符号检索、依赖追踪与变更影响分析，MCP 可选。

**工程亮点：** 102 项自动化测试通过；在 QuestPilot、UniMart 上进行的 6 轮真实仓库查询中，CLI/MCP 结果一致。

[Skill 定义](https://github.com/Congmoow/RepoWeft/blob/main/skills/repo-weft/SKILL.md) · [实测报告](https://github.com/Congmoow/RepoWeft/blob/main/docs/skill-first-validation.md) · [项目仓库](https://github.com/Congmoow/RepoWeft)

### [UniMart](https://github.com/Congmoow/UniMart) · `BACKEND & DATA`

契约驱动的校园交易系统，使用 Go 服务、Rust 图像处理、实时消息与搜索。

**工程亮点：** k6 8 个并发虚拟用户抢单测试：1 次成功、7 次冲突，0 超卖。

[并发测试与验证](https://github.com/Congmoow/UniMart#-benchmarks--verification) · [项目仓库](https://github.com/Congmoow/UniMart)

---

## 技术栈 · Tech Stack

<table>
<tr><td><strong>核心方向</strong><br/>Rust · C#/.NET · Tauri · Avalonia</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=rust,cs,dotnet,tauri&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=rust,cs,dotnet,tauri&amp;theme=light" alt="Rust, C#, .NET, Tauri" /></picture></td></tr>
<tr><td><strong>前端与交互</strong><br/>TypeScript · React · Next.js · Vite</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts,react,nextjs,vite&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=ts,react,nextjs,vite&amp;theme=light" alt="TypeScript, React, Next.js, Vite" /></picture></td></tr>
<tr><td><strong>服务与数据</strong><br/>Go · Node.js · PostgreSQL · SQLite · Redis</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=go,nodejs,postgres,sqlite,redis&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=go,nodejs,postgres,sqlite,redis&amp;theme=light" alt="Go, Node.js, PostgreSQL, SQLite, Redis" /></picture></td></tr>
<tr><td><strong>工程工具</strong><br/>Git · GitHub Actions · Docker · Vitest</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=git,githubactions,docker,vitest&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=git,githubactions,docker,vitest&amp;theme=light" alt="Git, GitHub Actions, Docker, Vitest" /></picture></td></tr>
</table>

---

## GitHub 动态 · Highlights

<div align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=Congmoow&amp;show_icons=true&amp;rank_icon=github&amp;include_all_commits=true&amp;theme=github_dark&amp;hide_border=true" /><img src="https://github-stats-extended.vercel.app/api?username=Congmoow&amp;show_icons=true&amp;rank_icon=github&amp;include_all_commits=true&amp;theme=default&amp;hide_border=true" alt="GitHub activity statistics" width="48%" /></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=Congmoow&amp;layout=compact&amp;langs_count=6&amp;theme=github_dark&amp;hide_border=true" /><img src="https://github-stats-extended.vercel.app/api/top-langs/?username=Congmoow&amp;layout=compact&amp;langs_count=6&amp;theme=default&amp;hide_border=true" alt="Languages across public repositories" width="48%" /></picture>
</div>

<sub>语言占比分布来自公开仓库，不代表熟练程度。</sub>

---

<div align="center"><sub>CONGMOOW · BUILD FOR CLARITY / ENGINEER FOR TRUST</sub></div>
