<div align="right">
  <a href="./README.md">简体中文</a> · <strong>English</strong>
</div>

## Hi, I'm WangZhongWu (Congmoow)

Software Engineering undergraduate at Zhejiang University of Water Resources and Electric Power (Class of 2027), currently seeking **Client / Desktop Development (Rust / C# / Cross-Platform)** internship opportunities.  
I focus on building **local-first desktop applications**, **high-performance interactive editors**, and **AI developer tooling**, complemented by polyglot full-stack experience with a strong emphasis on rendering performance, architecture evolution, and verifiable quality.

<p>
  <img src="https://img.shields.io/badge/Rust-171717?style=flat&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/C%23%20%2F%20.NET_8-171717?style=flat&logo=dotnet&logoColor=8B68FF" alt="C# / .NET 8" />
  <img src="https://img.shields.io/badge/TypeScript-171717?style=flat&logo=typescript&logoColor=3178C6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tauri_2-171717?style=flat&logo=tauri&logoColor=24C8D8" alt="Tauri 2" />
  <img src="https://img.shields.io/badge/Avalonia_UI-171717?style=flat&logo=avaloniaui&logoColor=C084FC" alt="Avalonia UI" />
  <img src="https://img.shields.io/badge/React-171717?style=flat&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/SQLite-171717?style=flat&logo=sqlite&logoColor=44A8E0" alt="SQLite" />
  <img src="https://img.shields.io/badge/Go-171717?style=flat&logo=go&logoColor=00ADD8" alt="Go" />
  <img src="https://img.shields.io/badge/Docker-171717?style=flat&logo=docker&logoColor=2496ED" alt="Docker" />
</p>

📫 [congmoow@gmail.com](mailto:congmoow@gmail.com) · 💼 Open to Internships

---

### Flagship Project

#### [QuestPilot](https://github.com/Congmoow/QuestPilot) — Local-First AI Study & Question-Bank Workbench · [Releases](https://github.com/Congmoow/QuestPilot/releases)

> `Rust 2024` · `Tauri 2` · `React 19` · `TypeScript` · `SQLite (sqlx WAL)` · `Vercel AI SDK` · `Typst`

My primary long-term project, re-architected from an earlier Electron build (v1.9) into a single-binary **Tauri 2 + Rust** desktop workbench with lossless legacy DB migration and in-app GitHub Releases updates:
- **Modular Rust Core & Typed IPC**: Layered 7-crate Rust workspace (`qp-domain` through `qp-mcp`) with `tauri-specta` end-to-end typed bindings enforced by zero-drift CI checks, paired with a `< 250 KB gzip` initial JS bundle budget.
- **Secure Streaming AI Proxy & Native Integration**: Key-injected Rust proxy isolating multi-profile credentials in the OS keyring with same-origin SSRF guards, driving Vercel AI SDK streaming Q&A, structured question ingestion, instant `AbortSignal` cancellation, and native Windows shell integration.
- **Offline Study Pipeline**: Pure-Rust Word / PDF / Excel parsing, FSRS-5 spaced repetition, hybrid BLAKE3 + semantic deduplication, embedded Typst offline PDF typesetting, and a built-in local HTTP MCP server.

---

### Other Selected Projects

| Project | Highlights | Tech Stack |
| :--- | :--- | :--- |
| **[FlowForge](https://github.com/Congmoow/FlowForge)** | **Cross-platform node-based visual AI workflow editor** ([Releases](https://github.com/Congmoow/FlowForge/releases)). Custom canvas with viewport culling and retained draw ops benchmarked at **~59.9 FPS** on 1,000 nodes in real Release windows (~1.03s cold start, 3.07ms median 100-node load); Kahn DAG scheduler with per-edge `Channel` streaming & bounded backpressure; unloadable plugin isolation (`AssemblyLoadContext`), DPAPI/OS keychain integration, and full ADRs. | `C#` `.NET 8` `Avalonia 11` `ReactiveUI` `xUnit` |
| **[RepoMapper](https://github.com/Congmoow/RepoMapper)** | **Local-first MCP server & CLI for AI coding agents**. Zero API keys and zero code upload; indexes TS/JS/Python/Go import graphs locally with incremental `chokidar` refresh; exposes 12 stdio MCP tools (context, search, fan-in/fan-out, hubs, transitive impact analysis, shortest dependency path) with one-command setup for Claude Code, Cursor, and Codex. | `TypeScript` `Node.js` `MCP` `CLI` `Vitest` |
| **[UniMart](https://github.com/Congmoow/UniMart)** | **Campus marketplace (polyglot backend refactor)**. Evolved an earlier `Node/Prisma` course project into a contract-first polyglot system (`OpenAPI 3.0` + `JSON Schema` generating TS/Go types): Go REST API (`chi`/`pgx`), Go WebSocket gateway (Redis Pub/Sub), Meilisearch sync, and a Go + Rust async image worker (AVIF/WebP), backed by dual-token revocation, versioned SQL migrations, and Docker Compose API regression. | `Go` `TypeScript` `React` `Rust` `PostgreSQL` `Redis` `Docker` |

---

### Engineering Focus

- **Desktop Performance & Budgets**: Optimize rendering throughput, cold startup, and bundle footprint (`Avalonia` viewport virtualization benchmarked at ~60 FPS / 1,000 nodes; single-binary `Tauri 2` delivery with a `< 250 KB gzip` JS budget).
- **Contract-First Evolution**: Treat `tauri-specta`, `OpenAPI`, and `JSON Schema` as single sources of truth with zero-drift `GitHub Actions` gates to keep refactors and data migrations safe.
- **Local Security & Verifiable Quality**: Apply OS keyring isolation (DPAPI / Keyring), SSRF & path-traversal guards, `SQLite WAL` snapshots, and unloadable plugin sandboxing, backed by unit tests, `proptest`, `Playwright` E2E, Docker acceptance regression, and ADRs.
