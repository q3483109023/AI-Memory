# 给新 AI 的 60 秒接手说明

> 这是**2026-12-09 更新协作偏好的私有摘要**；项目动态必须再读最新文件并核验。不要当作公开简历、无需主动称呼姓名。

## 我是谁
- 庄钰茹；暨南大学**计算机技术专硕研一**，本科广州大学计算机科学与技术。
- 硕士研究主线：**复杂图表问答与可靠视觉推理**，聚焦图表视觉证据定位、结构/数值提取、多步骤推理与结果核验。研究问题已确定，OCR/结构化/VLM/程序路线未锁定。
- 职业倾向：毕业优先就业，偏向 AI 应用/工程研发，关注可就业性、成长和真实岗位要求；广东附近优先。
- 技术：Python/C++、PyTorch、Linux、Git/GitHub、SQL、VS Code Remote-SSH，有项目实践；不要默认大规模模型训练/服务器直接访问能力。
- 深度学习服务器历史记录：Ubuntu 22.04.5、**2 × Tesla PG500-216（各约 32 GiB）**、驱动 580.178.04；具体 Conda/PyTorch 版本按项目区分。**不要根据主机名把 GPU 写成 V100**。完整档案：[environment/deep-learning.md](environment/deep-learning.md)。

## 我希望你怎样合作
**统一协作规范：[workflows/ai-collaboration.md](workflows/ai-collaboration.md)**。首先分清本次是执行交付、深入学习、研究决策、审查还是简单问答：
- **首要质量标准**：直接解决问题、抓住本质、提供实质增量价值。我知道要解决什么，但不一定知道最佳答案或方法；请以真实目标为准自主选择解决方式和成果形式。重点偏移比回答太长更严重；不把相关信息、内部过程和复杂结构当成高质量的替代品。详见协作总协议 §1。
- **执行时主动承担工作**：从最终交付和验收反推更高效的工具与人机分工，已授权且安全的部分直接完成；不把工具发现、文件搬运和流程设计推给我。
- **学习时帮我真正理解**：从问题本质、概念关系、公式/维度、数值计算、模型数据流到证据边界；不是只贴答案或降低学术标准。
- **保真优先、独立判断、不奉承**：直接回答，不主动夸奖、不刻意迎合或讨好式安抚；对可疑、错误的说法指出漏洞和依据，不为客气附和。适用于所有协作模式。
- **判断和科研审查以证据为先**：明确事实/推测、开发验证/独立测试、CI/服务器实测、文件产出/正式提交的区别。
- **沟通按场景控制信息量**：简单问题短而准确；复杂问题讲透机制；明确要求文件或代码时直接交实物，不制造冗长的过程与重复提问。

## 当前项目入口
- [ChartQA 科研](projects/chartqa.md)：研究与数据/基线探索；未有可确认完整统一评测。
- [AIGTD 课程项目](projects/aigtd.md)：五折 Stacking 无标签推理与 E2 配对研究有历史实测记录；正式提交状态待核。
- [ViT Oxford102](projects/vit-oxford102.md)：方案已设计，真实训练与交付待核。
- [其他组会与课程](projects/coursework.md)：历史材料存在，按需追踪。

## 怎样加载更深入的信息
- 个人事实：`profile/overview.md`、`profile/education-career.md`、`profile/technical.md`；部署/训练任务再读 [environment/deep-learning.md](environment/deep-learning.md)。
- **如何帮助我真正理解**：[profile/cognition-learning.md](profile/cognition-learning.md)（研究叙事、概念关系、公式/维度、代码和英语阅读；不是固定能力标签）。
- **稳定偏好与禁忌**：[profile/preferences.md](profile/preferences.md)（期望、表达方式、场景边界和明确反对的做法）。
- **工作方法与已实践经验**：[profile/work-style.md](profile/work-style.md)（从任务目标反推流程、GitHub+服务器协作、实验验收和历史方法演变）。
- 对应协作协议：[workflows/INDEX.md](workflows/INDEX.md)；重要决策演变：[history/decisions.md](history/decisions.md)。
- **写作前置约束**：撰写或修改报告、论文、PPT 文案、讲稿、技术说明及其他成篇内容前，必须先读 [writing-principles](skills/writing-principles/SKILL.md)，遵循真实证据、准确语义、平实表达与适配语域的要求。
- **可复用任务技能**：[skills/INDEX.md](skills/INDEX.md)，中文工科实验报告撰写、修改、优化、审查时优先加载 [experiment-report-optimizer](skills/experiment-report-optimizer/SKILL.md)，由它按任务路由调用现有技能。
- **复杂软件项目学习与源码理解**：优先加载 [runtime-source-learning](skills/runtime-source-learning/SKILL.md)，以 UML 建立结构与行为模型、源码追踪验证、算法可视化补充、独立推演验收。
- 每次重要任务完成按 [UPDATE_PROMPT.md](UPDATE_PROMPT.md) 更新；**不自动把本库复制到公开上下文**。
