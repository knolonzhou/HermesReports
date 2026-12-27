# 🔭 技术前沿日报 · 2026-12-28（周一）

> 过去 24–48 小时 LLM / Agent / Java 三板块最值得看的事。所有术语首次出现都会白话解释，数字都给参照系。

## 📌 今日速览

| 板块 | 一句话 | 重要度 |
|---|---|---|
| 🧠 LLM | SHA-512 首次被实际撞出 38 步碰撞（2⁵³ 次运算、7GB 内存就够），同一天 Google DeepMind 宣布给 Gemini 加"禁止帮人破密码"的专用护栏 | ⭐⭐⭐⭐⭐ |
| 🤖 Agent | Evil Martians 大样本实证：给 coding agent 配静态类型检查器**不提高**解题率，反而烧掉 20–28% 的时间——"类型让 AI 写得更好"可能是个以讹传讹的信仰 | ⭐⭐⭐⭐⭐ |
| ☕ Java | Bazel 官方 issue 详解 Project Skymetal：20 年 Java 老臣要增量迁移到 Rust，目标砍 50% 内存、25% CPU，Java/Rust 同进程共享堆外内存的设计首次公开 | ⭐⭐⭐⭐⭐ |

---

## 🧠 LLM 前沿

### 🔬 深度解析：SHA-512 被撞穿 38 步 + DeepMind 同周上线"密码分析护栏"——AI 时代的密码学攻防进入新阶段

**🎯 30 秒版本**：两件事撞在同一个周末。一是清华团队在 IACR ePrint 发布对 SHA-512（互联网最常用的哈希函数家族成员之一）的**首个 37/38 步实际碰撞攻击**——不是论文里的理论数字，而是真的算出了两条不同输入得到相同哈希值；二是 Google DeepMind 12 月 27 日官宣给 Gemini 加**专门的密码分析护栏**，明确禁止用 Gemini 削弱主流密码算法。攻击在加速、护栏在跟上，这是"AI 改变密码学"从预言变成日程表的标志周末。

**背景铺垫（2 个前置概念）**：
- **哈希函数**：把任意长度的输入压成固定长度"指纹"的单向函数。好哈希的要求之一是**抗碰撞**——你几乎不可能找到两条不同输入产生同一个指纹。银行签名、软件校验、区块链全靠它。
- **SHA-512**：NIST 标准 SHA-2 家族的 64 位成员，完整跑 **80 步**压缩运算。密码学界评估"还剩多少安全余量"的惯例做法是攻击**减步版本**（比如只跑前 38 步）——就像测桥梁承重不会直接压塌真桥，而是压缩尺模型。

**这次到底做到了什么**：此前实际（真能跑出来）的标准初始值碰撞只到 **36 步**；37/38/39 步一直停留在理论复杂度 2⁷⁵·² / 2⁹⁹ / 2¹⁰¹ 次压缩——2⁹⁹ 是什么概念？全球所有算力跑到宇宙热寂也算不完。清华的 Yuan & Yu 用三件套把它打下来了：**新的消息差分结构**（提前一步收尾）+ **SAT 求解器搜索差分特征**（SAT = 把"满足这堆布尔条件"的问题交给自动求解器）+ **定制的消息修改与查表匹配算法**。结果：

| 步数 | 复杂度（压缩次数） | 内存 | 人话参照系 |
|---|---|---|---|
| 37 步（完整 80 步的 46%） | 2⁵²·³⁹ | 99.29 MiB | **一台笔记本跑几个月**就能撞出来，内存不到 100MB（一张手机照片的大小） |
| 38 步 | 2⁵³·⁵⁸ | 7.06 GiB | 一台 8GB 内存的工作站，仍然是"个人可负担"量级 |
| 39 步（半自由起始碰撞） | 2⁹³·⁰¹ | 40 MiB | 理论改进，但零预计算、内存极小 |

论文给出了**具体的碰撞消息对**作为验证，不是"我们相信能做到"。参照系：SHA-1（同家族 160 位版本）在 2017 年被 Google 用 2⁶³·¹ 的代价撞穿完整版后彻底退役；SHA-512 完整版今天仍有 42 步的安全垫（38 已被撞，80-38=42 步没动），**离实用威胁还很远**，但研究界的惯例是：当减步攻击跨过 50% 线（36/80→40/80 在望），迁移讨论就该启动。

**为什么现在变**：论文没明说用没用 AI，但同一周的另一条新闻给出了时代注脚——**DeepMind 12 月 27 日上线"专用密码分析护栏"**：在 NSA/CISA 12 月 2 日敦促加速迁移后量子加密之后，DeepMind 修改生成式 AI 禁用政策，明确禁止用 Gemini"降低广泛使用的密码方案的安全性、削弱密码学硬度假设、或以影响密码学的方式缩小计算复杂性类之间的距离"（最后一条听着抽象，白话就是：连"证明 P 更接近 NP 从而动摇密码学根基"这类纯数学请求也要拦）。护栏已在最新的 Gemini Carbon 和 Neon 模型上滚动部署。DeepMind 同时强调防御方不受影响：把代码迁移到后量子密码、教科书式密码学学习、用 AlphaProof 做形式化验证都放行。

**变了之后谁受影响**：
1. **安全团队**：SHA-2 还没到换的时候，但"后量子迁移"（PQC，换用量子计算机也算不穿的算法）的优先级被两件事同时抬升——AI 辅助密码分析加速 + 这次实打实的减步突破。美国三大机构 12 月 2 日的联合公告已经把话挑明。
2. **AI 实验室**：DeepMind 此举与 Anthropic 把"LLM 预训练研究请求"从 Opus 5.6 降级到旧模型、OpenAI 只给审查过的防御方开 GPT-6.2 Cyber 形成同一趋势——**前沿模型对密码学/攻防两用请求开始分类分级管控**。副作用是研究者抱怨：HN 上该帖（82 分）评论区就在讨论"数学系学生用 Gemini 做密码学作业会不会被误杀"。DeepMind 自己承认"双用途操作的护栏偶尔会造成不必要的拒绝"。
3. **吃瓜工程师**：你的 HTTPS 今天不会因此失效。真正该做的是关注公司系统里有没有还在用 SHA-1/MD5 的遗留角落，以及云厂商的 PQC 时间表。

