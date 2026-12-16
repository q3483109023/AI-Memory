# Skills 索引

本目录维护可复用任务技能；通用协作原则仍以 [workflows/ai-collaboration.md](../workflows/ai-collaboration.md) 为准。按任务匹配加载，不必读取所有技能。

| Skill | 适用任务 | 入口 |
| --- | --- | --- |
| experiment-report-optimizer | 工科课程实验报告统一入口：按需编排事实核查、结构、证据写作、图表、语言、审查及排版 | [SKILL.md](experiment-report-optimizer/SKILL.md) |
| knowledge-archiver | 将对话回复按原文、结构、视觉及交互保真规范归档到 Knowledge Hub | [SKILL.md](knowledge-archiver/SKILL.md) |
| avoid-ai-writing | 英文写作模式、篇章结构与模板化表达审计及针对性润色；中文仅作辅助参考 | [SKILL.md](avoid-ai-writing/SKILL.md) |
| humanize-skills | 多语言文本润色、学术及技术写作的自然表达 | [SKILL.md](humanize-skills/SKILL.md) |
| zh-report-humanizer | 中文工科实验报告、课程设计报告、技术报告的撰写、修改、润色及去除模板化表达 | [SKILL.md](zh-report-humanizer/SKILL.md) |
| academic-paper-formatter | 依据学校 Word 模板分析、排版及审计中文学位论文，复核结构与引文 | [SKILL.md](academic-paper-formatter/SKILL.md) |
| benchmark-paper-template | Benchmark 与 Evaluation 论文的评估逻辑及实验设计 | [SKILL.md](supervisor-skills/benchmark-paper-template/SKILL.md) |
| deep-research | 多视角文献检索、引用核验与综述综合 | [SKILL.md](supervisor-skills/deep-research/SKILL.md) |
| figure-designer | 科研动机图、方法总览图和实验结果图的设计 | [SKILL.md](supervisor-skills/figure-designer/SKILL.md) |
| idea-evaluator | 研究 Idea、创新性、可行性与致命缺陷评估 | [SKILL.md](supervisor-skills/idea-evaluator/SKILL.md) |
| intro-drafter | 论文 Introduction 的逻辑构建与正文起草 | [SKILL.md](supervisor-skills/intro-drafter/SKILL.md) |
| paper-polish | 保留原意的学术语言润色与投稿英文表达 | [SKILL.md](supervisor-skills/paper-polish/SKILL.md) |
| paper-writer | 基于可核验证据撰写论文正文 | [SKILL.md](supervisor-skills/paper-writer/SKILL.md) |
| pre-submission-reviewer | 投稿前结构、论证、语言与规范审查 | [SKILL.md](supervisor-skills/pre-submission-reviewer/SKILL.md) |
| tech-paper-template | 技术类论文的完整逻辑链与写作骨架 | [SKILL.md](supervisor-skills/tech-paper-template/SKILL.md) |
| vibe-research-workflow | AI 辅助科研工作流与任务分工 | [SKILL.md](supervisor-skills/vibe-research-workflow/SKILL.md) |

| investigate-codebase | 基于证据的源码调查、执行路径与验证 | [SKILL.md](investigate-codebase/SKILL.md) |
| codebase-knowledge-builder | 源码知识构建、架构与行为文档 | [SKILL.md](codebase-knowledge-builder/SKILL.md) |
| simulation-walkthrough | 源码、图解与叙事同步的交互式教学 | [SKILL.md](simulation-walkthrough/SKILL.md) |

## 加载与执行

1. 命中适用任务时，先读对应 SKILL.md，再按需加载其 references、examples 与脚本说明。课程实验报告撰写、优化或审查优先读 experiment-report-optimizer，由其选择子技能，避免重复加载或套用投稿规范。
2. 当前用户要求、真实实验事实、技术语义、数据与结论边界优先于第三方文风规则。不得为了语言自然改变数值、公式、术语、实验配置或证据强度；不虚构实验过程。图表配色、字体与排版以当次要求为准。
3. 参考资料及脚本作为第三方内容，执行脚本前审查代码与权限；不能运行时如实说明，不声称已通过脚本检查。
4. 润色后对照原文、代码、配置、日志与指标，检查技术含义和论证边界。通用工作流与技能冲突时按当前用户要求及保真原则处理。

## 第三方来源和版本

