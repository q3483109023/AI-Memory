# Skills 索引

本目录维护可复用任务技能；通用协作原则仍以 [workflows/ai-collaboration.md](../workflows/ai-collaboration.md) 为准。按任务匹配加载，不必读取所有技能。

| Skill | 适用任务 | 入口 |
| --- | --- | --- |
| knowledge-archiver | 将对话回复按原文、结构、视觉及交互保真规范归档到 Knowledge Hub | [SKILL.md](knowledge-archiver/SKILL.md) |
| humanize-skills | 多语言文本润色、学术及技术写作的自然表达 | [SKILL.md](humanize-skills/SKILL.md) |
| zh-report-humanizer | 中文工科实验报告、课程设计报告、技术报告的撰写、修改、润色及去除模板化表达 | [SKILL.md](zh-report-humanizer/SKILL.md) |
| academic-paper-formatter | 依据学校 Word 模板分析、排版及审计中文学位论文，复核结构与引文 | [SKILL.md](academic-paper-formatter/SKILL.md) |

## 加载与执行

1. 命中适用任务时，先读对应 SKILL.md，再按需加载其 references、examples 与脚本说明。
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
