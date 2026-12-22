# Multi-Stage Retrieval in Elasticsearch — Present and Future（FOSDEM 2026）

- 🔗 视频直链：https://video.fosdem.org/2026/ub4136/ZVGHWC-multi-stage_retrieval_in_elasticsearch_-_present_and_future.av1.webm（av1.webm 64.4MB）
- 来源页面：https://fosdem.org/2026/schedule/event/ZVGHWC-multi-stage_retrieval_in_elasticsearch_-_present_and_future
- 讲者：Carlos Delgado（Elastic Search Relevance 团队软件工程师，20+ 年经验）
- 时长：约 25 分钟（Search devroom，UB4.136）
- 幻灯片：https://archive.fosdem.org/2026/events/attachments/ZVGHWC-multi-stage_retrieval_in_elasticsearch_-_present_and_future/slides/267712/fosdem26_u48cwax.pdf

## 🎯 30 秒版本

搜索的演进方向：从 BM25 关键词匹配，到"多阶段检索"（multi-stage retrieval，先用便宜快的方法从百万文档里粗筛出几千条，再用贵而准的方法精排前几十条——就像招聘先扫简历、再电话面、最后现场面），再到用一条 ES|QL 管道查询把词法搜索、向量语义搜索、RRF 融合、rerank 模型、甚至 LLM 生成摘要全部串起来。Elastic 正在把"检索 + 精排 + LLM 增强"变成数据库查询语言的一等公民——这对做 RAG 的工程师意味着：很多以前要写胶水代码的 pipeline，以后可能一条查询搞定。

## 📺 视频讲了什么

讲者先用招聘漏斗类比讲清"为什么要多阶段"：候选池百万级、时间预算秒级、模型越准越贵——所以底层用快而糙的过滤（BM25、稀疏/稠密向量近似搜索、semantic_text 字段），中层做混合搜索/查询规则/learning-to-rank，顶层才对几十条结果"把油门踩到底"上 rerank 模型。然后重点展示 ES|QL（Elasticsearch 的管道式查询语言，语法类似 SPL/KQL：`FROM ... | WHERE ... | SORT ...`，每个命令的输出是下个命令的输入）如何天然匹配多阶段模型：FORK 并行发起词法+语义两路查询，FUSE RRF 用倒数排名融合（不看绝对分数、只看相对名次，避免两路评分空间不一致），EVAL 叠加日期衰减/人气等业务信号重打分，RERANK 调 jina-reranker-v3 推理端点精排，最后 COMPLETION 直接把结果喂给 chatgpt-5.2 生成产品摘要——**一条查询完成过滤→双路检索→融合→重打分→精排→LLM 增强的全链路**。结尾展望：稀疏向量、高亮、向量算术、MMR 结果多样化、图像搜索都在路上。

## 🔑 关键内容

- **画面实锤的完整查询**（vision 逐字转录，zvghwc_1020 帧）：
  ```
  FROM catalog METADATA _score
  | WHERE category = "Clothing" AND price < 100
  | FORK (MATCH(product, ?query, {"boost": 3.0}) OR MATCH(description, ?query))
         (MATCH(product_semantic, ?query))
  | FUSE RRF
  | EVAL date_score = DECAY(date_added, NOW(), 7 days)
  | EVAL combined_score = _score + date_score + sponsored
  | SORT combined_score DESC
  | LIMIT 30
  | RERANK ?query ON product, description WITH {"inference_id": "jina-reranker-v3"}
  | SORT _score DESC
  | LIMIT 5
  | EVAL prompt = CONCAT("Summarize this product...", product, description)
  | COMPLETION summary = prompt WITH {"inference_id": "chatgpt-5.2"}
  ```
  注意 LIMIT 30 → LIMIT 5 的漏斗收缩：贵操作只作用于小集合。
- **对比传统 Query DSL**（画面：一屏嵌套 JSON，含 rescore + decayDateGauss 高斯日期衰减脚本）：讲者直言 query DSL 是围绕单查询的树形嵌套结构，"fighting a JSON"；ES|QL 把同样的事写成显式的线性管道，"每步可以单独跑、单独看结果"，迭代快得多。METADATA _score 是让管道各阶段能读到并修改相关性分数的关键开关。
- **FUSE 的两种融合策略**：RRF（Reciprocal Rank Fusion，只按名次融合，安全默认）vs 线性加权（需要你真正理解两路的评分空间才敢用）——画面幻灯片明确写了 "in case that we really understand what we are doing"。
- **Q&A 精华**：① ES|QL vs DSL 性能/结果一致吗？"结果完全一致；DSL 优化了 15 年，ESQL 还在追，目标是反超"。② 观众挑战"为什么非要 FORK，单条查询串 MATCH 不行吗？"——讲者：因为每个全文函数都在就地改写同一个 _score，FORK 让两路分数各自独立可区分、可分别处理，"你可以不用 FORK 搞定，但我没说服你，会后接着聊"（全场笑）。这是真实的技术争论而非表演。
- **资料补充**（Elastic 官方文档/博客）：COMPLETION/RERANK 背后是 Elastic 的 inference API（`inference_id` 指向预先注册好的模型端点，支持 OpenAI、Jina、ELSER 等）；稀疏向量（如 ELSER）在 ES|QL 的支持当时还未落地，讲者确认"非常期待"。

![多阶段漏斗与完整 ES|QL 查询](assets/2026-12-23/zvghwc_1020.jpg)
![Rescoring 阶段示例](assets/2026-12-23/zvghwc_840.jpg)

## 🛠 值得学的点（给想转 AI Infra 的 Java 工程师）

1. **多阶段漏斗是所有"大候选集 + 贵模型"系统的通用骨架**：召回（recall，怕漏）→ 粗排 → 精排（precision，怕错）的成本递增结构与 vLLM 的调度、LLM 推理的 prefill/decode 分层同构。面试或设计 RAG 系统时，"为什么不直接对全库跑 rerank？"的标准答案就是这张漏斗图。
2. **查询语言是 AI Infra 的新战场**：Elastic 把 LLM（COMPLETION）和推理模型（RERANK）做成 SQL 级原语，等于把 RAG 的检索侧下沉进数据库——Java 侧的应用胶水代码会越来越少。跟踪 ES|QL、SingleStore、ClickHouse 的 AI 函数是判断"模型进数据库还是数据库进模型"这条路线的风向标。
3. **RRF 是混合搜索的安全默认**：词法分数和余弦相似度不在一个量纲，按名次融合天然免疫评分空间不一致——自己搭混合检索时先上 RRF，别一上来就调线性权重。

## ⚠️ 局限

- VTT 转写质量较差（"Elasticsearch"→"elastic search/ESKL/ESQL" 混写，"recall"→"specters"?? 实为 sparse vectors，"FOSDEM"结尾被转成"發 them"），本文技术内容以 vision 逐帧转录的幻灯片原文 + 官方幻灯片 PDF 交叉核对为准。
- 演讲无现场编码演示，全部为幻灯片静态查询，无法验证这些语法的实际执行输出；COMPLETION 用 chatgpt-5.2 的延迟/成本数字未给出。
- Q&A 第二个问题（FORK 之问）双方语速快且转写破碎，争论细节按幻灯片语义重构，可能丢失了观众原话的精确论点。
