## Wang Zhongwu · Seeking a desktop software internship

Software Engineering, Class of 2027 · Zhejiang University of Water Resources and Electric Power<br>
[congmoow@gmail.com](mailto:congmoow@gmail.com) · [简体中文](./README.md)

**[QuestPilot](https://github.com/Congmoow/QuestPilot) · Study app**　Rust / Tauri<br>
I built a local-first app that imports questions from Word and PDF files and schedules reviews based on practice history. I shipped it for [Windows x64 and Apple silicon Macs](https://github.com/Congmoow/QuestPilot/releases/latest).

**[FlowForge](https://github.com/Congmoow/FlowForge) · Custom canvas**　C# / Avalonia<br>
I implemented node dragging, connections and error highlighting in a visual workflow editor, then tested panning with 1,000 nodes. [Watch the 30-second demo](https://github.com/Congmoow/FlowForge/blob/main/docs/assets/flowforge-demo.gif)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/fieldnotes-desktop-dark.jpg">
  <img src="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/fieldnotes-desktop-light.jpg" width="100%" alt="QuestPilot review schedule and study history on the left, FlowForge order processing workflow on the right">
</picture>

## Technology stack

- **[Desktop UI](https://github.com/Congmoow/FlowForge/blob/main/Directory.Packages.props)**　C# · .NET · Avalonia · ReactiveUI
- **[Local data and async tasks](https://github.com/Congmoow/QuestPilot/blob/main/Cargo.toml)**　Rust · Tauri · Tokio · SQLite · SQLx
- **[Frontend and charts](https://github.com/Congmoow/QuestPilot/blob/main/apps/desktop/package.json)**　TypeScript · React · Vite · ECharts
- **[Testing and delivery](https://github.com/Congmoow/QuestPilot/blob/main/.github/workflows/ci.yml)**　[xUnit](https://github.com/Congmoow/FlowForge/blob/main/Directory.Packages.props) · Vitest · Playwright · Git · GitHub Actions

<details>
<summary>More projects · Services, tools and protocols</summary>

**[UniMart](https://github.com/Congmoow/UniMart)**　Go · PostgreSQL · Redis · WebSocket · Docker Compose · k6<br>
A campus marketplace. In a k6 race for one item, [one of eight orders succeeded and seven conflicted](https://github.com/Congmoow/UniMart#-benchmarks--verification).

**[RepoWeft](https://github.com/Congmoow/RepoWeft)**　Node.js · MCP · Zod<br>
A local code index for coding agents. CLI and MCP results matched in [six trials across two repositories](https://github.com/Congmoow/RepoWeft/blob/main/docs/skill-first-validation.md).

**[MedProvenance](https://github.com/Congmoow/MedProvenance)**　Next.js · Python · Solidity · Foundry<br>
My capstone project tracks versions of images and annotations. I built the web scaffold and [checked the protocol across languages](https://github.com/Congmoow/MedProvenance/blob/main/docs/reviews/README.md). Image import and review are planned.

</details>

## Engineering field notes

**What if the last write in a database upgrade fails?**<br>
QuestPilot takes a SQLite snapshot, then migrates the schema and data in one transaction. I forced the final log write to fail and checked that the old schema returned, the backup was readable and a retry succeeded. [Recovery test](https://github.com/Congmoow/QuestPilot/blob/cbbfb05cf09335f7100372bba0a6e0e3e22e7cde/crates/qp-store/tests/integration/upgrade_recovery.rs#L68-L112)

**What if I add a node while the file is being saved?**<br>
FlowForge records the revision that was sent to disk. Edits made during the write still show as unsaved. Undoing the intervening edit clears the indicator. [Save test](https://github.com/Congmoow/FlowForge/blob/5246f4f37896a809cc891486ca5a3c335df3a931/tests/FlowForge.App.Tests/Workflow/DocumentSessionTests.cs#L58-L84)

**How fast does the canvas redraw while panning across 1,000 nodes?**<br>
In a 30-second pan on a local Windows preview build, the background layer averaged **64.38** draws per second. [Test setup and raw samples](https://github.com/Congmoow/FlowForge/blob/main/docs/perf/desktop-preview.md)

## Languages in my public repositories

**TypeScript**&nbsp;40.88% · **Rust**&nbsp;27.33% · **C#**&nbsp;14.87% · **Go**&nbsp;6.46% · **JavaScript**&nbsp;5.21% · Other&nbsp;5.24%

<details>
<summary>All 14 entries · 28 Dec 2026</summary>

| Language or file type | Share |
| --- | ---: |
| TypeScript | 40.88% |
| Rust | 27.33% |
| C# | 14.87% |
| Go | 6.46% |
| JavaScript | 5.21% |
| CSS | 1.52% |
| Python | 1.39% |
| Solidity | 0.97% |
| PowerShell | 0.94% |
| Shell | 0.18% |
| Dockerfile | 0.09% |
| PLpgSQL | 0.08% |
| HTML | 0.04% |
| Swift | 0.03% |

Based on [GitHub language data](https://docs.github.com/en/rest/repos/repos#list-repository-languages) from five public code repositories. Shares reflect the number of bytes in each language. Rounding may affect the total.

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/monogram-card-fieldnotes-dark.svg">
  <img src="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/monogram-card-fieldnotes-light.svg" width="228" alt="Congmoow signature">
</picture>
