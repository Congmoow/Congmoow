<div align="right"><a href="./README.md">简体中文</a> · <strong>English</strong></div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/monogram-card-fieldnotes-dark.svg" />
  <img src="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/monogram-card-fieldnotes-light.svg" width="100%" alt="Congmoow · Engineering Field Notes · handwritten signature and champagne-gold C" />
</picture>

**I'm Wang Zhongwu (Congmoow).** I build cross-platform desktop apps in Rust and C# and I'm **looking for a desktop software internship**.

Software Engineering, Class of 2027 · Zhejiang University of Water Resources and Electric Power<br>
[congmoow@gmail.com](mailto:congmoow@gmail.com) · [GitHub stats](#github-stats-and-languages)

## Two Desktop Windows

**[QuestPilot](https://github.com/Congmoow/QuestPilot) · Local-first study app**　Rust / Tauri / React<br>
Import questions from Word and PDF files and schedule reviews based on practice history. Available for **Windows x64 and Apple silicon Macs**.<br>
[Latest release](https://github.com/Congmoow/QuestPilot/releases/latest) · [How does a failed upgrade recover the old database?](https://github.com/Congmoow/QuestPilot/blob/cbbfb05cf09335f7100372bba0a6e0e3e22e7cde/crates/qp-store/tests/integration/upgrade_recovery.rs#L68-L112)

**[FlowForge](https://github.com/Congmoow/FlowForge) · Visual workflow editor with a custom canvas**　C# / .NET / Avalonia<br>
Drag nodes, connect ports, diagnose missing inputs and undo changes. In a 30-second pan across **1,000 nodes** on a local Windows preview build, the background layer averaged **64.38 FPS** and peak working set was **216.7 MB**.<br>
[30-second demo](https://github.com/Congmoow/FlowForge/blob/main/docs/assets/flowforge-demo.gif) · [Benchmarks](https://github.com/Congmoow/FlowForge/blob/main/docs/perf/desktop-preview.md) · [What happens if I edit while saving?](https://github.com/Congmoow/FlowForge/blob/5246f4f37896a809cc891486ca5a3c335df3a931/tests/FlowForge.App.Tests/Workflow/DocumentSessionTests.cs#L58-L84)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/fieldnotes-desktop-dark.jpg">
  <img src="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/fieldnotes-desktop-light.jpg" width="100%" alt="QuestPilot review schedule and study history on the left, FlowForge order processing workflow on the right">
</picture>

## GitHub Stats and Languages

<div align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=Congmoow&amp;show_icons=true&amp;hide_rank=true&amp;include_all_commits=true&amp;line_height=37&amp;hide=issues%2Ccontribs&amp;show=prs_merged%2Ccontributions&amp;card_width=345&amp;custom_title=GitHub%20Stats&amp;theme=github_dark&amp;title_color=DBB983&amp;icon_color=C99E68&amp;text_color=E3DCD3&amp;hide_border=true&amp;bg_color=00000000&amp;disable_animations=true" /><img src="https://github-stats-extended.vercel.app/api?username=Congmoow&amp;show_icons=true&amp;hide_rank=true&amp;include_all_commits=true&amp;line_height=37&amp;hide=issues%2Ccontribs&amp;show=prs_merged%2Ccontributions&amp;card_width=345&amp;custom_title=GitHub%20Stats&amp;theme=default&amp;title_color=835922&amp;icon_color=966B32&amp;text_color=3D3933&amp;hide_border=true&amp;bg_color=00000000&amp;disable_animations=true" alt="GitHub activity, including stars, contributions, commits and merged pull requests" width="406" /></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=Congmoow&amp;layout=compact&amp;langs_count=20&amp;card_width=326&amp;custom_title=Language%20Breakdown&amp;theme=github_dark&amp;title_color=DBB983&amp;icon_color=C99E68&amp;text_color=E3DCD3&amp;hide_border=true&amp;bg_color=00000000&amp;disable_animations=true" /><img src="https://github-stats-extended.vercel.app/api/top-langs/?username=Congmoow&amp;layout=compact&amp;langs_count=20&amp;card_width=326&amp;custom_title=Language%20Breakdown&amp;theme=default&amp;title_color=835922&amp;icon_color=966B32&amp;text_color=3D3933&amp;hide_border=true&amp;bg_color=00000000&amp;disable_animations=true" alt="Public repository language breakdown, including TypeScript, Rust, C#, Go and JavaScript" width="386" /></picture>
</div>

<sub>28 Dec 2026 · 14 languages and file types across five public code repositories. TypeScript, Rust and C# account for about 83% of code bytes.</sub>

## Engineering Notes

**[MedProvenance](https://github.com/Congmoow/MedProvenance) · Medical imaging dataset provenance**　Capstone project, protocol validation<br>
Which images and annotations did an experiment use? I split the manifest by case. On a 100,000-entry PROSTATEx sample, the **top-level manifest shrank from about 40 MB to 25 KB**. The image files were unchanged. Image import and review are planned.<br>
[Sharding design](https://github.com/Congmoow/MedProvenance/blob/95d5f732f49cd7dc75838a6996693a974861c1fe/docs/05-decision-log.md#L322-L330) · [42 tables, 12 Rust tests and 15 contract tests](https://github.com/Congmoow/MedProvenance/blob/main/docs/reviews/README.md)

**[RepoWeft](https://github.com/Congmoow/RepoWeft) · Local code navigation for coding agents**<br>
Which modules depend on a file? I built a persistent index to trace dependencies. **102 tests passed**, and CLI and MCP queries matched in **six trials** across two repositories. [Validation report](https://github.com/Congmoow/RepoWeft/blob/main/docs/skill-first-validation.md)

**[UniMart](https://github.com/Congmoow/UniMart) · Campus marketplace**<br>
What if eight buyers try to buy the same item? A concurrent k6 test recorded **one successful order, seven conflicts and zero oversells**. [Concurrency test](https://github.com/Congmoow/UniMart#-benchmarks--verification)

## Tech Stack

<table>
<tr><td><strong>Desktop and systems</strong><br/>Rust · Tauri · Tokio · C# · .NET · Avalonia · ReactiveUI</td><td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=rust%2Ccs%2Cdotnet%2Ctauri&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=rust,cs,dotnet,tauri&amp;theme=light" alt="Rust, C#, .NET, Tauri" width="154" /></picture></td></tr>
<tr><td><strong>UI and visualization</strong><br/>TypeScript · React · Next.js · Vite · ECharts</td><td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts%2Creact%2Cnextjs%2Cvite&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=ts,react,nextjs,vite&amp;theme=light" alt="TypeScript, React, Next.js, Vite" width="154" /></picture></td></tr>
<tr><td><strong>Services and data</strong><br/>Go · Node.js · WebSocket · PostgreSQL · SQLite · SQLx · Redis</td><td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=go%2Cnodejs%2Cpostgres%2Csqlite%2Credis&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=go,nodejs,postgres,sqlite,redis&amp;theme=light" alt="Go, Node.js, PostgreSQL, SQLite, Redis" width="194" /></picture></td></tr>
<tr><td><strong>Testing and delivery</strong><br/>Git · GitHub Actions · Docker Compose · xUnit · Vitest · Playwright · k6</td><td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=git%2Cgithubactions%2Cdocker%2Cvitest&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=git,githubactions,docker,vitest&amp;theme=light" alt="Git, GitHub Actions, Docker, Vitest" width="154" /></picture></td></tr>
<tr><td><strong>Developer tools and protocols</strong><br/>MCP · Zod · Python · Solidity · Foundry</td><td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py%2Csolidity&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=py,solidity&amp;theme=light" alt="Python, Solidity" width="74" /></picture></td></tr>
</table>

---

[Email me](mailto:congmoow@gmail.com) · [Compose in Gmail](https://mail.google.com/mail/?view=cm&fs=1&to=congmoow%40gmail.com)

<sub>BUILD FOR CLARITY / ENGINEER FOR TRUST</sub>
