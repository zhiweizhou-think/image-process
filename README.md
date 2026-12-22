## 目录

- [视觉开源仓库周报（2026-12-22）](#视觉开源仓库周报2026-12-22)
  - [🔥 本周热点仓库](#-本周热点仓库)
    - [1. commaai/openpilot — 视觉感知 + 传感融合](#1-commaaiopenpilot)
    - [2. ultralytics/ultralytics — 检测/分割/跟踪 + TensorRT](#2-ultralyticsultralytics)
    - [3. dusty-nv/jetson-inference — Jetson 端 TensorRT 部署](#3-dusty-nvjetson-inference)
  - [🧪 易复现仓库](#-易复现仓库)
    - [1. fast-openISP — ISP/3A 全链路](#1-qiujueqinfast-openisp)
    - [2. anomalib — 工业异常检测](#2-open-edge-platformanomalib)
    - [3. Zero-DCE — 低照度增强](#3-li-chongyizero-dce)
  - [📈 本周趋势点评](#-本周趋势点评)
- [GitHub 本周热点开源仓库（2026-12-22 更新）](#github-本周热点开源仓库2026-12-22-更新)
  - [1. Ray-lea/Argus — Rust 重写的 Windows 任务管理器](#1-ray-leaargus--rust-重写的-windows-任务管理器)
  - [2. BitterSecurity/Decepticon — 自主红队攻击链智能体](#2-bittersecuritydecepticon--自主红队攻击链智能体)
  - [3. commaai/openpilot — 视觉优先的辅助驾驶系统](#3-commaaiopenpilot--视觉优先的辅助驾驶系统)
  - [4. magnitudedev/magnitude — GPU/内存/SSD 三层跑](#4-magnitudedevmagnitude--把大模型拆到-gpu内存ssd-三层跑)
  - [5. jesdga95/basalt — 只认 Blackwell 的本地推理引擎](#5-jesdga95basalt--只认-blackwell-的本地推理引擎)
  - [6. deepseek-ai/3FS — AI 训练/推理分布式文件系统](#6-deepseek-ai3fs--为-ai-训练推理重造的分布式文件系统)
  - [7. Leonxlnx/cinetic — 让编码智能体拍发布短片](#7-leonxlnxcinetic--让编码智能体拍发布短片)
  - [8. google-gemini/gemini-skills — 给智能体补 API 知识](#8-google-geminigemini-skills--给智能体补上自家-api-的知识)
  - [本周趋势点评](#本周趋势点评)

---

# 视觉开源仓库周报（2026-12-22）

> 选题口径：优先匹配 ISP/3A、降噪、HDR、低照度、色彩还原、传感融合、算法芯片协同、激光雷达点云、标定、FPGA 视觉、2D 定位分割测量、工业视觉、目标检测跟踪、Jetson/TensorRT 部署等企业招聘赛道，已排除纯大模型对话项目。星标取 GitHub API 实时值。

## 🔥 本周热点仓库

### 1. [commaai/openpilot](https://github.com/commaai/openpilot)
相机帧经 CNN 直接输出本车路径、车道线与前车预测，再由规划器换算横向/纵向控制，同时把 IMU、GPS 与 CAN 车速/转角做时间同步融合，运行在自带摄像头与 CAN 接口的 comma four / 3X 车机上，已在 325+ 车型实现车道保持与自适应巡航（66,498 star，本周 Python 榜 +2,104），对口视觉感知、传感融合与车端部署。

### 2. [ultralytics/ultralytics](https://github.com/ultralytics/ultralytics)
单个 Python 包统一封装训练/验证/推理/导出，一套 YOLO 权重覆盖检测、实例与语义分割、姿态、OBB、分类、深度并支持视频目标跟踪，官方基准同时给出 8 核 CPU（ONNX Runtime FP32）与 RTX PRO 6000（TensorRT FP16）延迟，可一键导出 ONNX/TensorRT/OpenVINO 落到 Jetson 等边缘设备（36,077 star），对口目标检测跟踪、2D 分割测量与 TensorRT 部署。

### 3. [dusty-nv/jetson-inference](https://github.com/dusty-nv/jetson-inference)
在 NVIDIA Jetson 上用 TensorRT 跑检测/分割/姿态与多路摄像头流处理的原生 C++ 工具链，把 `detectNet`、`segNet`、`poseNet` 等视觉原语封装成即用接口，配套 Hello AI World 教程、预训练模型与 Docker 镜像，开机即可把模型跑到 Orin/Xavier 的 GPU 上（9,039 star，MIT），对口 Jetson/TensorRT 部署与算法芯片协同。

## 🧪 易复现仓库

### 1. [QiuJueqin/fast-openISP](https://github.com/QiuJueqin/fast-openISP)
用 numpy 矩阵运算重写 openISP 的 17 个 ISP 模块（坏点校正、黑电平、AWB、去马赛克、CCM 色彩还原、伽马、NLM 非局部均值降噪、双边滤波、锐化、色相/亮度对比度控制），只依赖 numpy 与 opencv/scikit-image 做 IO，克隆后 `python demo.py` 即出整条流水线结果，1080p Bayer 端到端从 2894 s 压到 7.82 s（NLM 单模块 1600 s→5.37 s，Ryzen 7 1700 / MIT），对口 ISP/3A、降噪与色彩还原。

### 2. [open-edge-platform/anomalib](https://github.com/open-edge-platform/anomalib)
面向工业质检的异常检测库，内置 PatchCore、PaDiM、EfficientAd 等无监督算法，训练完成可直接导出 ONNX/OpenVINO 做 CPU 或边缘推理，`pip install anomalib` 后在 MVTec AD 这类单类正常样本上即可训出异常定位热图（6,486 star，Apache-2.0，本月仍在提交），对口工业视觉、异常识别与边缘部署。

### 3. [Li-Chongyi/Zero-DCE](https://github.com/Li-Chongyi/Zero-DCE)
零参考低照度增强：不依赖成对的低照度/正常光数据，用小 CNN 估计逐像素高阶光照曲线（DCE-Net 约 8 万参数）完成提亮与色彩恢复，PyTorch 下 `python lowlight_test.py` 直接跑 LIME/MEF/NPE 样张，单卡乃至 CPU 均可推理（1,101 star，仅限非商用），对口低照度、动态范围与实时前处理。

## 📈 本周趋势点评

本周视觉开源的热度集中在"能直接进产线"的方向：车端感知与传感融合、工业异常检测、Jetson 端 TensorRT 部署占据榜单，而纯刷点类算法项目的关注度明显退潮。另一个信号是前后处理链路重新被重视——ISP 全链路 numpy 化、零参考低照度增强这类"上模型之前"的模块，正成为 ISP/3A、降噪、色彩还原等招聘考点的实战入口。HDR、激光雷达点云、标定与 FPGA 视觉本周未出现高热度新仓库，仍以 OpenCV、PCL、Kalibr 等成熟工具链为主。

---

# GitHub 本周热点开源仓库（2026-12-22 更新）

> 数据来源：GitHub Trending 周榜（总榜、C++ 榜、Python 榜的 `?since=weekly`），累计 star 取 GitHub API 实时值。
> 排序依据：本周新增 star、技术影响面，以及与本仓库（图像处理 / 计算机视觉）的相关度。

## 1. [Ray-lea/Argus](https://github.com/Ray-lea/Argus) — Rust 重写的 Windows 任务管理器
**一句话摘要**：用 Rust 直连 Windows 原生接口 + GPUI Kit 自绘界面，做出比系统任务管理器快一个数量级的进程/性能/历史回溯工具（32,064 star，本周 +11,237，周榜第一）。

- **技术原理**：界面走自绘 GPU 渲染管线，数据面直接调用 NT 原生 API 采集进程、句柄、线程与端口；历史记录本地落盘保留 30 天，性能曲线按屏幕刷新率连续刷新而非定时轮询。
- **硬件平台**：Windows 10 22H2 / Windows 11，x64 与 ARM64；CPU 逐核心频率、温度、功耗走内核传感器，显卡读数依赖 Intel IGCL、AMD ADL、NVIDIA NVML，磁盘走 SMART。
- **最终效果**：页面切换 28–52 ms（系统版 127–871 ms），冷启动 739 ms（系统版 2970 ms）；支持拖入文件反查占用进程、按端口断连、MCP 只读接口让本机 AI 查询性能历史。

## 2. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) — 自主红队攻击链智能体
**一句话摘要**：不是"跑个 nmap 写报告"的扫描器，而是在 Kali 沙箱里用持久化 tmux 会话操作 msfconsole、sliver、evil-winrm 等交互式工具，自动走完侦察→利用→提权→横向→C2 的攻击链（22,213 star，本周 +8,514）。

- **技术原理**：Python LangGraph 编排多角色智能体（侦察/利用/分析/修补）并保存可持久化的执行状态，Neo4j 存攻击链知识图谱；命令行通过 Docker socket 下发到独立 `sandbox-net` 网络中的 Kali 沙箱，与 `decepticon-net` 管理面隔离；对交互式提示做自动检测并补发后续命令。
- **硬件平台**：任意可跑 Docker Compose v2 的机器——macOS（Apple Silicon / Intel）、Linux（amd64 / arm64）、Windows（原生 PowerShell 或 WSL2 上的 Ubuntu / Kali）；Rust 运行时目前是可选源码预览。
- **最终效果**：一条命令拉起 Neo4j + 沙箱 + CLI 后即可交付完整攻击链演练；路线图把"攻击→防守→验证"的 Offensive Vaccine 闭环作为下一步，用同一套发现驱动防御加固。

## 3. [commaai/openpilot](https://github.com/commaai/openpilot) — 视觉优先的辅助驾驶系统
**一句话摘要**：摄像头输入直接驱动驾驶策略的开源辅助驾驶栈，已适配 325+ 车型，是"端到端感知→控制"在真实硬件上规模最大的公开实现（66,498 star，本周 +2,104）。

- **技术原理**：前视摄像头 + IMU/GPS + CAN 数据送入神经网络策略输出转向与油门，控制端由 C 语言编写的 safety 层与 panda 接口在硬件层做限幅与校验，遵循 ISO 26262 思路；仓库同时提供软件在环（每 commit 跑测试）与硬件在环（设备上持续回放真实路线）两套验证。
- **硬件平台**：官方设备 comma four / comma 3X / chestnut（自带摄像头、IMU、CAN 接口），也可在自备硬件上自行部署；社区另有 10 台设备组成的测试柜连续回放真实路段。
- **最终效果**：325+ 车型可即插即用获得车道保持与自适应巡航；MIT 许可、代码与训练数据闭环全部开源，但官方明确标注为研究用途的 alpha 软件。

## 4. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) — 把大模型拆到 GPU/内存/SSD 三层跑
**一句话摘要**：开源推理引擎，把 MoE 模型的专家按热度分层放显存、内存和 NVMe，让普通 Mac/PC 也能跑前沿开源大模型（15,923 star）。

- **技术原理**：超稀疏 MoE 每 token 仅激活约 5% 专家，引擎按激活频率做三层缓存，并在每个 token 前预测、预取即将用到的专家从 SSD→RAM→VRAM 上行；下载模型时针对本机芯片自动编译调优 kernel，并为每个模型匹配最优投机解码草稿模型。
- **硬件平台**：Apple Silicon、NVIDIA、AMD、Intel GPU 或纯 CPU；macOS / Windows / Linux（桌面版、CLI、Docker）。VRAM 至少要装下活跃专家，PCIe 5.0 NVMe 决定溢出到磁盘部分的速度。
- **最终效果**：官方基准覆盖 Mac mini M5 Pro、RTX 3090、DGX Spark、RTX 5090 的 decode 速度；权重只读流式读取不产生闪存磨损，KV 内存按会话空闲动态收缩，本地零 token 成本（Apache 2.0）。

## 5. [jesdga95/basalt](https://github.com/jesdga95/basalt) — 只认 Blackwell 的本地推理引擎
**一句话摘要**：纯 C++ 推理引擎，把 NVFP4 量化、专家溢出到内存、投机解码压进同一套为 Blackwell 编译的 kernel，单卡即可跑 35B 级 MoE（9,293 star，本周 +2,086）。

- **技术原理**：模型打包成 `.basalt` 文件，权重走 NVFP4 或 STQ-Trellis（Hadamard 旋转 + 混合码率 1.5–4.0 bpw）以压缩显存/内存占用；显存放不下的 MoE 专家回落系统内存，KV 缓存可压到 int8；内置 DFlash 2 / MTP 等投机解码草稿器，服务端直出 OpenAI 与 Anthropic 兼容 API。
- **硬件平台**：NVIDIA Blackwell 独显（sm_120，Linux / Windows x64）、DGX Spark 与 RTX Spark 的集成 Blackwell（Arm64，sm_121），需 R580+ 驱动与 CUDA 13 运行时（cuBLAS 运行时加载）；x86 侧要求 AVX2。
- **最终效果**：单卡可跑 Qwen4-35B-A3B、DeepSeek-V4.1-Flash 等 MoE，上下文最高 1M；部分型号支持 GPU 硬件解码视频（NVDEC），`doctor` 子命令在启动前自检驱动、cuBLAS 与显存档位。

## 6. [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) — 为 AI 训练/推理重造的分布式文件系统
**一句话摘要**：基于 SSD 与 RDMA 的解耦式存储层，用一个共享文件系统同时承接数据准备、随机读 dataloader、并行 checkpoint 和 KVCache（11,873 star，本周 +830）。

- **技术原理**：元数据服务无状态、后端挂事务型 KV（FoundationDB）；数据面用链式复制 CRAQ 保证强一致，读写分散到上千块 SSD；提供 FUSE 与用户态零拷贝 USRBIO 环形队列接口，vnext 分支新增纠删码与直连 chunk API 的 KVCache 客户端。
- **硬件平台**：单存储节点 96 核 CPU、12×96 GB DDR5-6400、20×30.72 TB PCIe 5.0×4 SSD、2×400 Gbps RDMA 网卡；要求 x86_64 支持 SSE4.2/AVX2，或 ARMv8-A + LSE。
- **最终效果**：240 节点生产集群日均读带宽 0.96 TiB/s、峰值 4.67 TiB/s；300 节点 KVCache 实例存约 100 PiB，日均读 6.3 TiB/s、中位读延迟 14.7 ms，缓存命中率约 95%–97.6%。

## 7. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) — 让编码智能体拍发布短片
**一句话摘要**：给智能体一段 brief，它写脚本、做动效、配乐、剪节奏并自检导出，交付影片同时交付可改的源码（9,739 star，本周 +6,203）。

- **技术原理**：以 Skill 形式封装"导演方法论"——按时长排练文案、字幕基线/轮廓/字距的运动规范、8 种合成转场、配乐试听与节奏审查脚本；渲染落到本地 Python（Skia、uharfbuzz、OpenCV）与 FFmpeg libx264，另提供 Remotion 套件；`evals/studio.py` 做隔离环境回归。
- **硬件平台**：任意能跑 Python 3.10+ 与 FFmpeg 的本机（含 Apple Silicon 与普通 x86 笔记本），无云端渲染依赖；默认输出 1920×1080@60fps。
- **最终效果**：一分钟 1080p60 带解说、音效与字幕的发布片可全自动产出，改一个颜色变量即可重渲单帧校验，产物是可直接二次编辑的工程而非黑盒视频。

## 8. [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) — 给智能体补上自家 API 的知识
**一句话摘要**：Google 官方把 Gemini API/SDK 的最新用法（含实时音视频、视频生成、世界模型）打包成 Skill，喂给任意编码助手（7,683 star，本周 +2,247）。

- **技术原理**：Skill 是轻量上下文包，按需注入模型训练截止之后才出现的 API 细节与最佳实践（如 thought signatures、Live Interactions 的 WebRTC/WebSocket 通道、临时鉴权 token），绕开模型对自身 SDK 的知识盲区。
- **硬件平台**：无本地算力要求，纯提示层方案；可装进 Claude Code、Cursor、Codex、Antigravity、Context7/Vercel skills CLI。
- **最终效果**：官方评测中生成符合最佳实践的 API 代码正确率提升到 Gemini 3 Flash 87%、Gemini 3.1 Pro 96%。

## 本周趋势点评

本周榜单的两条主线都是"把模型塞进既有硬件"：magnitude 用 SSD 换显存、basalt 用 NVFP4 与 Blackwell 专用 kernel 压单卡门槛，方向一致但取舍相反，说明本地推理已进入按硬件特性分化的阶段。另一条线仍是智能体工程化——技能包类项目继续霸榜（`mattpocock/skills` 已达 35.5 万 star），官方也开始亲自发布 API 知识包。对视觉方向而言，openpilot 这类"感知→控制"闭环持续走高，提示评价标准正在从离线指标转向真实设备上的稳定性。
