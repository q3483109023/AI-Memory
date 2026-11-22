# AI-Memory · 私有跨 AI 上下文库

> 用途：保存**个人画像**、**活跃项目状态**及**协作规则**，让不同 AI 在换平台、换会话或长期中断之后快速接手。  
> 基线：**2026-11-22**。使用前须根据现实变化更新，不能把历史快照当作实时事实。

## 先读什么

| 目的 | 必读文件 | 按需补充 |
|---|---|---|
| 1 分钟了解我和项目 | [`START_HERE.md`](START_HERE.md) | — |
| 写作、答疑、学习规划 | [`profile/overview.md`](profile/overview.md)、[`profile/preferences.md`](profile/preferences.md) | [`profile/education-career.md`](profile/education-career.md) |
| 编程、部署、工程开发 | `profile/overview.md`、[`profile/technical.md`](profile/technical.md) | `profile/preferences.md` |
| 科研或课程项目接手 | [`STATUS.md`](STATUS.md)、对应 [`projects/`](projects/) 文件 | `profile/preferences.md` |
| 完成任务后回写状态 | [`UPDATE_PROMPT.md`](UPDATE_PROMPT.md) | `CHANGELOG.md` |

### 目录

```text
AI-Memory/
├── README.md                  # 使用说明
├── START_HERE.md              # 所有 AI 的短上下文入口
├── STATUS.md                  # 活跃项目状态索引
├── AGENTS.md                  # AI 代理协作规范
├── UPDATE_PROMPT.md           # 任务结束后增量更新规则与提示词
├── REVIEW_CHECKLIST.md       # 初始化质量审查、待核实项
├── CHANGELOG.md               # 重要记忆更新记录
├── profile/
│   ├── overview.md            # 稳定身份、长期目标、研究核心
│   ├── education-career.md    # 经历、阶段目标、职业规划
│   ├── technical.md           # 自评技能和历史开发环境
│   └── preferences.md         # 阅读、科研、写作、AI 协作偏好
└── projects/
    ├── chartqa.md
    ├── aigtd.md
    ├── vit-oxford102.md
    └── coursework.md
```

## 数据来源与可信度

- **用户明确确认**：来自用户直接陈述、较稳定的信息，带有时间背景。
- **资料/操作证据**：项目文件、程序运行记录、GitHub 分支/PR；用来区分“计划、代码存在、执行通过、课程交付”。
- **待核实**：只留在对应文件的待确认区，不默认为已完成。
- 不得用 AI 的旧建议、推测、过时计划替换用户已更新的决定。

## 私有仓库安全规则

**仅用于私有仓库。** `profile/` 有个人履历与学习信息，绝不直接把此仓库改成 Public。Git 历史不会因为删除某段文字就自动消失。不得保存 API Key、密码、访问令牌、Cookie、SSH 私钥、学号证件号码、手机号、未授权的原始课程数据、他人私密信息。服务器路径只是历史环境记录，不是可登录凭证。

**这份库不是自动记忆服务**：不同 AI 需要有读取此私有仓库的权限；能否写回、是否自动读取由平台及用户授权决定。未经审查不要直接提交或同步记忆更改。
