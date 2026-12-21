# Beyond MCP Servers：网络自动化 Agent 为什么需要知识图谱（Cisco AGNTCY 实战）

- **视频**：[Beyond MCP Servers: Why Network Automation Agents Need Knowledge Graphs](https://video.fosdem.org/2026/h1302/VSW38B-beyond_mcp_servers_why_network_automation_agents_need_knowledge_graphs.av1.webm)（FOSDEM 2026，Software Defined Networking devroom，H.1302，约 23.2 分钟，100MB av1.webm）
- **来源页**：[fosdem.org/2026/schedule/event/VSW38B](https://fosdem.org/2026/schedule/event/VSW38B-beyond_mcp_servers_why_network_automation_agents_need_knowledge_graphs/)
- **讲者**：Shereen Bellamy（Cisco AI Security & Quantum 高级开发者布道师，背景是 AI + HCI）
- **理解方式**：官方 VTT 字幕全文 + vision 逐页读幻灯片（6 帧转录，含架构图与 Cypher 查询原文），交叉核对 ✅

## 📺 视频讲了什么

MCP（Model Context Protocol，让 LLM 调用外部工具的标准协议）2025 年火遍全网，但讲者在 Cisco 开源多 Agent 项目 **AGNTCY**（"Internet of Agents" 参考实现）的 coffeeAGNTCY demo 里踩到一个真实的坑：Agent 能答"你有多少咖啡豆"，答不了"这个订单为什么失败"——因为它对**自己跑在什么基础设施上毫无感知**，每次查询都把整个网络拓扑 JSON 灌进上下文，token 爆炸还答不到点上。她试了三种方案（让 MCP 直接回答 → KAG/GraphRAG 从文档抽图谱 → 图数据库后端的 MCP server），最终结论：**网络拓扑本来就是结构化数据，别抽图谱，直接挂一个 Neo4j + Cypher 查询的 MCP server**，token 消耗和答案精度都数量级改善。

## 🔑 关键内容

**画面里看到的（VTT + vision 转录）：**

- **AGNTCY 是什么**：不是 Cisco 独家项目，而是多公司协作回答"当人人都在聊 Agent 协议时，规模化的 Internet of Agents 到底长什么样、各层能不能混搭"。参考应用 coffeeAGNTCY（一个虚构的全球咖啡贸易企业用 Agent 协调采购/物流）= Corto（小 demo：两个 Agent 用 A2A over SLIM 通信，展示传输层可混搭）+ Lungo（大 demo：完整多 Agent 模拟）。Lungo 结构：Auction Supervisor（LangGraph 编排的买方主管 Agent）通过 SLIM Gateway 与各农场 Agent 通信（支持 pub-sub 广播和点对点），仓库里已有两个 MCP server：weather_service（PostgreSQL 后端）和 payment_service。
- **问题的三个症状**（vision 转录了 "The Problem – Infrastructure Awareness" 页原文）：①上下文窗口被迅速填满；②LLM 自己做图遍历推理导致 token 膨胀；③每次查询都重发整个拓扑。目标让 Agent 能回答："Order failed. I don't know why. Retry? Give up?"
- **Attempt #2：图谱抽取方案对比**（vision 转录）：KAG（OpenSPG 引擎从文档建图，逻辑形式引导推理 + 多跳问答）vs GraphRAG（抽实体关系、建社区层级、生成摘要）。把 Lungo 部署日志和网络图文本喂进去实测：**KAG 丢失隐式连接**（多跳能力名不副实）；**GraphRAG 摘要好但非常慢，且每次都在重建拓扑**——和 attempt 1 一个毛病。关键领悟：两者都是"从**文档**抽图"，而 Lungo 的拓扑**本来就是结构化 JSON**——"why extract what we already have?"
- **Attempt #3（最终方案）：graph-backed MCP server**。栈：LangGraph（编排）→ MCP server（接口）→ Cypher（检索）→ Neo4j 知识图谱（数据）。MCP server 收到问题后**自己执行 Cypher 查询**，只把恰好需要的结果 token 返回给 LLM，不再让 LLM 嚼整坨 JSON。vision 转录了架构框图：weather_service(PostgreSQL/MCP) EXISTING 与 network_kg_service(MCP) ★NEW ADDITION★ 并列挂在 SLIM Gateway 下，后者下接 Neo4j (Knowledge Graph)。
- **杀手级用例——Impact Analysis（影响面分析）**：问题 "If Link-X fails, what services go down?"（如果某条链路挂了，哪些服务遭殃）。vision 逐字转录了幻灯片上的 Cypher：`MATCH (link:Link {id: $link_id}) MATCH (d:Device)-[:CONNECTS_TO]->(link) MATCH (prefix:Prefix)-[:ROUTES_VIA]->(d) MATCH (service:Service)-[:USES]->(prefix) RETURN service.name, service.criticality` —— 一条查询算出 blast radius（爆炸半径）。配图是 Neo4j 浏览器里的真实拓扑：7 个服务节点（lungo_network、lungo_weather、vietnam_farm、colombia_farm、brazil_farm、lungo_auction、slim_gateway）经 USES 边指向 Application Tier prefix，再 ROUTES_VIA 指向高亮的 Access-Switch 设备。
- **延伸用例**：路由依赖（"router X 挂了哪些 prefix 受影响"）、策略依赖（把安全组/ACL/防火墙规则建成图，"删掉这条防火墙规则会破坏什么"）。讲者在同一 UI 里做了对照 demo：新方案给出精确短答案，"approach 1" 生成一大坨文本，用**字符数**（而非 token，因 tokenizer 而异）量化差异。
- **Q&A 三问**：①A2A/MCP 本质是两种通信模式，AGNTCY 关注的是层与层之间怎么混搭、可加身份/目录等；②拓扑动态变化时图谱维护成本——取决于架构，可把变化频繁的部分自动化同步；③从零建图的最佳策略——若已有结构化属性就直接用，自动化增强应放在消息层（负责 pub-sub / request-response 传输）。

**资料补充**：AGNTCY 是 Cisco 发起的开源组织（[agntcy.org](https://agntcy.org)），仓库即幻灯片上的 `agntcy/coffeeAgntcy` 和 `agntcy/app-sdk`；SLIM 是其消息传输层（Secure Low-latency Interactive Messaging）。LinkedIn/Cisco 的知识图谱 + MCP 提升工单解决率案例是讲者口述引用，未给具体数字，无法核实。

![问题架构：基础设施感知缺失](assets/2026-12-22/kg-problem-architecture.jpg)
![KAG vs GraphRAG 对比](assets/2026-12-22/kg-kag-vs-graphrag.jpg)
![Cypher 查询算爆炸半径](assets/2026-12-22/kg-cypher-blast-radius.jpg)

## 🛠 值得学的点（给转 AI Infra 的 Java 工程师）

1. **别让 LLM 干数据库的活**：这是全场最硬的一课。拓扑查询本质是图遍历，LLM 用推理硬啃 JSON 又贵又错；换成 Cypher 精确查询后 LLM 只负责"把结果说成人话"。对应到 Java 世界：就像别把业务规则硬编进代码让 JVM 反复解释，交给规则引擎/SQL。设计 Agent 工具时先问"这个查询有没有确定性的执行器可以下沉"。
2. **"数据已经是结构化的就别抽取"**：GraphRAG/KAG 适合从非结构化文档挖知识；对本来就是 JSON/schema 的系统数据，直接映射进图数据库（ETL 而非抽取）。选型时先看数据形态，别被 RAG 热潮带着走。
3. **MCP server 可以做"厚"的**：很多人把 MCP server 写成薄透传（把原始数据丢回给模型）。这里展示了厚 MCP：server 内部完成查询、裁剪、只回传最小结果集——上下文工程（context engineering）的一半功夫在工具侧，不在 prompt 侧。

## ⚠️ 局限

- VTT 自动转写噪音大："AGNTCY" 被转成 "agency"、"Neo4j" 转成 "Neo for J"、"Cypher" 转成 "cipher"、"CAG/KAG" 混用（幻灯片原文是 KAG）——本文已用 vision 读幻灯片纠正关键名词，但口述部分的专有名词仍可能有个别错误。
- 量化对比只给了"字符数明显更少"的定性演示，幻灯片上的具体数字未被 vision 帧覆盖，无法给出精确倍数。
- demo UI 操作过程画面切换快，个别界面细节（如完整查询日志）没截全。
