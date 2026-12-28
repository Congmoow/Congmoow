<div align="right"><a href="./README.md">简体中文</a> · <strong>English</strong></div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Congmoow/Congmoow/raw/b0243a5546ad0b577930df8212dee21aa800e8c6/assets/signature-card-dark.svg" />
  <img src="https://github.com/Congmoow/Congmoow/raw/b0243a5546ad0b577930df8212dee21aa800e8c6/assets/signature-card-light.svg" width="100%" alt="Congmoow · Wang Zhongwu · Desktop and systems engineering · congmoow@gmail.com · Open to internships" />
</picture>

## Profile

Hi, I'm Wang Zhongwu, a Software Engineering undergraduate at Zhejiang University of Water Resources and Electric Power, Class of 2027.

I enjoy building local-first software meant to last, exploring the connection between desktop interaction, native runtimes and trustworthy data. I care about measurable performance, data safety and architecture that can evolve over time.

- **Now building:** MedProvenance, verifiable versioning and provenance for medical imaging datasets.
- **Focus:** cross-platform desktop applications, systems engineering and AI developer tooling.
- **Open to:** Rust / C# / cross-platform desktop development internships.

[Email: congmoow@gmail.com](mailto:congmoow@gmail.com) · [Compose in Gmail](https://mail.google.com/mail/?view=cm&fs=1&to=congmoow%40gmail.com)

---

## Now Building

### [MedProvenance](https://github.com/Congmoow/MedProvenance) · `ACTIVE DEVELOPMENT`

A verifiable medical imaging dataset versioning platform designed to trace the exact data used in each research experiment, its changes and integrity proofs.

`C# / .NET 10` · `Avalonia 11` · `Rust` · `Next.js` · `PostgreSQL` · `Besu`

Contracts, protocol reference implementations and infrastructure validation baselines are ready; the business system remains in preparation.

<details open>
<summary>Architecture diagram and validation evidence</summary>

<a href="https://github.com/Congmoow/MedProvenance"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/medprovenance-dark.svg" /><img src="./assets/medprovenance-light.svg" width="100%" alt="MedProvenance target version lifecycle / 目标版本生命周期" /></picture></a>

Target design, not a deployed interface. Protocol and infrastructure baseline (2026-12-26): approximately 40 MB → 25 KB for the top-level manifest (100K prostatex scenario, not total storage); 42 PostgreSQL tables; 12/12 Rust hash-engine and 15/15 contract tests passed.

[Architecture](https://github.com/Congmoow/MedProvenance/blob/main/docs/09-target-architecture-and-transition-plan.md) · [Contracts](https://github.com/Congmoow/MedProvenance/blob/main/docs/contracts/README.md) · [Database validation](https://github.com/Congmoow/MedProvenance/blob/main/docs/reviews/2026-12-26-greenfield-native-pg.json) · [Protocol validation](https://github.com/Congmoow/MedProvenance/blob/main/docs/reviews/2026-12-26-d091-protocol-hashes.json)

</details>

---

## Selected Work

| Project | Highlights |
| :--- | :--- |
| [**QuestPilot**](https://github.com/Congmoow/QuestPilot) · v2 Beta | Local-first AI study workbench evolved from Electron to Tauri 2 + Rust, with offline document parsing, streaming AI and FSRS. [Releases](https://github.com/Congmoow/QuestPilot/releases) |
| [**FlowForge**](https://github.com/Congmoow/FlowForge) | Cross-platform node-based AI workflow editor, with a custom Avalonia canvas and streaming DAG runtime; v0.1.0 Windows Release averaged 59.93 FPS in a 1,000-node real-window test. [Releases](https://github.com/Congmoow/FlowForge/releases) · [Performance evidence](https://github.com/Congmoow/FlowForge/blob/main/docs/perf/fps-vs-node-count.html) |
| [**RepoMapper**](https://github.com/Congmoow/RepoMapper) | Local MCP server and CLI for AI coding agents, featuring incremental code dependency graphs, symbol search and change-impact analysis. |
| [**UniMart**](https://github.com/Congmoow/UniMart) | Contract-first campus marketplace with Go services, Rust image processing, realtime messaging and search. |

<details open>
<summary>Actual application screenshots</summary>

**QuestPilot** · Learning analytics dashboard

<a href="https://github.com/Congmoow/QuestPilot"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Congmoow/QuestPilot/main/docs/images/dashboard-dark.png" /><img src="https://raw.githubusercontent.com/Congmoow/QuestPilot/main/docs/images/dashboard-light.png" alt="Actual QuestPilot application" width="100%" /></picture></a>

**FlowForge** · Windows stress-tested canvas

<a href="https://github.com/Congmoow/FlowForge"><img src="https://raw.githubusercontent.com/Congmoow/FlowForge/main/docs/assets/flowforge-screenshot.png" alt="Actual FlowForge application" width="100%" /></a>

</details>

---

## Tech stack

<table>
<tr><td><strong>Desktop &amp; systems</strong><br/>Rust · C# / .NET · Tauri · Avalonia</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=rust,cs,dotnet,tauri&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=rust,cs,dotnet,tauri&amp;theme=light" alt="Rust, C#, .NET, Tauri" /></picture></td></tr>
<tr><td><strong>Frontend &amp; interaction</strong><br/>TypeScript · React · Next.js · Vite</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts,react,nextjs,vite&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=ts,react,nextjs,vite&amp;theme=light" alt="TypeScript, React, Next.js, Vite" /></picture></td></tr>
<tr><td><strong>Services &amp; storage</strong><br/>Go · Node.js · PostgreSQL · SQLite · Redis</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=go,nodejs,postgres,sqlite,redis&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=go,nodejs,postgres,sqlite,redis&amp;theme=light" alt="Go, Node.js, PostgreSQL, SQLite, Redis" /></picture></td></tr>
<tr><td><strong>Engineering &amp; tooling</strong><br/>Git · GitHub Actions · Docker · Vitest</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=git,githubactions,docker,vitest&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=git,githubactions,docker,vitest&amp;theme=light" alt="Git, GitHub Actions, Docker, Vitest" /></picture></td></tr>
</table>

---

## GitHub highlights

<div align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=Congmoow&amp;show_icons=true&amp;rank_icon=github&amp;include_all_commits=true&amp;theme=github_dark&amp;hide_border=true" /><img src="https://github-stats-extended.vercel.app/api?username=Congmoow&amp;show_icons=true&amp;rank_icon=github&amp;include_all_commits=true&amp;theme=default&amp;hide_border=true" alt="GitHub activity statistics" width="48%" /></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=Congmoow&amp;layout=compact&amp;langs_count=6&amp;theme=github_dark&amp;hide_border=true" /><img src="https://github-stats-extended.vercel.app/api/top-langs/?username=Congmoow&amp;layout=compact&amp;langs_count=6&amp;theme=default&amp;hide_border=true" alt="Languages across public repositories" width="48%" /></picture>
</div>
<div align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=Congmoow&amp;theme=github-dark-blue&amp;hide_border=true" /><img src="https://streak-stats.demolab.com?user=Congmoow&amp;theme=default&amp;hide_border=true" alt="GitHub contribution streak" width="64%" /></picture>
</div>

<sub>Language distribution reflects public repositories, not proficiency.</sub>

---

<div align="center"><sub>CONGMOOW · BUILD FOR CLARITY / ENGINEER FOR TRUST</sub></div>
