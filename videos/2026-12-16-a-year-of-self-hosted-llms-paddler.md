# 自托管 LLM 一年实战：Paddler 从负载均衡器长成"推理平台"

- **视频**：From Infrastructure to Production: A Year of Self-Hosted LLMs（FOSDEM 2026，AI Plumbers devroom）
- **直链**：https://video.fosdem.org/2026/ud2120/PD8WGF-from_infrastructure_to_production_a_year_of_self-hosted_llms.av1.webm（av1.webm 76MB，另有 mp4 420MB）
- **来源页**：https://fosdem.org/2026/schedule/event/PD8WGF-from_infrastructure_to_production_a_year_of_self-hosted_llms/
- **讲者**：Mateusz Charytoniuk、Gosia Zagajewska、Luiz Miguel（Intentee / Paddler 团队）
- **时长**：约 19 分 5 秒（VTT 字幕末条 19:00）

## 📺 视频讲了什么

去年他们在 FOSDEM 首发了 Paddler——一个开源的 llama.cpp 负载均衡器（把用户请求分给多台跑模型的机器）。一年后的今天，Paddler 已经不只是"分流的"：llama.cpp 被整个**烤进了单个二进制**里（不再依赖 llama-server 的 HTTP 接口），还长出了 Web 管理面板、模型加载、采样参数最佳实践集成。演讲后半段回答了更实际的问题：**什么时候值得自托管 LLM**（成本可预测、数据隐私、延迟可控、不被厂商静默更新坑），并用两个真实项目演示——静态站点生成器 PoET（内置 MCP server，用本地小模型做文档一致性检查）和一个基于 Fire SPARQL 研究的无代码工具（用户说自然语言 → 微调过的 8B 模型翻译成 SPARQL 查询）。

## 🔑 关键内容

**1. 为什么把 llama.cpp 从"外挂"改成"内置"**（画面：Page 6 "LLAMA-SERVER REWRITE" 幻灯片，红色手绘羊驼）
- **语义化版本**：llama.cpp 是滚动发布，生产部署没法锁版本；Paddler 需要固定某个 llama.cpp 快照，用自己的 semver 发版。
- **摆脱调试接口依赖**（画面：Page 7 直接截了 llama.cpp 官方文档）：llama-server 的 `GET /slots` 接口官方文档写着 "intended for debugging... strongly advise against enabling it in production"——但 slots 状态恰恰是负载均衡最需要的信息，所以干脆重写。
- **重写 slots**：llama.cpp 上游一度想废弃 slots 特性（把上下文内存切成多份并发处理请求的机制），Paddler 生产重度依赖，于是自己接管实现。

**2. 管理面板长什么样**（画面：Page 9-12，均为 Web UI 截图/线框）
- Dashboard 显示 Management addr `127.0.0.1:8989`、Inference addr `127.0.0.1:8881`、缓冲队列 11/30、单请求超时 30s，每个 agent 卡片显示模型文件和 slots 占用（2/2/2、4/4/4）。
- Model 页可以直接贴 HuggingFace URL 加载 GGUF，内置推理参数表（CONTEXT_LENGTH、N_GPU_LAYERS、TEMPERATURE=0.7、TOP_K=20、REASONING_BUDGET=512 等），并**集成了模型作者推荐的采样参数**——画面里 Qwen3 的 Best Practices 原文照抄：thinking 模式 T=1.0/TopP=0.95/TopK=20/PresencePenalty=2.0，"DO NOT use greedy decoding"；non-thinking T=0.7/TopK=20/TopP=0.8/PresencePenalty=1.5。
- Prompt 页能直接试聊（演示问"怎么让猫开心"），thinking 阶段渲染成"书页边注"样式。

**3. 云上部署与多云**（画面：Page 5，AWS EC2 Image Builder 控制台真实截图，paddler-image 管线 5 个版本 4 Available / 1 Failed）
- 用 StatsD 指标喂 CloudWatch 规则做 GPU 实例自动伸缩；balancer 放 AWS、agent 放 OVH 的多云混搭也支持。
- 团队本地玩法：Gosia 的 Mac 统一内存大，能加载更大模型，就给她 Mac 分 8 个 slots 当集群节点。

**4. 自托管什么时候划算**（资料补充：GitHub intentee/paddler，~1700 star，Apache 2.0）
- 大模型对标商业 API 时前期硬件成本高，要有规模才省；**专用小模型立刻省**，且成本完全可预测。
- 医疗等强隐私行业、需要 grammars（约束模型输出格式的语法采样）的场景、不想被厂商模型静默更新坑的产品，都是自托管主场。
- Fire SPARQL 案例：研究者用 70B 模型造数据、微调 8B 模型跑生产——小模型+输出约束，商业 API 反而做不了这么稳。

**5. 路线图**（画面：Page 14 "DESTINATION FUTURE"）：多模态（llama.cpp 上游已实现，待移植）、更多 API 兼容端点（标了 "GOOD 1st ISSUE"，欢迎贡献）、浏览器 agent（集群里一部分 agent 跑在浏览器端）。

![Paddler 封面页](assets/2026-12-16/paddler_60.jpg)
![AWS EC2 Image Builder 管线截图](assets/2026-12-16/paddler_240.jpg)
![Dashboard 管理面板](assets/2026-12-16/paddler_420.jpg)
![Paddler 官网 Keep AI on your own servers](assets/2026-12-16/paddler_600.jpg)
![What are we Building Next：PoET](assets/2026-12-16/paddler_780.jpg)
![Exhibit 2: Fire SPARQL](assets/2026-12-16/paddler_960.jpg)

## 🛠 值得学的点（给想转 AI Infra 的 Java 工程师）

1. **负载均衡 LLM ≠ 负载均衡 Web 服务**：Nginx 那套 round-robin/least-conn 对 llama.cpp 无效——推理请求是长任务、按 slots（并发上下文槽位）消耗显存。Paddler 的"slot 感知 + 请求缓冲（可从 0 实例冷启动扩容）"是 LLMOps 的核心模式，等价于 Java 世界里连接池感知的路由，但状态重得多。
2. **单二进制 + 内嵌引擎的运维哲学**：与其集成一个滚动发布、接口标着"仅供调试"的上游服务，不如 fork 关键部分内嵌进自己二进制锁快照。这和 Spring Boot fat-jar 的思路一脉相承——部署可预测性优先。
3. **小模型 + 微调 + 语法约束是产品的护城河**：Fire SPARQL 用 8B 微调模型干 70B 的活，输出还被 grammar 严格约束。想验证自托管价值，从"一个窄任务的小模型"开始，别从"私有 ChatGPT"开始。

## ⚠️ 局限

- 音频不可听，全靠官方 VTT 字幕；转写错词多（Paddler→"Padler/Parallel"、llama.cpp→"Lama Cvp"、Fire SPARQL→"Fire Sparkle"、HuggingFace→"hugging phase"），已用 GitHub README 和 vision 读屏校正，但个别口语细节可能有偏差。
- vision 逐页读了全部 22 页幻灯片（含 UI 截图文字），但 Page 8 用户评论、Page 10 参数表等小字仅摘录可见部分。
- Q&A 只有 1 分钟且提问内容未听清（字幕无有效转写）。
