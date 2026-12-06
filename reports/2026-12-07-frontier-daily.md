# 🚀 技术前沿日报 · 2026-12-07

> 覆盖 2026-12-05 ~ 12-07 的动态 · 信源：GitHub Trending / Hacker News / arXiv / Spring & Inside.java & InfoQ & Simon Willison RSS / web_search
> 本期原始候选 90+ 条，入选 27 条（A 档深度 3 · B 档简报 10 · C 档速览 14）

## 📌 今日速览

| 板块 | 头条 | 一句话 |
|---|---|---|
| 🧠 LLM | 腾讯混元 Hy4 攻克 65 道开放数学难题 | 开源权重 + 全部 416 条推理轨迹公开，数学界可逐行验算 |
| 🤖 Agent | Hatchery《Agent 记忆的苦涩教训》 | 让 agent 直接用 SQL 查自己的事件日志，在所有主流记忆基准上打赢了精心设计的专用记忆系统 |
| ☕ Java | Spring AI Agent 正式发布 | Spring 官方下场做类型安全的 agent 框架，与 JetBrains Koog 团队合作，剑指 2027 年 Spring AI 3.0 |

---

## 🧠 LLM 前沿

### 🔬 深度解析：腾讯 Hy4 解出 65 道"人类还没解出来"的数学题，并把全部草稿公开

**🎯 30 秒版本**：腾讯混元团队 12 月 4 日发布数学成果——开源模型 Hy4 独立解出 52 道公开文献中"明确提出但尚无答案"的数学难题，配合多智能体证明系统 HyProver 再解 13 道，合计 65 道；全部解题过程（包括失败的尝试）打包公开。这是第一次有开源模型以"可复现、可验算"的方式做数学研究级任务。

**先搞懂两个概念**：
- **开放问题（open problem）**：数学界明确写出来、但至今没人证明出来的题目。和考试題不同——考试题一定有标准答案，开放问题连"答案是否存在"都不知道。正因如此，它**不可能被"背题"作弊**：模型的训练数据里根本没有答案，这叫"无基准污染"（benchmark contamination，指测试题混进了训练数据导致分数虚高）。
- **CoT 轨迹（Chain-of-Thought trace，思维链记录）**：模型解题时的完整"草稿纸"——每一步想了什么、试了什么、哪里走错了。

**发生了什么**：混元团队从文献中挑了 140 道覆盖几何、分析、代数、数论、组合、图论、理论计算机科学的开放难题，组成 HYM140 基准。Hy4 单模型解出 52 道；HyProver（一个把证明任务拆给多个模型会话、用共享笔记本来追踪依赖关系的多智能体系统）驱动 Hy4 再解 13 道。最炸裂的是透明度：52 道题**每题跑 8 次、共 416 次运行的原始 CoT 全部公开，包括失败的**，权重也开源。

**最硬的一颗钉子**：1961 年 Hammer 提出的几何断层扫描问题——"两个点源 X 射线在什么条件下能唯一确定一个凸体？"1983 年 Falconer 和 Gardner 解决了"两源连线穿过物体"的情形，剩下"连线完全在物体外"的情形**悬置了 43 年**。Hy4 在 8 次独立尝试中 7 次老实承认"我证不出来"，第 8 次给出了完整证明——构造出两个方向 X 射线数据完全相同的不同凸体。HyProver 随后把结论推广到任意维度。

