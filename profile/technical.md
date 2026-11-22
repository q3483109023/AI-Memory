# 技术基础与真实工程环境

> 2026-11-22，技能多是用户自评及项目证据，**熟悉、接触、能运行、能独立实现、能复现论文、工程生产经验**是不同能力层级。

## 技能画像（保守、具体）
- **Python、C++**：有独立编程与项目实践；数据结构算法约中等基础。曾深入追问 Python 对象/变量绑定、容器、列表推导式、嵌套表达式与实际执行语义。
- **PyTorch/深度学习**：能配置环境、运行模型、部分修改代码/阅读训练与推理逻辑；接触 CNN、Transformer、Attention、BERT/RoBERTa、ViT、CLIP、LLM/MLLM 等；仍在深化公式/张量理解与系统复现能力。
- **Linux / Bash / Git / GitHub**：能使用 VS Code Remote-SSH、Conda、SSH Git 认证、分支/PR 协作、远程运行与推送；对 Git 历史和大文件清理、版本控制风险需要安全流程。
- **数据库与 Web**：SQL 中等及 MySQL/PostgreSQL 项目实践；Svelte、Babylon.js、Go/网页前后端有历史接触，不等同全面精通。
- **工程与实验**：会查看数据集实际组织、运行日志、PyTorch 模型推理、指标与真实文件；想提高测试、复现、实验治理、AI 应用工程与可展示产物能力。

## 历史研究计算环境（必须以实时运行结果为准）

**详细权威环境档案：[`environment/deep-learning.md`](../environment/deep-learning.md)**（硬件、GPU 型号、CUDA、Miniforge、各项目 Python/PyTorch 版本、只读环境检查命令）。此处仅为索引摘要。
- 服务器：Linux Ubuntu 22.04.5；历史主机名 v100-desktop，工作区 `/home/zhuangyr/dl-workspace`；用户以 VS Code Remote-SSH 和 Bash 访问，历史实测 GPU 为 **2 × Tesla PG500-216（每张 32768 MiB）**，**主机名不代表 GPU 是 V100**。无需将账号名/地址作为跨 AI 登录凭据。
- Miniforge 目录曾为 `/home/zhuangyr/tools/miniforge3`；历史示例环境包含 Python 3.11.18、PyTorch 2.5.1+cu121、驱动 580.178.04 和系统报告 CUDA 13.0。**CUDA 驱动显示版本≠PyTorch 构建版本**。
- DePlot 本地权重与脚本、AIGTD 五折模型等仅在各自工作环境中存在，GitHub 文件/连接器不保证能访问远程权重和数据。
- 偏好每项目独立 Conda 环境、不自动激活、不动系统 Python、不用 sudo pip/全局安装；不同项目已有环境路径可能不同，应先检查并复用，不自作主张迁移。

## 验证和安全原则
1. 先核查 git status/分支/依赖/GPU/脚本/数据/权重，避免覆盖非空目录或猜测工作环境。
2. 先单样本/小批量 dry-run，再批量运行，再根据真实日志修复；训练昂贵时先判断可行性与最小实验。
3. 模型评估明确数据集/划分/协议/阈值/随机种子与正类定义，保留日志和配置，拒绝跨协议夸大比较。
4. 使用 GitHub PR/CI 与服务器日志双层验收；单元测试、合成测试、回放一致性、真实 GPU 推理各证明不同事情。
5. 不意外追踪原始数据、密钥、模型大权重或敏感逐样本输出；不做不必要的强制 push、clean、重写历史。

相关工作法：`../workflows/engineering-github.md`、`../workflows/dataset-experiments.md`。
