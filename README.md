# GitHub 本周热点开源仓库（2026-12-22）

> 数据来源：GitHub Trending 周榜（`github.com/trending?since=weekly` 与 `?since=weekly` 的 Python 分榜）。
> 排序依据：综合本周新增 star、技术影响面，以及与本仓库（图像处理 / 计算机视觉）的相关度。

## 1. [Ray-lea/Argus](https://github.com/Ray-lea/Argus) — Rust 重写的 Windows 任务管理器
**一句话摘要**：用 Rust 直连 Windows 原生接口 + GPUI Kit 自绘界面，做出比系统任务管理器快一个数量级的进程/性能/历史回溯工具（32,010 star，本周 +11,237，周榜第一）。

- **技术原理**：界面走自绘 GPU 渲染管线，数据面直接调用 NT 原生 API 采集进程、句柄、线程与端口；历史记录本地落盘保留 30 天，性能曲线按屏幕刷新率连续刷新而非定时轮询。
- **硬件平台**：Windows 10 22H2 / Windows 11，x64 与 ARM64；CPU 逐核心频率、温度、功耗走内核传感器，显卡读数依赖 Intel IGCL、AMD ADL、NVIDIA NVML，磁盘走 SMART。
- **最终效果**：页面切换 28–52 ms（系统版 127–871 ms），冷启动 739 ms（系统版 2970 ms）；支持拖入文件反查占用进程、按端口断连、MCP 只读接口让本机 AI 查询性能历史。

## 2. [commaai/openpilot](https://github.com/commaai/openpilot) — 视觉优先的辅助驾驶系统
**一句话摘要**：摄像头输入直接驱动驾驶策略的开源辅助驾驶栈，已适配 325+ 车型，是"端到端感知→控制"在真实硬件上规模最大的公开实现（66,498 star，本周 +2,104）。

- **技术原理**：前视摄像头 + IMU/GPS + CAN 数据送入神经网络策略输出转向与油门，控制端由 C 语言编写的 safety 层与 panda 接口在硬件层做限幅与校验，遵循 ISO 26262 思路；仓库同时提供软件在环（每 commit 跑测试）与硬件在环（设备上持续回放路线）两套验证。
- **硬件平台**：官方设备 comma four / comma 3X / chestnut（自带摄像头、IMU、CAN 接口），也可在自备硬件上自行部署；社区另有 10 台设备组成的测试柜连续回放真实路段。
- **最终效果**：325+ 车型可即插即用获得车道保持与自适应巡航；MIT 许可、代码与训练数据闭环全部开源，但官方明确标注为研究用途的 alpha 软件。

## 3. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) — 把大模型拆到 GPU/内存/SSD 三层跑
**一句话摘要**：开源推理引擎，把 MoE 模型的专家按热度分层放显存、内存和 NVMe，让普通 Mac/PC 也能跑前沿开源大模型（24,073 star）。

- **技术原理**：超稀疏 MoE 每 token 仅激活约 5% 专家，引擎按激活频率做三层缓存，并在每个 token 前预测、预取即将用到的专家从 SSD→RAM→VRAM 上行；下载模型时针对本机芯片自动编译调优 kernel，并为每个模型匹配最优投机解码草稿模型。
- **硬件平台**：Apple Silicon、NVIDIA、AMD、Intel GPU 或纯 CPU；macOS / Windows / Linux（桌面版、CLI、Docker）。VRAM 至少要装下活跃专家，PCIe 5.0 NVMe 决定溢出到磁盘部分的速度。
- **最终效果**：官方基准覆盖 Mac mini M5 Pro、RTX 3090、DGX Spark、RTX 5090 的 decode 速度；权重只读流式读取不产生闪存磨损，KV 内存按会话空闲动态收缩，本地零 token 成本（Apache 2.0）。

## 4. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) — 自主红队攻击链智能体
**一句话摘要**：不是"跑个 nmap 写报告"的扫描器，而是在 Kali 沙箱里用持久化 tmux 会话操作 msfconsole、sliver、evil-winrm 等交互式工具，自动走完侦察→利用→提权→横向→C2 的攻击链（22,198 star，本周 +8,514）。

- **技术原理**：Python LangGraph 编排多角色智能体（侦察/利用/分析/修补）并保存可持久化的执行状态，Neo4j 存攻击链知识图谱；命令行通过 Docker socket 下发到独立 `sandbox-net` 网络中的 Kali 沙箱，与 `decepticon-net` 管理面隔离；对交互式提示做自动检测并补发后续命令。
- **硬件平台**：任意可跑 Docker Compose v2 的机器——macOS（Apple Silicon / Intel）、Linux（amd64 / arm64）、Windows（原生 PowerShell 或 WSL2 上的 Ubuntu / Kali）；Rust 运行时目前是可选源码预览。
- **最终效果**：一条命令拉起 Neo4j + 沙箱 + CLI 后即可交付完整攻击链演练；路线图把"攻击→防守→验证"的 Offensive Vaccine 闭环作为下一步，用同一套发现驱动防御加固。