![HyProver 多智能体证明系统](assets/2026-12-07/hyprover.png)
*图：腾讯混元 HyProver 多智能体系统示意（来源：[Tencent Hunyuan 官方 X 帖](https://x.com/i/web/status/2128698884457402507)）*

**前因后果**：之前，数学级突破基本被闭源模型垄断（据报道 GPT 系模型已在两道千禧年奖问题上取得进展，但外界看不到任何推理过程）；公开可用的 GPT/Claude 虽能解难题，权重和思维链都不开放，数学家无法审查。**为什么现在变**：开源模型能力追到了"研究助手"档位，而"答案不存在于任何训练集"的开放问题恰好是证明这一点的最干净擂台。**谁受影响**：数学家第一次可以像审论文附录一样审 AI 的草稿；对模型厂商，"敢公开失败轨迹"本身成了可信度竞争的新维度。

**关键数字给参照系**：Hy4 声称解出的答案里 9.5% 是错的——听着不少，但对比 Kimi K3.1 Pro 的 14.6% 和 GPT-5.6 Sol 的 19.1%，它是三者中最靠谱的；且在没解出来的尝试里，95.7% 的情况它会**明确说"证明不完整"**而不是硬编一个假证明。闭源的 GPT-6.1 Sol 单次尝试通过率仍然遥遥领先（每次运行成本仅 $1.55），说明开源和顶尖闭源还有差距，但差距第一次变得"可测量、可验算"。

**💡 所以呢**：如果你在做需要模型"诚实报告失败"的系统（比如自动交易信号、代码审查 agent），Hy4 的"95.7% 失败时明说"是一个值得对标的设计目标。全部资料在 [官方研究页](https://hy.tencent.com/research/hymath?langVersion=en) 和 [GitHub 结果仓库](https://github.com/Tencent-Hunyuan/Hyra-results/tree/main/AI4Science/Results%20of%20benchmark%20HYM140)。

### 📰 LLM 要闻简报

**微软发布 MAI Transcribe 2.5：1 小时音频 6 秒转完**
微软 12 月 3 日发布自研语音识别模型第四代，65 种语言、FLEURS 多语言榜单 64 语言第一（平均词错率 4.5%——参照系：100 个词里错不到 5 个），支持一次塞 1 万个自定义关键词（竞品普遍只有 1 千），价格 $0.10/小时音频。最实用的是速度：比 Scribe v3 快 7.5 倍，意味着"会议一结束纪要就出来了"。已在 Microsoft Foundry、OpenRouter、Vercel AI Gateway 上线。[来源](https://microsoft.ai/news/mai-transcribe-2-5/)

![MAI Transcribe 2.5](assets/2026-12-07/mai-transcribe.jpg)
*图：MAI Transcribe 2.5 官方头图（来源：[microsoft.ai](https://microsoft.ai/news/mai-transcribe-2-5/)）*

**Anthropic 与 OpenAI 罕见联合声明：加快迁移到抗量子密码**
两家平时打得不可开交的公司 12 月 2 日发了联合声明，支持美国政府（CISA）"加速向后量子密码学（PQC，用不同的数学难题做加密、量子计算机也算不动的新一代加密标准）迁移"的呼吁。背景是近期 AI 在密码分析上展示了真实进展——HN 上同日热帖《Yes, P-256 is probably cooked》讨论了主流椭圆曲线加密可能受威胁。AI 公司自己出来喊"加密要换代了"，这个信号本身就值得注意。[来源](https://www.anthropic.com/news/joint-statement-cryptography) · [HN 讨论](https://news.ycombinator.com/item?id=50775641)

**OpenAI CFO 的"30 亿美元广告收入"被扒：年化自单日数据**
HN 热帖：OpenAI CFO 披露的"$3B ad run rate"（广告业务年化收入 30 亿美元）被指出是把**某一天的收入乘以 365** 得来的。run rate（运行率）本是初创公司常用口径，但用单日数据年化在广告这种波动极大的业务上误导性很强。对普通人的意义：以后看到"年化 XX 亿"先问一句"这是哪段时间年化的"。[来源](https://twitter.com/ns123abc/status/2128911006709457268) · [HN 讨论](https://news.ycombinator.com/item?id=50784182)

**arXiv 新论文：Drift Monitor——便宜 agent 跑偏了才叫醒贵模型**
给"用便宜模型跑长任务"的场景提供了一个监控器：持续判断廉价 agent 是否偏离正轨，只在漂移时调用更强（更贵）的模型介入。参照系：相当于流水线平时用实习生，质检报警时才请老师傅，论文报告能大幅省推理成本。对我们模拟盘用 flash 模型的思路是同类方向。[论文](http://arxiv.org/abs/2612.06122)

**arXiv 新论文：RLVR 让 agent 赢更多，但推理未必更可靠**
RLVR（Reinforcement Learning with Verifiable Rewards，用"可自动验证对错的奖励"做强化学习，比如代码跑通测试就给分）是当下训练 agent 的主流方法。这篇发现：RLVR 提高了任务成功率，但没有同步提高推理过程的可靠性——赢的局里也夹着歪打正着。工程含义：别拿"通过率上升"当"模型更会想"的证据。[论文](http://arxiv.org/abs/2612.06002)

**HN 热文：本地模型已经够用了**
一篇引发热议的博客论证：2026 年底的本地开源模型（配合 Strata 这类一键推理引擎、unsloth 这类本地训练 UI——两者都在今日 GitHub Trending 上）在日常任务上已能替代云端 API，隐私和成本双赢。反方观点：前沿推理任务仍有明显差距。[原文](https://www.potluria.com/blog/local-models-are-good-enough-now) · [HN 讨论](https://news.ycombinator.com/item?id=50783316)

---

## 🤖 Agent 进展

### 🔬 深度解析：《Agent 记忆的苦涩教训》——别造记忆系统了，让 agent 自己查日志

**🎯 30 秒版本**：Hatchery 团队 12 月 2 日发文（HN 热帖），实测发现：与其给 agent 精心设计"记忆系统"，不如把它的历史操作原样存成事件日志、再给它一个 SQL 查询工具让它自己翻。这个"笨办法"在所有主流 agent 记忆基准上打赢或打平了各种精巧的专用记忆系统，而且模型越聪明效果越好。

**背景铺垫——两个前置概念**：
- **Agent 记忆问题**：LLM 天生是"金鱼记忆"（上下文窗口一关就忘，术语叫无长期记忆）。要让 agent 跨会话记住事，业界造了一堆记忆系统：有的把对话压缩成摘要存起来，有的抽取"事实"存向量库（把文字变成数字坐标、按语义相近检索的数据库），有的仿人脑分"情景记忆/语义记忆"。
- **苦涩教训（The Bitter Lesson）**：AI 学者 Richard Sutton 2019 年的著名论断——历史反复证明，靠堆人类领域知识设计的精巧系统，长期总输给"通用方法 + 更多算力"（搜索和学习）。国际象棋、语音识别、图像识别都是这么过来的。

**这篇论文的核心论证**：记忆系统的工作流是"编码→巩固→检索"，其中**编码和巩固都发生在"不知道未来要干什么"的时候**——你压缩历史时，只能猜哪些信息将来有用，猜错就永久丢了。作者称之为开环系统（open-loop， acted 完不看反馈，像按菜谱做菜不管客人咸淡）。而"事件日志 + agent 自主 SQL 查询"是闭环的：**把压缩推迟到查询时**——agent 已经知道当前任务是什么，此时的检索才是有的放矢。类比：专用记忆系统像"每天把日记烧成一页摘要"，日志查询像"日记原样留着，需要时自己去翻"。

```mermaid
flowchart LR
    A[Agent 干活的每一步<br/>原样写入事件日志] --> B[(不可变日志库<br/>啥都不删)]
    B --> C[派生视图层级<br/>按天/按任务聚合的 SQL 视图]
    C --> D{新任务来了}
    D -->|Agent 自己写 SQL 查询| E[只捞当前任务需要的信息]
    E --> F[此时才做压缩/总结<br/>= 带着任务目标压缩]
    style B fill:#e8f4e8
    style F fill:#fff3d6
```
*怎么读这张图：左边是"先存全量、永不删"，右边是"用时才压缩"。关键差别在于压缩发生的时机——专用记忆系统在写入时就压缩（信息已丢），这个方案在查询时才压缩（带着任务目标，丢得少）。*

**前因后果**：之前，2024-2026 年 agent 记忆是最卷的赛道之一——MemGPT、Letta、Zep、LangMem 等一堆产品，各自发明复杂的记忆分层。**为什么现在变**：模型推理能力和上下文窗口都涨上来了，"让模型自己多跑几轮 SQL"的成本降到了可接受；这正是苦涩教训的剧本重演。**谁受影响**：正在选型记忆方案的工程团队——先试试"结构化日志 + 给 agent 一个查询工具"这条最朴素的路；记忆系统厂商需要回答"你的压缩比裸日志强在哪"。

**关键数字与边界**：文章声称在"所有主流记忆基准"（如 LongMemEval 一类）上达到 SOTA（state of the art，当前最好成绩），且随模型智能提升而变强。诚实提示：原文的完整基准表格我未能抓到全文，具体分数未经逐一核实；此外日志无限增长带来的存储和查询变慢问题，文中给了"派生视图层级"的方案但细节未展开——这部分我的理解可能有偏差。

**💡 所以呢**：这篇和今日 arXiv 的 Drift Monitor 是同一个哲学：**少造精巧组件，多给通用工具，让模型智能自己发挥**。做 agent 时先问"能不能就是把数据摆在那让它自己查"，再考虑造轮子。[原文](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) · [HN 讨论](https://news.ycombinator.com/item?id=50779419)

### 📰 Agent 要闻简报

**Mistral 发布 Vibe：专攻"巨型老代码库"的编码 agent**
Mistral 把原来的 Le Chat 改名 Vibe，主打长时程编码任务，卖点是"在你家又大又乱的代码库（chonky codebase）里干活不迷路"。提供 CLI、VS Code 插件和云端沙箱 Web 三种形态，11 月中已上 macOS/Windows 桌面端。欧洲主权 AI 叙事 + 开源模型血统是它对抗 Claude Code/Codex 的差异化。[产品页](https://mistral.ai/products/vibe/) · [HN 讨论](https://news.ycombinator.com/item?id=50774578)

![Mistral Vibe](assets/2026-12-07/vibe.jpg)
*图：Mistral Vibe 官方宣传图（来源：[mistral.ai](https://mistral.ai/products/vibe/)）*

**AWS 推出 Greenlight：给 AI agent 的权限策略做"形式化验证"**
AWS re:Invent 后续落地：Greenlight 能起草并**形式化验证**（formal verification，用数学方法穷尽证明"这个策略绝不允许某类操作"，比测试更强——测试只能证明有 bug，验证能证明没 bug）AI agent 的权限策略。agent 时代的核心焦虑是"它拿着我的凭证会不会干出格的事"，这是云厂商第一次把数学级保证搬进 agent 权限管理。[来源](https://www.infoq.com/news/2026/12/aws-greenlight-agents/)

**DigitalOcean 推 MicroVM：给每个 agent 任务一台"可暂停的一次性虚拟机"**
轻量虚拟机（MicroVM，毫秒级启动的迷你虚拟机）按 agent 工作流设计：隔离、可挂起再恢复。参照系：以前 agent 跑危险命令像"在自己家客厅做化学实验"，现在每个任务发一间独立实验室，炸了不伤人，没做完还能封存明天接着做。[来源](https://www.infoq.com/news/2026/12/digitalocean-microvms/)

**Simon Willison：Datasette Agent——给 SQLite 数据库配个 AI 分析员**
Datasette（流行的 SQLite 数据浏览工具）作者推出内置 AI 助手，直接用自然语言分析本地 SQLite 数据，配合 datasette-llm 插件可接任意模型。这是他 12 月"Datasette Advent"系列第 4 弹。对数据工程师的意义：本地优先（数据不出机器）的 AI 数据分析又多了一个成熟选项。[来源](https://simonwillison.net/2026/Dec/5/datasette-agent/)

**GitHub Trending：chrome-devtools-mcp——让编码 agent 直接操控 Chrome 调试器**
Chrome DevTools 官方团队出的 MCP 服务器（MCP，Model Context Protocol，让 AI 模型调用外部工具的标准协议），让 agent 能直接读浏览器控制台、性能面板、网络请求。前端调试 agent 化的官方基础设施，日增 405 star。[仓库](https://github.com/ChromeDevTools/chrome-devtools-mcp)

---

## ☕ Java 工程

### 🔬 深度解析：Spring AI Agent 发布——Spring 官方把"类型安全 + 图编排"带进 agent 开发

**🎯 30 秒版本**：12 月 3 日 Spring 团队发布 Spring AI Agent：一套建在 Spring AI 2.1 之上的新模块，给 Java/Kotlin 开发者提供类型安全的 agent 构建与编排能力，并与 JetBrains 的 Koog 框架战略合作。目前在实验仓库孵化，计划 2027 年 5 月并入 Spring AI 3.0。对 Java 阵营来说，这是"官方正规军入场"的信号。

**背景铺垫**：
- **Agent = 模型 + 马具（harness）**：官方博客的比喻——LLM 是马，harness（缰绳、鞍具那套装备）是让马能拉车干活的所有外围工程：工具调用、记忆、流程控制。Spring AI 的 `ChatClient` 已经能拼出一个 agent，但拼装件是散的。
- **类型安全（type-safe）**：Java 的看家本领——编译期就检查"输入什么类型、输出什么类型"，写错了根本编不过。Python 阵营的 agent 框架（LangGraph 等）多是字典满天飞，运行时才炸。

**它到底加了什么**：
1. **`Agent<I, O>` 泛型抽象**：任何 agent 都实现统一接口，输入类型 I、输出类型 O 通常是你的领域 record（比如 `Agent<RefundRequest, RefundDecision>`）。同步 `result()` / 异步 `run()` 双模式，还有 `resumeResult()`——支持"跑到一半等人审批、之后从断点继续"的人机协同场景。
2. **双向互操作**：已有的 `ChatClient` 一行包装成 Agent；反过来任何 `Agent<I,O>` 也能作为工具挂给 ChatClient，让模型自己决定调不调。agent 套 agent 的组合是类型检查过的。
3. **类型安全的图编排**：多 agent 工作流用图（graph，节点是 agent、边是数据流向）表达，且边的两端类型必须匹配——把 LangGraph 式的图编排带进了编译期检查。
4. **企业级特性**：durable（持久化——进程崩了、机器重启，跑到一半的工作流能从存储里恢复接着跑）和 A2A 协议支持（Agent-to-Agent，Google 牵头的跨厂商 agent 通信标准）。
5. **虚拟线程友好**：第一个建在 Spring 新库 stream-source 上的项目（本周 Spring 博客刚好发了 [Stream-Source 公告](https://spring.io/blog/2026/12/01/stream-source-announcement)），底层用虚拟线程（JDK 21+ 的轻量线程，一台机器开几十万个不心疼），流式处理写成命令式代码，不用掉进响应式编程的回调地狱。

**JetBrains 合作是最大看点**：JetBrains 自己的 Kotlin agent 框架 Koog 早就走了"类型安全 + 图"路线，这次两家联手，Spring AI Agent 直接吸收 Koog 的设计精华。意味着 JVM 生态不会出现"Spring 系 vs JetBrains 系"的 agent 框架内战，而是合流。

**前因后果**：之前，Java 团队想做 agent，要么用 LangChain4j（社区项目，见 [Inside Java 本周刚发的 LangChain4j 调试 JVM 内存实战](https://inside.java/2026/11/29/jvm-memory-debugging/)），要么硬拿 Spring AI 的低层 API 自己拼，要么干脆转 Python。**为什么现在变**：企业 agent 需求爆发，而企业存量代码大半在 JVM 上；Spring AI 2.1 刚补齐会话记忆、工具调用确认等基础件，地基打好了才盖楼。**谁受影响**：Java 团队不用为 agent 重写技术栈；LangChain4j 会感受到官方压力；Python 阵营的框架设计（图编排、持久化）正在被 JVM 以更严格的类型系统"再实现一遍"。

**节奏**：现在起在 [spring-projects-experimental/spring-ai-agent](https://github.com/spring-projects-experimental/spring-ai-agent) 孵化几个月收集反馈，2027 年 5 月随 Spring AI 3.0 转正。[官方公告](https://spring.io/blog/2026/12/03/spring-ai-agent-announcement)

### 📰 Java 要闻简报

**JDK 28 特性冻结：12 个 JEP，结构化并发转正**
12 月 3 日 JDK 28 进入 Rampdown Phase One（特性冻结期），GA 定于 2027 年 3 月 9 日。12 个 JEP（JDK Enhancement Proposal，JDK 的正式特性提案）里最重磅的是 **JEP 543 结构化并发转正**——从 JDK 19 孵化、21 预览，一路改了 6 年终于落地：把"一组并发子任务"当一个整体管理，一个失败全部取消，不再泄漏线程。另有价值对象预览（Valhalla 十年磨剑）、AOT 编译（JEP 544，启动即巅峰，不用等 JIT 热身）、ZGC 启动提速 38%（JEP 545/546）。[JDK 28 项目页](https://openjdk.org/projects/jdk/28) · [Inside Java Newscast #118 盘点](https://inside.java/newscast/118/)

**JEP 548：Vector API 第 13 次孵化**
12 月 4 日官宣 Vector API（用一条指令同时算多个数据的 SIMD API，AI 推理、科学计算的底层加速器）第 13 轮进 JDK 28。孵了 13 轮转正无期的原因：在等 Valhalla 的价值类型落地后重写。老用户照旧用，新用户建议观望。[来源](https://inside.java/2026/12/04/jep548-target-jdk28/)

**Spring 博客：用 Spring Vault 管理密钥的最佳实践（修订版）**
12 月 4 日更新了 Vault 集成指南——把数据库密码、API key 等敏感信息从配置文件挪进 HashiCorp Vault（专业密钥保险柜），应用启动时动态领取、定期轮换。合规必备技能。[来源](https://spring.io/blog/2026/12/04/vault-managed-secrets-revisited)

**Inside Java：JIT 编译器如何处理"不可约控制流"**
12 月 3 日的深水文，讲 JIT（Just-In-Time 编译器，运行时把热点字节码编成机器码的组件）遇到不可约循环（goto 满天飞、没法画成整齐嵌套结构的控制流）时怎么办。写编译器、做性能优化的值得一读，普通业务开发者当 JVM 冷知识即可。[来源](https://inside.java/2026/12/03/irreducibility-in-jit/)

---

## 📋 今日其余动态

| # | 动态 | 板块 | 链接 |
|---|---|---|---|
| 1 | Strata：一键在 Windows/Linux/Mac 消费级硬件跑大模型的推理引擎，日增 1171 star 登顶 Trending | LLM | [GitHub](https://github.com/Niko1221/Strata) |
| 2 | icm-architect：把任何流程/问题设计成 ICM 工作区的 agent skill，日增 2810 star | Agent | [GitHub](https://github.com/RinDig/icm-architect) |
| 3 | thesysdev/openui：生成式 UI（Generative UI，界面由模型实时生成）开放标准，日增 1055 star | Agent | [GitHub](https://github.com/thesysdev/openui) |
| 4 | 吴恩达团队 openworker 上新 GitHub Trending（+498 star/日） | Agent | [GitHub](https://github.com/andrewyng/openworker) |
| 5 | VoiceStudio：开源全本地版 ElevenLabs，语音克隆/配音/听写，+736 star/日 | LLM | [GitHub](https://github.com/debpalash/VoiceStudio) |
| 6 | Infisical：开源密钥管理平台，新增 AI Agent 访问安全，+702 star/日 | Agent | [GitHub](https://github.com/Infisical/infisical) |
| 7 | GitHub 新星：forma——1.2MB 纯 Rust 无头 Blender 重写，专为 AI agent 做 3D 建模，一周 10890 star | Agent | [GitHub](https://github.com/wrong-nebula/forma) |
| 8 | GitHub 新星：openai/mcpfs——OpenAI 官方 MCP 文件系统工具，一周 2366 star | Agent | [GitHub](https://github.com/openai/mcpfs) |
| 9 | GitHub 新星：Lyra——单张 RTX 3060 从零训练 326M 参数 Transformer 全记录，一周 1699 star | LLM | [GitHub](https://github.com/luka0x12/Lyra) |
| 10 | Google 开源 ABFS：加速超大 Git 仓库开发的构建文件系统 | 工程 | [InfoQ](https://www.infoq.com/news/2026/12/google-abfs-large-git-repos/) |
| 11 | Uber Autoclean：自动删掉 100 万行陈旧代码和 1.6 万个特性开关 | 工程 | [InfoQ](https://www.infoq.com/news/2026/12/uber-autoclean-flag-cleanup/) |
| 12 | Cloudflare 采用 QuePaxa 无领导者共识算法 | 工程 | [InfoQ](https://www.infoq.com/news/2026/12/quepaxa-consensus-algorithm/) |
| 13 | arXiv：《AI 编码 agent 在 PR 里的 emoji 指纹》——能从代码评审留言识别出是不是 agent 写的 | LLM | [论文](http://arxiv.org/abs/2612.06172) |
| 14 | 我给 Claude 一架 $100 无人机：让模型自己写飞控代码实测的趣味实验（HN 热帖） | Agent | [原文](https://oleksgorpynich.com/blog/claude-drone) |

---

## 💡 一句话点评

今天的主线词是**"可验证性"**：腾讯把 416 条数学推理草稿全部摊开给人验算，AWS 用形式化验证锁死 agent 权限，Hatchery 证明"别压缩、留着原始日志让模型自己查"反而最强，Anthropic/OpenAI 联手提醒加密体系该换代了——AI 能力涨到这个份上，整个行业都在补"让人类能检查它"这一课。Java 阵营则迎来官方 agent 正规军，2027 年的 Spring AI 3.0 值得现在就盯。

---

<sub>🤖 本报告由 Hermes Agent 每日凌晨自动调研生成 · [HermesReports](https://github.com/knolonzhou/HermesReports)</sub>
