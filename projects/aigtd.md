# AIGTD — 人机混合文章中的 AI 生成句子检测

**快照日期**：2026-11-22  
**项目性质**：数据挖掘与知识发现课程 Project  
**代码仓库**：[q3483109023/AIGTD](https://github.com/q3483109023/AIGTD)  
**阶段**：主要实验已有实测记录；课程报告已制作并修改；最终提交状态待确认。

## 任务

对一篇人机混合文章中的每个句子判定 Human / Machine。使用可审计的验证协议、可信指标和对照实验，避免训练集泄漏及把开发数据当成独立测试。

## 已有基线与主要结果（注意协议）

1. **Stage-1 Stacking（冻结的工程推理基线）**：TF-IDF + 线性 SVM、RoBERTa，五折 OOF Logistic Stacking。**Fold-matched Novel 开发验证** Macro-F1 **0.9174**，不是独立盲测结果。
2. **无标签测试推理**：历史服务器日志记录五折模型对 **500 篇文章、4,264 个句子**完成全量 GPU 推理，通用输出结构校验 PASS；**无标签，因此没有测试集 Accuracy/F1**。老师的正式提交 Schema 仍需确认。
3. **E2 选择性上下文**：独立于 Stage-1 Stacking，比较配对 Sentence/Context 基线，通过固定的“**至少 20 词且 Context 判 Machine、Sentence 判 Human 时 Human-veto**”规则进行对照。历史记录显示严格配对 OOF 中 Macro-F1 **0.8998 → 0.9067**，但要同时报告 Human 误报减少与 Machine 漏报增加。
4. **Novel 固定规则复核**：在**此前已使用的开发集**上，同一规则在两种预测协议下均较同协议 Context 提升，不能视为独立外部验证，也**没有替换最终 Stacking 无标签预测**。

## GitHub 代码状态（2026-11-22 连接器实查）

- `main` 的 README 主要描述 Stage-1 OOF 训练流程，**不是所有新实验和最终报告状态的完整合并版**。
- **PR #1–#8 均为 Open / Draft / 未合并**。各 PR 为逐级衔接分支：
  - [PR #5](https://github.com/q3483109023/AIGTD/pull/5) 基线冻结/交接；
  - [PR #6](https://github.com/q3483109023/AIGTD/pull/6) OOF Stacking 推理与复核；
  - [PR #7](https://github.com/q3483109023/AIGTD/pull/7) E2 配对 OOF；
  - [PR #8](https://github.com/q3483109023/AIGTD/pull/8) 固定规则 Novel 复核。
- PR #8 分支 `validation/e2-fixed-veto-novel`，通过它可查看当前最新实验文档；不可假设主分支包含这些文件。

## 报告材料状态

- 曾生成课程实验报告 DOCX，并进行封面、格式、模型/流程图、表格、参考文献和自然语言表达方面的修改。
- 历史文件中存在“最终修改版”等命名，但**仅凭文件名不能认定已经由用户确认定稿或提交**。
- 最新课程通知、最终提交字段格式、提交是否成功：当前无确凿完成证据。

## 下一步

1. 检查最终报告（最新版本）是否满足用户提出的全部排版与引用修改；人工审阅结果文字与表格数字。
2. 核实老师公布的**正式提交格式**和截止要求；对冻结推理结果做只读转换和二次验证（若需要）。
3. 评估 PR #1–#8 逐级合并/压缩合并方案；保留原始实验可追溯记录，**不得盲目将 PR 全部直接合并**。
4. 提交前完成非敏感代码/脚本/环境说明检查；原始训练/测试文本、逐句输出和模型权重仍不进入公开 AIGTD 仓库。
5. 如果课程已经结束，记录最终提交文件、提交日期和教师验收状态，再标记“已交付”。

## 关键证据入口

- [冻结 Stacking 推理说明](https://github.com/q3483109023/AIGTD/blob/validation/e2-fixed-veto-novel/docs/oof_stacking_test_inference.md)
- [E2 固定规则 Novel 复核](https://github.com/q3483109023/AIGTD/blob/validation/e2-fixed-veto-novel/docs/e2_fixed_rule_novel_recheck.md)
- [Stage-1 冻结决策](https://github.com/q3483109023/AIGTD/blob/validation/e2-fixed-veto-novel/docs/freeze_candidate.md)

## 新 AI 接手时先核对

- 当前提交材料的**最终版**是哪个？是否已提交？
- 当前服务器所处 Git 分支/提交，是否已有新模型或分析？
- 正式提交格式和 PR 合并状态是否较本快照发生变化？

## 记忆库使用说明（2026-11-22）

本文件只记录项目事实与后续行动。涉及用户长期背景、个人技能或协作偏好，请改读 `../profile/` 下的对应文件；本快照之后的进展应以用户最新确认、仓库/日志/课程原文等证据更新。
