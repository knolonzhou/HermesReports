# GraphRAG 三大开源方案实测对比：微软 GraphRAG vs LlamaIndex vs Graphiti（FOSDEM 2026）

- **视频直链**：https://mirrors.dotsrc.org/fosdem/2026/ub4136/NHNPMY-deriving_maximum_insight_open-source_graph-enhanced_rag_for_complex_question_ans.av1.webm（~62MB，av1.webm）
- **来源页面**：https://fosdem.org/2026/schedule/event/NHNPMY-deriving_maximum_insight_open-source_graph-enhanced_rag_for_complex_question_ans/
- **官方幻灯片 PDF**：https://fosdem.org/2026/events/attachments/NHNPMY-deriving_maximum_insight_open-source_graph-enhanced_rag_for_complex_question_ans/slides/267596/fosdem_20_jwwzwyu.pdf（本文所有数字以 PDF 原文为准）
- **演讲人**：Mykyta Kemarskyi（12new.ai CTO，做采购谈判 AI Agent 的创业公司）
- **时长**：约 22 分钟（FOSDEM 2026，UB4.136，Search devroom）

## 📺 视频讲了什么

普通 RAG（检索增强生成：把文档切块、按问题相似度捞 top-K 块喂给 LLM）在简单问题上很好用，但遇到**多跳推理、全局性问题、矛盾检测、时间演化**就抓瞎——因为这些答案散落在文档之间的"关系"里，而不是任何单独一块文本里。GraphRAG 的思路是加一层知识图谱（实体+关系）把结构找回来。讲者拿《圣诞颂歌》全书（2.9 万词）和一个合成 HR 事件流，实测了三个主流开源方案的成本、延迟和答案质量，结论扎心：**GraphRAG 有效但贵得离谱，且没有公认 benchmark，选型只能拿自己的数据自己测**。

## 🔑 关键内容

**画面里看到的（VTT 全文 + vision 逐页转录 + 官方幻灯片 PDF 三方核对，数字以 PDF 为准）：**

1. **Vanilla RAG 的五种死法**（页 3）：多跳推理、实体关系建模、全局查询（"这批数据的主要主题是什么？"）、矛盾检测（"哪些文档对 X 公司的归属说法不一？"）、时间推理（"X 公司股权 2018-2023 怎么变的？"）——chunk 检索天生答不了，因为答案不在任何 chunk 里。
2. **三方案能力矩阵**（页 5，vision 从表格逐格读出）：

| 方案 | License | 自动建图 | 上下文检索 | 答案生成 | 自定义本体 |
|---|---|---|---|---|---|
| Microsoft GraphRAG | MIT | ✅ | ✅ | ✅ | ❌ |
| LlamaIndex PropertyGraphIndex | MIT | ✅ | ✅ | ✅ | ✅ |
| Graphiti (getzep) | Apache-2.0 | ✅ | ✅ | ❌（只管建图+检索，生成自己做） | ✅ |

3. **微软 GraphRAG 的成本账**（页 7-8，《圣诞颂歌》29K 词实测）：索引烧掉 **~335K 输入 + ~727K 输出推理 token**、耗时 **390 秒**——同样语料 vanilla RAG 只需 44K embedding token、**3 秒**，索引成本差 **100 倍以上**。查询更惨：global query ~78 秒/28K token，local query ~50 秒，vanilla RAG 只要 6.5 秒。原理是把实体聚成层级社区、逐层生成摘要（摘要的摘要），全局视野就是这么烧出来的。硬伤：**不支持增量索引**（来新数据要全量重建）、答案溯源困难（引的是社区摘要不是原文档）、query type 要手动选（Local/Global/Drift/Basic，无自动路由）。
4. **LlamaIndex = 可配置的中间路线**（页 11-12）：同一语料索引 105 秒、~48K+195K 推理 token，查询 ~16 秒——比微软省 3-4 倍，但仍是 vanilla 的几十倍。优势是全流程可定制（自定义实体类型、关键词+语义双路检索）。TypeScript API 残缺（没有 PropertyGraphIndex），Python only。
5. **Graphiti = 时间感知图谱**（页 13-16）：把数据当**带时间戳的事件流**（episodes）摄入，新事实不覆盖旧事实而是打上"失效时间"，因此能回答"Alice 现在的经理是谁"vs"2023 年 6 月她经理是谁"。查询 P95 **300ms**（因为查询阶段不调 LLM，纯图检索），但摄入一条 180 字符的事件要 **~15 秒**（每条都触发 LLM 建图）——只适合慢变数据，高频事件流直接劝退。讲者实测默认配置还答错了：问"当前经理"返回了已被取代的 Bob Wilson（未配本体+用小模型所致）。
6. **benchmark 真空**（页 17-18）：GraphRAG-Bench（MIT，定量指标，覆盖 local/multi-hop/global/creative 四类查询）和微软 Benchmark-QED（MIT，成对比较）都太新没人用。其他值得看的方案：OpenSPG/KAG、LightRAG、HippoRAG2。
7. **Q&A 亮点**：讲者公司自己反而不用 RAG 了——倾向长上下文窗口直接塞全文，"chunk 切得越碎丢的上下文越多"；他们做过一个反腐败 copilot，用 LlamaIndex 建条款引用图（条款 5.1 引用了谁），后因资金问题下线。

![微软 GraphRAG vs vanilla RAG 性能对比表（官方幻灯片第 8 页）](assets/2027-01-02/rag-slide-performance-graphrag.jpg)

![Graphiti 时间感知查询演示：SUPERSEDED vs CURRENT 事实（视频关键帧）](assets/2027-01-02/rag-f760.jpg)

![RAG benchmark 对比表（视频关键帧）](assets/2027-01-02/rag-f900.jpg)

## 🛠 值得学的点（写给转 AI Infra 的 Java 工程师）

1. **"加结构"从来不是免费的**：GraphRAG 的本质是用建图时的海量 LLM 调用换取查询时的全局视野——类比你建数据仓库：ETL（抽取转换加载）越重，报表越快，但数据一变就要重跑。微软方案不支持增量索引，等于每次进货都重建整个数仓，生产环境基本不可用。
2. **时态建模是 Graphiti 的真正创新**：不覆盖旧事实而是标记失效区间（valid_from/valid_until），和数据库的 SCD Type 2（缓慢变化维）完全同构——Java 工程师做过的审计日志、账务快照，就是这套思想。做 Agent 长期记忆（mem0、Zep 一脉）绕不开它。
3. **选型方法论比结论值钱**：没有公认 benchmark 时，唯一靠谱的路是"自己的数据 + 自己的问题"跑一遍成本/延迟/质量三轴——讲者用一本公版小说 + 一个玩具 JSON 就把三个方案量化到 token 级，这个"最小可信实验"的做法值得抄。

## ⚠️ 局限

- vision 转录的 Graphiti 演示 JSON（页 14）与官方 PDF 里的时间戳/薪资数字不一致（vision 读出 2023-2024 年、PDF 是 2020-2024 年）——以 PDF 为准，说明 vision 对小字号代码块的读取不可靠，本文数字全部改用官方 PDF 校对。
- Graphiti 的答案质量只在玩具数据集上验证过，讲者自己承认"没有足够时间准备有代表性的时态数据集"；三方案的答案质量对比整体偏定性（没有量化准确率）。
- VTT 自动转录人名/术语错误多（"GraphRAG"→"graph rack"、"LlamaIndex"→"lama index/lemma index"），已按幻灯片校正。
