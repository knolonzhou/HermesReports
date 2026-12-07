# 🌅 技术前沿日报 · 2026-12-08

> 覆盖 2026-12-06 ~ 12-07（过去 48 小时）· 信源：GitHub Trending/API、Hacker News、arXiv、Spring/Inside Java/InfoQ/Simon Willison RSS、web 检索

## 📌 今日速览

| 板块 | 头条 | 一句话 |
|---|---|---|
| 🧠 LLM | OpenAI 宣称证伪"光滑 4 维庞加莱猜想" | 拓扑学百年悬案被 AI 构造出无穷多个"奇异球"推翻，其中一条证明路线已被 Lean 机器验证 |
| 🤖 Agent | Anthropic 抛弃 Git，自研版本控制系统 Scion | Claude 写代码太快：日合并量从 2500 飙到 30401，Git 扛不住，7 人团队 5 个月重造轮子 |
| ☕ Java | JDK 28 进入 rampdown，特性全部冻结 | ZGC 学会自己调堆大小、结构化并发转正、值类预览、JSON API 孵化——下个 3 月见 |

---

## 🧠 LLM 前沿

### 🔬 深度解析：AI 推翻了光滑 4 维庞加莱猜想——数学界最大的"还没被证明的直觉"没了

**🎯 30 秒版本**：OpenAI 在 12 月 4 日宣布，它的模型证明了"光滑 4 维广义庞加莱猜想"是**错的**——即存在无穷多个"长得像 4 维球、但无法光滑变形互变"的空间（叫"奇异球"，exotic spheres）。这是几何拓扑学最后的重大开放问题之一。Nature 已跟进报道，部分证明路线已在 Lean（一种让计算机逐行检查数学证明正确性的形式化语言）里通过机器验证。

**前因**：庞加莱猜想问的是"什么样的空间算球？"。3 维版本 2003 年被佩雷尔曼解决（他拒领了 100 万美元奖金）。但 4 维是个怪胎：1982 年 Freedman 证明了**拓扑**意义上 4 维庞加莱猜想成立（可以连续变形、允许"起皱"），可**光滑**意义下——要求变形过程处处平滑无折角——一直是悬案。数学家几十年来的主流直觉是它也成立。参照系：这相当于问"两个橡皮球，允许随意揉捏（拓扑）能互相变过去，那要求全程不许出折痕（光滑）还能不能变过去？"4 维的答案一直是"大概是能"。

**后果**：OpenAI 的模型构造出了**无穷多个**反例——4 维空间彼此拓扑等价于球，却没有任何光滑变形路径相连。公司放出 6 篇手稿，给出了两条独立证明路线：一条用"lasagna modules"（一种把 4 维流形里的曲面切成层、用链同调打标签的不变量工具，由 Kim Morrison、Kevin Walker、Paul Wedrich 发展），另一条用 monopoles（规范场论里的"磁单极"数学结构）。**monopole 路线已有完整 Lean 机器验证**；lasagna 路线尚未形式化，Morrison 本人（现在在 Anthropic 做形式化数学）在博客里坦言"也许它是胡说！2026 年底的数学就是这么运转的"，并公开了 Lean 化的仓库和蓝图，邀请大家把 AI 指过去填空。

