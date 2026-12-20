# OneAI：用 OpenNebula 把"模型仓库→GPU 推理服务"做成一条 CLI 命令

- 🎬 视频直链（AV1/WebM，76.8 MB）：https://video.fosdem.org/2026/ud2120/7PAYWS-oneai_an_open-source_framework_for_managing_ai_models_at_scale.av1.webm
- 📄 来源页面：https://fosdem.org/2026/schedule/event/7PAYWS-oneai_an_open-source_framework_for_managing_ai_models_at_scale
- ⏱ 时长：约 17 分 45 秒（ffprobe 实测 1065s）｜🎤 讲者：Daniele（OpenNebula 创新团队软件开发者）
- 🏷 会场：FOSDEM 2026 · AI Plumbers devroom（UD2.120）

## 🎯 30 秒版本

OneAI 是 OpenNebula（一个 15 年历史的开源 IaaS 云平台，全球 5000+ 私有云在用）上正在开发的 AI 模型管理框架：一条 `oneai run --model Qwen/Qwen2.5-14B-Instruct ...` 命令，就能从 Hugging Face 拉模型元数据、把权重放进共享存储、起一台带 GPU 直通的 VM 跑 vLLM、暴露 OpenAI 兼容 API。它解决的不是"怎么跑得快"，而是"多团队共用一批 GPU 服务器时，怎么不重复下载几百 GB 权重、不改客户端代码"。项目还在开发中，将随未来 OpenNebula 版本发布。

## 📺 视频讲了什么

讲者先介绍 OpenNebula 的定位：开源的虚拟基础设施管理器（VIM），类似轻量版 OpenStack，不需要 K8s 也能多租户运行。然后讲 AI Factory 概念——你有 GPU/网络/存储，需要把它们切成隔离的租户环境。OneAI 要解决的痛点是三连问：模型发现（我的模型放哪？）、存储（每个 100GB+ 的权重不能每台 VM 下载一遍）、部署（部署完客户端代码要不要改？）。答案是三根支柱：HF Hub Marketplace（只存元数据的目录）、SharedFS Datastore（共享文件系统当 VM 磁盘，权重下载一次全集群复用）、推理服务层（VM 里跑 vLLM，PCI 直通 GPU，对外 OpenAI 兼容端点）。原定 6 分钟 demo 因笔记本故障取消，改为逐条讲解命令参数和 curl 示例。

## 🔑 关键内容

**1. 元数据优先的 Marketplace（画面+口述）**
从 Hugging Face 公有/私有 collection 导入时只拉元数据（vision 转录的实际字段：`METADATA_ONLY=YES`、`MODEL_ID=Qwen/Qwen2.5-14B-Instruct`、`TASK=text-generation`、`LICENSE=apache-2.0`），权重"物化"推迟到第一次部署。类比：先建图书馆索引卡片，有人要借才去买书——书买回来后放公共书架（SharedFS），后面所有人直接借。

**2. SharedFS Datastore：目录即镜像（画面+口述）**
OpenNebula 传统 datastore 里 image 是磁盘文件；SharedFS datastore 把共享存储上的**目录**直接当 image 用，VM 经 virtiofs 挂载（Q&A 确认）。架构图显示 Image 1 (Model Directory) 和 Image 2 (Engine Directory) 分别挂载进 VM Instance 1/2/3——模型文件和推理引擎解耦成两块"盘"，一份权重服务 N 台 VM。研究所/公司已有的高性能存储（NFS/Lustre 等）可直接复用，省一笔下载时间和存储成本。

**3. 一条命令的完整链路（画面：`oneai run` 参数页 + 口述）**
CLI 生成 VM template → OpenNebula 调度到满足 GPU 数量/型号要求的 host → 挂模型盘 + 引擎盘 → PCI passthrough 把 GPU 直通给 VM → 起 vLLM → 暴露端点。参数包括 `--model`、`--inference-engine`（当前仅 vLLM）、`--network`、`--cpu`、`--memory`、`--gpu-count`、`--gpu-type`。**不需要外部调度器**——OpenNebula 自己按 GPU 可用性选 host。无 GPU 时回退 CPU 推理。

