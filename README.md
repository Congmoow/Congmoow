<div align="right"><strong>简体中文</strong> · <a href="./README.en.md">English</a></div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/monogram-card-fieldnotes-dark.svg" />
  <img src="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/monogram-card-fieldnotes-light.svg" width="100%" alt="Congmoow · Engineering Field Notes · 手写签名与香槟金 C" />
</picture>

**我是王忠武（Congmoow）。** 我喜欢把软件里说不清楚的事，做成能被验证的记录。

浙江水利水电学院 · 软件工程 2027 届本科生 · Rust / C#/.NET · 跨平台桌面与系统工程 · **寻找客户端开发实习**

---

## 最近在做 · [MedProvenance](https://github.com/Congmoow/MedProvenance)

**上个月那次研究实验，用的究竟是哪一版影像和标注？**

我在探索医学影像科研数据的可信版本管理，让每次实验所依赖的具体数据、变更与完整性证明都能够追溯。目前处于 Stage 0 / D-091：协议、契约参考实现与基础设施基线已验证，影像导入及审阅等业务功能尚未实现。

### 约 40 MB → 约 25 KB

10 万条目 prostatex 样例的**顶层版本清单**，不是整个数据集的压缩率。

[决策记录 ↗](https://github.com/Congmoow/MedProvenance/blob/main/docs/05-decision-log.md) · [D-091 协议验证 ↗](https://github.com/Congmoow/MedProvenance/blob/4e5b8a8508a24bac6800f0d582ffed316d88257a/docs/04-research-design-and-open-questions.md#L810-L813) · [设计中的工作流 ↗](./assets/medprovenance-light.svg)

阶段性验证（2026-12-26）：[原生 PostgreSQL 42 张表](https://github.com/Congmoow/MedProvenance/blob/main/docs/reviews/2026-12-26-greenfield-native-pg.json)；Rust 哈希引擎 12/12、Foundry 合约 15/15 测试通过。

`C# / .NET 10` · `Avalonia 11` · `Rust` · `Next.js` · `PostgreSQL` · `Besu`

---

## 两扇桌面窗口 · Desktop Work

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/fieldnotes-desktop-dark.jpg" />
  <img src="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/fieldnotes-desktop-light.jpg" width="100%" alt="两幅真实应用截图近景：左为 QuestPilot 的学习分析看板，右为 FlowForge 的节点工作流画布" />
</picture>

**[QuestPilot](https://github.com/Congmoow/QuestPilot)** · 为什么把桌面端从 Electron 迁到 Tauri + Rust？<br/>
本地优先 AI 学习工作台，支持离线文档解析、流式 AI 与 FSRS 复习。<br/>
[Windows x64 v2.0.0-beta.4 预览版 ↗](https://github.com/Congmoow/QuestPilot/releases/tag/v2.0.0-beta.4) · [完整界面 ↗](https://raw.githubusercontent.com/Congmoow/QuestPilot/main/docs/images/dashboard-light.png)

**[FlowForge](https://github.com/Congmoow/FlowForge)** · 一千个节点同时出现在画布上，交互还能流畅吗？<br/>
Avalonia 自绘节点工作流画布；Windows 千节点实窗测试，历史 Release 构建（`7764672`）平均 59.93 FPS，本地 v0.2.0-preview（.NET 11 / Avalonia 12）实测平均 64.38 FPS。<br/>
[历史构建证据 ↗](https://github.com/Congmoow/FlowForge/blob/main/docs/perf/fps-vs-node-count.html) · [预览版实测 ↗](https://github.com/Congmoow/FlowForge/blob/main/docs/perf/desktop-preview.md) · [完整界面 ↗](https://raw.githubusercontent.com/Congmoow/FlowForge/main/docs/assets/flowforge-screenshot.png)

---

## 两条工具手记 · Engineering Notes

**[RepoWeft](https://github.com/Congmoow/RepoWeft)** · 修改文件前，先知道它会影响谁。<br/>
面向 AI 编程助手的本地代码导航 Skill + CLI + 持久化索引，MCP 可选。102 项测试通过；两套真实仓库的 6 轮 CLI/MCP 查询结果一致。 [Skill ↗](https://github.com/Congmoow/RepoWeft/blob/main/skills/repo-weft/SKILL.md) · [验证报告 ↗](https://github.com/Congmoow/RepoWeft/blob/main/docs/skill-first-validation.md)

**[UniMart](https://github.com/Congmoow/UniMart)** · 八个用户同时抢单，怎样验证不会超卖？<br/>
契约驱动的校园交易系统，使用 Go 服务和 Rust 图像处理。k6 的 8 VU 并发测试中，1 次成功、7 次冲突、0 超卖。 [验证报告 ↗](https://github.com/Congmoow/UniMart#-benchmarks--verification)

---

## 技术栈 · Tech Stack

<table>
<tr><td><strong>核心方向</strong><br/>Rust · C#/.NET · Tauri · Avalonia</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=rust,cs,dotnet,tauri&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=rust,cs,dotnet,tauri&amp;theme=light" alt="Rust, C#, .NET, Tauri" /></picture></td></tr>
<tr><td><strong>前端与交互</strong><br/>TypeScript · React · Next.js · Vite</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts,react,nextjs,vite&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=ts,react,nextjs,vite&amp;theme=light" alt="TypeScript, React, Next.js, Vite" /></picture></td></tr>
<tr><td><strong>服务与数据</strong><br/>Go · Node.js · PostgreSQL · SQLite · Redis</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=go,nodejs,postgres,sqlite,redis&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=go,nodejs,postgres,sqlite,redis&amp;theme=light" alt="Go, Node.js, PostgreSQL, SQLite, Redis" /></picture></td></tr>
<tr><td><strong>工程工具</strong><br/>Git · GitHub Actions · Docker · Vitest</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=git,githubactions,docker,vitest&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=git,githubactions,docker,vitest&amp;theme=light" alt="Git, GitHub Actions, Docker, Vitest" /></picture></td></tr>
</table>

---

## 语言构成 · Language Breakdown

<div align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=Congmoow&amp;layout=compact&amp;langs_count=6&amp;theme=github_dark&amp;hide_border=true" /><img src="https://github-stats-extended.vercel.app/api/top-langs/?username=Congmoow&amp;layout=compact&amp;langs_count=6&amp;theme=default&amp;hide_border=true" alt="Languages across public repositories" width="400" /></picture>
</div>

<sub>语言占比分布来自公开仓库，不代表熟练程度。</sub>

---

[联系我：congmoow@gmail.com](mailto:congmoow@gmail.com) · [Gmail 网页写信](https://mail.google.com/mail/?view=cm&fs=1&to=congmoow%40gmail.com)

<sub>BUILD FOR CLARITY / ENGINEER FOR TRUST</sub>
