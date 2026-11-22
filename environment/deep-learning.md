# 深度学习服务器与工程环境（历史实测档案）

> **资料整理：2026-11-22。** 来源于 2026-10 至 11 月用户提供的系统/终端输出及项目记录。**不是本次远程登录后的实时检测**；换环境、安装包或启动训练前应运行下方只读核验命令。不要仅凭主机名推定 GPU 型号。

## 1. 硬件与操作系统

| 项目 | 历史记录 | 证据/时间边界 |
| --- | --- | --- |
| 主机名 | `v100-desktop` | 历史 shell 提示符；名字不代表 GPU 是 V100 |
| 操作系统 | Ubuntu **22.04.5 LTS**，x86_64，Bash | 2026-10 用户终端配置 |
| CPU | Intel Xeon **E5-2686 v4**；18 核 / 36 线程（历史报告） | 2026-11-22 用户提供的配置，建议用 `lscpu` 复核 |
| 内存 | 约 **62 GiB** | 2026-11-22 历史配置 |
| GPU | **2 × Tesla PG500-216**，每卡 `32768 MiB`（约 32 GiB） | 2026-10/11 `nvidia-smi` 历史输出；**不要写成 Tesla V100** |
| NVIDIA 驱动 | **580.178.04** | 2026-10/11 历史输出 |
| `nvidia-smi` 显示 CUDA | **13.0** | 表示驱动支持的 CUDA 上限，**不是**当前 PyTorch 编译 CUDA 或 `nvcc` 版本 |
| `nvcc` / 系统 CUDA Toolkit | 2026-10 曾反馈**未安装 / 不在 PATH** | 是否后来安装过，需要实时 `command -v nvcc` 复核 |

**不要把以下三件事混为一谈：** `nvidia-smi` 的 CUDA 13.0、PyTorch 的 `torch.version.cuda`（某环境历史为 **12.1**）、`nvcc --version`（当时不存在）。使用预编译 PyTorch wheel 并不必然需要单独安装系统 CUDA Toolkit。

## 2. Python、Miniforge 与环境管理

- Miniforge 历史安装位置：`/home/zhuangyr/tools/miniforge3`；2026-10 曾记录安装版本 **26.7.2**（后续可能更新）。
- 工作区：`/home/zhuangyr/dl-workspace`，项目通常放于 `/home/zhuangyr/dl-workspace/projects/`。
- 主要工作方式：Windows 上 VS Code **Remote-SSH** 连接 Linux，Bash + Conda 环境，在远程终端运行 GPU 模型。
- **首选约定：** 每个项目使用独立 Conda 环境；历史规划是项目根目录的 `.conda/`。但实际存在名为 `nanovlm` 的集中式环境，**不能认定所有项目已统一迁移到 `.conda/`**。
- **已表达的限制：** 不自动激活 `base`，不默认自动进入项目环境；不擅自更改系统 Python、全局依赖或共享服务器配置；不用 `sudo pip`；创建新环境前检查是否已有适合的环境及其依赖。
- 当 `conda` 命令未初始化时，可按需执行 `source /home/zhuangyr/tools/miniforge3/etc/profile.d/conda.sh`，但不要在未经许可时修改 `~/.bashrc`。

## 3. 项目环境与历史版本（**不要跨环境混写**）

| 项目/环境 | 历史路径/名称 | 已知 Python / 深度学习库 | 边界 |
| --- | --- | --- | --- |
| **nanoVLM** | `/home/zhuangyr/dl-workspace/projects/nanoVLM`；Conda 环境 `nanovlm`，解释器曾位于 `/home/zhuangyr/tools/miniforge3/envs/nanovlm/bin/python` | 2026-11-14 实测：Python **3.11.18**、PyTorch **2.5.1+cu121**，`torch.cuda.is_available()` 为 True | 没有同一条记录确认 torchvision 版本；依赖及 HF 模型缓存需按实际环境复查 |
| **ChartQA / DePlot** | 研究项目曾采用 `/home/zhuangyr/dl-workspace/projects/chartqa`，本地 DePlot 权重相对路径 `weights/deplot`，推理脚本 `src/deplot_inference.py` | 历史 ChartQA 环境报告：Python **3.11.18**、PyTorch **2.5.1+cu121**、torchvision **0.20.1+cu121**、CUDA 可用 | 这些是历史项目快照；**具体 Conda 环境名/前缀应在服务器复核**，不能无证据认定与 `nanovlm` 是同一环境 |
| **AIGTD 当前项目** | `/home/zhuangyr/dl-workspace/projects/AIGTD_project_starter/AIGTD`；历史终端出现 `(nanovlm)` 前缀 | 2026-11-21/22 有真实 CUDA 五折推理记录 | 不能用某次终端前缀推定该项目最终标准环境、完整 requirements 或所有权重的当前路径 |
| **AIGTD 早期工作目录** | `/home/zhuangyr/dl-workspace/projects/ai_sentence_detection`；曾使用项目下的 `.conda` | 一份早期交接记录写 Python **3.12.16**，该环境当时 `import torch` 失败 | 与后续 AIGTD 成功运行使用的环境**不是同一次检测**，不能直接作为当前运行环境 |
| **ViT 课程项目** | 曾使用/规划 `projects/flower-vit` | 暂无同一环境的可靠最新版本清单 | 方案存在不等于环境部署及模型训练已完成 |

