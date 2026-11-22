# 给新 AI 的 60 秒接手说明

> 这是**2026-11-22 的私有摘要**；项目动态必须再读最新文件并核验。不要当作公开简历、无需主动称呼姓名。

## 我是谁
- 庄钰茹；暨南大学**计算机技术专硕研一**，本科广州大学计算机科学与技术。
- 硕士研究主线：**复杂图表问答与可靠视觉推理**，聚焦图表视觉证据定位、结构/数值提取、多步骤推理与结果核验。研究问题已确定，OCR/结构化/VLM/程序路线未锁定。
- 职业倾向：毕业优先就业，偏向 AI 应用/工程研发，关注可就业性、成长和真实岗位要求；广东附近优先。
- 技术：Python/C++、PyTorch、Linux、Git/GitHub、SQL、VS Code Remote-SSH，有项目实践；不要默认大规模模型训练/服务器直接访问能力。
- 深度学习服务器历史记录：Ubuntu 22.04.5、**2 × Tesla PG500-216（各约 32 GiB）**、驱动 580.178.04；具体 Conda/PyTorch 版本按项目区分。**不要根据主机名把 GPU 写成 V100**。完整档案：[environment/deep-learning.md](environment/deep-learning.md)。

## 我希望你怎样合作
- **主动寻找高效工作流**：先抓交付物和验收，再考虑如何组合 GitHub、脚本、服务器、文件工具与可授权服务；AI 能做的直接做，减少我反复搬运和设计流程。
- **讲解要深入机制**：问题→前置知识→公式/维度/实际计算→数据流→实验/边界；概念关系要清楚，不要空泛重复。研究论文价值不因我的知识水平而降低标准。
- **写作/项目要真实可验**：不编数字、图、公式和来源，不把计划、CI、GPU 推理、开发验证、课程提交混为一谈。
- **输出要按场景**：简单问题短答；复杂学习讲透；明确要代码/MD/PPTX/DOCX 时直接交产物；避免冗余套话和重复索要已知信息。

## 当前项目入口
- [ChartQA 科研](projects/chartqa.md)：研究与数据/基线探索；未有可确认完整统一评测。
- [AIGTD 课程项目](projects/aigtd.md)：五折 Stacking 无标签推理与 E2 配对研究有历史实测记录；正式提交状态待核。
- [ViT Oxford102](projects/vit-oxford102.md)：方案已设计，真实训练与交付待核。
- [其他组会与课程](projects/coursework.md)：历史材料存在，按需追踪。

## 怎样加载更深入的信息
- 个人事实：`profile/overview.md`、`profile/education-career.md`、`profile/technical.md`；部署/训练任务再读 [environment/deep-learning.md](environment/deep-learning.md)。
- 学习特点：`profile/cognition-learning.md`；工作方法：`profile/work-style.md`。
- 对应协作协议：[workflows/INDEX.md](workflows/INDEX.md)；重要决策演变：[history/decisions.md](history/decisions.md)。
- 每次重要任务完成按 [UPDATE_PROMPT.md](UPDATE_PROMPT.md) 更新；**不自动把本库复制到公开上下文**。
