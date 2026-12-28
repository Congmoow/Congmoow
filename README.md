<div align="right"><strong>简体中文</strong> · <a href="./README.en.md">English</a></div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/monogram-card-fieldnotes-dark.svg" />
  <img src="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/monogram-card-fieldnotes-light.svg" width="100%" alt="Congmoow · Engineering Field Notes · 手写签名与香槟金 C" />
</picture>

**我是王忠武（Congmoow）。** 我用 Rust 和 C# 开发跨平台桌面应用，正在寻找**客户端开发实习**。

浙江水利水电学院 · 软件工程 2027 届本科生 · [congmoow@gmail.com](mailto:congmoow@gmail.com) · [查看 GitHub 数据](#github-数据与语言构成)

## 两扇桌面窗口 · Desktop Work

**[QuestPilot](https://github.com/Congmoow/QuestPilot) · 本地题库**　Rust / Tauri / React<br>
从 Word 和 PDF 导入题目，按练习情况安排间隔复习。支持 **Windows x64 和 Apple 芯片 Mac**。<br>
[下载正式版](https://github.com/Congmoow/QuestPilot/releases/latest) · [升级失败时，如何恢复题库？](https://github.com/Congmoow/QuestPilot/blob/cbbfb05cf09335f7100372bba0a6e0e3e22e7cde/crates/qp-store/tests/integration/upgrade_recovery.rs#L68-L112)

**[FlowForge](https://github.com/Congmoow/FlowForge) · 自绘工作流画布**　C# / Avalonia<br>
在 Windows 本地预览版上，平移含 **1,000 个节点**的画布 30 秒，背景层平均绘制 **64.38 FPS**，峰值工作集 **216.7&nbsp;MB**。<br>
[30 秒实窗演示](https://github.com/Congmoow/FlowForge/blob/main/docs/assets/flowforge-demo.gif) · [性能实测](https://github.com/Congmoow/FlowForge/blob/main/docs/perf/desktop-preview.md) · [保存时又编辑怎么办？](https://github.com/Congmoow/FlowForge/blob/5246f4f37896a809cc891486ca5a3c335df3a931/tests/FlowForge.App.Tests/Workflow/DocumentSessionTests.cs#L58-L84)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/fieldnotes-desktop-dark.jpg">
  <img src="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/fieldnotes-desktop-light.jpg" width="100%" alt="左侧是 QuestPilot 的复习计划和学习记录，右侧是 FlowForge 中读取、遍历和输出订单的工作流">
</picture>

## GitHub 数据与语言构成

<div align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=Congmoow&amp;show_icons=true&amp;hide_rank=true&amp;include_all_commits=true&amp;line_height=37&amp;hide=issues%2Ccontribs&amp;show=prs_merged%2Ccontributions&amp;card_width=345&amp;custom_title=GitHub%20Stats&amp;theme=github_dark&amp;title_color=DBB983&amp;icon_color=C99E68&amp;text_color=E3DCD3&amp;hide_border=true&amp;bg_color=00000000&amp;disable_animations=true" /><img src="https://github-stats-extended.vercel.app/api?username=Congmoow&amp;show_icons=true&amp;hide_rank=true&amp;include_all_commits=true&amp;line_height=37&amp;hide=issues%2Ccontribs&amp;show=prs_merged%2Ccontributions&amp;card_width=345&amp;custom_title=GitHub%20Stats&amp;theme=default&amp;title_color=835922&amp;icon_color=966B32&amp;text_color=3D3933&amp;hide_border=true&amp;bg_color=00000000&amp;disable_animations=true" alt="GitHub 活动统计，含 Star、贡献、提交和合并的拉取请求" width="406" /></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=Congmoow&amp;layout=compact&amp;langs_count=20&amp;card_width=326&amp;custom_title=Language%20Breakdown&amp;theme=github_dark&amp;title_color=DBB983&amp;icon_color=C99E68&amp;text_color=E3DCD3&amp;hide_border=true&amp;bg_color=00000000&amp;disable_animations=true" /><img src="https://github-stats-extended.vercel.app/api/top-langs/?username=Congmoow&amp;layout=compact&amp;langs_count=20&amp;card_width=326&amp;custom_title=Language%20Breakdown&amp;theme=default&amp;title_color=835922&amp;icon_color=966B32&amp;text_color=3D3933&amp;hide_border=true&amp;bg_color=00000000&amp;disable_animations=true" alt="公开仓库语言占比图，覆盖 TypeScript、Rust、C#、Go、JavaScript 等语言和文件类型" width="386" /></picture>
</div>

<sub>2026-12-28 · 5 个公开代码仓库共 14 种语言及文件类型。按代码字节数统计，TypeScript、Rust 和 C# 合计约 83%。</sub>

## 工程手记 · Engineering Notes

**[MedProvenance](https://github.com/Congmoow/MedProvenance) · 医学影像数据版本追溯**　毕业设计，协议验证阶段<br>
实验用的是哪一版影像和标注？我按病例拆分版本清单。在 10 万条目的 PROSTATEx 样例中，**顶层清单从约 40 MB 降到约 25 KB**，影像文件大小不变。真实影像导入与审阅仍待实现。<br>
[分片设计](https://github.com/Congmoow/MedProvenance/blob/95d5f732f49cd7dc75838a6996693a974861c1fe/docs/05-decision-log.md#L322-L330) · [42 张表、12 项 Rust 测试和 15 项合约测试](https://github.com/Congmoow/MedProvenance/blob/main/docs/reviews/README.md)

**[RepoWeft](https://github.com/Congmoow/RepoWeft) · 编程助手的本地代码导航工具**<br>
我用本地索引追踪文件依赖。**102 项测试通过**，在两个真实仓库上进行的 **6 轮** CLI 与 MCP 查询结果一致。[验证报告](https://github.com/Congmoow/RepoWeft/blob/main/docs/skill-first-validation.md)

**[UniMart](https://github.com/Congmoow/UniMart) · 校园二手交易系统**<br>
八个人同时抢一件商品会怎样？用 k6 模拟并发下单，结果为 **1 次成功、7 次冲突、0 超卖**。[并发测试](https://github.com/Congmoow/UniMart#-benchmarks--verification)

## 技术栈 · Tech Stack

<table>
<tr><td><strong>桌面与系统</strong><br/>Rust · Tauri · Tokio · C# · .NET · Avalonia · ReactiveUI</td><td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=rust%2Ccs%2Cdotnet%2Ctauri&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=rust,cs,dotnet,tauri&amp;theme=light" alt="Rust, C#, .NET, Tauri" width="154" /></picture></td></tr>
<tr><td><strong>界面与可视化</strong><br/>TypeScript · React · Next.js · Vite · ECharts</td><td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts%2Creact%2Cnextjs%2Cvite&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=ts,react,nextjs,vite&amp;theme=light" alt="TypeScript, React, Next.js, Vite" width="154" /></picture></td></tr>
<tr><td><strong>服务与数据</strong><br/>Go · Node.js · WebSocket · PostgreSQL · SQLite · SQLx · Redis</td><td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=go%2Cnodejs%2Cpostgres%2Csqlite%2Credis&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=go,nodejs,postgres,sqlite,redis&amp;theme=light" alt="Go, Node.js, PostgreSQL, SQLite, Redis" width="194" /></picture></td></tr>
<tr><td><strong>测试与交付</strong><br/>Git · GitHub Actions · Docker Compose · xUnit · Vitest · Playwright · k6</td><td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=git%2Cgithubactions%2Cdocker%2Cvitest&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=git,githubactions,docker,vitest&amp;theme=light" alt="Git, GitHub Actions, Docker, Vitest" width="154" /></picture></td></tr>
<tr><td><strong>开发工具与协议</strong><br/>MCP · Zod · Python · Solidity · Foundry</td><td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py%2Csolidity&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=py,solidity&amp;theme=light" alt="Python, Solidity" width="74" /></picture></td></tr>
</table>

---

[联系我](mailto:congmoow@gmail.com) · [Gmail 网页写信](https://mail.google.com/mail/?view=cm&fs=1&to=congmoow%40gmail.com)

<sub>BUILD FOR CLARITY / ENGINEER FOR TRUST</sub>