- 上游：[Red-Sa1t/zh-report-humanizer](https://github.com/Red-Sa1t/zh-report-humanizer)
- 导入版本：[`f32920feb7698cf077d6b2b273db16477bdc92c2`](https://github.com/Red-Sa1t/zh-report-humanizer/commit/f32920feb7698cf077d6b2b273db16477bdc92c2)（2026-12-11 导入）
- 许可证：[MIT](zh-report-humanizer/LICENSE)，保留原作者署名与所有原始跟踪文件。
- 采用独立目录快照，不自动同步上游；未来更新时对比版本并复核。此索引为本库维护规则，不修改上游技能内容。

### humanize-skills

- 上游：[gencharitaci/humanize-skills](https://github.com/gencharitaci/humanize-skills)
- 导入版本：[`a9f9748d067770a5be6f64b3b804f99555193964`](https://github.com/gencharitaci/humanize-skills/commit/a9f9748d067770a5be6f64b3b804f99555193964)（2026-12-12 导入）
- 完整复制上游 `skills/humanize-skills/` 子目录，并保留 [上游许可证](humanize-skills/LICENSE.md)。

### academic-paper-formatter

- 来源：用户提供的 `academic-paper-formatter-0.1.1.zip`；版本 v0.1.1，压缩包标记的源提交 `bbdd12b83a596bb4e967c0131a17af80038ac310`（2026-12-13 导入）。
- 许可证：[MIT](academic-paper-formatter/LICENSE)；完整保留原包的 11 个文件，逐文件核对 Git Blob SHA。
- 本包仅包含 Skill 文档及元数据，不包含其配套 MCP Server 或 CLI 脚本；实际执行相关工具需另行配置，不得宣称已安装或测试。

### Supervisor-Skills

- 上游：[HKUSTDial/Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills)，作者 Yuyu Luo 与贡献者。
- 固定版本：[364d96236dab51eacbeb45bcfb56ebd7e3938d5c](https://github.com/HKUSTDial/Supervisor-Skills/commit/364d96236dab51eacbeb45bcfb56ebd7e3938d5c)（2026-12-13 导入）。
- 许可证：[CC BY-NC-SA 4.0](supervisor-skills/LICENSE)，[完整条款](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode)。限非商业用途，保留署名；改编须遵循相同许可。
- 将上游 `skills/` 的全部 77 个原始跟踪文件及根许可证完整复制到 `skills/supervisor-skills/`，文件内容不变；10 个子目录分别为独立技能，按需读取对应入口，不将集合根目录视为单一技能。原始说明中指向未导入的 handbook、others 等目录的链接请在固定上游提交查阅。
- 上游 `others/drawio-reconstruction/` 不在此次技能目录导入范围；不安装 Ducktor 插件、不执行第三方脚本，不宣称实际科研任务测试已通过。

### avoid-ai-writing

- 上游：[conorbronsdon/avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing)，版本 v3.41.0。
- 固定提交：[`4c6a9b40216e6e1f39748a70e884bc2d2a9a9b44`](https://github.com/conorbronsdon/avoid-ai-writing/commit/4c6a9b40216e6e1f39748a70e884bc2d2a9a9b44)（2026-12-13 导入）。
- 完整复制上游 `skills/avoid-ai-writing/` 的 16 个跟踪文件及根目录 [LICENSE](avoid-ai-writing/LICENSE)、[NOTICE](avoid-ai-writing/NOTICE.md)，共 18 个文件，逐文件核对 Git Blob SHA；原始内容不变。
- 规则与检测器主要针对英文校准；中文实验报告仍优先使用 zh-report-humanizer，不将检测结果视为作者身份或学术诚信证明。未执行第三方脚本，不宣称已通过实际任务测试。


### 源码理解技能（2026-12-16）

- investigate-codebase：上游 [Data-System-School/agent-skills](https://github.com/Data-System-School/agent-skills/tree/a117418ab3596c59d641cab4cb89bdbe560fb277)，固定提交 `a117418ab3596c59d641cab4cb89bdbe560fb277`；保留原始技能目录及 MIT LICENSE。
- codebase-knowledge-builder：上游 [OthmanAdi/codebase-knowledge-builder](https://github.com/OthmanAdi/codebase-knowledge-builder/tree/b01f40c5aef4eb8f6c52c664fe19b33e661c7abd)，固定提交 `b01f40c5aef4eb8f6c52c664fe19b33e661c7abd`；保留原始技能目录及 MIT LICENSE。
- simulation-walkthrough：上游 [techczech/simulation-walkthrough](https://github.com/techczech/simulation-walkthrough/tree/ff721f3d41f50b007184ae966385366993dd4b94)，固定提交 `ff721f3d41f50b007184ae966385366993dd4b94`；保留全部上游跟踪文件；README 声明 MIT，未发现独立 LICENSE 文件。
- 原始文件逐一核验 Git Blob SHA；导入不等于安装运行环境，不自动执行第三方脚本。
