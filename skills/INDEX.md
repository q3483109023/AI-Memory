# Skills 索引

本目录维护可复用任务技能；通用协作原则仍以 [workflows/ai-collaboration.md](../workflows/ai-collaboration.md) 为准。按任务匹配加载，不必读取所有技能。

| Skill | 适用任务 | 入口 |
| --- | --- | --- |
| writing-principles | 所有成篇内容、报告、论文、PPT 文案和讲稿的写作前置约束：真实证据、关系词汇、平实自然与语域适配 | [SKILL.md](writing-principles/SKILL.md) |
| zh-text-polisher | 仅润色已有中文、去 AI 味或标出模板化表达。最小修改，保留原意、判断强度、个人语气与格式 | [SKILL.md](zh-text-polisher/SKILL.md) |
| academic-ppt-workflow | 学术 PPT 制作入口：分轮澄清需求，确认字体与版式、逐页蓝图和样页，制作并验收全稿 | [SKILL.md](academic-ppt-workflow/SKILL.md) |
| academic-ppt-design | PPT 制作负面约束：避免 AI 模板化、过度装饰、机械排版、空泛文案和失实图表 | [SKILL.md](academic-ppt-design/SKILL.md) |
| runtime-source-learning | 复杂软件项目理解：UML 结构/行为建模、运行时对象图、真实源码调用链、算法可视化与独立推演 | [SKILL.md](runtime-source-learning/SKILL.md) |
| runtime-code-explanation | 面向学习者的运行时源码讲解：沿一个真实场景逐函数展示调用、参数来源、具体数据、关键代码、状态变化和返回路径；适合局部机制与实验实现 | [SKILL.md](runtime-code-explanation/SKILL.md) |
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

## 加载与执行

1. 撰写、续写、改写或润色成篇内容之前，必须读取 writing-principles；再加载对应专业 Skill，避免重复润色。仅润色已有中文或检查措辞时，选用 [zh-text-polisher](zh-text-polisher/SKILL.md)，无需扩写或重做实验分析。命中适用任务时，先读对应 SKILL.md，再按需加载其 references、examples 与脚本说明。课程实验报告撰写、优化或审查优先读 experiment-report-optimizer，由其选择子技能，避免重复加载或套用投稿规范。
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

### academic-ppt-design

- 上游：[hanekawaichi37/academic-ppt-design-skill](https://github.com/hanekawaichi37/academic-ppt-design-skill)（研呈）。
- 固定提交：[`3aa555e6aa5296c55e22190849c13b72789914ba`](https://github.com/hanekawaichi37/academic-ppt-design-skill/commit/3aa555e6aa5296c55e22190849c13b72789914ba)（2026-12-17 导入）。
- 完整复制上游 `skills/academic-ppt-design/` 的 6 个跟踪文件及根目录 [MIT 许可证](academic-ppt-design/LICENSE)，共 7 个文件，逐文件 Git Blob SHA 一致。导入时原始内容不变；未导入仓库外层 README、示例和打包检查脚本。
- 2026-12-17 按用户要求改编为仅包含应避免行为的 PPT 制作原则 Skill，删除原 references 中的制作流程、环境配置与设计推导等内容；保留 MIT 许可证和原始版本来源，原版可在导入提交中查阅。未执行实际 PPT 测试。
