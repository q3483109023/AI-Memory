# 技术能力与工程环境

**快照日期：2026-11-22**。技能熟练度是用户自评与历史操作经验，不能当作客观认证；环境信息需在服务器实际执行时重新验证。

## 技术基础（实事求是）

| 领域 | 历史能力/经验 | 使用时注意 |
|---|---|---|
| 编程 | Python 与 C++ 有独立做项目经验，了解常用数据结构算法 | 遇到新框架仍需提供真实可执行例子 |
| 工具 | Linux、Bash、Git、GitHub、VS Code Remote-SSH、Conda | 不默认无条件拥有本机/远程执行权限 |
| 数据与后端 | SQL（包括 MySQL/PostgreSQL 相关实践），Python 数据处理 | 不假定已经精通生产级数据库运维 |
| AI/深度学习 | PyTorch 能运行与部分修改代码；学习过 CNN、ViT、Transformer、BERT、GPT、CLIP、MLLM 等 | 理解机制不等于完整复现过论文或大规模模型训练 |
| Web/工程 | 有 Svelte、Babylon.js、Go 等历史项目接触 | 技能是否熟练需根据具体项目验证 |
| 实验分析 | 能检查数据集、训练日志、评价指标和模型样例；正积累评估/错误分析规范 | 不得把小样例跑通等同完整实验通过 |

## 历史深度学习服务器环境（仅供查找与复核）

- 主要流程：本地 VS Code Remote-SSH 连接 Linux 服务器、Bash 命令、独立 Conda 环境；偏好不修改系统配置、不在全局环境安装包。
- 历史记录：Ubuntu 22.04.5；服务器有两张 GPU；此前曾使用 NVIDIA 驱动 580.178.04、显示 CUDA 13.0，具体项目 Python 3.11 / PyTorch 2.5.1+cu121。
- 历史工作区：`/home/zhuangyr/dl-workspace`。ChartQA 项目目录曾约定为 `/home/zhuangyr/dl-workspace/projects/chartqa`；AIGTD 历史工作目录为 `/home/zhuangyr/dl-workspace/projects/AIGTD_project_starter/AIGTD`。
- ChatGPT 与 GitHub 连接可编辑授权仓库，**不代表直接操作远程服务器**。通常由 AI 改动仓库，你拉取并在服务器运行，把日志反馈给 AI。

## 工程协作规则

1. 先检查仓库当前分支、Git status、相关权重/数据是否存在、环境版本和 CUDA 可用性；不要从旧对话想当然。
2. 能用最小实验验证就先做最小实验，避免直接开始代价较高的训练或大量下载。
3. 优先可追溯分支、PR、单元测试、运行命令和输出目录；需要用户决定时明确呈现差异。
4. 避免未经授权提交原始数据、逐样本敏感输出、模型权重、密钥；不得擅自覆盖文件、清理仓库或大范围重构。
5. 区分“GitHub CI 通过”与“用户本地 GPU 运行通过”；两者并不等价。
