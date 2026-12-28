<div align="right"><a href="./README.md">简体中文</a> · <strong>English</strong></div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/monogram-card-compact-dark.svg" />
  <img src="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/monogram-card-compact-light.svg" width="100%" alt="Congmoow · Wang Zhongwu · Desktop and systems engineering · Software Engineering Class of 2027 · Open to internships" />
</picture>

## Profile

Hi, I'm Wang Zhongwu, a Software Engineering undergraduate at Zhejiang University of Water Resources and Electric Power, Class of 2027.

I enjoy turning complex software problems into tools built to last: migrating QuestPilot from Electron to Tauri + Rust, performance-testing FlowForge's custom canvas with 1,000 nodes, and exploring verifiable data versioning and provenance in MedProvenance.

**Focus:** Rust, C#/.NET, cross-platform desktop and systems engineering · **Open to:** client development internships

[Email: congmoow@gmail.com](mailto:congmoow@gmail.com) · [Compose in Gmail](https://mail.google.com/mail/?view=cm&fs=1&to=congmoow%40gmail.com)

---

## Now Building

### [MedProvenance](https://github.com/Congmoow/MedProvenance) · `ACTIVE DEVELOPMENT`

**Which exact version of the medical images and annotations did last month's experiment use?**

MedProvenance is a proposed verifiable dataset versioning platform for medical imaging research, designed to trace data, changes, and integrity proofs back to a specific version.

`C# / .NET 10` · `Avalonia 11` · `Rust` · `Next.js` · `PostgreSQL` · `Besu`

**Current stage:** protocol and contract reference implementations and infrastructure validation baselines are complete (Stage 0 / D-091); image import, review, and other application workflows are not yet implemented.

| [40 MB → 25 KB](https://github.com/Congmoow/MedProvenance/blob/main/docs/05-decision-log.md) | [42 tables](https://github.com/Congmoow/MedProvenance/blob/main/docs/reviews/2026-12-26-greenfield-native-pg.json) | [12/12 · 15/15](https://github.com/Congmoow/MedProvenance/blob/4e5b8a8508a24bac6800f0d582ffed316d88257a/docs/04-research-design-and-open-questions.md#L810-L813) |
| :---: | :---: | :---: |
| Top-level manifest, 100K scenario | Native PostgreSQL baseline | Rust hash engine · contract tests |

<a href="https://github.com/Congmoow/MedProvenance"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/medprovenance-dark.svg" /><img src="./assets/medprovenance-light.svg" width="100%" alt="MedProvenance target version lifecycle: workspace, staging, commit, release and verification" /></picture></a>

<sub>Validation baseline: December 26, 2026. The manifest reduction for the 100K prostatex scenario is not a reduction in total storage. The diagram illustrates the target workflow, not a deployed interface.</sub>

[Architecture and transition plan](https://github.com/Congmoow/MedProvenance/blob/main/docs/09-target-architecture-and-transition-plan.md) · [API contracts](https://github.com/Congmoow/MedProvenance/blob/main/docs/contracts/README.md) · [Repository](https://github.com/Congmoow/MedProvenance)

---

## Selected Work

### [QuestPilot](https://github.com/Congmoow/QuestPilot) · `WINDOWS BETA`

A local-first AI study workbench migrated from Electron to Tauri 2 + Rust, with offline document parsing, streaming AI, and FSRS review.

**Engineering highlight:** v2.0.0-beta.4 Windows x64 preview installer and checksums available.

<a href="https://github.com/Congmoow/QuestPilot"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Congmoow/QuestPilot/main/docs/images/dashboard-dark.png" /><img src="https://raw.githubusercontent.com/Congmoow/QuestPilot/main/docs/images/dashboard-light.png" alt="QuestPilot actual learning analytics dashboard" width="78%" /></picture></a>

[Download preview](https://github.com/Congmoow/QuestPilot/releases/tag/v2.0.0-beta.4) · [Repository](https://github.com/Congmoow/QuestPilot)

### [FlowForge](https://github.com/Congmoow/FlowForge) · `DESKTOP ENGINEERING`

A cross-platform node-based AI workflow editor powered by a custom Avalonia canvas and streaming DAG runtime.

**Engineering highlight:** 1,000-node real-window tests on Windows averaged 59.93 FPS in a historical Release build (`7764672`) and 64.38 FPS in a local v0.2.0 preview (.NET 11 / Avalonia 12).

<a href="https://github.com/Congmoow/FlowForge"><img src="https://raw.githubusercontent.com/Congmoow/FlowForge/main/docs/assets/flowforge-screenshot.png" alt="Actual FlowForge node workflow canvas" width="78%" /></a>

[Releases](https://github.com/Congmoow/FlowForge/releases) · [Historical build performance evidence](https://github.com/Congmoow/FlowForge/blob/main/docs/perf/fps-vs-node-count.html) · [Preview benchmark](https://github.com/Congmoow/FlowForge/blob/main/docs/perf/desktop-preview.md)

### [RepoWeft](https://github.com/Congmoow/RepoWeft) · `AGENT SKILL`

A local code navigation Skill for AI coding agents, powered by a CLI and persistent structural index for symbol search, dependency tracing, and change-impact analysis. MCP is optional.

**Engineering highlight:** 102 automated tests passed; CLI/MCP query results matched across six real-repository benchmark trials on QuestPilot and UniMart.

[Skill definition](https://github.com/Congmoow/RepoWeft/blob/main/skills/repo-weft/SKILL.md) · [Validation report](https://github.com/Congmoow/RepoWeft/blob/main/docs/skill-first-validation.md) · [Repository](https://github.com/Congmoow/RepoWeft)

### [UniMart](https://github.com/Congmoow/UniMart) · `BACKEND & DATA`

A contract-first campus marketplace using Go services, Rust image processing, realtime messaging, and search.

**Engineering highlight:** k6 concurrent order race with eight virtual users: one success, seven conflicts, zero oversells.

[Concurrency benchmarks and verification](https://github.com/Congmoow/UniMart#-benchmarks--verification) · [Repository](https://github.com/Congmoow/UniMart)

---

## Tech stack

<table>
<tr><td><strong>Core focus</strong><br/>Rust · C#/.NET · Tauri · Avalonia</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=rust,cs,dotnet,tauri&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=rust,cs,dotnet,tauri&amp;theme=light" alt="Rust, C#, .NET, Tauri" /></picture></td></tr>
<tr><td><strong>Frontend &amp; interaction</strong><br/>TypeScript · React · Next.js · Vite</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts,react,nextjs,vite&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=ts,react,nextjs,vite&amp;theme=light" alt="TypeScript, React, Next.js, Vite" /></picture></td></tr>
<tr><td><strong>Services &amp; data</strong><br/>Go · Node.js · PostgreSQL · SQLite · Redis</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=go,nodejs,postgres,sqlite,redis&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=go,nodejs,postgres,sqlite,redis&amp;theme=light" alt="Go, Node.js, PostgreSQL, SQLite, Redis" /></picture></td></tr>
<tr><td><strong>Engineering tooling</strong><br/>Git · GitHub Actions · Docker · Vitest</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=git,githubactions,docker,vitest&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=git,githubactions,docker,vitest&amp;theme=light" alt="Git, GitHub Actions, Docker, Vitest" /></picture></td></tr>
</table>

---

## GitHub highlights

<div align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=Congmoow&amp;show_icons=true&amp;rank_icon=github&amp;include_all_commits=true&amp;theme=github_dark&amp;hide_border=true" /><img src="https://github-stats-extended.vercel.app/api?username=Congmoow&amp;show_icons=true&amp;rank_icon=github&amp;include_all_commits=true&amp;theme=default&amp;hide_border=true" alt="GitHub activity statistics" width="48%" /></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=Congmoow&amp;layout=compact&amp;langs_count=6&amp;theme=github_dark&amp;hide_border=true" /><img src="https://github-stats-extended.vercel.app/api/top-langs/?username=Congmoow&amp;layout=compact&amp;langs_count=6&amp;theme=default&amp;hide_border=true" alt="Languages across public repositories" width="48%" /></picture>
</div>

<sub>Language distribution is based on public repositories, not proficiency.</sub>

---

<div align="center"><sub>CONGMOOW · BUILD FOR CLARITY / ENGINEER FOR TRUST</sub></div>
