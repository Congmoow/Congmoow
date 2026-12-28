<div align="right"><strong>简体中文</strong> · <a href="./README.en.md">English</a></div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Congmoow/Congmoow/raw/b0243a5546ad0b577930df8212dee21aa800e8c6/assets/signature-card-dark.svg" />
  <img src="https://github.com/Congmoow/Congmoow/raw/b0243a5546ad0b577930df8212dee21aa800e8c6/assets/signature-card-light.svg" width="100%" alt="Congmoow · Wang Zhongwu · Desktop and systems engineering · congmoow@gmail.com · Open to internships" />
</picture>

## 关于我 · Profile

你好，我是王忠武，浙江水利水电学院 2027 届软件工程本科生。

我喜欢构建能够长期使用的本地优先软件，探索桌面交互、原生运行时与可信数据之间的连接。比起堆叠功能，我更关注软件的运行性能、数据安全，以及架构能否经得起持续迭代。

- **目前在做：** MedProvenance，医学影像数据集的可信版本管理与溯源。
- **主要方向：** 跨平台桌面应用、系统工程、AI 开发工具。
- **正在寻找：** Rust / C# / 跨平台客户端开发实习。

[联系我：congmoow@gmail.com](mailto:congmoow@gmail.com) · [Gmail 网页写信](https://mail.google.com/mail/?view=cm&fs=1&to=congmoow%40gmail.com)

---

## 当前主力 · Now Building

### [MedProvenance](https://github.com/Congmoow/MedProvenance) · `ACTIVE DEVELOPMENT`

面向医学影像科研团队的可信数据版本管理平台，目标是让每一次实验所依赖的数据版本、变更与完整性证明都可追溯、可核验。

`C# / .NET 10` · `Avalonia 11` · `Rust` · `Next.js` · `PostgreSQL` · `Besu`

目前已完成契约、协议参考实现与基础设施验证基线；业务系统仍在开发准备阶段。

<details open>
<summary>架构示意与阶段性验证</summary>

<a href="https://github.com/Congmoow/MedProvenance"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/medprovenance-dark.svg" /><img src="./assets/medprovenance-light.svg" width="100%" alt="MedProvenance target version lifecycle / 目标版本生命周期" /></picture></a>

图为目标设计，并非已上线界面。2026-12-26 协议与基础设施基线：100K prostatex 场景顶层清单约 40 MB → 25 KB（非总存储量）；原生 PostgreSQL 42 张表；Rust 哈希引擎 12/12、合约 15/15 测试通过。

[架构](https://github.com/Congmoow/MedProvenance/blob/main/docs/09-target-architecture-and-transition-plan.md) · [契约](https://github.com/Congmoow/MedProvenance/blob/main/docs/contracts/README.md) · [数据库验证](https://github.com/Congmoow/MedProvenance/blob/main/docs/reviews/2026-12-26-greenfield-native-pg.json) · [协议验证](https://github.com/Congmoow/MedProvenance/blob/main/docs/reviews/2026-12-26-d091-protocol-hashes.json)

</details>

---

## 精选作品 · Selected Work

| 项目 | 方向与亮点 |
| :--- | :--- |
| [**QuestPilot**](https://github.com/Congmoow/QuestPilot) · v2 Beta | 本地优先 AI 学习工作台，从 Electron 迁移至 Tauri 2 + Rust，支持离线文档解析、流式 AI 与 FSRS。 [Releases](https://github.com/Congmoow/QuestPilot/releases) |
| [**FlowForge**](https://github.com/Congmoow/FlowForge) | 跨平台节点式 AI 工作流编辑器，Avalonia 自绘画布与流式 DAG 运行时；v0.1.0 Windows Release 1,000 节点实窗平均 59.93 FPS。 [Releases](https://github.com/Congmoow/FlowForge/releases) · [性能证据](https://github.com/Congmoow/FlowForge/blob/main/docs/perf/fps-vs-node-count.html) |
| [**RepoMapper**](https://github.com/Congmoow/RepoMapper) | 本地 MCP 服务与 CLI，为 AI 编程助手提供增量代码依赖图、符号检索与变更影响分析。 |
| [**UniMart**](https://github.com/Congmoow/UniMart) | 契约驱动的校园交易系统，Go 服务、Rust 图像处理、实时消息与搜索。 |

<details open>
<summary>实际应用截图</summary>

**QuestPilot** · 学习分析看板

<a href="https://github.com/Congmoow/QuestPilot"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Congmoow/QuestPilot/main/docs/images/dashboard-dark.png" /><img src="https://raw.githubusercontent.com/Congmoow/QuestPilot/main/docs/images/dashboard-light.png" alt="QuestPilot 实际应用界面" width="100%" /></picture></a>

**FlowForge** · Windows 性能压测画布

<a href="https://github.com/Congmoow/FlowForge"><img src="https://raw.githubusercontent.com/Congmoow/FlowForge/main/docs/assets/flowforge-screenshot.png" alt="FlowForge 实际应用界面" width="100%" /></a>

</details>

---

## 技术栈 · Tech Stack

<table>
<tr><td><strong>桌面与系统</strong><br/>Rust · C# / .NET · Tauri · Avalonia</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=rust,cs,dotnet,tauri&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=rust,cs,dotnet,tauri&amp;theme=light" alt="Rust, C#, .NET, Tauri" /></picture></td></tr>
<tr><td><strong>前端与交互</strong><br/>TypeScript · React · Next.js · Vite</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts,react,nextjs,vite&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=ts,react,nextjs,vite&amp;theme=light" alt="TypeScript, React, Next.js, Vite" /></picture></td></tr>
<tr><td><strong>后端与数据</strong><br/>Go · Node.js · PostgreSQL · SQLite · Redis</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=go,nodejs,postgres,sqlite,redis&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=go,nodejs,postgres,sqlite,redis&amp;theme=light" alt="Go, Node.js, PostgreSQL, SQLite, Redis" /></picture></td></tr>
<tr><td><strong>工程与工具链</strong><br/>Git · GitHub Actions · Docker · Vitest</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=git,githubactions,docker,vitest&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=git,githubactions,docker,vitest&amp;theme=light" alt="Git, GitHub Actions, Docker, Vitest" /></picture></td></tr>
</table>

---

## GitHub 动态 · Highlights

<div align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=Congmoow&amp;show_icons=true&amp;rank_icon=github&amp;include_all_commits=true&amp;theme=github_dark&amp;hide_border=true" /><img src="https://github-stats-extended.vercel.app/api?username=Congmoow&amp;show_icons=true&amp;rank_icon=github&amp;include_all_commits=true&amp;theme=default&amp;hide_border=true" alt="GitHub activity statistics" width="48%" /></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=Congmoow&amp;layout=compact&amp;langs_count=6&amp;theme=github_dark&amp;hide_border=true" /><img src="https://github-stats-extended.vercel.app/api/top-langs/?username=Congmoow&amp;layout=compact&amp;langs_count=6&amp;theme=default&amp;hide_border=true" alt="Languages across public repositories" width="48%" /></picture>
</div>
<div align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=Congmoow&amp;theme=github-dark-blue&amp;hide_border=true" /><img src="https://streak-stats.demolab.com?user=Congmoow&amp;theme=default&amp;hide_border=true" alt="GitHub contribution streak" width="64%" /></picture>
</div>

<sub>语言占比分布来自公开仓库，不代表熟练程度。</sub>

---

<div align="center"><sub>CONGMOOW · BUILD FOR CLARITY / ENGINEER FOR TRUST</sub></div>
