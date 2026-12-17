---
name: experiment-report-optimizer
description: 统筹中文工科课程实验报告、课程设计报告的撰写、修改、优化和验收，尤其适用于有代码、实验日志、数据、图表与 Word 文档的深度学习、数据挖掘、计算机网络等项目。按任务编排已有技能，先核实事实，后优化逻辑、分析、图表、表达与排版，交付可验证成果。
metadata:
  version: "1.0.0"
  updated: "2026-12-13"
---

# 实验报告优化｜Skill Orchestration

## 1. 适用范围与原则

涉及正文起草、续写或修改时，必须在写作之前加载 [writing-principles](../writing-principles/SKILL.md)，其通用内容与语言约束贯穿各阶段；本 Skill 仍负责具体编排。

本 Skill 是课程实验报告统一入口，不是新的润色器、自动训练器或学位论文模板。目标是满足课程评分要求、保证技术事实和论证正确、图文一致、交付可用成果。简单概念问答、单纯训练代码、正式投稿论文不默认进入本流程。先读 [通用协作协议](../../workflows/ai-collaboration.md)、[课程交付规范](../../workflows/coursework-delivery.md) 相关条款；按需读 [实验规范](../../workflows/dataset-experiments.md)，本轮已读材料不重复加载。

- 老师任务书、评分细则、模板及用户本轮明确要求决定交付；一手实测证据决定事实。不能以用户期望替代证据；冲突明确指出，不猜测。
- 课程及授权范围优先于本编排规则，本规则优先于子技能的通用文风与论文结构建议。不得强加学位论文声明、六段式 Introduction、原创贡献、LaTeX 或投稿篇幅。
- 一项职责一个主技能，辅助技能只补缺口。中文表达由 zh-report-humanizer 主导，paper-polish 仅按需审查语义及结论强度；不机械重复润色。图表由 figure-designer 主导，课程及用户字体、色彩、打印要求优先。
- 保真优先。不得虚构实测、引文、贡献或心得；不得以规避 AI 检测、机械禁词零命中或格式检查通过代替质量判断。

## 2. 路由：先判任务，再选择必要阶段

| 模式 | 触发 | 阶段 | 交付 |
| --- | --- | --- | --- |
| A 只审查 | 对照仓库、找错误、评估质量 | S0→S1→S5→S7（只读） | 分级清单、定位、证据与修复建议；不改原稿 |
| B 局部修复 | 指定图表、字体、段落、部分实验 | S0→相关事实核查→对应阶段→S7 | 修订副本、连带检查及变更摘要 |
| C 全文优化 | 已有稿，整体优化/最终修订 | S0→S1→S2→S3→S4→S5→S6→S7 | 完整修订稿与验收摘要 |
| D 从零撰写 | 有任务书和材料，尚无报告 | 同 C，按证据写作 | 完整报告或明确标注的部分稿 |

局部任务不扩大范围；只排版不改语义；仅审查不写回。内容变化涉及编号、统一对比、图表和结论时必须同步修复依赖项。全文流程中不适用的阶段标记 N/A。先审后改按用户明确要求执行。

## 3. 技能调度登记表

实际读取对应 SKILL.md 及必要 references，再以宿主真实可用工具实施；不能读取时如实说明，不宣称已调用。各子技能原文件保持不变，不需要加载整个技能集合。

