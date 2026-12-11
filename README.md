# AI-Memory｜私有跨 AI 个人与项目上下文库

> **Private · 2026-11-22 体系重构**。用途：跨 ChatGPT、Claude、Gemini、编程代理等迁移我的稳定背景、思考/学习特点、协作规则和项目进度。它不是公开简历、聊天记录备份或自动后台同步服务。

## 从哪里开始（按任务选择，不需通读全部）
| 需求 | 读取入口 |
| --- | --- |
| 一分钟接手 | [START_HERE.md](START_HERE.md) |
| 个人背景、能力 | [profile/overview.md](profile/overview.md)、[profile/technical.md](profile/technical.md) |
| **认知与学习特点** | [profile/cognition-learning.md](profile/cognition-learning.md) |
| **稳定偏好与明确禁忌** | [profile/preferences.md](profile/preferences.md) |
| **工作方法、已实践经验与形成过程** | [profile/work-style.md](profile/work-style.md) |
| **人机协作总规则（执行 AI 必读）** | [workflows/ai-collaboration.md](workflows/ai-collaboration.md) → [workflows/INDEX.md](workflows/INDEX.md) 中的任务专用协议 |
| 深度学习服务器、GPU、Conda 与模型环境 | [environment/deep-learning.md](environment/deep-learning.md) |
| 当前科研/课程项目进度 | [STATUS.md](STATUS.md) → [projects/](projects/) |
| 重要目标变化与已实践案例 | [history/decisions.md](history/decisions.md)、[history/workflow-evidence.md](history/workflow-evidence.md) |
| 可复用任务技能（实验报告撰写与润色等） | [skills/INDEX.md](skills/INDEX.md) |
| 任务结束后的记忆更新 | [UPDATE_PROMPT.md](UPDATE_PROMPT.md)；[CHANGELOG.md](CHANGELOG.md) |

## 仓库结构（一个事实尽量只维护一个权威位置）
```text
AI-Memory/
├── README.md, START_HERE.md, STATUS.md
├── AGENTS.md, UPDATE_PROMPT.md
├── CHANGELOG.md, REVIEW_CHECKLIST.md
├── profile/
│   ├── overview.md, education-career.md, technical.md
│   ├── cognition-learning.md, work-style.md
│   ├── preferences.md, timeline.md
├── workflows/
│   ├── INDEX.md, ai-collaboration.md
│   ├── learning-explanation.md, paper-research.md
│   ├── academic-presentation.md, engineering-github.md
│   ├── dataset-experiments.md, coursework-delivery.md
│   └── english-reading.md
├── skills/
│   ├── INDEX.md
│   └── zh-report-humanizer/
├── environment/
│   └── deep-learning.md
├── history/
│   ├── decisions.md, workflow-evidence.md
└── projects/
    ├── chartqa.md, aigtd.md, vit-oxford102.md, coursework.md
```

## 数据分类与证据标准
- **profile/**：稳定事实、长期取向、学习观察；`profile/preferences.md` 是偏好摘要，`profile/work-style.md` 记录经历与形成原因，不单独作为执行规则。
- **workflows/**：`ai-collaboration.md` 是人机协作的**唯一通用执行规范**；`INDEX.md` 负责任务分流，其他文件针对特定场景细化。不是所有任务都要跑完整流程。
- **skills/**：可复用任务技能与第三方原始快照；按 [skills/INDEX.md](skills/INDEX.md) 匹配任务，通用协作规则不重复维护。
- **environment/**：服务器硬件、GPU/CUDA、Python/Conda、项目环境和只读检查命令的带日期历史实测，不当作实时配置。
- **projects/** + **STATUS.md**：当前项目及时间性状态，按真实代码、数据/日志、报告与交付证据更新。
- **history/**：重要决策理由和已验证/未验证协作案例，不保存每次聊天的流水账。
- **CHANGELOG + Git 历史**：重要更新摘要和可恢复版本；不把已经过时的状态不断堆进首页。

## 安全、权限、维护
- 这里有姓名、教育、技能及历史工作环境等私有信息，**不可转公开仓库或原样复制到公共 Issue、论文、简历**。
- 绝不加入 API Key、Token、SSH 私钥、密码、Cookie、证件/学号号码、他人敏感信息、未经授权的原始数据。
- 每个 AI 需独立授权才能读取私有仓库；外部 AI 没有权限时只给必要摘要或受控文件，不声称自动同步。
- **当前用户要求优先于历史偏好**；事实冲突时先查最新一手证据，保留未知和时效性。
- 重要里程碑后用 [UPDATE_PROMPT.md](UPDATE_PROMPT.md) 提议最小差异、检查隐私、提交 Git；不为无关问答更新。

最后核验：仓库是否 Private；主分支内容和实际项目状态是否匹配；用户可随时修改/减少任何自我描述。
