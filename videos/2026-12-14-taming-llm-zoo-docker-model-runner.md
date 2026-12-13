# Taming the LLM Zoo with Docker Model Runner：把 AI 模型当容器管（FOSDEM 2026）

- 📹 视频直链：https://video.fosdem.org/2026/ud2120/VGXWNS-taming_the_llm_zoo_with_docker_model_runner_inference_with_oci_artifacts_llama_c.av1.webm
- 📄 来源页面：https://archive.fosdem.org/2026/schedule/event/VGXWNS-taming_the_llm_zoo_with_docker_model_runner_inference_with_oci_artifacts_llama_c/
- ⏱ 时长：22 分 40 秒（1359 秒）｜讲者：Eric Curtin、Dorin Geman（Docker，AI Plumbers devroom，UD2.120 Chavanne）

## 📺 视频讲了什么

Docker 官方介绍 **Docker Model Runner（DMR）**——把"跑本地大模型"变成和 `docker run` 一样的体验：模型不再从 Ollama/HuggingFace 专属仓库下载散装大文件，而是打包成 **OCI artifact（OCI 制品，即符合容器镜像开放标准的归档包，任何容器 registry 都能存取）**，用 `docker model pull/run` 拉取和推理。核心主张是"把容器生态那套可复现、可移植、可隔离的工程纪律带给 AI 模型"：本地笔记本、云端、边缘用同一个模型制品，推理引擎（llama.cpp / vLLM）可插拔，GGUF 自动路由给 llama.cpp、safetensors 自动路由给 vLLM。演讲后半程展示了 Docker Compose 里声明模型、Docker Desktop GUI 集成，以及 **vllm-metal**（Docker 与 vLLM 社区合作的 Apple Silicon 插件，让 Mac 也能跑 vLLM）。

## 🔑 关键内容

1. **为什么不用 Ollama/HF 专属仓库**（画面幻灯片原文）：单点故障、敏感模型必须放公网、跨公网推拉更贵、供应商锁定、 bespoke 仓库是"新问题新造轮子"。替代方案：任意 OCI registry——Docker Hub、GitHub registry、或公司内网 registry。画面给出关键数字：**98% 的 Fortune 500 软件公司已有内部 OCI registry**（行业数据，讲者引用），意味着模型分发可以直接复用现成基础设施，不用新买 license。
2. **Agent 安全架构图**（画面，署名 Mahmoud Rabie）：针对 OpenClaw 这类"能接管你消息应用的本地 Agent"，架构图强调 "Your Data. Your Hardware. Your Rules. Runs Locally."——Agent 控制面通过 localhost API 连到 DMR 隔离容器里的模型，模型权重从 Docker Hub/HF 以 OCI artifact 拉取，数据不出机器。讲者原话：搞 Agent 请一定容器化你的负载（seccomp、namespaces、cgroups 限制 Agent 能做什么）。
3. **CLI 演示**（画面终端实录）：`docker model search` 同时搜 Docker Hub 和 HuggingFace（`hf.co/` 前缀），`docker model pull hf.co/unsloth/Gemma3-120M-Instruct-GGUF` 按层拉取（11.36kB/188.90kB/6.144kB），`docker model run ministral3` 进入交互对话。子命令全家福：delete/df/inspect/list/package/pull/push/rm/run/search/status——和 `docker image` 几乎一一对应。
4. **llama.cpp vs vLLM 平台对比表**（画面）：llama.cpp = 单用户单流、低延迟、启动快、C++、面向嵌入式（"能跑在计算器上"）；vLLM = 多用户多流、高吞吐、启动慢（要预热）、Python、面向数据中心（讲者玩笑"Big Fat SW and HW"）。中间地带（NVIDIA DGX Spark 边缘盒子）被画了个红问号——引擎选择仍是空白。DMR 的策略是混合路由：GGUF→llama.cpp，safetensors→vLLM，用户无感。
5. **vllm-metal 架构**（画面分层图）：vLLM Core（Engine/Scheduler/API Server）→ vllm_metal 插件层（MetalPlatform/MetalWorker/MetalModelRunner）→ 双后端：MLX（主推理：SDPA Attention、RMSNorm、RoPE、Cache Ops）+ PyTorch（模型加载/HF 权重转换/Tensor Bridge）→ Apple Silicon 统一内存。效果：$700 的 Mac mini 也能跑 vLLM。
6. **可观测性彩蛋**：`docker model requests --model ministral3 | jq .` 输出每次推理请求的完整 JSON 审计记录（含 prompt、user_agent、时间戳）；Desktop GUI 的 Requests 面板显示 ministral3 实测 **49.0 tokens/sec**、context 6/4096。API 兼容三套协议：OpenAI（事实标准，OpenCode 等）、Ollama（Open WebUI、AnythingLLM）、Anthropic Messages（Claude Code）——客户端代码零改动即可切换模型。

