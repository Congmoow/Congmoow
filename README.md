## 王忠武 · 客户端开发实习

2027 届 · 浙江水利水电学院软件工程本科<br>
[congmoow@gmail.com](mailto:congmoow@gmail.com) · [English](./README.en.md)

**[QuestPilot](https://github.com/Congmoow/QuestPilot) · 跨平台交付**　Rust / Tauri<br>
这款本地题库应用能从 Word 和 PDF 导入题目，按练习情况安排复习。已发布 [Windows 和 macOS 版](https://github.com/Congmoow/QuestPilot/releases/latest)。

**[FlowForge](https://github.com/Congmoow/FlowForge) · 自绘画布**　C# / Avalonia<br>
我为工作流编辑器实现了节点拖拽、连线和错误定位，还用 1,000 个节点测试了画布平移性能。[看 30 秒演示](https://github.com/Congmoow/FlowForge/blob/main/docs/assets/flowforge-demo.gif)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/fieldnotes-desktop-dark.jpg">
  <img src="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/fieldnotes-desktop-light.jpg" width="100%" alt="左侧是 QuestPilot 的复习计划和学习记录，右侧是 FlowForge 中读取、遍历和输出订单的工作流">
</picture>

## 技术栈

- **[桌面交互](https://github.com/Congmoow/FlowForge/blob/main/Directory.Packages.props)**　C# · .NET · Avalonia · ReactiveUI
- **[本地存储与异步任务](https://github.com/Congmoow/QuestPilot/blob/main/Cargo.toml)**　Rust · Tauri · Tokio · SQLite · SQLx
- **[界面与图表](https://github.com/Congmoow/QuestPilot/blob/main/apps/desktop/package.json)**　TypeScript · React · Vite · ECharts
- **[测试与交付](https://github.com/Congmoow/QuestPilot/blob/main/.github/workflows/ci.yml)**　[xUnit](https://github.com/Congmoow/FlowForge/blob/main/Directory.Packages.props) · Vitest · Playwright · Git · GitHub Actions

<details>
<summary>更多项目与技术 · 服务端、工具与协议验证</summary>

**[UniMart](https://github.com/Congmoow/UniMart)**　Go · PostgreSQL · Redis · WebSocket · Docker Compose · k6<br>
校园二手交易系统。在 k6 模拟的八人抢购中，[一单成功，七单冲突](https://github.com/Congmoow/UniMart#-benchmarks--verification)。

**[RepoWeft](https://github.com/Congmoow/RepoWeft)**　Node.js · MCP · Zod<br>
为编程助手构建本地代码索引。在两个仓库上，[六轮 CLI 与 MCP 查询](https://github.com/Congmoow/RepoWeft/blob/main/docs/skill-first-validation.md)的结果一致。

**[MedProvenance](https://github.com/Congmoow/MedProvenance)**　Next.js · Python · Solidity · Foundry<br>
我的毕业设计，研究医学影像和标注的版本追溯。Web 端已有工程骨架，[协议通过跨语言验证](https://github.com/Congmoow/MedProvenance/blob/main/docs/reviews/README.md)，实际影像导入与审阅仍待实现。

</details>

## 工程手记

**升级题库，最后一步写入失败怎么办？**<br>
QuestPilot 先备份 SQLite 数据库，再用一个事务迁移表结构和数据。我故意让最后一次日志写入失败，验证旧表能恢复、备份可读、升级能重试。[看恢复测试](https://github.com/Congmoow/QuestPilot/blob/cbbfb05cf09335f7100372bba0a6e0e3e22e7cde/crates/qp-store/tests/integration/upgrade_recovery.rs#L68-L112)

**保存时又加了一个节点，应该提示未保存吗？**<br>
FlowForge 只把开始写入时的版本标为已保存。新增节点后，编辑器仍提示有未保存的修改，撤销后提示才消失。[看保存测试](https://github.com/Congmoow/FlowForge/blob/5246f4f37896a809cc891486ca5a3c335df3a931/tests/FlowForge.App.Tests/Workflow/DocumentSessionTests.cs#L58-L84)

**千节点画布平移时，绘制有多快？**<br>
在 FlowForge 的 Windows 本地预览版中，连续平移画布 30 秒，背景层平均每秒绘制 **64.38 次**。[看测试条件和原始数据](https://github.com/Congmoow/FlowForge/blob/main/docs/perf/desktop-preview.md)

## 公开仓库语言构成

**TypeScript**&nbsp;40.88% · **Rust**&nbsp;27.33% · **C#**&nbsp;14.87% · **Go**&nbsp;6.46% · **JavaScript**&nbsp;5.21% · 其余 9 项&nbsp;5.24%

<details>
<summary>查看全部 14 项 · 2026-12-28</summary>

| 语言或文件类型 | 占比 |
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

汇总 5 个公开代码仓库的 [GitHub 语言统计](https://docs.github.com/en/rest/repos/repos#list-repository-languages)，按各项字节数占总字节数的比例计算。四舍五入后合计可能略有偏差。

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/monogram-card-fieldnotes-dark.svg">
  <img src="https://raw.githubusercontent.com/Congmoow/Congmoow/main/assets/monogram-card-fieldnotes-light.svg" width="228" alt="Congmoow 手写签名">
</picture>
