# 用 NVIDIA Dynamo 给 LLM 推理服务加速（FOSDEM 2026 AI Plumbers）

- **视频直链**：https://video.fosdem.org/2026/ud2120/Z7LBYT-supercharging_llm_serving_with_dynamo.mp4
- **来源页面**：https://fosdem.org/2026/schedule/event/Z7LBYT-supercharging_llm_serving_with_dynamo
- **讲者**：Piotr Tarasiewicz（NVIDIA，主攻 disaggregated serving，也是 vLLM 贡献者）
- **时长**：约 18 分 28 秒（FOSDEM 2026-01-31，AI Plumbers devroom）

## 📺 视频讲了什么

Dynamo 不是推理引擎，而是**架在 vLLM/SGLang/TensorRT-LLM 之上的数据中心级分布式推理框架**（Rust 内核 + Python API，200+ 贡献者开源），解决"单引擎很快，但几百块 GPU 一起跑时路由、KV 缓存传输、扩缩容、容错全是坑"的系统问题。三招：按 KV 缓存命中率+负载智能路由；Prefill/Decode 分离部署；KV 缓存四级内存下沉避免重算。幻灯片讲解 + 官方基准图，无现场 demo。

## 🔑 关键内容（画面识别 + VTT 字幕交叉核对）

1. **规模为何难**（画面）：真实数字——288 GPU（4×12 GB200）、24 副本、103k 在途请求、3.7k req/s、2.21M output tok/s，且任何部件随时会死。
2. **Router 成本公式**（画面 09:45，最干货一页）：`cost = overlap_weight × prefill_blocks + decode_blocks`；KVIndexer 追踪前缀缓存在哪个 worker，SlotManager 追踪负载（571 vs 4122 块），加权选落点。Baseten 案例：Qwen3 480B Coder 开 KV routing 后 TPS 43.39→69.92（官方口径"2x faster"）。
3. **PD 分离消息流**（画面 11:00）：Router 选 prefill worker（max_tokens:1 只算上下文）→携 kv-transfer-params 转发 decode worker→经 NIXL 远程读 KV 块→通知 prefill 释放；NIXL connector 已与 Red Hat 合作合入 vLLM。
4. **KVBM 分层缓存**（画面 13:36）：逐出的 KV 块沿 GPU显存→主机内存→SSD→网络存储下沉；Qwen3-8B、20K 上下文实测 TTFT 改善 55+%——生产 vLLM 高负载下 TTFT 恶化到 30 秒级，vLLM+KVBM 稳在约 0.6 秒。理由：prefill 注意力代价随输入长度平方增长，读盘也比重算便宜。
5. **Planner+Grove**（画面）：离线 AI Configurator 模拟最优配置（终端截图"1.79x better"），运行时按 SLA（TTFT 50ms/ITL 5ms 目标线）预测负载自动伸缩；Grove 做 K8s 多节点 gang scheduling，落到 GB200 NVL72 拓扑。组件可拆出单用（如插进 Red Hat llm-d），每个组件本质是"多入单出 async generator"。

![InferenceMAX 基准：要右上角](assets/2026-12-12/dynamo-inferencemax.jpg)
![Dynamo 组件总架构图](assets/2026-12-12/dynamo-arch-components.jpg)
![Router 成本公式](assets/2026-12-12/dynamo-router-cost.jpg)
![KVBM 20K 上下文 TTFT 改善 55+%](assets/2026-12-12/dynamo-kvbm-ttft.jpg)

## 🛠 值得学的点（写给想转 AI Infra 的 Java 工程师）

1. **引擎之上的系统层才是主战场**：路由（缓存亲和性）、跨节点状态传输（KV cache ≈ 超大号的有状态 session）、按 SLA 伸缩——与你熟悉的微服务治理同构，只是状态量级完全不同。
2. **缓存分层思想可直接抄**：KVBM 的"逐出≠丢弃，按热度下沉"就是堆内缓存→堆外→Redis→DB 多级缓存的翻版；"重算平方代价 vs 读盘线性代价"的 trade-off 判断适用于一切缓存设计。

## ⚠️ 局限

- 无现场 demo，AIPerf/AIConfigurator 均为终端截图，小字数值以截图印刷为准。
- VTT 为机器转写，专有名词错漏严重（vLLM→"Viel LOM"、NIXL→"nixel"），已按上下文纠正，口述细节可能有偏差。
- InferenceMAX 曲线读数（约 10–11k tok/s/GPU）为视觉估读，精确值需查 SemiAnalysis 原报告。