**4. 验证命令（vision 逐页转录的实证页）**
`curl http://10.0.1.104:8000/v1/completions`，body 为 `{prompt: "What is OpenNebula?", max_tokens: 50, temperature: 0.7}`，标准 OpenAI 格式——客户端只需改 base URL。讲者特意点出：这对 MCP server / 自动化工作流友好，因为接口是事实标准。

**5. 现状与短板（口述，诚实声明）**
- OneAI + SharedFS datastore **仍在开发中**，未随当前版本发布；
- 推理引擎只支持 vLLM，Q&A 有人问能不能支持 llama.cpp 之类 CPU 友好引擎（很多旧集群 GPU 很弱），讲者答"计划中，现在不行"；
- 演讲最后强调"same results"：与手动流程（marketplace 导入→datastore 导入→改 VM template→实例化→挂盘）产出一致，CLI 只是把五六步手工操作自动化。

![Pillar 2: SharedFS Datastore 架构图（9:00 处截帧，vision 核对）](assets/2026-12-21/oneai-540.jpg)
![OneAI: The Solution——三支柱总览（5:00 处截帧，vision 核对）](assets/2026-12-21/oneai-300.jpg)
![GPU Scheduling——调度与 PCI 直通页（11:00 处截帧，vision 核对）](assets/2026-12-21/oneai-660.jpg)

## 🛠 值得学的点（写给想转 AI Infra 的 Java 工程师）

1. **"元数据先行、物化延迟"是重资产管理的通用模式**。Marketplace 只存 KB 级文本、部署才拷 GB 级权重——等价于 Java 世界 Maven 仓库的 pom（元数据）与 jar（artifact）分离，或 JPA 的懒加载。凡是"目录很大、单体很重、复用很多"的系统（模型、镜像、数据集）都适用。
2. **把共享存储抽象成"目录即镜像"降低了整个系统的耦合**：模型盘和引擎盘分开挂载，意味着升级 vLLM 版本不用碰权重文件，换模型不用重打引擎。类比微服务里把配置中心与二进制分离部署。
3. **OpenAI 兼容 API 已成事实上的"JDBC"**：不管底层怎么折腾，客户端零改动。做 infra 产品时，优先适配既有生态接口而不是发明新协议，是采用率的第一杠杆。

## ⚠️ 局限

- 内容基于官方 VTT 字幕全文（去时间轴后约 1.6 万字符）+ bl vision 逐页幻灯片转录（19 页，含架构页组件名、marketplace 字段、curl 命令原文）交叉核对；讲者带意大利口音，VTT 个别词转写混乱（如 "OpenNebula" 多处误作 "open able/OpenNable"），已按上下文和 vision 幻灯片纠正。
- 原定 demo 因讲者笔记本故障未演示，视频里没有真实运行画面，性能/易用性数字全无——项目成熟度只能以"开发中"判断。
- vision 输出尾部（Slide 1-9 的逐页细节）被工具截断，仅拿到 Slide 17-19 全文和三大支柱汇总；前半部分幻灯片内容以 VTT 口述为准。

## 🧠 关键概念表

| 术语 | 白话解释 | 为什么重要 |
|---|---|---|
| OpenNebula | 开源私有云管理平台（虚拟化基础设施管理器），比 OpenStack 轻 | OneAI 的底座，负责调度和多租户 |
| VIM | Virtual Infrastructure Manager，管"哪台物理机跑哪个 VM" | 理解 OneAI 不需要 K8s 的原因 |
| PCI passthrough | 把物理 GPU 整卡直通给一台 VM 独占 | VM 里跑 vLLM 能拿到接近裸机性能 |
| virtiofs | VM 与宿主机共享文件系统的高性能方案 | SharedFS 权重复用的挂载通道 |
| vLLM | 主流开源 LLM 推理引擎 | OneAI 当前唯一支持的引擎 |
| OpenAI 兼容 API | 与 OpenAI 接口格式一致的 REST 端点 | 客户端只改 URL 即可迁移 |
