# Deriving Maximum Insight：开源 GraphRAG 实测对比（FOSDEM 2026）

- 📹 视频直链：https://video.fosdem.org/2026/ub4136/NHNPMY-deriving_maximum_insight_open-source_graph-enhanced_rag_for_complex_question_ans.av1.webm
- 📄 来源页面：https://archive.fosdem.org/2026/schedule/event/NHNPMY-deriving_maximum_insight_open-source_graph-enhanced_rag_for_complex_question_ans/ ｜ [官方 slides PDF（20页）](https://archive.fosdem.org/2026/events/attachments/NHNPMY-deriving_maximum_insight_open-source_graph-enhanced_rag_for_complex_question_ans/slides/267596/fosdem_20_jwwzwyu.pdf)
- ⏱ 时长：22 分 36 秒（1356 秒）｜讲者：Mykyta Kemarskyi（12new.ai CTO，做采购自动谈判 AI agent）｜Search devroom，UB4.136，2026-02-01 14:35

## 🎯 30 秒版本

普通 RAG（检索增强生成：把文档切块存向量库，提问时捞最相似的几块塞给 LLM）在"跨文档关联、矛盾检测、时间演化"这类问题上会失灵；GraphRAG 用知识图谱（把文档里的实体和关系抽成图结构）来补这个短板。这位讲者拿《圣诞颂歌》(2.9 万词)和一个人力资源事件玩具数据集，实测对比了 Microsoft GraphRAG、LlamaIndex PropertyGraphIndex、Graphiti 三个开源方案的**真实 token 账单和延迟**。结论很清醒：GraphRAG 确实能做普通 RAG 做不到的事，但成本是 100 倍量级，而且目前没有公认 benchmark，选型必须用自己的数据自己测。

## 📺 视频讲了什么

演讲先用一张流程图回顾 vanilla RAG（普通 RAG），然后列出它的五大失灵场景：多跳推理（答案要串起多篇文档）、实体关系建模、全局性问题（"这批数据的主要主题是什么？"——需要鸟瞰整个数据集而不是几个 chunk）、矛盾检测（"哪些文档对 X 公司的归属说法不一致？"）、时间推理（"X 公司的所有权 2018-2023 怎么变的？"）。接着给出三个开源 GraphRAG 方案的实测数字，最后谈 benchmark 现状和选型建议。

## 🔑 关键内容

1. **三方案定位对比表**（画面原文）：Microsoft GraphRAG（MIT）和 LlamaIndex PropertyGraphIndex（MIT）覆盖全流程（建图→检索→生成答案）；Graphiti（Apache-2.0）只做建图和检索，答案生成留给你自己。GraphRAG 不支持自定义本体（ontology，即"你规定实体和关系必须有哪些类型"），LlamaIndex 和 Graphiti 支持。
2. **Microsoft GraphRAG 的账单**（画面表格，实测于《圣诞颂歌》29K 词）：索引阶段推理消耗 input ~335K + output ~727K tokens、embedding ~76K tokens，耗时 **390 秒**；vanilla RAG 索引只要 44K embedding tokens、**3 秒**。查询阶段更夸张：global query ~78 秒、local query ~50 秒（vanilla 6.5 秒），slides 直接写着 "**>100x expensive than vanilla RAG**"。另外不支持增量索引——新数据进来要全量重建，社区摘要重算是最烧 token 的一步。
3. **GraphRAG 的答案溯源很难看**（画面终端截图）：回答里嵌的是 `[Data: Relationships (107, 113...); Entities (74, 75...)]` 这种 parquet 文件内部索引，想追到"哪份原始文档贡献了这句话"还得自己解析——这对审计场景是硬伤。
4. **查询类型要你手选**（画面红字）：GraphRAG 的 Local（查具体实体）/Global（全局问题）/Drift（Local+摘要扩展）/Basic（就是 vanilla RAG 对照组）四种模式**没有自动选择**，你得自己判断问题该用哪种。
5. **LlamaIndex 便宜不少但仍贵于 vanilla**（画面表格）：索引 input ~48K + output ~195K tokens、105 秒；查询 ~16 秒。卖点是可配置——你能规定抽什么实体、怎么建关系、关键词检索和语义检索并用。TypeScript 版没有 PropertyGraphIndex。
6. **Graphiti 的时间感知与翻车现场**（画面）：它以带时间戳的 episode 摄入事件，新事实不覆盖旧事实而是打上 invalidated 时间戳，理论上能答"某时刻什么是真的"。但讲者用 10 条 HR 事件（Alice 换经理、跳槽、升职）实测："Alice 现在的经理是谁"，Graphiti 返回了两条都标 CURRENT 的关系（David Chen 和更早的），没答出最新的 Eva Martinez——他自己归因于默认配置没上本体约束+用了小模型。**每条事件摄入 ~15 秒**（180 字符的 JSON！），查询 P95 300ms（但不含生成）。结论：只适合慢变数据，高频事件流撑不住。
7. **Benchmark 缺位**（画面）：GraphRAG-Bench（MIT，量化指标，覆盖事实检索/多跳/全局摘要/创意生成四类）和 Microsoft Benchmark-QED（MIT，成对比较 local vs global）都刚出来还没被广泛采用。讲者的建议原话："The only reliable path today is evaluation on your own data with your own questions."
8. **问答里的实用观点**（音频字幕）：讲者公司实际反而倾向用长上下文窗口少切 chunk——"chunk 越小丢上下文越多"；他做过的反腐 copilot 用 LlamaIndex 建条款间引用关系的图（"条款 5.1 提到 X"这种引用 vanilla RAG 根本追不了），项目因资金下线。