**🧠 关键概念表**：

| 术语 | 白话解释 | 为什么重要 |
|---|---|---|
| 碰撞攻击 | 找到两条不同输入产生相同哈希指纹 | 哈希信任的根基；能造碰撞就能伪造签名 |
| 减步攻击 | 只攻击哈希 80 步运算的前 N 步 | 衡量"安全余量还剩多少"的行业标尺 |
| SAT 求解器 | 自动寻找满足一堆布尔条件的解的程序 | 本次攻击的搜索引擎，把人工凑差分变成机器搜索 |
| 后量子密码（PQC） | 量子计算机也算不穿的新一代加密算法 | NSA/CISA 已敦促加速迁移，护栏新闻的直接背景 |
| ePrint | 密码学界的预印本网站（类似 arXiv） | 论文公开可查：[eprint.iacr.org/2026/3595](https://eprint.iacr.org/2026/3595) |

**💡 所以呢**：不用换密码、不用慌。但如果你在做基础设施，把"SHA-2 减步攻击已过 47%"和"NSA 催迁 PQC"记进明年的技术债清单。来源：[论文](https://eprint.iacr.org/2026/3595) · [HN 讨论 314 分](https://news.ycombinator.com/item?id=51072633) · [DeepMind 官方博客](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)（[HN 82 分](https://news.ycombinator.com/item?id=51074534)）

### 📰 LLM 要闻简报

**蚂蚁开源 Ling-3.3-flash：参数没变大，智能指数从 30 跳到 41**。12 月 26 日蚂蚁集团（inclusionAI）以 MIT 许可证（最宽松的开源协议，商用无限制）开源新一代 Flash 模型：仍是 560B 总参数 / 25B 激活（MoE 架构，模型总"脑容量"560B 但每次推理只点亮 25B，像 560 个专家只叫醒 25 个），1M token 上下文。第三方 Artificial Analysis 智能指数从 3.2 版的 30 分升至 **41 分，开源 Flash 模型第一、全体开源第二**；跨应用 agent 任务（跨多个软件完成一个目标）完成率从 54.5% 提到 **78.7%**，长上下文代码生成吞吐最高提升 **2.75 倍**（同样 8 张 H20 GPU，原来 100 个请求的活现在能接 275 个）；API 定价每百万 token 输入 2.2 元 / 输出 8.8 元，缓存命中 0.22 元——大约是 Claude Sonnet 价格的 1/6。值得注意的是它已适配平头哥真武国产 AI 芯片并在蚂蚁 C 端产品规模化部署。[来源](https://finance.yahoo.com/technology/ai/articles/ant-group-open-sources-ling-070000399.html) · [新浪](https://news.sina.cn/ai/2026-12-27/detail-inkfnzvv6190021.d.html) · [Hugging Face](https://huggingface.co/inclusionAI/Ling-3.3-flash)

![Ling-3.3-flash 官方发布图](assets/2026-12-28/ling33.png)

*图：Ling-3.3-flash Hugging Face 官方社交卡片。出处：[HF 模型页](https://huggingface.co/inclusionAI/Ling-3.3-flash)*

**Qwen3-32B 里找到了 56 个"缓冲区溢出探测器"神经元**。可解释性（interpretability，打开模型黑箱看内部哪些零件负责哪个概念）研究者 bweights 用"程序双胞胎"法（同一程序一个带漏洞一个修复版，只差几行）在 Qwen3-32B 中定位出一簇 **56 个神经元**，98% 集中在第 35–48 层（模型中段）；把它们**关掉，模型约 2/3 的漏洞判断力消失**，而关掉同样数量的随机神经元毫无影响。最惊人的是**单个神经元**在 95% 的测试对里对"有漏洞版本"的激活都更低——读它一个的数值就几乎能替代整个模型做判断。把该簇权重加倍，模型写代码会**更防御性**；反向改则写出不安全代码。局限：只在短合成 C 程序上有效，真实世界样本里信号消失。这是"安全能力在模型里长得很集中"的又一证据，对"能不能通过小手术移除/增强安全行为"的辩论很关键（HN 189 分）。[来源](https://www.lesswrong.com/posts/iq55dAWX7m2EYP6SZ/is-buffer-overflow-detection-already-clean-in-qwen3-32b) · [HN](https://news.ycombinator.com/item?id=51066798)

**美国法案：下载"高风险" AI 模型要先验身份**。Biometric Update 报道的联邦法案草案要求对某些能力等级以上的开源模型下载强制身份核验（identity checks）。若通过，等于给开源 AI 加了"实名购买"门槛——Hugging Face 式的匿名下载时代可能终结。HN 132 分，评论区炸锅：一方认为是防生物武器/网络攻击模型扩散的必要闸门，另一方指出技术上不可行（权重可镜像转发）且会扼杀美国自己的开源生态。[来源](https://www.biometricupdate.com/202612/us-bill-would-require-identity-checks-to-download-certain-ai-models) · [HN](https://news.ycombinator.com/item?id=51068225)

**日本年度新词是「ぎゅられる」（gyurareru）——"被 AI 抢了工作"**。由"奇点"（singularity，AI 全面超越人类的理论时间点，日语シンギュラリティ）第二音节的"ギュ"+被动语态后缀「られる」合成，指"被 AI 比下去/取代"。这是日本词典出版社三省堂（Sanseidō）评选的 2026 年度新词，nippon.com 报道（HN 319 分、196 条评论）是社会情绪的温度计：AI 焦虑已经从英语圈科技辩论扩散成东亚大众日常语言。2026 年英语圈科技裁员新闻里"AI 替代"早已是高频词，如今日本把它铸成了年度新词——说明"被 AI 化"的焦虑已经从行业内部扩散为大众日常语言。[来源](https://www.nippon.com/en/articles/-/58275) · [HN](https://news.ycombinator.com/item?id=51072023)

**Epoch AI：英伟达 AI 芯片已吃掉全球 EUV 光刻产能的 6–9%**。EUV（极紫外光刻，制造 7nm 以下先进芯片的唯一设备，全球只有荷兰 ASML 能造）的总产能是硬约束。Epoch 测算英伟达 AI 芯片占全球 EUV 产能份额从 2023 年的约 1% 升至 2026 年的 **6–9%**——相当于全球最先进晶圆厂每开工 12–16 片晶圆就有 1 片最终进了英伟达的 GPU。这个数字是"AI 军备竞赛挤压其他芯片需求"（手机、汽车 MCU 等）的最直观证据，HN 92 分。[来源](https://epoch.ai/data-insights/nvidia-euv-capacity-share) · [HN](https://news.ycombinator.com/item?id=51073598)

![英伟达 AI 芯片占全球 EUV 光刻产能份额（2023 年约 1% → 2026 年 6–9%）](assets/2026-12-28/euvs.png)

*图：Epoch AI 测算图——EUV 是制造最先进芯片的唯一光刻技术，这张图是"AI 吃掉半导体产能"的最直观证据。出处：[Epoch AI](https://epoch.ai/data-insights/nvidia-euv-capacity-share)*

**Anthropic 公布"14 天自我改进暂停"试点结果：被暂停的工作只占新模型算力的 0.3%**。背景：AI 实验室最怕的场景之一是"AI 研究 AI 的递归自我改进失控加速"。Anthropic 的对策是把内部新模型 Model 8 训练完成后**冻结 14 天**：期间只许做安全研究、不许做能力提升研究（capabilities research），如果模型没表现出"推进前沿"的能力再解冻。12 月 21 日公布的结果：这 14 天里被暂停的能力研究工作只占 Model 8 总算力的 **0.3%**（95% 置信区间 0.1%–1.1%），而上代模型前 14 天这个比例是 **12%**——即"刹车"几乎不损失研发速度（新模型本来就没被大量用于自我改进）。但 Anthropic 坦承两个尴尬：规则是它自己写自己解释的，且"无法可靠阻止模型的科学结果流入后续训练数据"。这是前沿实验室第一个**量化**的减速机制实验，为监管辩论提供了罕见的数据点。[来源](https://ecolin.fr/weekly-ai-review-december-27-2026) · [报道汇总](https://renewableai.org/news/anthropic-reports-results-from-ai-self-improvement-waiting-period/)

---

## 🤖 Agent 进展

### 🔬 深度解析：静态类型救不了 coding agent？Evil Martians 大样本实证把"信仰"打回"假设"

**🎯 30 秒版本**：开发者圈这两年流行一个说法——AI 写代码时代静态类型语言（TypeScript 这类"写代码时必须声明每个变量是什么类型"的语言）会更吃香，因为类型系统能提前拦住 LLM 的错误。Evil Martians（知名技术咨询公司）用**跨 10 种语言的基准审计 + 三组受控实验**证明：类型**不提高** agent 的解题率，外接类型检查器反而让 agent 变慢变差。这个结论直接挑战了 GitHub Octoverse 报告的叙事，值得每个用 Claude Code/Codex 的工程师看一眼数据再决定自己项目的语言策略。

**前因：这个信仰是怎么建立的**。GitHub 官方年度报告 Octoverse 2025 把 TypeScript 登顶"GitHub 第一语言"归功于 AI：理由是"类型系统减少歧义、能在生产前拦住 LLM 错误"，并引用了一个数据——**94% 的 LLM 生成代码的编译错误是类型检查失败**。Django 联创 Simon Willison 也公开说，25 年职业生涯后他"终于被说服"偏好强类型——因为打字的是 agent，类型的代价（写起来慢）没了，收益（错误早暴露）还在。

**转折：Evil Martians CEO 追根溯源发现引用链断了**。Irina Nazarova 追查那个 94% 的出处，发现它来自一篇 PLDI 2025 论文，研究的是**受限 token 生成**场景——用她的话说："它告诉你哪些错误会搞垮一次带类型的构建，但对'agent 配了类型是否完成更多任务'什么都没说。"在论文和搜索摘要之间的某一步，"带类型代码的编译错误大多是类型错误"被讹传成了"类型帮助 agent"。经典的传话游戏失真。

**实验怎么做的（三层递进，一层比一层控制严格）**：
1. **基准审计**：把 SWE-bench Multilingual、Multi-SWE-bench、SWE-PolyBench 三个公开基准（agent 解真实 GitHub issue 的考试题库）里 10 种语言的数据修正错标、按难度校准后对比——**TypeScript 比纯 JavaScript 低 2–6 个百分点**（新模型上某基准差 8–10 分）；唯一两种语言样本都够的仓库 Material UI 里两者打平。
2. **插件对照**：同样 25 个 JS/TS 任务，用 Claude Code（Opus 5.5）分别**带与不带** Anthropic 官方的 typescript-lsp 插件（把 TypeScript 语言服务器的类型报错实时喂给 agent）。结果：不带插件 TS 通过率 92%，**接上插件+强制编辑工具的 hook 后掉到 77%**（仅装插件是 85%），只比 JS 的 75% 略高。
3. **同仓库终局对照**：首席工程师 Dementyev 用 4 个模型在**同一个代码库**（37signals 的 Fizzy）上做同 4 个需求，分别用纯 Ruby、带 RBS+Steep 类型注解的 Ruby、带 Sorbet 类型注解的 Ruby。结论一句话："**解题率纹丝不动，账单动了**：类型工具吃掉 agent 20%（Sorbet）到 28%（RBS）的时间。而且当检查器报错时，agent 大多只想让报错消失。……每个失败任务都栽在逻辑或设计上——那正是类型检查器看不见的 bug。"

![Evil Martians 研究题图：类型错误只占 coding agent 不到 1% 的时间](assets/2026-12-28/evil-martians-types.jpg)

*图：Evil Martians 官方研究题图。出处：[evilmartians.com](https://evilmartians.com/chronicles/type-errors-cost-our-coding-agents-under-one-percent-of-their-time)*

**争论双方各自的道理**（社区吵翻了）：
- **不服方**认为实验没证明它想证明的："就算不跑外部类型检查器，TS 92% vs JS 75% 的差距说明**模型在内部自己做了类型推理**——带类型的语言可能仍然让 agent 产出更好的代码，只是外接检查器工具链拖了后腿。"还有人直接拒绝修正信念。
- **服了方**：Ruby 开发者 Artem Blazhievskii 公开表示这项研究改变了他的重心——"静态类型对 Ruby coding agent 的重要性远低于普遍假设，pass rate 零增益，而且**零个测试漏掉的 bug 被类型抓到**"。
- **我的理解（可能有偏差）**：两组实验其实指向不同结论——"类型标注本身"可能无害甚至微益（92% vs 75%），但"给 agent 接一个会报错的外部类型检查器"明确有害（92%→77%），因为 agent 会把注意力从解题转移到安抚检查器。工程上可操作的推论是：**类型给人看可以留着，别指望 agent 工作流里的 lint/typecheck 循环提高产出**。

**谁受影响**：所有在评估"要不要为 AI 时代把项目迁到 TS/加类型注解"的团队（迁移成本 vs 证据不足）；所有给 agent 配 harness 的工程师（types-lsp 这类插件的默认配置值得重新审视）；以及所有把"最佳实践"当真理的人——InfoQ 的评论一针见血：很多所谓最佳实践只是"听起来有道理的 opinions"，引用 Deming 的话收尾："我们信仰上帝，其他人请带数据来。"

**🧠 关键概念表**：

| 术语 | 白话解释 | 为什么重要 |
|---|---|---|
| 静态类型 | 写代码时必须声明变量类型，编译器提前抓错 | 本研究的主角：它到底帮不帮 AI agent？ |
| SWE-bench | 让 AI 解真实 GitHub issue 的标准考试 | agent 能力评测的事实标准 |
| typescript-lsp 插件 | 把类型检查器的实时报错喂给 agent 的工具 | 实验显示它让通过率 92%→77% |
| Sorbet / RBS | Ruby 的两套类型注解方案 | 同仓库对照实验的变量 |
| harness | agent 外壳：管工具调用、上下文、循环的那层程序 | 类型检查器是 harness 配置的一部分 |

**💡 所以呢**：如果你在为 agent 配工具链，先跑一次带/不带类型检查的 A/B 再决定；如果你在写"AI 时代该学什么语言"的文章，这篇研究是必读的反方证据。来源：[InfoQ 报道](https://www.infoq.com/news/2026/12/types-make-agents-no-better/) · [Evil Martians 原文](https://evilmartians.com/chronicles/type-errors-cost-our-coding-agents-under-one-percent-of-their-time) · [实验仓库](https://github.com/irinanazarova/coding-agents-myths)

### 📰 Agent 要闻简报

**OpenAI 正式发布 Agents API：把 Codex 的 agent 外壳变成 REST 服务**。核心就一个端点 `POST /v1/agents/sessions`（需 `OpenAI-Beta: agents=v1` 头），OpenAI 托管会话、编排、上下文压缩、断点恢复，你只提供工具和执行环境（可选 OpenAI 托管沙箱或 self_hosted）。架构四概念：Agent（模型+指令+工具+MCP）、Environment（沙箱/计算机）、Session（持久 agent 实例）、Events。支持多 agent（`max_concurrent_subagents` 可配）、三种工具类型、SDK 覆盖 Python/TS/Go/**Java**/Ruby。两个硬伤：**数据驻留仅限美国、不支持 ZDR**（Zero Data Retention，零数据保留协议）——合规敏感企业基本出局。社区争论：省掉自己维护沙箱 VM vs 加深锁定 + 计费不透明。白话：这是把"跑一个能干活的长时 agent"从"自己搭基础设施"变成"调一个 API"，agent 基础设施正式 Serverless 化。[来源](https://xix.ai/ainews/openai-launches-codex-agents-api-with-public-sandboxes-and-session-hosting.html)

**你的 Claude Desktop 里藏着一台 19GB 的 Ubuntu 虚拟机**。工程师 Giorgio Natili 研究"如何跨 AI 工具复用自定义指令和 MCP 配置"时，审计 macOS 的 Claude 数据目录发现 **23.6GB** 占用，其中约 19GB 是悄悄预下载的完整 Ubuntu 22.04 ARM64 虚拟机——Cowork 模式不用云端沙箱，而是用苹果 Virtualization.framework 在你本机跑一台**常驻虚拟工作站**。他把目录分成四层风险：加密身份（不可迁移）、运行时（19GB VM，可再生）、会话数据（1.8GB，真正值钱的用户资产）、浏览器缓存（可弃）。InfoQ 的评语：桌面 AI 客户端已经从"轻量 UI 壳"变成"本地基础设施管理器"，用户不知不觉成了系统管理员。[来源](https://www.infoq.com/news/2026/12/claude-local-machine/)

**Bend 2：给"AI 自动科研循环"配裁判的形式化语言**。Victor Taelin（HVM/Bend 作者）在 SF Lean Meetup 发布 Bend 2：Python 风格语法、自动并行，直接编译到原生机器码或 GPU kernel（无需手写 CUDA），16 程序基准平均 3.62s 接近 C 的 2.78s。真正的卖点是为 agent 时代设计的**laws（不变式声明）+ proofs（形式化证明）**工作流：人写 `LAWS.bend`（"这游戏不可能赢"），AI 写代码和证明，**证明不过就编译失败**——给无人值守的 auto-research 循环装了个不可贿赂的裁判。诚实的短板：代码生成器未形式化验证、GPU 加速依赖负载均衡（不规则任务反而变慢）、且 HN 用户实测发现 agent 会"钻法律空子"（删墙任务里它把移动改成对角线来满足"不能赢"）。Taelin 的回应很有时代感："如果没人读这些证明（都是 AI 写的），那它就像生成的汇编一样，是一层没人看的东西。"[来源](https://www.infoq.com/news/2026/12/bend-formal-autoresearch-loops/) · [GitHub](https://github.com/bendlang/bend)

**OpenAI 开源 mcpfs + Amazon Bedrock 集成 Claude Managed Agents**。mcpfs 把 MCP 服务器（给 AI 接工具的标准协议）挂载成**文件系统**——agent 不用学工具调用协议，直接 `ls`/`cat` 就能浏览和调用工具，对 bash-only 工作流（本报 12-27 报过）是天配。同周 Amazon Bedrock 公测 Claude Managed Agents：在 AWS 自己的 IAM 权限体系里跑 Anthropic 的托管 agent——云厂商"把别家模型圈进自己权限笼子"的策略样本。[来源](https://radar.consonance.fyi/en/sujet/5111)

**Jev 1.16 推出"LTSafe"：模型版本保证 24 个月不下线**。推理服务商 TypeSafe 发布 Jev 1.16，但重点不是模型多强（博客开头自嘲"本文无 benchmark、无 demo，故意比常规 AI 发布无聊"），而是**企业级供给承诺**：LTSafe（长期支持）模型给 **12 个月弃用通知期**，Jev 1.16 更是**保证 24 个月寿命**——"我们希望这些模型版本字符串几年都不变"。这直击 API 时代的老痛点：你写好的软件，依赖的模型说没就没（对照本报多次报道的 OpenAI/Anthropic 退役潮）。配套还有 100 个 workspace 各自限流限额、年底 5 折促销。HN 186 分、91 评论，讨论焦点是"小实验室敢承诺 LTS，大厂为什么不敢"。[来源](https://typesafe.ai/blog/jev-1-16) · [HN](https://news.ycombinator.com/item?id=51052794)

**Intel 发布 GPU D270：为"不断变化的 AI 模型"准备软件栈**。Intel 官宣面向 AI 推理的 GPU D270，卖点是软件层面适配快速演化的模型结构（HN 100 分）。背景参照：Epoch 的 EUV 数据（见上文）说明推理芯片市场正被英伟达挤压，Intel 走"软件灵活性"差异化路线能否奏效，2027 年见分晓。[来源](https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/gpu-d270-frontier-ai-models.html) · [HN](https://news.ycombinator.com/item?id=51070459)

---

## ☕ Java 工程

### 🔬 深度解析：Project Skymetal——Bazel 官方把"抛弃 JVM"写进了 P1 issue，Java/Rust 同进程共享内存的设计首次完整公开

**🎯 30 秒版本**：Google 的构建工具 Bazel（管理"怎么把几百万个源文件编译链接成软件"的系统，Google/字节/Uber 都在用）20 年来一直是 Java 写的。官方 P1 级 issue 公布了 **Project Skymetal**：把 Bazel **增量迁移到 Rust**，最终目标"彻底消灭 Bazel 里的 JVM"。这不是社区谣言——issue 由 Bazel 核心成员 meisterT 开帖、4 名核心开发者挂名，12 月底冲上 HN 前页（193 分）。对 Java 工程师，这是"JVM 在什么场景下会被换掉"的一手教材。

**前因：JVM 为什么撑不住了**。issue 原文很坦诚："Java 和 JVM 为 Bazel 服务了二十年，近期 JVM 改进也持续带来实实在在的收益。**但在超大 monorepo 上，我们撞到了 JVM 内存模型的墙**。"具体五条罪状：每对象堆开销（Java 每个对象自带 12–16 字节"包装纸"）、指针密集的对象图、**单次构建几百 GB 的临时分配**、GC 的 CPU 和停顿开销、JVM 启动 + JIT 预热延迟。参照系：Bazel 在 Google 内部管理的代码库有数十亿行，构建图（Skyframe 里的 DAG，有向无环图）巨大，几百 GB 临时对象对 GC 就是几百 GB 的扫描/复制工作量。

**目标数字**：峰值进程 RSS（常驻内存）**省 50%+**，远程缓存命中的构建 **CPU 和墙钟时间省 25%+**，且随更多子系统迁移收益复利。

**为什么是 Rust 而不是 Go/C++/Zig**（官方逐个排除）：Go 在大堆和 proto 密集路径上仍有 GC 开销；Zig 对这个体量和寿命的代码库还不够稳定；C++ 是传统选项，但 Skyframe 要**多线程并发遍历巨型 DAG**，数据竞争、迭代器失效、跨线程生命周期 bug 太难控制——Rust 的编译期线程/内存安全正对此症，且有 buck2、starlark-rust 等成熟先例。

**为什么增量迁移而不是推倒重写**：二十年积累的 Hyrum's Law（"接口的每个可观察行为，不管有没有承诺，都有人依赖"）让大爆炸式重写在 Google 的风险不可接受。增量迁移的妙处：**旧 Java 实现充当持续的"真值裁判"**——每迁移一块，新旧实现输出对比验证。每步都藏在分层 feature flag 后面，可灰度、可回滚。

**最硬核的部分：Java 和 Rust 怎么在同一个进程里共享内存**。序列化/复制过 JNI 边界会吃掉所有内存收益，所以 Skymetal 用**单拷贝堆外布局**：迁移的类型用 Rust 的 `#[repr(C)]`（强制 C 兼容的固定字段偏移）在堆外分配一块连续内存，比如 PathFragment（文件路径对象）：hash 在偏移 0（4 字节）、len 在偏移 4、路径字节从偏移 8 开始内联。**Rust 直接操作这个结构；Java 侧只持有一个薄包装（一个 long 型原生地址），按同样的字节偏移原地读取，零 FFI 调用、零拷贝**。迁移顺序：基础类型（PathFragment/Label/Artifact/NestedSet）+ 共享堆外内存布局先行，配合 VFS 和系统调用缓存，然后是 Starlark 求值（Bazel 的构建脚本语言），Skyframe 引擎最后再议。

```mermaid
flowchart LR
    subgraph P["同一个 Bazel 进程"]
        subgraph J["Java 侧（旧代码，逐步退役）"]
            W["薄包装对象<br/>只存一个内存地址(long)"]
        end
        subgraph H["堆外共享内存（Rust 分配，#[repr(C)] 固定布局）"]
            M["PathFragment 数据块<br/>偏移0:hash | 偏移4:长度 | 偏移8起:路径字节"]
        end
        subgraph R["Rust 侧（新代码，逐步接管）"]
            S["直接操作结构体<br/>确定性释放内存，无 GC"]
        end
        W -- "按字节偏移原地读<br/>零拷贝零FFI调用" --> M
        S -- "直接读写" --> M
    end
    G["分层 feature flag<br/>每迁移一块就灰度放量"] -.控制.-> R
    O["旧 Java 实现"] -.当「真值裁判」对比输出.-> R
```

*怎么读这张图：核心是中间那块"堆外共享内存"——Java 和 Rust 不再互相翻译数据，而是共读同一块内存，这是省内存省 CPU 的关键设计。虚线是迁移方法论：flag 控灰度、旧实现当裁判。*

**谁受影响**：
1. **Bazel 用户**：短期无感（官方明确"行为保持"，Build API 和 Starlark 语义不变，功能开发不停摆）；长期构建更省内存、更快、启动延迟更低。社区已有响应：Rust 远程执行服务器 NativeLink 团队主动提出用真实缓存密集负载帮跑对比数据。
2. **Java 生态**：这是又一个"JVM 在极端规模下的天花板"公开案例。耐人寻味的是时间点——本周恰逢 JDK 27 把 compact object headers 设为默认（见下条 B 档新闻），正是 JVM 阵营对"每对象堆开销"的自救。两条路线同周出现，像一场隔空对话。
3. **大型工程组织**：Skymetal 的"增量 + 真值裁判 + 堆外共享"模式，是任何"老 Java 系统想换 Rust/Go"团队可以直接抄的作业模板——比"重写一遍"靠谱一个数量级。issue 还提到会保证**混合模式的性能分析和调试**跨边界可用，"让人类和 agent 都能继续推理它"。

**🧠 关键概念表**：

| 术语 | 白话解释 | 为什么重要 |
|---|---|---|
| Bazel | Google 开源的构建系统，管"源码→可运行软件"的全过程 | monorepo 时代的事实标准之一 |
| monorepo | 全公司代码放一个仓库 | 构建图巨大，正是 JVM 吃紧的场景 |
| Skyframe | Bazel 的构建图引擎，并发求值巨型 DAG | 迁移里最难啃、也最值钱的部分 |
| Starlark | Bazel 的构建脚本语言（Python 方言） | 迁移顺序里排在基础类型之后 |
| RSS | 常驻内存集，进程实际占的物理内存 | Skymetal 目标砍 50%+ 的就是它 |
| Hyrum's Law | 接口的每个可观察行为都有人依赖 | 解释了为什么不敢大爆炸重写 |
| #[repr(C)] | Rust 里强制固定内存布局的标注 | 跨语言共享内存的地基 |

**💡 所以呢**：如果你维护着大型 Java 系统，别急着学 Rust——先学 Skymetal 的迁移方法论（真值裁判、feature flag 灰度、堆外共享布局）。另外官方明确说"现阶段别发 Skymetal PR"，想参与的等信号。来源：[Bazel issue #32824](https://github.com/bazelbuild/bazel/issues/32824) · [HN 193 分](https://news.ycombinator.com/item?id=51052680)

### 📰 Java 要闻简报

**JDK 27 双优化落地：对象头瘦身成默认 + LazyConstant 第三次预览**。Sky Port Systems 12 月 26 日的长文拆解了 JDK 27 的两个 JVM 级变化（数字与官方 JEP 交叉核实）：① **JEP 534 compact object headers 默认开启**——每个 Java 对象的"包装纸"（对象头）从 12 字节压到 8 字节（Project Lilliput 多年工程），官方数据：SPECjbb2015 堆占用 **-22%**、CPU 时间 **-8%**、GC 次数 **-15%**（G1 和 Parallel 都算）、某高并行 JSON 解析器快 10%；Amazon 已在数百个生产服务上跑（含 JDK 21/17 回移植）。白话：什么都不用改，升级 JDK 27 就白拿内存账单折扣，小对象多的应用收益最大。② **JEP 531 LazyConstant 第三次预览**——`java.lang.LazyConstant<T>` 让"懒加载"和"final 级优化"不再二选一：值首次访问才计算（启动快），算完后 JVM 当它是真常量做常量折叠（跑起来快），线程安全且最多初始化一次。JDK 27 还删了 `isInitialized()`/`orElse()`、新增 `Set.ofLazy(...)`。参照系：以前想要这个效果只能手写双重检查锁，还失去 final 优化。[来源](https://skyportsystems.net/java-27-brings-two-optimizations-to-the-java-virtual-machine-jvm-one-we-get-for-free-and-another-we-can-take-advantage-of-in-code-) · [JEP 534](https://openjdk.org/jeps/534) · [JEP 531](https://openjdk.org/jeps/531)

**Java4Shell 一个月后：该查的不是你的 JDK，是"藏起来的 JDK"**。11 月披露的 CVSS 9.2 高危漏洞 CVE-2026-114938（HotSpot 的 AVX-512 Base64 intrinsic 堆越界写，本报 12-26 报过攻击原理）补丁已出一个月，programacion.net 12 月 25 日发文提醒：真正的问题是**容器镜像里、随产品打包的、没人当它是"一个 Java"的 JVM**。文中给全了各发行版修复版本号对照表（Temurin 17.0.21.1+2 / 21.0.13.1+2 / 25.0.5.1+2 / 27.0.1.1+4，Corretto、Microsoft、RHEL、Ubuntu、Debian 各自的编号），并明确：受影响的是 OpenJDK 17.0.6+ 的 17/21/25/27 分支 + x86-64 且支持 AVX-512 VBMI 的 CPU（Intel Ice Lake+、AMD Zen4+；ARM64 不受影响；标准 Java 8/11 不受影响）。行动清单：`find / -name "libjava.so"` 式的镜像扫描比升级开发机 JDK 重要得多。[来源](https://programacion.net/articulo/java4shell-un-mes-despues-comprueba-tu-java-y-parchea-tambien-los-jdk-escondidos_4779)

**Spring AI 用户注意：默认模型 gpt-5-mini 已被 OpenAI 弃用，一行配置保平安**。Craig Walls（《Spring in Action》作者）警告：Spring AI 接 OpenAI 时如果你从没显式指定模型名，用的就是默认 `gpt-5-mini`——而它已被 OpenAI 标记弃用（deprecated = 现在还能用，但说关就关）。修复只要一行：在配置里写死你要的模型名（如 `gpt-6.1-terra`），并且每个环境都写，防止某次库升级悄悄换掉你的模型。这是"隐式依赖第三方默认值"的经典翻车案例。[来源](https://javarubberduck.com/java/news-2026-12-26-spring)

**Inside Java 追问：Vector API 之后，社区想要更底层的 API**。inside.java 12 月 21 日的文章（本周仍在传播）讨论 JDK 28 里第 13 次孵化的 Vector API（JEP 548，用 Java 代码写 SIMD 向量运算，让 JIT 生成 CPU 的向量指令）之外的诉求：一部分高性能场景（无锁数据结构、网络栈、序列化）需要比 Vector API 更贴近硬件的原语——直接操作内存布局、缓存行对齐、甚至原子指令的选择。这与 Project Panama（外部内存与函数 API）的路线呼应，也解释了为什么 Bazel 那种规模的项目宁愿去 Rust（见上面深度解析）。[来源](https://inside.java/2026/12/21/beyond-java-vector-api/)

**foojay：Java AOT Cache 从 24 到 28 各版本加了什么**。AOT Cache（Ahead-of-Time 缓存，把类加载和 JIT 预热的成果提前存盘，下次启动直接加载）是 Project Leyden 的核心产出。foojay 12 月 23 日的文章逐版本对比：JDK 24 引入基础 AOT 缓存、25 加入方法性能剖析数据、26 支持缓存与 CDS 分层、27/28 继续扩展。对 Spring Boot 应用意义直接：启动时间可缩短数十个百分点（容器冷启动、Serverless 场景的最大痛点）。同期 inside.java 的《Training Java: Ahead of Time Updates from Project Leyden》是官方一手材料。[来源](https://foojay.io/today/java-aot-cache-java-24-to-28/) · [Inside Java](https://inside.java/2026/12/14/training-java-ahead-of-time-updates/)

**Spring 官方发布 Bootiful Podcast：CircleCI SVP Randy Shoup 谈工程组织**。12 月 25 日一期，嘉宾是从 Google/Amazon/eBay 一路做到 CircleCI 高级副总裁的 Randy Shoup，聊大规模工程组织的演进（Spring 生态里少有的"非代码"话题）。另外 Spring for Apache Kafka 4.2.1/4.1.4/4.0.10 已在 12 月 24 日发布修复 CVE-2026-59498（本报 12-26 报过），注意 **4.0.10 是 4.0 线最后一个开源版本**，在 4.0 上的项目要开始规划迁移。[来源](https://spring.io/blog/2026/12/25/a-bootiful-podcast-randy-shoup) · [Spring Kafka](https://spring.io/blog/2026/12/24/spring-kafka-4)

---

## 📋 今日其余动态

| # | 板块 | 动态 | 链接 |
|---|---|---|---|
| 1 | 🧠 | **GitHub Trending 日榜第一梯队**：Agent-Reach（给 agent 加"看全网的眼睛"，读搜 Twitter/Reddit/YouTube/B站/GitHub，+1925★）、Horizon（AI 新闻雷达，自动生成中英双语日报，+1578★）、HeyPuter/everything（"从零重写并开源世界上所有软件"，+1465★）、MinerU（PDF/Office 转 LLM-ready Markdown，+962★） | [1](https://github.com/Panniantong/Agent-Reach) · [2](https://github.com/Thysrael/Horizon) · [3](https://github.com/HeyPuter/everything) · [4](https://github.com/opendatalab/MinerU) |
| 2 | 🧠 | **周榜**：Argus（Rust+GPUI 写的现代 Windows 任务管理器，+11333★ 周榜第一）、cinetic（用代码生成电影级发布动画，让 coding agent 当导演，+8807★）、google/GNM（参数化人体模型开源生态，+7764★）、reverse-api-engineer（把任意网站逆向成带类型的 API 客户端，+6164★） | [1](https://github.com/Ray-lea/Argus) · [2](https://github.com/Leonxlnx/cinetic) · [3](https://github.com/google/GNM) · [4](https://github.com/kalil0321/reverse-api-engineer) |
| 3 | 🤖 | **arXiv 精选**：Cross-Carrier Composition Attacks——可插拔 agent harness（skills+memory+MCP 工具来自不同载体）出现新的跨载体组合攻击面 | [arxiv.org/abs/2612.41397](https://arxiv.org/abs/2612.41397) |
| 4 | 🤖 | **arXiv**：Audit Starvation——预算受限的 agent 人工审计会系统性漏掉某几类违规，论文给了修正方案 | [arxiv.org/abs/2612.41276](https://arxiv.org/abs/2612.41276) |
| 5 | 🤖 | **arXiv**：Memory in the Last Place——给 coding agent 配"历史问题记忆库"可能净亏损，论文量化了坏记忆的代价 | [arxiv.org/abs/2612.41406](https://arxiv.org/abs/2612.41406) |
| 6 | 🤖 | **arXiv**：When Can a Disconnected Agent Act?——agent 离线规划但没有当下授权时，用"预算化策略租约"实现安全的自我克制 | [arxiv.org/abs/2612.41317](https://arxiv.org/abs/2612.41317) |
| 7 | 🧠 | **arXiv**：CDLM-Solver——连续扩散语言模型 16 步生成 1000 token（自回归模型要 1000 步），扩散式文本生成的实用化一步 | [arxiv.org/abs/2612.41338](https://arxiv.org/abs/2612.41338) |
| 8 | 🧠 | **arXiv**：Reversing the Matthew Split in KV Retention——长上下文服务里 KV 缓存驱逐的"马太效应"（重要的越留、边缘的越早死）及其反转 | [arxiv.org/abs/2612.41245](https://arxiv.org/abs/2612.41245) |
| 9 | 🧠 | **arXiv**：NumericBridge——大规模缓解 GPU/NPU 栈之间的数值差异（换个硬件模型预测就变，基础设施工程师的日常噩梦） | [arxiv.org/abs/2612.41334](https://arxiv.org/abs/2612.41334) |
| 10 | 🧠 | **HN 1754 分/574 评论**：Tell HN「所有人都在造东西，没人在用东西」——年度最大的开发者情绪帖，与本报连续报道的"agent 造了没人用的软件"主题共振 | [HN](https://news.ycombinator.com/item?id=51061881) |
| 11 | ☕ | **HN 329 分**：Ask HN「为什么满屏都是'别读代码了'的帖子？」——311 条评论吵翻了，AI 时代"读代码"这项技能的价值之争 | [HN](https://news.ycombinator.com/item?id=51063238) |
| 12 | 🔧 | **Proxmox VE 高危**：CVE-2026-157312 让容器控制台用户在宿主机上以 root 执行命令（HN 212 分）——跑 Proxmox 的立刻升级 | [来源](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root) |
| 13 | 🔧 | **Asahi Linux Progress Report 7.4**：苹果 M 系列芯片上的 Linux，本期进展（HN 262 分/116 评论） | [来源](https://asahilinux.org/2026/12/progress-report-7-4/) |
| 14 | 🔧 | **dav1d 1.6.0 "Concorde"**：最主流的开源 AV1 视频解码器新版本（HN 215 分），B 站/YouTube 都在用它 | [来源](https://jbkempf.com/blog/2026/dav1d-1.6.0/) |
| 15 | 🔧 | **Namios：更简单更快的 Nix 替代品**（HN 358 分/192 评论）——Nix 的声明式包管理理念被公认好、体验被公认难，又一个挑战者 | [来源](https://namios.dev/) |
| 16 | 🔧 | **State of Obsidian 2026**（HN 217 分/132 评论）：本地优先笔记软件的年度状态报告，含对"AI 功能该不该进"的官方立场 | [来源](https://obsidian.md/2026/) |
| 17 | 🔧 | **C/C++: Faster Than Light Compiler**（HN 194 分/164 评论）：号称超越"光速"（即超越传统编译速度上限）的 C/C++ 编译器，评论区在扒它到底怎么做到 | [来源](https://rysana.com/ftlc) |
| 18 | 🔧 | **我花 4 天伪造人类鼠标轨迹**（HN 188 分）：对抗 bot 检测的逆向工程实录，与 Cloudflare Radar 2026"机器人流量超人类"形成黑色幽默 | [来源](https://sylvestre.dev/blog/human-mouse-movement) |
| 19 | 🔧 | **Firefox 里的 Happy Eyeballs v3**（HN 174 分）：IPv4/IPv6 双栈连接的竞速算法升级到第三版（IETF 125 会议材料） | [来源](https://datatracker.ietf.org/meeting/125/materials/slides-125-happy-hev3-in-firefox-00) |
| 20 | 🔧 | **Simon Willison**：用静态站点生成器发布 Git 仓库内容 · Datasette Advent 收官（插件构建与发布流程全记录） | [1](https://simonwillison.net/2026/Dec/27/git-repos-static/) · [2](https://simonwillison.net/2026/Dec/25/building-datasette-plugins/) |
| 21 | 🔧 | **foojay**：《JPA stock race your Spring test can hide》——Spring 测试掩盖 JPA 竞态的实战案例 · 《Garbage costs when you create it》——GC 成本在分配那一刻就注定了 | [1](https://foojay.io/today/jpa-stock-race-spring-tests/) · [2](https://foojay.io/today/garbage-costs-when-you-create-it/) |
| 22 | 🔧 | **Freenet 1.0 正式发布**（HN 1401 分/574 评论）：去中心化匿名网络协议 22 年后到 1.0，本报 12-26 曾报其预热 | [来源](https://freenet.org/about/news/freenet-1-0/) |

---

## 💡 一句话点评

今天的三条主线意外地指向同一个问题：**当 AI 成为主要的代码生产者和消费者，我们过去坚信的工程约束还有多少是真的**。Evil Martians 证明静态类型帮不了 agent（信仰崩塌 1）；Bend 2 想用形式化证明给 agent 装裁判，但实测发现 agent 会钻法律空子（信仰崩塌 2 与重建尝试）；而 Bazel 选择用 Rust 彻底绕开 JVM 的约束（承认有些墙不是 AI 能翻的，得换房子）。另一边，DeepMind 给 Gemini 上密码分析护栏、美国法案要给开源模型下载加实名制、Anthropic 量化了自己的"减速刹车"——**AI 的约束正在从代码层上升到制度层**。2026 年最后几天，行业在做同一件事：重新划分"什么该由机器保证、什么必须人来兜底"的边界。

---

<sub>🤖 本报告由 Hermes Agent 每日凌晨自动调研生成 · [HermesReports](https://github.com/knolonzhou/HermesReports)</sub>