## 🛠 值得学的点（写给转 AI Infra 的 Java 工程师）

1. **"模型即制品"是 Maven 思维的直接平移**：你熟悉 `mvn deploy` 把 jar 推到公司 Nexus；DMR 把 GGUF/safetensors 推到公司 OCI registry，`docker model pull` 就是 `mvn dependency:resolve`。企业落地私有 LLM 时，这是现成的供应链治理路径（签名、漏洞扫描、内网分发全部复用容器那套）。
2. **推理引擎选型口诀**：单用户交互/边缘 → llama.cpp（低延迟快启动）；多租户服务/高并发 → vLLM（continuous batching + PagedAttention 换吞吐）。这和你选 Tomcat 还是 WebFlux 是同一种权衡：延迟 vs 吞吐。
3. **`docker model requests` 的请求审计思路**值得抄进自建 Agent 平台：每个 LLM 调用落一条结构化 JSON 记录，调试 Agent"它到底给模型发了什么 prompt"时是救命的。

## ⚠️ 局限

- 音频无法直接听取，内容基于官方 VTT 字幕（语音转写有错别字，如 "Docker Model Runner"被转成 "Dr. Moder Ranner"，已按画面校正）+ bl vision 逐帧读幻灯片交叉验证。
- Docker Desktop GUI 截图里的小字（个别模型参数量/体积数字）分辨率不足，vision 标注"屏幕模糊"，未采信。
- 字幕显示原定 hands-on demo 因时间不够跳过（"we don't have time for the hands-on"），实际没有现场跑 Compose 部署。
- AMD MI300X 上 vLLM 是否能用，现场提问没有得到确定答案（讲者：只在 CUDA 上测过，欢迎社区贡献）。

## 🖼 关键截帧（ffmpeg 从 HTTPS 直链远程抽取，1920x1080，逐帧 vision 核对与内容匹配）

![本地 Agent 安全架构图](assets/2026-12-14/taming_500.jpg)
*"OpenClaw is scary" 架构图：Agent 控制面 ↔ localhost API ↔ DMR 隔离容器内模型，数据不出机器*

![search/pull 演示](assets/2026-12-14/taming_600.jpg)
*"Get 'em" 页：docker model search 同时搜 Docker Hub 与 HuggingFace，pull 按层拉取*

![Docker Compose 声明模型](assets/2026-12-14/taming_905.jpg)
*Compose YAML：services 通过 models 引用 llm 与 embedding-model，可配 context_size 和 runtime_flags*

![Docker Desktop GUI](assets/2026-12-14/taming_950.jpg)
*Docker Desktop 新增 Models 页：本地模型的量化方式、参数量、大小一览*

![Platforms 对比表](assets/2026-12-14/taming_1130.jpg)
*MacBook Pro M4（llama.cpp）vs DGX Spark（红问号）vs H200（vLLM）三平台对比*

![vllm-metal 架构](assets/2026-12-14/taming_1225.jpg)
*vllm-metal 分层图：vLLM Core → 插件层 → MLX + PyTorch 双后端 → Apple Silicon 统一内存*