## 🛠 值得学的点（写给转 AI Infra 的 Java 工程师）

1. **先算 token 账单再上 GraphRAG**：这场演讲最值钱的就是那几张成本表。索引 390s vs 3s、单次 global 查询 78s vs 6.5s——给内部知识库选型时，把这些数字乘上你的语料规模和查询 QPS，很多"想用图"的冲动会自然消失。
2. **增量更新是 GraphRAG 目前最大的工程坑**：MS GraphRAG 全量重建、Graphiti 每条事件 15 秒 LLM 摄入。如果你的场景数据持续在变（监控告警、工单、代码库），要么接受高推理成本，要么等生态成熟——这和你评估任何中间件时问"它怎么应对数据变更"是同一个思维。
3. **Graphiti 有 MCP server**：想低成本试水知识图谱，不用改现有 RAG 管道，直接把 Graphiti 当 MCP 工具挂进 agent 里做实体/关系检索，生成环节仍用自己的 LLM——这是三个方案里对 Java/agent 工程师侵入最小的接入方式。

## ⚠️ 局限

- 内容基于官方 VTT 字幕 + bl vision 逐页读幻灯片 + 官方 slides PDF 三方交叉核对；字幕自动转写有错词（"RAG"转成"rack"、"Graphiti"转成"graffiti"），已按 slides 校正。
- 讲者的性能数字自称"rough comparison"，用的是 GPT-5-nano 级别小模型，绝对值不可直接搬到你的场景。
- Graphiti 翻车实验用的是玩具数据集（10 条事件），讲者自己承认不足以代表真实性能；KAG/OpenSPG 在摘要里提到但演讲中只出现在"其他方案"一页，未实测。

## 🖼 关键截帧（ffmpeg 从 HTTPS 直链远程抽取，1920x1080，逐帧 vision 核对）

![RAG 基本流程](assets/2026-12-15/graphrag-85.jpg)
*vanilla RAG 流程图：Knowledge Base → Retriever(Top-K chunks) → LLM → 答案*

![三方案对比表](assets/2026-12-15/graphrag-255.jpg)
*MS GraphRAG / LlamaIndex / Graphiti 的许可证与能力覆盖对比*

![Microsoft GraphRAG 详表](assets/2026-12-15/graphrag-406.jpg)
*不支持本体、层级社区摘要方案、>100x 成本等 Caveats*

![GraphRAG 查询溯源](assets/2026-12-15/graphrag-509.jpg)
*local query 答案内嵌 Relationships/Entities 索引——溯源要靠解析*

![Graphiti 时间感知](assets/2026-12-15/graphrag-688.jpg)
*temporally-aware、Python API + MCP server、面向演化数据*

![Graphiti 实测翻车](assets/2026-12-15/graphrag-773.jpg)
*"Alice 现在的经理"返回两条 CURRENT，未答出预期的 Eva Martinez*