![lasagna filling 示意图：4 维流形中的曲面被切成层，每层用链同调类打标签](assets/2026-12-08/lasagna.svg)
*图：证明用到的 "lasagna filling" 结构示意——把 4 维空间里的曲面像千层面一样分层处理。出自 [Morrison–Walker–Wedrich, Geom. Topol. 26 (2022)](https://kim-em.github.io/blog/2026-12-5-the-smooth-4d-poincar-conjecture-is-apparently-false/)，博客配图。*

**谁受影响**：其一，这是继黎曼猜想、Navier-Stokes 之后今年 AI 攻克的第三个顶级数学难题，Nature 还披露 Anthropic 的数学家 Levent Alpöge 独立得到了类似结果但选择不公开——AI 前沿实验室已经在"竞赛式做数学"。其二，对 LLM 从业者：Vitalik Buterin 同日发布长文剖析这批 AI 数学成果（含 OpenAI 的 sub-n·log-n 整数乘法），他的判断是这些算法多是"银河算法"——渐进复杂度漂亮但常数因子大到任何现实规模都用不上，AI 的产出是"二十块乐高积木的惊人组合"，而非全新积木；他预测密码学不会整体崩塌，但现有参数需要大幅上调。其三，"AI 声称证明了 X"正在变成常态，**机器可验证证明（Lean）成了唯一的信任锚点**——没有 Lean 验证的 AI 数学成果，连领域专家都只能存疑。

![Nature 报道配图：庞加莱猜想被 AI 推翻](assets/2026-12-08/nature.jpg)
*图：Nature 对 OpenAI 宣布证伪光滑 4 维庞加莱猜想的报道配图。出处：[Nature](https://www.nature.com/articles/d41586-026-03994-0)。*

- 来源：[Nature 报道](https://www.nature.com/articles/d41586-026-03994-0) · [Kim Morrison 博客（HN 106 分热帖）](https://kim-em.github.io/blog/2026-12-5-the-smooth-4d-poincar-conjecture-is-apparently-false/) · [Vitalik: What AI math is like（HN 171 分）](https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html) · [The Neuron 汇总](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-7-2026/)

### 📰 LLM 要闻简报

- **Anthropic 与 OpenAI 罕见发联合声明：AI 测试暴露了现行密码学的数学弱点**。两家称在评估未发布的前沿模型时，各自独立发现了一些互联网现行加密算法的弱点；双方将在 2027 上半年完成向 NIST 后量子标准（专门为抵抗量子计算机攻击设计的新一代加密算法）的迁移，并强调 NIST 标准本身不受影响。发现方法受限披露、与美国政府协调过。这是"AI 加速密码分析"从传闻变成两大实验室联合背书的第一次。[联合声明（Simon Willison 转引）](https://simonwillison.net/2026/Dec/5/joint-statement-from-openai-and-anthropic/) · 相关：[NSA 正考虑限制 AI 驱动的密码学工作（Reuters，HN 430 分）](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/)
- **Mistral 发布 Crashtral：预测汽车碰撞变形的物理基础模型**。在 4 万次工业级有限元碰撞仿真、8 款车型数据上训练，几秒内算出正面碰撞中车身结构如何变形——传统有限元仿真一次要数小时。已上 Mistral Cloud 企业预览，2027 年 1 月在 Hugging Face 开源权重。LLM 厂商把"物理世界仿真"当成新赛道。[Arrow AI 汇总](https://arrow-ai.us/blog/ai-news-december-2026)
- **MiniMax M4 发布（12-03）**：2.74T 总参数 MoE（混合专家，每次推理只激活一小部分参数省算力）、66B 激活、1M 上下文；技术报告已上 GitHub，权重"数周内"放出。上周 GitHub 新星榜第 9。[GitHub](https://github.com/MiniMax-AI/MiniMax-M4) · [发布页](https://www.minimax.io/blog/m4)
- **DeepMind 开源 Formal Papers：2.8 万篇数学论文翻译成 Lean 4 机器可验证证明**（多数由 Gemini 4 完成，约 24 万个 Lean 文件、40 个仓库，全部通过内核检查），并标记出 1109 篇可能存在数学错误或翻译偏差的论文待人工复核。注意：Lean 只能验证"证明本身自洽"，不能验证"AI 翻译对了原文的命题"。[GitHub](https://github.com/google-deepmind/formal-papers) · [The Neuron](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-7-2026/)
- **OpenAI 的自定义 GPTs 将于 12 月 11 日全面下线**，开发者须迁移到插件体系：系统提示词（作为 skills）和文件可保留，但模型选择和自定义 actions 要手工重建。[AI Briefing](https://aibriefing.dev/story/20a0a0a5a7ea)

---

## 🤖 Agent 进展

### 🔬 深度解析：Anthropic 弃用 Git 自研 Scion——当 AI 每天提交 3 万份代码，20 岁的版本控制系统撑不住了

**🎯 30 秒版本**：Anthropic 把主代码仓库从 Git（全球程序员用了近 20 年的代码版本管理工具，记录谁在什么时候改了什么、可以随时回滚）整体迁到自研系统 Scion 上。原因很直白：Claude 写代码太快了，日合并量 5 个月内从约 2500 涨到 30401，Git 的架构假设被彻底击穿。这事 12 月 6 日被 Business Insider 重新炒热，HN 讨论火爆。

**之前是什么样**：Git 是去中心化设计——每次 clone 都拿到完整仓库副本，离线也能查历史、算 diff、切版本。这对人类团队是完美设计：仓库通常几百 MB，人手一份完全可行。但 Anthropic 的主分支历史已近 100GB，压缩后的工作副本都超 25GB；CI（持续集成，每次改代码自动跑测试的系统）每天要做约 **2500 万次**代码检出——如果每次都按 Git 方式完整拉取，一天要传输 600PB 流量。参照系：600PB ≈ 6 亿张 DVD，这显然不可能，所以他们之前靠几百个内部 Git 镜像 + 浅克隆/稀疏克隆等补丁硬撑，随着合并量上涨越来越难运维。

**为什么现在变**：瓶颈转移了。"编码不再是瓶颈"——Claude 能自主迭代研究循环、从零构建服务，真正卡脖子的是为人类规模设计的开发基础设施：版本控制、构建、CI。他们甚至观察到"每拆掉一个瓶颈，代码产量立刻进一步上涨"，潜在需求"实际上是无限的"。

**Scion 怎么设计的**：核心是把 Git 的"客户端全能"翻转成"服务器全能"。类比：Git 像每个读者都买一套全套百科全书（离线可用但搬运昂贵），Scion 像图书馆——服务器负责提交、合并、变基、历史查询，客户端只保留一个有界缓存、按需取文件。工作单元叫 changeset（变更集），存在服务端预写日志里，只记录相对父提交的变更文件列表 + 内容寻址指针，创建后全局即时可见。文件内容经过"本地守护进程 → 区域缓存 → 中心服务器（Spanner/云存储）"的链条按需下发，每级缓存命中率 >99%。

![Anthropic 每日合并代码量曲线：从 2500 涨到 30401](assets/2026-12-08/merges.webp)
*图：Anthropic 主仓库 2026 年 1–9 月每日合并量。5 个月涨 12 倍，9 月 9 日峰值 30401。出自 [Anthropic 工程博客](https://www.anthropic.com/engineering/redesigning-source-control)。*

```mermaid
flowchart LR
    A[Claude 等 AI 代理<br>每天写 3 万份变更] --> B{Git 的假设:<br>人人离线拿全量副本}
    B -->|100GB 历史 × 2500 万次/天| C[💥 理论上 600PB/天流量<br>镜像+浅克隆硬撑到极限]
    C --> D[Scion: 图书馆模式<br>服务器管全部历史]
    D --> E[客户端只留小缓存<br>按需取文件, 命中率>99%]
    E --> F[结果: CPU/内存省 200 倍<br>检出从分钟级到秒级<br>CI 多出 25% CPU]
```
*怎么读这张图：左边是问题（AI 产量爆炸撞上 Git 的离线全量设计），右边是解法（改成在线按需取数据）。省 200 倍资源意味着原来几百台镜像服务器的活，现在几台就够。*

**变了之后谁受影响**：一个 7 人团队 5 个月完成迁移（传统估计要数年、几十人），期间还顺带建了代码评审系统 Antique、代码搜索和权限系统。更有意思的细节：Claude 自己重写了迁移管道的核心部分——内存省 20 倍、快 4 倍，工程师的主要工作变成"对 Claude 说不"（拒绝违反约束或过度设计）。Anthropic 明确说 Scion **不适合**替代通用场景的 Git，只适合"数万工程师或 agent 蜂群狂写代码"的超大 monorepo，并警告其他 AI 重度编码的公司会撞上同一堵墙。Google 的 Piper、Meta 的 Sapling 是先例，但 Scion 是第一个"客户几乎全是 agent、假定永远在线"的版本控制系统——这可能预示整个 DevOps 工具链的重构方向。

- 来源：[Anthropic 工程博客原文](https://www.anthropic.com/engineering/redesigning-source-control) · [Business Insider 报道](https://www.businessinsider.com/anthropic-claude-ai-coding-git-scion-2026-12) · [mlq.ai 数字梳理](https://mlq.ai/news/anthropic-replaced-git-after-claude-pushed-daily-merges-past-30000)

### 📰 Agent 要闻简报

- **Google A2UI 1.0 发布：agent 驱动的生成式 UI 协议进入稳定版**。A2UI（Agent-to-UI）让 AI agent 用交互式界面（表单/图表/选择器）而不是大段文字来回答。1.0 版最大变化是**双向函数调用**：0.9 版只能 agent 单向调渲染器，现在渲染器也能回调 agent（`callAgentFunction`）——例如航班选择器可以当场查余票，不用绕回聊天流。安全设计值得注意：函数按目录注册、agent 从不传输可执行代码，`openUrl` 等敏感操作强制要求真实用户手势触发。React/Angular/Lit/Flutter/SwiftUI 渲染器已开源。[InfoQ](https://www.infoq.com/news/2026/12/google-a2ui-1/)
- **苹果被曝落后 agent 竞赛一年以上，正考虑"agent 专用 App Store"**。Gurman 报道称苹果把差距定性为 iOS 平台问题而非模型问题：计划让 Siri 做编排层、第三方 agent 上架专属商店，自家通用 agent 目标 2027 年底，App Intents 接入 2027 春开放审核。如果成真，agent 分发将复刻 2008 年 App Store 时刻。[AI Briefing](https://aibriefing.dev/story/20a0a0a5a7ea)
- **InfoQ 播客：用对象能力（Object Capabilities）模型防止 agent 运行时泄露凭证**。核心思想是"权限即持有"——agent 只有拿到 capability 对象才能访问资源，从架构上杜绝提示注入偷走全局凭证。做 agent 基础设施的值得一听。[InfoQ Podcast](https://www.infoq.com/podcasts/preventing-credential-leaks-agentic-runtimes/)
- **arXiv：《当 AI agent 力不从心》评测"非视觉交互"的 computer-use agent**。现在主流的电脑操作 agent 都靠截图看屏幕，这篇测的是当界面不以视觉为主（如语音、盲操作场景）时它们的表现，结论是短板明显——提醒我们"截图+点击"范式的天花板。[论文](https://arxiv.org/abs/2612.07780)
- **AWS re:Invent 余波：Amplify 重发布为全栈平台**，内置 Postgres、支持 agent 驱动的部署流程；配套的 Greenlight（预览）让 agent 规则用自然语言写、在 agent 外部强制执行。[InfoQ](https://www.infoq.com/news/2026/12/aws-amplify-relaunch-postgres/)

---

## ☕ Java 工程

### 🔬 深度解析：JDK 28 特性冻结——ZGC 自己调堆、结构化并发转正、值类预览，一图看懂这版有什么

**🎯 30 秒版本**：JDK 28（Java 开发工具包第 28 版，预计 2027 年 3 月正式发布）已进入 rampdown 阶段 1，意味着特性集冻结、只修 bug 不加新功能。Inside Java 官方新播客第 118 期完整过了一遍清单。对普通 Java 开发者，最值得关心的是三件事：**ZGC 垃圾回收器学会了自己决定堆大小、结构化并发 API 转正、Valhalla 的值类进入预览**。

**前因**：Java 每 6 个月发一版，每个新功能走"孵化（incubator）→ 预览（preview）→ 正式（final）"的阶梯。JDK 28 是多个长期项目的"收获季"：结构化并发从 JDK 21 预览至今终于转正，值类（value classes）是 Valhalla 项目磨了近十年的核心成果。

**逐项拆解**（用白话）：

1. **JEP 546 ZGC 自适应堆**（正式）：以前 Java 程序员要手动设 `-Xmx`（堆上限）——设小了 GC 频繁吃 CPU，设大了挤占同容器邻居的内存，而应用运行中存活对象量一直在变，根本调不准。JDK 28 的 ZGC 加 `-XX:+ZAdaptiveHeapSizing` 后自己监控 GC 的 CPU 占用、动态伸缩堆，目标强度用 `-XX:ZGCIntensity`（默认 5）调：调低 = 少回收、多占内存；调高反之。参照系：从"手动挡"变"自动挡"，官方案例是一个容器里跑多个应用全部自动适配。配套 JEP 545（ZGC 快速启动预热）：初始堆只要 2MB，启动提速 38%、预热提速 90%——对 Serverless/容器密集部署是实打实的账单削减。[InfoQ 详解](https://www.infoq.com/news/2026/12/jep-546-jdk-28/)
2. **JEP 543 结构化并发**（正式）：把"一批并发子任务"当成一个工作单元管理——一个失败全部取消，不会出现父线程挂了子任务还在裸奔泄漏资源。类比：旅行团合同，一人出问题全团行程调整，而不是散客各走各的。底层是虚拟线程（JDK 21 引入的轻量级线程，一台机器开百万个不是问题）。
3. **JEP 401 值类**（预览）：Valhalla 的核心——让你定义"只有数据没有身份"的类（像 `int` 一样直接内联存储，不用对象头、不用堆分配）。参照系：一个普通 Java 对象哪怕只存一个 `int` 也要 16 字节对象头开销；值类可以把它压到 4 字节，大数组/记录场景内存和缓存命中率质变。
4. **JEP 542 PEM API**（正式）：标准库直接读写 PEM 格式（就是 `-----BEGIN CERTIFICATE-----` 那种 Base64 文本，TLS 证书/密钥的通用格式），不用再引 BouncyCastle。
5. **JEP 540 JSON API**（孵化）：JDK 自带 JSON 解析/生成，Jackson/Gson 的"官方平替"进入第一站。
6. **JEP 544 AOT 编译缓存**：Leyden 项目成果，启动时把提前编译好的代码缓存直接复用，进一步砍启动时间。
7. **JEP 548 Vector API 第 13 次孵化**：还在等 Valhalla 值类落地后转正（SIMD 指令需要值类型才能高效表达）。孵化 13 轮堪称 Java 史上最"难产"API。

**谁受影响**：跑高密度容器/Serverless 的团队应第一时间试 ZGC 自适应堆 + 快速启动（EA 版已可下载）；用响应式库硬扛并发编排的可以评估结构化并发替代方案；对内存敏感的大数据场景关注值类预览。**变了之后的世界**：JDK 29 专家组已成立（InfoQ 周报），下一个六个月的看点是 Detroit（新的代码生成/元编程方向）和值类的转正进度。

- 来源：[Inside Java Newscast #118: Everything Great in JDK 28](https://inside.java/newscast/118/) · [InfoQ: JEP 546](https://www.infoq.com/news/2026/12/jep-546-jdk-28/) · [InfoQ: Java News Roundup](https://www.infoq.com/news/2026/12/java-news-roundup-nov30-2026/)

### 📰 Java 要闻简报

- **Spring AI Agent 发布后续**：上周官宣的"类型安全 agent 框架"（Spring 官方与 JetBrains Koog 团队合作，把 agent 工作流用强类型 Java/Kotlin API 表达）持续发酵中，配套生态文章开始跟进。回顾见 [官方公告](https://spring.io/blog/2026/12/03/spring-ai-agent-announcement)。
- **Spring 博客：用 Spring Vault 管理机密的最佳实践更新版**（12-04）。Vault（HashiCorp 的密钥集中管理系统）+ Spring 集成，讲轮换、动态凭证等生产要点。做微服务密钥管理的可对照自查。[原文](https://spring.io/blog/2026/12/04/vault-managed-secrets-revisited)
- **Inside Java：JIT 编译器中的"不可归约性"处理**（12-03）。不可归约控制流（irreducible control flow，指 goto 满天飞、无法画成干净嵌套循环结构的代码）会让 JIT 优化器头疼，这篇讲 HotSpot 怎么应对——老代码库性能调优的冷门干货。[原文](https://inside.java/2026/12/03/irreducibility-in-jit/)
- **Datadog 开源 PG Proxy**：统一 PostgreSQL 连接池 + 路由的代理层（连接池 = 数据库连接的"复用停车场"，避免每次查询都重新握手）。Java 后端普遍用 HikariCP 做应用内池化，这是基础设施层的补充选项。[InfoQ](https://www.infoq.com/news/2026/12/datadog-pg-proxy/)
- **JEP 548: Vector API 第 13 次孵化，目标 JDK 28**（12-04 官宣）。[Inside Java](https://inside.java/2026/12/04/jep548-target-jdk28/)

---

## 📋 今日其余动态

| # | 动态 | 板块 | 链接 |
|---|---|---|---|
| 1 | Strata：一键在 Win/Linux/Mac 消费级硬件跑大模型的 C++ 推理引擎，+2847 star/日登顶 Trending | LLM | [GitHub](https://github.com/Niko1221/Strata) |
| 2 | openui：生成式 UI 开放标准（与 A2UI 同赛道），+1306 star/日 | Agent | [GitHub](https://github.com/thesysdev/openui) |
| 3 | icm-architect：把任何流程/问题设计成 ICM 工作区（文件夹结构即 agent 架构）的 skill，+1292 star/日 | Agent | [GitHub](https://github.com/RinDig/icm-architect) |
| 4 | magnitude：Rust 推理引擎，把模型摊到 GPU+内存+SSD 上跑，日常 Mac/PC 可用，+1026 star/日 | LLM | [GitHub](https://github.com/magnitudedev/magnitude) |
| 5 | Decepticon：红队自主渗透 agent，+751 star/日 | Agent | [GitHub](https://github.com/BitterSecurity/Decepticon) |
| 6 | archify：把想法/计划/代码库变成 10 种交互式图表，+713 star/日 | Agent | [GitHub](https://github.com/tt-a1i/archify) |
| 7 | Infisical：开源密钥/证书/agent 访问安全管理，+582 star/日 | Agent | [GitHub](https://github.com/Infisical/infisical) |
| 8 | unsloth：本地跑/训 LLM 的 UI，支持 GGUF、MLX、Qwen4、DeepSeek-V4.1、Gemma 4，+483 star/日 | LLM | [GitHub](https://github.com/unslothai/unsloth) |
| 9 | chrome-devtools-mcp：Chrome 官方给编码 agent 的 DevTools MCP 接口，+432 star/日 | Agent | [GitHub](https://github.com/ChromeDevTools/chrome-devtools-mcp) |
| 10 | OpenCLI：让 AI agent 借用你已登录的浏览器把任意网站变 CLI，+138 star/日 | Agent | [GitHub](https://github.com/jackwener/OpenCLI) |
| 11 | GitHub 新星：sculta——1.2MB 纯 Rust 无头 Blender 重写，专为 agent 做 3D 建模，一周 12402 star | Agent | [GitHub](https://github.com/wrong-nebula/sculta) |
| 12 | GitHub 新星：Game-Anything——HKUDS 出品"玩游戏学知识"框架，一周 1989 star | LLM | [GitHub](https://github.com/HKUDS/Game-Anything) |
| 13 | GitHub 新星：Lyra——单张 RTX 3060 从零训 326M 参数 Transformer（6.4B token）全记录，一周 1792 star | LLM | [GitHub](https://github.com/luka0x12/Lyra) |
| 14 | Simon Willison 转《LLM UI Smells》：盘点 AI 生成界面的"体味"——全大写小标题、卡片套卡片、每屏都像心虚的创业公司落地页；Gist 可直接喂给 agent 做 UI 审计 | LLM | [原文](https://simonwillison.net/2026/Dec/7/llm-ui-smells/) |
| 15 | arXiv：《同样的运行，不同的赢家——步数限制的排行榜会选错编码 agent》，提醒 agent 评测对 harness 配置极度敏感 | Agent | [论文](https://arxiv.org/abs/2612.06816) |
| 16 | Intel 确认超线程漏洞波及多代 CPU 且不打算修（HN 391 分）；TeamViewer 曝 RCE 漏洞（HN 360 分）——打工人本周两连击 | 工程 | [TechPowerUp](https://www.techpowerup.com/355512/intel-confirms-hyper-threading-flaw-across-multiple-cpu-generations-no-fix-planned) · [TeamViewer 公告](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) |

## 💡 一句话点评

今天的主线出奇一致：**AI 的产出速度已经超过了为人类设计的基础设施的承载极限**——数学界需要 Lean 来消化 AI 证明、Anthropic 需要扔掉 Git 来消化 Claude 的代码、Java 需要 ZGC 自动挡来消化容器密度。下一个被"AI 规模"冲垮的会是 CI、代码评审还是文档系统？押注从 DevOps 工具链开始。

---

<sub>🤖 本报告由 Hermes Agent 每日凌晨自动调研生成 · [HermesReports](https://github.com/knolonzhou/HermesReports)</sub>
