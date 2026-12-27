<div align="right">
  <a href="./README.md">简体中文</a> · <strong>English</strong>
</div>

# Wang Zhongwu · Congmoow

**Desktop Applications / Systems Engineering / AI Tooling**

Software Engineering undergraduate, Zhejiang University of Water Resources and Electric Power · Class of 2027

I build local-first, high-performance and verifiable software systems, spanning desktop interactions, native runtimes, trustworthy data and polyglot service architecture.  
Currently seeking **client / desktop development internships (Rust / C# / cross-platform)**.

`Rust` · `C# / .NET` · `TypeScript`

**[congmoow@gmail.com](mailto:congmoow@gmail.com)** · [Compose in Gmail](https://mail.google.com/mail/?view=cm&fs=1&to=congmoow%40gmail.com) · **Open to Internships**

---

## 01 / Featured Project

### [MedProvenance](https://github.com/Congmoow/MedProvenance)

**Verifiable medical imaging dataset versioning and provenance** · `ACTIVE DEVELOPMENT`

A research desktop workbench and web review portal designed to identify the exact dataset version used in an experiment, trace its changes, and verify its integrity.

<a href="https://github.com/Congmoow/MedProvenance">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/medprovenance-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/medprovenance-light.svg" />
    <img src="./assets/medprovenance-light.svg" alt="MedProvenance target version lifecycle: workspace, staging, immutable snapshot, verification and release" width="100%" />
  </picture>
</a>

`C# / .NET 10` · `Avalonia 11` · `Rust` · `Next.js` · `PostgreSQL` · `Besu`

- **Verifiable versioning:** Content addressing, incremental changesets, two-level manifests, and Merkle proofs; a design that separates off-chain snapshot commits from on-chain publication commitments.
- **Desktop and web collaboration:** Planned Avalonia research workbench, Next.js review portal, and DICOM / NIfTI image inspection.
- **Contract-first implementation:** OpenAPI, SQL constraints, and reproducible validation form the implementation baseline.

**Validation evidence (protocol and infrastructure baseline, 2026-12-26)**

| ~40 MB → ~25 KB | 42 tables | 12/12 · 15/15 |
| :--- | :--- | :--- |
| Top-level manifest size in 100K prostatex scenario, not total storage | Native PostgreSQL schema and constraint validation | Rust hash-engine tests · contract tests passed |

> **Current status:** Contracts, protocol reference implementations and validation baselines are ready; the business system is still in preparation. The diagram illustrates the target design, not a deployed UI.

[Source](https://github.com/Congmoow/MedProvenance) · [Target Architecture](https://github.com/Congmoow/MedProvenance/blob/main/docs/09-target-architecture-and-transition-plan.md) · [Contracts](https://github.com/Congmoow/MedProvenance/blob/main/docs/contracts/README.md) · [Database Validation](https://github.com/Congmoow/MedProvenance/blob/main/docs/reviews/2026-12-26-greenfield-native-pg.json) · [Protocol Validation](https://github.com/Congmoow/MedProvenance/blob/main/docs/reviews/2026-12-26-d091-protocol-hashes.json)

---

## 02 / Selected Work

### [QuestPilot](https://github.com/Congmoow/QuestPilot)

**Local-first AI study and question-bank workbench** · `v2 Beta`

A long-term project evolved from Electron v1.9 to Tauri 2 + Rust, bringing together question banks, streaming AI assistance, spaced repetition, and local learning analytics.

<a href="https://github.com/Congmoow/QuestPilot">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Congmoow/QuestPilot/main/docs/images/dashboard-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Congmoow/QuestPilot/main/docs/images/dashboard-light.png" />
    <img src="https://raw.githubusercontent.com/Congmoow/QuestPilot/main/docs/images/dashboard-light.png" alt="Actual QuestPilot desktop application: learning analytics dashboard" width="100%" />
  </picture>
</a>

`Rust 2024` · `Tauri 2` · `React 19` · `TypeScript` · `SQLite`

- Seven Rust crates, tauri-specta typed IPC and CI contract checks, with legacy data migration and in-app updates.
- Secure Rust proxy, OS keyring, streaming Q&A and cancellable structured ingestion, alongside offline document parsing, FSRS-5 and Typst typesetting.
- A learner has used the project for coursework revision and practice exams, and extended it for their own workflows.

[Source](https://github.com/Congmoow/QuestPilot) · [Tauri 2 Beta](https://github.com/Congmoow/QuestPilot/releases/tag/v2.0.0-beta.3) · [User Feedback](https://github.com/Congmoow/QuestPilot/issues/17)

### [FlowForge](https://github.com/Congmoow/FlowForge)

**Cross-platform, node-based AI workflow editor** · `v0.1.0`

Combines a custom Avalonia canvas, typed ports and a streaming DAG runtime for visual editing and observable execution.

<a href="https://github.com/Congmoow/FlowForge"><img src="https://raw.githubusercontent.com/Congmoow/FlowForge/main/docs/assets/flowforge-screenshot.png" alt="Actual FlowForge Windows Release stress-test canvas and performance HUD" width="100%" /></a>

`C#` · `.NET 8` · `Avalonia 11` · `ReactiveUI`

| 59.93 FPS | ~1.03 s | 3.07 ms |
| :--- | :--- | :--- |
| Mean real-window FPS, 1,000 nodes | Cold startup to window Opened | Median 100-node workflow load |

- Custom canvas, viewport culling and retained draw operations; Kahn DAG scheduling, per-edge channels and cooperative cancellation.
- Unloadable plugin isolation, OS secret storage and a versioned workflow format.

Measured in specific Windows Release scenarios; environment details and raw data are documented in the repository.

[Source](https://github.com/Congmoow/FlowForge) · [Download](https://github.com/Congmoow/FlowForge/releases) · [Video Demo](https://github.com/Congmoow/FlowForge/blob/main/docs/assets/flowforge-demo.mp4) · [Performance Evidence](https://github.com/Congmoow/FlowForge/blob/main/docs/perf/fps-vs-node-count.html)

---

## 03 / More Projects

| Project | Highlights |
| :--- | :--- |
| **[RepoMapper](https://github.com/Congmoow/RepoMapper)** | Local MCP server and CLI for AI coding agents, offering incremental code dependency graphs, symbol search and change-impact analysis. `TypeScript` · `Node.js` · `MCP` |
| **[UniMart](https://github.com/Congmoow/UniMart)** | Contract-first campus marketplace, evolved from Node/Prisma to Go services and Rust image processing, with realtime messaging, search and observability. `Go` · `Rust` · `React` · `PostgreSQL` |

---

## 04 / Engineering Focus

| Area | Technology |
| :--- | :--- |
| Desktop & systems | Rust · C# / .NET · Tauri · Avalonia |
| Frontend & interaction | TypeScript · React · Next.js |
| Services & data | Go · PostgreSQL · SQLite · Redis · Docker |
| Engineering quality | OpenAPI / JSON Schema · GitHub Actions · xUnit / Vitest · ADR |

My engineering practice emphasizes **contract-first development, measurable performance, sustainable architectural evolution, and local data security**, with reproducible tests and tangible delivery evidence.