**较早历史的差异：** 2026-03 曾计划/报告 Python 3.12、PyTorch 2.8.0 与 CUDA 12.8 的训练基线。那是不同时间/项目的条件，**不能覆盖** 2026-10/11 的服务器与 `nanovlm` 实测，也不能将多个版本拼成同一环境。

## 4. DePlot / 多模态模型运行记录

- ChartQA 研究使用过本地 DePlot 权重，历史记载 `weights/deplot` 约 **2.2 GB**，执行过样例 Chart-to-Table 推理；不据此宣称完成全量 ChartQA 基准评测。
- nanoVLM 项目曾运行/尝试 `lusxvr/nanoVLM-230M-8k` 模型。历史曾遇到 Hugging Face 请求 `Connection reset by peer`，连接问题不应直接判断为模型代码错误；镜像、缓存和网络状态须当次确认。
- AIGTD 的大模型权重和逐样本结果位于服务器受控目录；**GitHub 仓库没有存放这些模型文件并不等于服务器上不存在**。

## 5. 新 AI 接手时的只读检测（用户在服务器执行）

以下命令不会创建环境、下载模型或安装任何包。执行前先确定所在项目环境，以免把系统 Python 的结果当成目标环境的结果。

```bash
hostname
cat /etc/os-release | head -n 5
lscpu | grep -E 'Model name|CPU\(s\)|Core\(s\) per socket|Thread\(s\) per core'
free -h
nvidia-smi --query-gpu=name,memory.total,driver_version --format=csv
command -v nvcc || true
command -v python
python --version
source /home/zhuangyr/tools/miniforge3/etc/profile.d/conda.sh
conda info --envs
python - <<'PY'
import sys
print("executable:", sys.executable)
try:
    import torch
    print("torch:", torch.__version__)
    print("torch CUDA build:", torch.version.cuda)
    print("CUDA available:", torch.cuda.is_available())
    if torch.cuda.is_available():
        for i in range(torch.cuda.device_count()):
            print("GPU", i, torch.cuda.get_device_name(i))
except ImportError as exc:
    print("torch not installed in current interpreter:", exc)
try:
    import torchvision
    print("torchvision:", torchvision.__version__)
except Exception as exc:
    print("torchvision unavailable or import failed:", type(exc).__name__, str(exc))
PY
```

## 6. 执行与安全边界

1. 在新任务开始时检查目标项目的 `git status --short --branch`、当前 Python 解释器、Conda 环境、模型权重、显存占用和可用空间，再规划命令。
2. 先单样例/小批量 GPU dry-run，再进行批量推理或训练；避免无谓的全量下载和重训。
3. AI 可以修改有授权的 GitHub 仓库，但**除非另有明确的远程执行工具权限**，不能宣称已经登录或修改这台服务器；由用户执行真实命令并反馈日志。
4. 本私有文档只记非凭证性环境信息；**不存 SSH 私钥、密码、Token、真实登录地址或账号恢复材料**。
5. 本文件的硬件与版本是**日期标注的历史快照**；出现冲突时以项目指定环境的当前命令输出为准，并增量更新本文件。

相关资料：[`profile/technical.md`](../profile/technical.md)、[`workflows/engineering-github.md`](../workflows/engineering-github.md)、[`projects/chartqa.md`](../projects/chartqa.md)、[`projects/aigtd.md`](../projects/aigtd.md)。