| 职责 | 主技能 | 触发及边界 |
| --- | --- | --- |
| 结构与论证 | [tech-paper-template](../supervisor-skills/tech-paper-template/SKILL.md) | 新稿或结构断裂；借鉴问题、方案、证据对应，服从课程结构 |
| 证据写作 | [paper-writer](../supervisor-skills/paper-writer/SKILL.md) | 实质补写实验过程、结果与分析；不靠模型记忆生成实验事实 |
| 图表 | [figure-designer](../supervisor-skills/figure-designer/SKILL.md) | 新增、重绘或审查方法图、实验图；实际生成使用真实数据与工具 |
| 中文表达 | [zh-report-humanizer](../zh-report-humanizer/SKILL.md) | 中文正文需要润色时，保留技术语义、限定条件及真实过程 |
| 语义校准 | [paper-polish](../supervisor-skills/paper-polish/SKILL.md) | 结论过强、英文摘要或明确润色需求；不重复全文中文润色 |
| 内容审查 | [pre-submission-reviewer](../supervisor-skills/pre-submission-reviewer/SKILL.md) | 审查及完整修订；英语和 LaTeX 审查改为实际语言与格式 |
| 排版 | [academic-paper-formatter](../academic-paper-formatter/SKILL.md) | DOCX 排版、模板与格式审计；不强制学位论文结构 |
| 可选补充 | [intro-drafter](../supervisor-skills/intro-drafter/SKILL.md)、[benchmark-paper-template](../supervisor-skills/benchmark-paper-template/SKILL.md)、[deep-research](../supervisor-skills/deep-research/SKILL.md)、[humanize-skills](../humanize-skills/SKILL.md) | 分别用于确有需要的背景叙事、基准设计、文献检索、特定语言问题；默认不加载 |

idea-evaluator、vibe-research-workflow 不属于报告优化默认阶段，仅额外要求选题评价或协作方案时调用。

## 4. 阶段编排与门禁

| 阶段 | 工作及产物 | 进入下一阶段的最低条件 |
| --- | --- | --- |
| S0 定界 | 确认课程要求、报告版本、授权、工具、交付类型；选 A/B/C/D | 明确目标及范围，识别阻断信息 |
| S1 事实核查 | [证据台账与对照表](references/evidence-and-analysis.md)，核对仓库、配置、日志、权重及指标 | 拟写事实均有依据；冲突不得写成确定结论 |
| S2 结构 | 按评分项组织实验目标、原理、方案、过程、结果与结论 | 每一必做项有归属；分析对应问题和证据 |
| S3 内容与图表 | paper-writer 写作，figure-designer 设计并实际绘图，统一表、图、文 | 数据和结论可追溯，图表与正文一致 |
| S4 表达 | zh-report-humanizer；必要时 paper-polish | 数字、公式、术语、条件及结论边界不变 |
| S5 内容审查 | pre-submission-reviewer；按 [质量门禁](references/quality-gates.md) 独立复核 | 范围内 CRITICAL/MAJOR 已解决，或明确阻断 |
| S6 排版 | 在定稿副本上统一字体、样式、图表、题注、编号及分页 | 模板一致，原稿保留，文件可打开 |
| S7 验收 | 重提取文稿、复核事实与依赖，具备条件时渲染逐页检查 | 实际交付物存在，未验证项如实披露 |

内容问题返回 S1/S2/S3，修复后复验受影响图表、审查及排版；独立图表与文本可并行准备，但合并后统一复核。发现明确缺陷才返工，无实质收益即停止。S5 存在阻断项时仍可完成独立工作，但不得声称全篇验收通过。

## 5. 工具、缺失信息与交付

先固定真实报告版本、仓库分支/提交及实验运行 ID；能读取已提供资料就直接读取，不凭文件名或聊天记忆猜测。缺失不可替代证据时集中询问最少必要信息，完成独立部分；缺结果、分工或心得不编造。无实测日志不得称训练或评估成功。

academic-paper-formatter 的专用 MCP/CLI 不一定已安装。只有实际可用且工作区已确认时按其文档调用；否则使用宿主实际可用的 DOCX/PDF 工具，保护源文件并记录替代方案。无渲染能力时标记视觉未验证。不得未经授权安装第三方工具、重训、下载大数据、修改原项目或覆盖原稿。

按要求交付真实 DOCX、PDF、Markdown、图表或错误清单；不以建议替代可完成的修订。默认另存副本。内部路由、证据台账和审查记录不混入正式正文；最终简述产物、重要变更、实际验证及未验证项。必要或用户要求时附图表源文件/生成脚本。

参见 [证据与分析](references/evidence-and-analysis.md)、[质量门禁](references/quality-gates.md)、[路由示例](references/routing-examples.md) 和 [来源及许可](README.md)。这是独立编排规范，不是自动执行引擎。依赖的原始技能许可不变，Supervisor-Skills 适用 CC BY-NC-SA 4.0 非商业用途条款。