## 5. [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) — 为 AI 训练/推理重造的分布式文件系统
**一句话摘要**：基于 SSD 与 RDMA 的解耦式存储层，用一个共享文件系统同时承接数据准备、随机读 dataloader、并行 checkpoint 和 KVCache（11,865 star，本周 +830）。

- **技术原理**：元数据服务无状态、后端挂事务型 KV（FoundationDB）；数据面用链式复制 CRAQ 保证强一致，读写分散到上千块 SSD；提供 FUSE 与用户态零拷贝 USRBIO 环形队列接口，vnext 分支新增纠删码与直连 chunk API 的 KVCache 客户端。
- **硬件平台**：单存储节点 96 核 CPU、12×96 GB DDR5-6400、20×30.72 TB PCIe 5.0×4 SSD、2×400 Gbps RDMA 网卡；要求 x86_64 支持 SSE4.2/AVX2，或 ARMv8-A + LSE。
- **最终效果**：240 节点生产集群日均读带宽 0.96 TiB/s、峰值 4.67 TiB/s；300 节点 KVCache 实例存约 100 PiB，日均读 6.3 TiB/s、中位读延迟 14.7 ms，缓存命中率约 95%–97.6%。

## 6. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) — 让编码智能体拍发布短片
**一句话摘要**：给智能体一段 brief，它写脚本、做动效、配乐、剪节奏并自检导出，交付影片同时交付可改的源码（9,705 star，本周 +6,203）。

- **技术原理**：以 Skill 形式封装"导演方法论"——按时长排练文案、字幕基线/轮廓/字距的运动规范、8 种合成转场、配乐试听与节奏审查脚本；渲染落到本地 Python（Skia、uharfbuzz、OpenCV）与 FFmpeg libx264，另提供 Remotion 套件；`evals/studio.py` 做隔离环境回归。
- **硬件平台**：任意能跑 Python 3.10+ 与 FFmpeg 的本机（含 Apple Silicon 与普通 x86 笔记本），无云端渲染依赖；默认输出 1920×1080@60fps。
- **最终效果**：一分钟 1080p60 带解说、音效与字幕的发布片可全自动产出，改一个颜色变量即可重渲单帧校验，产物是可直接二次编辑的工程而非黑盒视频。

## 7. [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) — 给智能体补上自家 API 的知识
**一句话摘要**：Google 官方把 Gemini API/SDK 的最新用法（含实时音视频、视频生成、世界模型）打包成 Skill，喂给任意编码助手（7,679 star，本周 +2,247）。

- **技术原理**：Skill 是轻量上下文包，按需注入模型训练截止之后才出现的 API 细节与最佳实践（如 thought signatures、Live Interactions 的 WebRTC/WebSocket 通道、临时鉴权 token），绕开模型对自身 SDK 的知识盲区。
- **硬件平台**：无本地算力要求，纯提示层方案；可装进 Claude Code、Cursor、Codex、Antigravity、Context7/Vercel skills CLI。
- **最终效果**：官方评测中生成符合最佳实践的 API 代码正确率提升到 Gemini 3 Flash 87%、Gemini 3.1 Pro 96%。

## 8. [mattpocock/skills](https://github.com/mattpocock/skills) — 把工程师的 `.agents` 目录公开
**一句话摘要**：作者直接开源自己日常使用的智能体技能目录，是本周"技能包"类项目里累计 star 最高者（355,012 star，本周 +7,815）。

- **技术原理**：以纯 Shell + Markdown 组织可复用的操作指令与脚本，靠约定目录被各家智能体自动发现，无需插件运行时或额外依赖。
- **硬件平台**：与平台无关，跟随宿主机上的编码助手运行。
- **最终效果**：把个人的提示词工程沉淀成可 diff、可版本化、可协作的工程资产，而非散落在聊天记录里的临时指令。

## 本周趋势点评

本周榜单的重心从"生成内容"转向"重写基础设施"：Rust 重做的系统工具、按硬件层级调度的本地推理引擎、为 KVCache 重新设计的分布式文件系统，都在用更底层的工程手段换取可量化的延迟与带宽收益。与此同时，openpilot 这类"感知到控制"的端到端视觉栈持续走高，说明视觉模型的价值正从离线指标转向真实设备上的闭环表现。两条线共同的落点仍是硬件——谁能在有限的显存、SSD、网卡与车载算力上把调度做到极致，谁就掌握了下一轮体验差距的来源。
