# Docker Model Runner：把模型当容器管，OCI 仓库当模型仓库（FOSDEM 2026）

- **视频**：[Taming the LLM Zoo with Docker Model Runner: Inference with OCI Artifacts, llama.cpp, and vLLM](https://mirrors.dotsrc.org/fosdem/2026/ud2120/VGXWNS-taming_the_llm_zoo_with_docker_model_runner_inference_with_oci_artifacts_llama_c.av1.webm)（FOSDEM 2026，AI Plumbers devroom，UD2.120，约 22 分钟，av1.webm 109MB）
- **来源页**：[archive.fosdem.org/2026/schedule/track/ai/](https://archive.fosdem.org/2026/schedule/track/ai/)（GitHub：[docker/model-runner](https://github.com/docker/model-runner)）
- **讲者**：Eric Curtin（Docker Model Runner 团队负责人，Red Hat 系开源老兵）、Dorin Geman（Docker 三年十个月，先做 Docker Desktop 底层 VM，一年前加入 DMR）

## 📺 视频讲了什么

Docker Model Runner（DMR，发布约一年）的核心主张一句话：**像对待容器一样对待 AI 模型**。模型打包成 OCI Artifact（OCI 制品，就是容器镜像那套标准格式扩展来装任意大文件），从任何 OCI 仓库拉取——Docker Hub、GitHub registry、公司内网 registry、Hugging Face 都行；命令行从 `docker run` 变成 `docker model run`，本地跑通后原样推到 Kubernetes。后半程重点讲了为什么加 vLLM 后端：llama.cpp 管本地低延迟，vLLM 管数据中心级吞吐，DMR 按模型格式自动路由（GGUF→llama.cpp，Safetensors→vLLM），还有一段关于"OpenClaw 这类 agent 很危险、请把 AI 工作负载容器化"的安全呼吁。

## 🔑 关键内容

**画面/字幕里看到的（VTT 全文 + 5 帧 vision 逐字转录交叉核对）：**

- **为什么用 OCI 仓库而不是专用模型仓库**（Eric 的原话逻辑链）：Ollama 库/HF 库这类方案有四个问题——①单点故障（仓库挂在 Cloudflare 后面，CF 挂了就拉不到模型）；②敏感模型被迫放公网（医疗数据、公司内部数据训练的模型）；③公网推大文件贵，内网推拉便宜；④厂商锁定。而模型分发本质就是"推拉几十 GB 数据"，这个问题 OCI 仓库早就解决过了。幻灯片给了个数字：**98% 的财富 500 软件公司已有内部 OCI registry**——不用新建基础设施、不用买新 license。
- **对 Ollama 的点名吐槽**（Eric 原话，挺狠）：Ollama 起初只是 llama.cpp 的包装、给了 Docker 式体验，但去年"扔掉 llama.cpp 从零自写推理引擎"，还把 GGUF 标准 fork 成只兼容 Ollama 自己的格式——"not very community friendly"。所以 DMR 幻灯片上只放 Hugging Face 不放 Ollama。
- **安全插曲**（vision 转录了整页）：标题 "OpenClaw is scary"，图是 Mahmoud Rabie 画的 agent 架构图：用户经聊天软件→Clawdbot 控制面→localhost:12434 本地 API→DMR 隔离引擎→AI 模型，四个角标着 Privacy First / Secure & Isolated / Cost Control / Your Data Your Hardware Your Rules。Eric 的呼吁：agent 时代"把钥匙交给模型"，请务必用 SELinux、namespaces、cgroups、seccomp 容器化你的 AI 工作负载。
- **平台与引擎矩阵**：DMR 跑在 Linux（Docker CE）、Windows（随 Docker Desktop，也可独立装）、macOS（随 Desktop）；硬件覆盖 CUDA、ROCm、Vulkan，还有社区贡献的 Canon(?)/MUSA 支持。引擎三选：**llama.cpp**（起步后端，全平台，GGUF）、**vLLM**（Linux→Windows→macOS；Windows 上是个 trick：vLLM 原生不支持 Windows，DMR 把它跑在 WSL2 容器里借 GPU 直通；macOS 用 Docker+vLLM 社区发起的 **vLLM Metal 插件**，底层是 Apple MLX，尚未合并）、**Diffusers**（Stable Diffusion 文生图）。字幕还提到 SGLang 也在后端概念里。
- **vLLM 幻灯片的四象限**（vision 逐字转录）：数据中心级并发（continuous batching 扛高并发不排队）、内存效率（PagedAttention 像 OS 虚拟内存一样管理显存、减少碎片）、**"Hybrid" 工作流**（DMR 智能路由：GGUF→llama.cpp 管边缘/本地，Safetensors→vLLM 管云端规模）、行业标准对齐（原生支持 Safetensors，生产管线免去量化/转换步骤）。Eric 补充的定位对比：llama.cpp"能跑在计算器上"、单流低延迟、启动飞快，适合端侧/嵌入式；vLLM 面向多用户多流最大化吞吐、启动慢但没关系。痛点：以前本地 GGUF、生产 Safetensors 是两套东西，不像容器"本地和生产同一个镜像"。
- **开发者体验**：`docker model search` 同时搜 Docker Hub 和 HF；模型成为 compose 一等公民（可配 context size、temperature、top-k 采样，应用可以"依赖一个模型"就像依赖 volume/network）；Docker Desktop 带简易 UI 和 **API recorder**——录下你的 AI 编码 agent 和 LLM 的完整交互，调试利器；API 兼容 OpenAI / Ollama / Anthropic 格式，所以 Open WebUI、OpenCode、Claude Code 都能直连。
- **Q&A**：有人问 AMD Strix Halo 上 vLLM 表现如何——答：不知道，团队没人有那台机器，"我们只测过 CUDA，欢迎社区贡献"。开源项目对长尾硬件的真实态度。

**资料补充（web_search 核实）：**

- Docker 官方文档确认三引擎分工：llama.cpp（本地开发/资源效率，GGUF 量化）、vLLM（生产/高吞吐，Safetensors，Linux+NVIDIA）、Diffusers（Stable Diffusion 文生图）；`docker model package --gguf/--safetensors-dir` 可把任意模型文件打包成 OCI artifact 推到任何兼容 registry。

![“不如就用 Docker Hub”：为什么模型分发该复用 OCI 仓库](assets/2026-12-29/vgxwns_02.jpg)

![OpenClaw is scary：agent + 本地模型的容器化安全架构](assets/2026-12-29/vgxwns_03.jpg)

![vLLM 四象限与 GGUF/Safetensors 混合路由](assets/2026-12-29/vgxwns_05.jpg)

## 🛠 值得学的点（写给转 AI Infra 的 Java 工程师）

1. **"模型即制品"是你已经会的那套**：OCI Artifact 之于模型，相当于 Maven Central 之于 jar——只是文件大到几十 GB。公司已有 Harbor/Nexus/ECR 的话，模型内网分发、版本、权限体系零新建成本；这比接一个 HF token 到生产环境干净得多。
2. **格式即路由键**：GGUF→llama.cpp、Safetensors→vLLM 的自动分流，等价于 Java 里按 content-type 选序列化器。理解"两种格式对应两种部署形态（端侧量化 vs 数据中心全精度）"就理解了本地/生产一致性问题的根源。
3. **API recorder 值得抄**：把 agent↔LLM 的请求全录下来做回放调试，相当于给 AI 应用装了 tcpdump。自研 agent 平台时这是个低成本高收益的可观测性组件。

## ⚠️ 局限

- VTT 错词极多："Docker Model Runner"→"Dr. Moder Ranner"、"llama.cpp"→"Lambda CPP/Lamissy P"、"Hugging Face"→"hooking face/hacking phase"、"GGUF"→"G-G-G-WF/GJWF"、"Safetensors"→"safe tensors"、"WSL2"→"WLL2"、"OpenClaw"→"open claw/loop and claw"，本文已按上下文与 Docker 官方文档校正；幻灯片 vision 转录中 "Canon(?)/MUSA" 硬件名不确定（推测为寒武纪 CN 系或 Moore Threads MUSA，未经证实）。
- 音频未直接听；Eric 提到"上一场 multimodal 演讲"的引用内容无法从本片核实。
- vLLM Metal 插件"尚未合并"是演讲时点状态，现状可能已变。
