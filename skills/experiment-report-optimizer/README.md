# experiment-report-optimizer

AI-Memory 自有课程实验报告统一编排入口，v1.0.0（2026-12-13）。

入口：[SKILL.md](SKILL.md)。从 [技能索引](../INDEX.md) 加载，适用于深度学习、数据挖掘、计算机网络等有可验证实验材料的项目。

- [证据与分析](references/evidence-and-analysis.md)：事实、统一口径及论证。
- [质量门禁](references/quality-gates.md)：分级审查、图表、排版与交付。
- [路由示例](references/routing-examples.md)：典型请求的编排及静态检查。

本目录是独立编排规范，不包含自动执行引擎，不复制或改写上游技能原文。由能够读取仓库的 Agent 按需加载并用实际工具执行，不代表 ChatGPT 客户端已自动安装或运行全部技能。

## 来源与许可

- [HKUSTDial/Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills)，Yuyu Luo 与贡献者，固定上游提交 [364d962](https://github.com/HKUSTDial/Supervisor-Skills/commit/364d96236dab51eacbeb45bcfb56ebd7e3938d5c)，[CC BY-NC-SA 4.0](../supervisor-skills/LICENSE)（非商业用途，改编须遵循相同许可）。
- [zh-report-humanizer](../zh-report-humanizer/SKILL.md)，[MIT](../zh-report-humanizer/LICENSE)。
- [academic-paper-formatter](../academic-paper-formatter/SKILL.md)，[MIT](../academic-paper-formatter/LICENSE)，原包 v0.1.1，仅文档与元数据。
- [humanize-skills](../humanize-skills/SKILL.md)，按需选用，[上游许可](../humanize-skills/LICENSE.md)。

依赖保留原署名及许可。初版只做静态规则和路径检查，真实任务效果、专用工具、宿主自动发现及脚本运行均需独立验证。
