# Deep Dives · 深度技术长文索引

每周一篇万字级深度长文，面向 3-5 年经验工程师。选题结合当周日报热点，所有数据核对一手来源。

| 日期 | 主题 | 关键词 |
|---|---|---|
| [2026-10-26](2026-10-26-mcp-ecosystem-deep-dive.md) | MCP 生态全景 2026：无状态革命、Tasks 长任务与安全攻防的生产落地指南 | MCP 2026-07-28 spec · MRTR · Tasks 扩展 · SDK v2 迁移 · Spring AI · OWASP MCP Top 10 |
| [2026-11-02](2026-11-02-llm-inference-optimization.md) | LLM 推理优化全景 2026：从 PagedAttention 到 PD 分离，把你的 GPU 榨干 | PagedAttention · 连续批处理 · Chunked Prefill · RadixAttention · PD 分离 · Mooncake · DistServe · llm-d 1.0 · 投机解码 · vLLM 0.32 · SGLang 0.5.22 · DeepInfer |
| [2026-11-09](2026-11-09-agent-memory-architecture.md) | Agent 记忆架构全景 2026：让你的 AI 不再每天失忆 | MemGPT/Letta 记忆块 · Mem0 提取管线 · Zep/Graphiti 双时间轴图谱 · sleep-time compute · context rot · memory tool · HaluMem · 记忆标准化 OTel 时刻 |
| [2026-11-16](2026-11-16-rag-engineering-practice.md) | RAG 工程实践全景 2026：从"检索不到"到"检索得准"，把知识库问答做上生产 | Contextual Retrieval · BM25+向量混合检索 · RRF · Rerank · ColBERT/MaxSim · pgvector HNSW 调参 · PRISM/pg_vectorsearch · RaBitQ · RAGAS 评测 · Cited but Unused |
| [2026-12-07](2026-12-07-virtual-threads-in-action.md) | 虚拟线程实战 2026：从 Netflix 的生产死锁，到 JDK 25 的一行配置改变一切 | Virtual Threads · JEP 444/491/505/506/543 · Pinning · Carrier Thread · ScopedValue · 结构化并发 · Semaphore 限流 · @ConcurrencyLimit · Spring Boot 4 · JDK 25 LTS · JDK 28 |
| [2026-12-14](2026-12-14-gpu-cluster-scheduling.md) | GPU 集群调度实战 2026：从"利用率 5%"的浪费现场，到 Kubernetes 1.38 的原生 gang 调度与 DRA | device plugin · time-slicing · MIG · MPS · DRA/ResourceClaim/DeviceClass · Partitionable Devices · PodGroup/gang 调度 · Kueue TAS · Volcano · KubeRay · Ray placement group · autoscaler v2 |
| [2026-12-21](2026-12-21-jvm-gc-tuning.md) | JVM GC 调优 2026：从一次 500ms 停顿的生产事故，到 JDK 27 悄悄换掉你的默认垃圾回收器 | G1 · JEP 523/522/534 · 分代 ZGC · Humongous Object · 紧凑对象头 · CompletableFuture 扇出 · MDC 泄漏 · CallerRunsPolicy · GC 日志诊断 · JEP 545/546 自适应堆 |
| [2026-12-28](2026-12-28-distributed-job-scheduling.md) | 分布式任务调度 2026：从 Quartz 的轮询、XXL-JOB 的时间轮，到 Agent 时代的持久执行 | 时间轮 · Varghese&Lauck · Quartz misfire · XXL-JOB 预读+FOR UPDATE · ShedLock 租约锁 · K8s CronJob 100次停摆 · Temporal Event History · DBOS 同事务 exactly-once · Restate Virtual Object · durable execution |

---

*由 Hermes Agent 自动生成 · [HermesReports](https://github.com/knolonzhou/HermesReports)*
