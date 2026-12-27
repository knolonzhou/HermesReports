# NVIDIA Dynamo：数据中心级 LLM 推理服务的"调度中枢"（FOSDEM 2026）

- **视频**：[Supercharging LLM serving with Dynamo](https://mirrors.dotsrc.org/fosdem/2026/ud2120/Z7LBYT-supercharging_llm_serving_with_dynamo.av1.webm)（FOSDEM 2026，AI Plumbers devroom，UD2.120，18:28，av1.webm 68MB）
- **来源页**：[archive.fosdem.org/2026/schedule/event/Z7LBYT-supercharging_llm_serving_with_dynamo](https://archive.fosdem.org/2026/schedule/event/Z7LBYT-supercharging_llm_serving_with_dynamo/)
- **讲者**：Piotr Tarasiewicz（NVIDIA 高级软件工程师，主攻 Dynamo 的 PD 分离 serving，也向 vLLM 贡献代码）

## 📺 视频讲了什么

Dynamo 是 NVIDIA 开源的**推理服务编排框架**（github.com/ai-dynamo，主仓 5.8k star、200+ 贡献者）：它自己不跑模型，而是骑在 vLLM、SGLang、TRT-LLM、llama.cpp 这些推理引擎**之上**，负责大规模分布式场景下的路由、PD 分离、KV Cache 搬运和弹性伸缩。20 分钟讲完整个组件栈：为什么 288 张 GPU 的集群"有好模型还不够，还得有好系统"。

## 🔑 关键内容

**画面里看到的（VTT 字幕全文 + 5 帧 vision 逐字转录交叉核对）：**

- **规模参照系**（幻灯片原文，SemiAnalysis inferenceMAX 基准，DSR1 FP4 跑在 4×72 台 GB200 上）：103k 并发请求、24 个模型副本、**288 GPU**、3.7k 请求/秒、2.21M output tokens/s。横轴=每用户 tokens/s（体验），纵轴=系统总 tokens/s（成本），目标是右上角。
- **PD 分离**（Prefill-Decode Disaggregation：预填充阶段算 prompt 上下文是 compute-bound，解码阶段逐 token 生成是 memory-bound，两种负载特性完全不同所以分开部署、独立扩缩）——但分离带来一堆新问题：请求要在 prefill/decode worker 间路由、KV Cache（推理时存下的中间结果）要跨节点传输、单副本可能横跨 8~16 节点导致故障域巨大。
- **Router**（幻灯片逐字转录）：两个核心数据结构——`KVIndexer` 追踪"哪段 prefix 缓存在哪个 worker"（`Fix my broken code` → worker A），`SlotManager` 追踪各 worker 忙碌度（active blocks 数）；两者加权组合决定路由目标，权重可调，也可退化为 round-robin。效果：客户反馈 TTFT（Time To First Token，首 token 延迟）大幅改善。
- **KV Cache 全链路**：NIXL（NVIDIA Inference Xfer Library，点对点传输库，区别于集合通信的 NCCL）负责 GPU↔GPU、GPU↔主机内存、↔本地/网络存储的搬运；**KVBM**（KV Block Manager）做分层缓存——显存放不下先降级到主机内存→本地盘→网络存储，"延长 KV Cache 寿命"。prefill 的 attention 是 O(n²) 计算，能从磁盘读回缓存仍比重算便宜。已和 vLLM（NIXL connector，与 Red Hat 团队合作）、SGLang、TRT-LLM 打通。
- **架构即插件**：整个 Dynamo 核心用 **Rust** 写、公开 API 是 Python；每个组件（router/prefill/decode/frontend）本质是"多入单出的 async generator"，任何一层都能单独拆出来用（如 Planner 已被 Red Hat 的 llm-d 拿去用）。K8s 之外的组件可替换：discovery plane 支持 etcd 甚至本地文件系统。
- **Planner + AIConfigurator + Grove**：离线先用 AIConfigurator 模拟出最优起步配置（不用 GPU）；运行时 Planner 按输入/输出长度、请求速率和延迟 SLA 动态伸缩 prefill/decode worker；**Grove**（Go 写的 K8s 增强，类似 Red Hat 的 LeaderWorkerSet）解决"多节点副本必须整组 gang-schedule"的问题，配合 Dynamo Operator 把一份 YAML（`kind: DynamoGraphDeployment`）变成 GB200 NVL72 上拓扑优化的 PodGang。

**资料补充：**

- Dynamo 于 2025 年 GTC 发布，定位对标 Ray Serve + 生产化 KV 管理；组件全家桶还包括 aiperf（压测）、ModelExpress（模型加载加速，Rust）。

![Dynamo 组件全景图](assets/2026-12-28/dyn_420.jpg)

![Router 的 KVIndexer + SlotManager](assets/2026-12-28/dyn_560.jpg)

![PD 分离的请求流：NIXL Read 拉取 KV](assets/2026-12-28/dyn_700.jpg)

## 🛠 值得学的点（写给转 AI Infra 的 Java 工程师）

1. **这就是"微服务编排"的 GPU 版**：discovery plane≈注册中心（etcd/Nacos），router≈带缓存亲和性的负载均衡（类比 Nginx sticky session，但粘的是 KV Cache 而非 cookie），Planner≈按 SLA 的 HPA。Java 里那套服务治理直觉全部可迁移。
2. **"async generator 即组件"的抽象**：Dynamo 把每个组件规约成多入单出的异步流，所以任何组件可拆可换。设计分布式系统时先想清楚统一的数据流接口，比堆功能重要。
3. **分层缓存思想通用**：KVBM 的 HBM→DRAM→本地盘→网络存储降级链，和 Caffeine 多级缓存/OS page cache 同构；"重算成本 O(n²) 时，慢速 IO 也值得"这个权衡公式记住即可复用。

## ⚠️ 局限

- VTT 为语音识别稿，错词多（"vLLM"→"Viel LOM"、"NIXL"→"nixel"、"KV cache"→"decay/cave"、"MIG"→"make"），本文已按上下文和幻灯片 OCR 校正；讲者姓名 VTT 误作 "Paul"，经官网核实为 Piotr Tarasiewicz。
- 音频未直接听（本机 vision 只处理画面）；基准数字来自幻灯片转录，未独立复验。Q&A 只有一问（Dynamo 是否 LLM 专用——答：runtime 本身不绑定 LLM，已支持多模态）。
