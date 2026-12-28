<div align="right"><a href="./README.md">简体中文</a> · <strong>English</strong></div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/monogram-card-fieldnotes-dark.svg" />
  <img src="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/monogram-card-fieldnotes-light.svg" width="100%" alt="Congmoow · Engineering Field Notes · handwritten signature and champagne-gold C" />
</picture>

**I'm Wang Zhongwu (Congmoow).** I like turning the ambiguous parts of software into records that can be verified.

Zhejiang University of Water Resources and Electric Power · Software Engineering undergraduate, Class of 2027 · Rust / C#/.NET · Cross-platform desktop and systems engineering · **Open to client development internships**

---

## Now Building · [MedProvenance](https://github.com/Congmoow/MedProvenance)

**Which exact version of the medical images and annotations did last month's experiment use?**

I'm exploring verifiable dataset versioning for medical imaging research, so each experiment can be traced to the data it used, its changes, and integrity proofs. At Stage 0 / D-091, the protocol, contract reference implementations and infrastructure baselines have been validated; image import, review, and other application workflows are not yet implemented.

### Approximately 40 MB → 25 KB

The **top-level version manifest** for a 100K-entry prostatex sample, not a compression ratio for the entire dataset.

[Decision log ↗](https://github.com/Congmoow/MedProvenance/blob/main/docs/05-decision-log.md) · [D-091 protocol validation ↗](https://github.com/Congmoow/MedProvenance/blob/4e5b8a8508a24bac6800f0d582ffed316d88257a/docs/04-research-design-and-open-questions.md#L810-L813) · [Target workflow ↗](./assets/medprovenance-light.svg)

Validation baseline, December 26, 2026: [42 native PostgreSQL tables](https://github.com/Congmoow/MedProvenance/blob/main/docs/reviews/2026-12-26-greenfield-native-pg.json); 12/12 Rust hash-engine tests and 15/15 Foundry contract tests passed.

`C# / .NET 10` · `Avalonia 11` · `Rust` · `Next.js` · `PostgreSQL` · `Besu`

---

## Two Desktop Windows

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/fieldnotes-desktop-dark.jpg" />
  <img src="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/fieldnotes-desktop-light.jpg" width="100%" alt="Cropped screenshots of real applications: QuestPilot learning analytics on the left and FlowForge node canvas on the right" />
</picture>

**[QuestPilot](https://github.com/Congmoow/QuestPilot)** · Why migrate a desktop application from Electron to Tauri + Rust?<br/>
A local-first AI study workbench with offline document parsing, streaming AI, and FSRS review.<br/>
[Windows x64 v2.0.0-beta.4 preview ↗](https://github.com/Congmoow/QuestPilot/releases/tag/v2.0.0-beta.4) · [Full screenshot ↗](https://raw.githubusercontent.com/Congmoow/QuestPilot/main/docs/images/dashboard-light.png)

**[FlowForge](https://github.com/Congmoow/FlowForge)** · Can a canvas remain responsive with 1,000 nodes visible?<br/>
A custom Avalonia node workflow canvas; 1,000-node real-window tests on Windows averaged 59.93 FPS in the historical Release build (`7764672`) and 64.38 FPS in a local v0.2.0 preview (.NET 11 / Avalonia 12).<br/>
[Historical build evidence ↗](https://github.com/Congmoow/FlowForge/blob/main/docs/perf/fps-vs-node-count.html) · [Preview benchmark ↗](https://github.com/Congmoow/FlowForge/blob/main/docs/perf/desktop-preview.md) · [Full screenshot ↗](https://raw.githubusercontent.com/Congmoow/FlowForge/main/docs/assets/flowforge-screenshot.png)

---

## Engineering Notes

**[RepoWeft](https://github.com/Congmoow/RepoWeft)** · Understand the impact of a change before editing a file.<br/>
A local code navigation Skill + CLI + persistent index for AI coding agents, with optional MCP. 102 tests passed; CLI/MCP query results matched in six trials on two real repositories. [Skill ↗](https://github.com/Congmoow/RepoWeft/blob/main/skills/repo-weft/SKILL.md) · [Validation report ↗](https://github.com/Congmoow/RepoWeft/blob/main/docs/skill-first-validation.md)

**[UniMart](https://github.com/Congmoow/UniMart)** · When eight users place an order concurrently, how do we verify no overselling?<br/>
A contract-first campus marketplace using Go services and Rust image processing. In the k6 8-VU race: one success, seven conflicts, zero oversells. [Verification ↗](https://github.com/Congmoow/UniMart#-benchmarks--verification)

---

## Tech stack

<table>
<tr><td><strong>Core focus</strong><br/>Rust · C#/.NET · Tauri · Avalonia</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=rust,cs,dotnet,tauri&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=rust,cs,dotnet,tauri&amp;theme=light" alt="Rust, C#, .NET, Tauri" /></picture></td></tr>
<tr><td><strong>Frontend &amp; interaction</strong><br/>TypeScript · React · Next.js · Vite</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts,react,nextjs,vite&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=ts,react,nextjs,vite&amp;theme=light" alt="TypeScript, React, Next.js, Vite" /></picture></td></tr>
<tr><td><strong>Services &amp; data</strong><br/>Go · Node.js · PostgreSQL · SQLite · Redis</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=go,nodejs,postgres,sqlite,redis&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=go,nodejs,postgres,sqlite,redis&amp;theme=light" alt="Go, Node.js, PostgreSQL, SQLite, Redis" /></picture></td></tr>
<tr><td><strong>Engineering tooling</strong><br/>Git · GitHub Actions · Docker · Vitest</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=git,githubactions,docker,vitest&amp;theme=dark" /><img src="https://skillicons.dev/icons?i=git,githubactions,docker,vitest&amp;theme=light" alt="Git, GitHub Actions, Docker, Vitest" /></picture></td></tr>
</table>

---

## Language Breakdown

<div align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=Congmoow&amp;layout=compact&amp;langs_count=6&amp;theme=github_dark&amp;hide_border=true" /><img src="https://github-stats-extended.vercel.app/api/top-langs/?username=Congmoow&amp;layout=compact&amp;langs_count=6&amp;theme=default&amp;hide_border=true" alt="Languages across public repositories" width="400" /></picture>
</div>

<sub>Language distribution is based on public repositories, not proficiency.</sub>

---

[Email: congmoow@gmail.com](mailto:congmoow@gmail.com) · [Compose in Gmail](https://mail.google.com/mail/?view=cm&fs=1&to=congmoow%40gmail.com)

<sub>BUILD FOR CLARITY / ENGINEER FOR TRUST</sub>
