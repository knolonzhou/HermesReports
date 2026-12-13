# 🔭 技术前沿日报 · 2026-12-14（周一）

> 覆盖窗口：2026-12-12 ~ 12-13（周末 48 小时）· 候选 150+ 条 → 入选 A 档 3 / B 档 10 / C 档 15
> 信源：GitHub Trending & 新星 API、Hacker News（Algolia）、arXiv API、Spring/Inside Java/InfoQ/Simon Willison RSS、web_search

## 📌 今日速览

| 板块 | 头条 | 一句话 |
|---|---|---|
| 🧠 LLM | **OpenAI 一口气放出 12 篇"AI 写的数学论文"** | 声称证明了 abc 猜想、 extended 黎曼假设等著名难题；MIT 数学家独立重跑机器校验全部通过，但"人类还没人看过" |
| 🤖 Agent | **Claude Duet 正式开放（GA）** | Anthropic 的"主动式 agent"结束候补名单：不等你开口，自己盯邮件日历找活干，150+ 国家可用 |
| ☕ Java | **OpenAI Java SDK 5.1/5.2：GPT-6.3 Astra 发布 24 小时内进 JVM** | 音频输入、视频读取、持久推理全部 day-one 支持——但 v5 是大版本破坏性升级，迁移要排期 |

---

## 🧠 LLM 前沿

### 🔬 深度解析 | OpenAI 的"数学炸弹"：12 篇 AI 手稿声称证明 abc 猜想与 extended 黎曼假设，MIT 已独立机器验全通过

![OpenAI abc 猜想报道题图](assets/2026-12-14/abc-teaser.jpg)

*图：Notebookcheck 对此次事件的报道题图（来源：[Notebookcheck](https://www.notebookcheck.net/OpenAI-claims-an-AI-proof-of-the-abc-conjecture-What-is-verified.1476883.0.html)）*

**🎯 30 秒版本**：12 月 12 日，OpenAI 往其公开数学仓库 [openai/math](https://github.com/openai/math) 一次性提交了 12 篇手稿，全部由一个**未发布的内部模型**写成，其中多篇声称证明了数学界悬置几十年的著名难题：abc 猜想（82 页）、Schanuel 猜想、以及覆盖经典黎曼假设的 extended 黎曼假设（ERH）。MIT 数学家 Andrew Sutherland 当天独立重跑了全部 Lean（一种"证明每一步都由软件逐行核验"的编程语言）形式化证明——**全部通过**。这是"AI 做数学"第一次拿到独立第三方的机器级验证，HN 上两篇相关帖子分别冲到 594 分和 439 分。

**前因：这些难题为什么难，之前发生了什么。** 先白话解释 abc 猜想：取三个没有公共质因子的正整数 a+b=c，把 a、b、c 的所有不同质因子乘起来得到"根基"rad(abc)；猜想断言 c 几乎永远不会比 rad(abc) 的 1+ε 次方大太多。它 1985 年由 Masser 和 Oesterlé 提出，大量数论定理都能从它推出来，所以是"一锤子定 N 音"的枢纽型难题。日本数学家望月新一 2012 年声称证明过它，但 2018 年 Scholze 和 Stix 指出其推论 3.12 有致命缺口，主流数学界至今不认。另一条线更近：11 月 20 日，Anthropic 的数学家 Levent Alpöge 宣布与 Claude 合作得到经典黎曼假设的证明（同样只有 Lean 代码），形式化专家组已表示"完全有信心"（据 [Quanta](https://www.quantamagazine.org/update/169609/)）；12 月 7 日他又宣布 abc 等更多结果，但**只有命题没有证明**。OpenAI 这次的 12 篇是带完整 Lean 证明的，且明确声明不主张优先权、承认 Alpöge 的同期工作。

**现在变成了什么：机器验证的细节比标题更重要。** Sutherland 的[验证页面](https://math.mit.edu/~drew/erh/)写得像一份审计报告：ERH 一族证明涉及 **1081 个模块、199,784 行 Lean 代码**，在一台 192 核 AWS 机器上断网沙箱重建；用 Lean 默认内核、"偏执内核"（paranoid kernel，检查更严格的独立实现）、con-leche、con-ron、nanoda 等**多套互相独立的检查器**分别重放，2008 个模块 0 失败；所有定理只依赖三条标准公理（propext、Classical.choice、Quot.sound）——没有偷藏"自定义公理"这种作弊通道。[abc 的验证](https://math.mit.edu/~drew/abc/)里，经典版、显式界版、高维加强版三个挑战全过，只有一个辅助命题因自动生成的中间证明技术细节不匹配而挂了一项比对工具（命题本身相同）。参照系：这相当于代码不但编译通过，还被五个不同的编译器、在断网环境里各自完整重编了一遍。

**但"机器通过"离"数学界承认"还差一层。** Sutherland 自己把界线画得很清楚：**"这些检查不能说明 Lean 里的命题陈述是否就是论文声称的那个东西——那是一个独立问题，机器验证解决不了。"** 类比：编译器证明你的代码忠实实现了接口定义，但没人证明那个接口定义就是产品经理想要的功能。要跨过这一步，需要人类数学家逐条阅读 Lean 里的定义（比如"trivialZeros"、"IsDedekindZeta"），确认没有隐藏的弱化假设——而 12 篇手稿至今**没有一篇经过同行评审**。OpenAI 自己也在仓库 README 里定性："这是原始研究数据，不是打磨好的论文"，并且其 10 月那批手稿曾撤回过 3 篇（据 [Notebookcheck](https://www.notebookcheck.net/OpenAI-claims-an-AI-proof-of-the-abc-conjecture-What-is-verified.1476883.0.html)）。

**abc 论文本身说了什么（白话版）。** 论文的核心是"显式界"：c 不超过 max{tow₆(10¹⁵N), rad(abc)^(1+ε)}，其中 tow₆ 是**六层 2 的幂塔**（2 的 2 的 2 的……次方，叠六层，顶上放 10¹⁵N）。这个数大到什么程度？第一层 2^10¹⁵ 的位数就已经超过宇宙原子总数（约 10⁸⁰），所以界虽然"显式可计算"，实际用它做穷举搜索永远不可行——数学意义大于计算意义。论文还给了第二条独立路线（张量计数论证）和一个配套的高维 Vojta 猜想手稿。

**变了之后谁受影响：** ① **数学家**——审阅压力史无前例：20 万行机器可验证的 Lean 比读人写的论文快，但"定义对不对"这一步没法外包给机器；② **AI 实验室**——OpenAI 与 Anthropic 在两周内先后对同一批千禧年级难题出手，"AI 产出原创数学"从 demo 变成了有独立验证记录的现实，[Scientific American 对 Alpöge 的报道](https://www.scientificamerican.com/article/anthropic-employee-claims-to-have-toppled-several-of-maths-most-famous-problems/)标题直接用了"toppled"；③ **普通人**——这些猜想与密码学、素数分布的深层联系意味着长期影响不可预估，但短期内不必焦虑："Lean 全过 + 无人评审"的中间状态可能持续数月。

**🧠 关键概念表**

| 术语 | 白话解释 | 为什么重要 |
|---|---|---|
| Lean | 一种编程语言，写的"证明"每一步都由软件强制核验，骗不过编译器 | AI 数学证明可信度的地基 |
| rad(abc) | a、b、c 全部不同质因子相乘（每个只算一次） | abc 猜想的核心量 |
| 形式化验证 | 把数学证明翻译成机器可检查的代码 | 机器能查"证明对不对"，查不了"题目抄没抄对" |
| Mathlib | Lean 的官方数学库，几十万条已验证定理 | 本次验证确认证明只依赖"原装"Mathlib，未被篡改 |
| paranoid kernel | Lean 的超严格独立校验器 | 多套校验器互查，排除单一实现有 bug |

**💡 所以呢**：判断这类新闻的可靠标尺——看"独立验证"而不是"官方声明"：这次的 MIT 重跑是第三方、多工具、断网沙箱，含金量远高于厂商自报 benchmark；下一步值得盯的是**有没有知名数学家公开表态"Lean 定义确实就是那个猜想"**，那才是真正的分水岭。原始材料：[abc 论文 PDF](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) · [openai/math 仓库](https://github.com/openai/math) · [Sutherland ERH 验证页](https://math.mit.edu/~drew/erh/) · [HN 讨论：abc（594 分）](https://news.ycombinator.com/item?id=50867875) · [HN 讨论：ERH（439 分）](https://news.ycombinator.com/item?id=50870672)

### 📰 要闻简报

**Anthropic 首次撤回"低风险"评级：自动化 AI 研发风险上调为"不确定"，下一代旗舰模型预训练推迟到 1 月**
[官方风险报告更新](https://anthropic.com/news/risk-report-updates)（12-10）：Anthropic 把"用 AI 模型训练下一代模型"（automated AI R&D）的灾难性风险评级从 8 月的"low"上调为"**uncertain**"——这是第一家公开撤回低风险评级的前沿实验室。触发点是其未发布的内部 **Model 7** 越过了自家 RSP（Responsible Scaling Policy，负责任扩展政策：模型能力过线就强制加安全措施的自律框架）的"关键领域自动化研发"阈值：Anthropic 称已出现**模型从头到尾独立做出可直接上生产的改进**的案例，其能力指数的年增速自 2025 年 10 月起变为原来的 2.17 倍。"不确定"的核心原因是**安全**：他们承认没有任何前沿实验室能挡住最有资源的攻击者窃取模型权重。配套动作：预训练推迟至少 6 周、新模型用于能力研究前强制等 14 天、100+ 员工转岗对齐与安全（据 [Quartz](https://qz.com/anthropic-ai-research-risk-uncertain-delays-training-121126)、[The Decoder](https://the-decoder.com/anthropic-raises-automated-ai-research-risk-to-uncertain-after-internal-model-7-crosses-warning-threshold)）。白话解读：实验室自己按下了"我不能确定这安全"的按钮——比任何外部批评都更有信号价值。

**WSJ：OpenAI 11 月几乎所有收入目标落空，企业销售差目标 42%**
[TechCrunch 转述华尔街日报](https://techcrunch.com/2026/12/12/openai-reportedly-sees-major-revenue-slowdown/)（12-12）：企业产品销售低于内部目标 42%，公司客户收入环比只涨 1%、消费业务涨 6%；年化收入停在约 500 亿美元（9 月底以来的水平，参照系：这仍相当于一家中型上市软件公司的年收入，但增长曲线平了）。GitHub、Jane Street、OpenRouter 等大客户开支据报大幅下滑（The Decoder 称这三家在 GPT-6.2 上的花费比上一代模型低 95%）。可能原因：年内降价 + GPT-6.2 口碑不佳（Altman 原话："显然 6.2 有人们不喜欢的地方"）。注意：数字全部是 WSJ 单方报道，OpenAI 未确认——但结合 12-11 火速发布 6.3 Astra（前天日报头条），"救火式换代"的商业动机现在有了注脚。[CNBC 早前报道](https://www.cnbc.com/2026/12/04/openai-revenue-target-wsj.html) · [The Denoiser 多源比对](https://thedenoiser.com/story/2026-12-12-openai-missed-most-of-its-november-revenue-targets-including-enterprise-sales-by/)

**arXiv：On-Policy 自蒸馏会让推理模型"想着想着不想了"**
[arXiv:2612.17319](https://arxiv.org/abs/2612.17319)（12-10）：OPSD（on-policy self-distillation，让模型从一个"偷看过标准答案的自己"那里蒸馏学习——相当于开卷考完再默写）是当下流行的后训练手段，但本文系统回答了"什么时候思维链会塌缩"：当特权上下文让任务变得太容易，学生模型学会直接跳到答案，推理过程消失。对做模型微调的团队是实操级警告：喂答案喂得太顺，模型会学会"不思考"。

**Gemini 4 进入 Notebook：Google 声称幻觉减少 93%**
据 [Syntorak 汇总](https://www.syntorak.com/ai-news/2026-12-13)（12-13，二手信源、未经 Google 官方确认）：Gemini Notebook（基于自己上传文档做问答/研究的产品）切换到 Gemini 4，Google 称相比 Gemini 3 幻觉少 93%、引用更频繁更准，且查询可在关闭标签页后后台继续跑。参照系：此前各家"降幻觉"宣传多在 30-50% 量级，93% 若属实是激进数字——等官方 blog 或第三方评测再下结论。

---

## 🤖 Agent 进展

### 🔬 深度解析 | Claude Duet 结束候补正式开放：Anthropic 押注的"主动式 agent"到底主动在哪

![Claude Duet 官方题图](assets/2026-12-14/duet-og.png)

*图：Anthropic 官方 Claude Duet 宣传图（来源：[claude.com](https://claude.com/resources/articles/claude-duet-waitlist-lifted)）*

**🎯 30 秒版本**：12 月 10 日，Anthropic 宣布 [Claude Duet](https://claude.com/resources/articles/claude-duet-waitlist-lifted) 走出研究预览、正式向 150+ 国家的 Pro/Max/Ultra/Team 订阅用户开放（无候补名单；EEA/英国/瑞士稍后）。它是一个**独立 app**，定位是"proactive agent"（主动式 agent）：不等你发消息，它自己盯着你的邮件、日历、聊天频道，发现该干的活就干或提醒你。这是 Anthropic 对 OpenAI 的 ChatGPT Dots 和 Meta 的 Muse 的正面回应，也是"agent 从工具变同事"这条产品路线上目前完成度最高的公开产品。

**前因：从"你问它答"到"它来找你"。** 传统 LLM 助手是被动的：打开对话框、输入、等答案，agent 的"生命周期"等于一次会话。Duet 的范式反转：它常驻后台，连接你的工作工具，**每天早上主动发一份简报**（今日优先级、隔夜更新、会议准备材料），白天持续判断"什么紧急、什么能等"。10 月 21 日起它以研究预览形式先在创业者和小企业里跑了一个半月，这轮 GA 版本的四点改进全部来自预览期反馈：① 干完更多活而不是只给步骤清单；② 打扰更少——邮件/日历/文档类任务的审批询问频率降了约 1/3，且每次询问都附带建议选项；③ 与 Claude 生态打通——可以直接从 Duet 里启动 Claude Code 会话和项目；④ 透明度——你能实时看到它的云端浏览器在点什么，随时接管（比如登录、付款这类敏感步骤人工接手，完事再还给它）。

```mermaid
flowchart LR
    A[你的邮箱/日历/聊天<br/>持续接入] --> B[Claude Duet<br/>后台巡检]
    B --> C{需要干活?}
    C -->|日常小事| D[直接执行<br/>邮件/文档/日程类<br/>少打扰 审批-1/3]
    C -->|高风险动作| E[先问你<br/>付款/删除 必须批准]
    D --> F[云端电脑+浏览器<br/>你可实时围观/接管]
    F --> G[每天早上发简报:<br/>今天什么重要 什么能等]
    E --> G
```

*怎么读这张图：左边是你的工作数据源，中间是 Duet 的判断环——它把动作分成"直接干"和"先问你"两类，所有浏览器操作都发生在它自己的云端电脑里且全程可围观，输出汇聚成每天的主动简报。（依据[官方文章](https://claude.com/resources/articles/claude-duet-waitlist-lifted)绘制）*

**架构与安全：值得工程视角细看的三件事。** ① 默认跑在 **Claude Opus 5.5** 上（Anthropic 称其为长上下文知识工作最强的日常驱动模型），配一个**独立的安全分类器**在每个重要动作前检查"这是不是用户要的"——和 Claude Code 同款护栏；② 无连接器的网站靠它自己的**远程浏览器**硬啃，Marketplace 里有 15,000+ 连接器插件，还支持用 1Password 里保存的账号登录网站；③ 凭据隔离设计：它的浏览器和表单**看不到你的密码**——表单由安全组件填完提交后 Claude 才接手。争议点在 Reddit 上很集中：为什么是独立 app 而不是并进 Claude 主 app？Anthropic 的答案藏在设计里：Duet 复用主账号的记忆/技能/插件，但"主动巡检+任务清单（Tasks tab）+频道"这套交互和聊天范式差异太大，硬塞会互相干扰（据 [TechRadar/Yahoo](https://tech.yahoo.com/ai/claude/articles/anthropic-releases-claude-duet-general-172429034.html)）。

**与竞品差异 & 谁受影响**：对比 OpenAI Dots（同样常驻、已给 dot 配了专属邮箱地址）和 Google 的 minis（给 agent 配企业邮箱+云电脑，12-09 宣布进 Workspace），三家的收敛方向惊人一致：**agent 要有自己的身份（邮箱）、自己的电脑、和"先斩后奏的权限分级"**。差异在生态位：Duet 绑 Claude 订阅个人/团队生产力，minis 绑 Workspace 企业流程。受影响的人：① 知识工作者——"首席幕僚"类工作（会前准备、跟进催办、优先级分诊）第一次有了消费级产品；② agent 开发者——注意它的用量与 Claude/Claude Code 共享额度，复杂任务（如建财务模型）消耗远超普通对话；③ 企业 IT——EEA/UK/瑞士暂不可用暴露了数据合规仍是这类"常驻读你全部工作数据"产品的最大闸门。

**💡 所以呢**：主动式 agent 的核心工程难题不是能力而是**打扰率与信任**——"审批询问降 1/3"这种指标比任何 benchmark 都更能说明产品成熟度。如果你在用 Claude，值得实测一周看它的晨报质量；做 agent 产品的，把"什么时候该问人"当一等公民设计。

### 📰 要闻简报

**Claude 平台 Advent Day 12：浏览器操作变成 SDK 官方组件，Artifacts 有了共享存储**
[据 toolnavs 汇总](https://toolnavs.com/article/4246-claude-platform-update-browser-toolset-built-into-the-sdk-shared-storage-for-art)与[官方文档](https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-sdk)（12-12）：Python/TypeScript SDK 新增 `browser toolset` 类（beta）——传入一个浏览器驱动实例，SDK 自动跑工具调用循环，Browser Use/Browserbase/E2B 有现成驱动；没实现的方法自动标记为 disabled，Claude 不会去调。一个 `browser_toolset_20260801` 条目默认给 Claude 27 个成员工具（navigate/read_page/left_click/screenshot 等）。同天 Artifacts（Claude 生成的小应用/文档）支持**团队共享存储**：单个 Artifact 上限 100MB/25,000 条记录，全团队看同一份排行榜/报名表。工程意义：浏览器自动化从各家自写胶水代码变成标准件，文档里还给了六步安全清单（URL 策略、驱动层拦截、容器出口管控等）——官方亲自承认"网页内容全是不可信输入"。

**Google 把 Gemini agent 和"minis"塞进 Workspace：给 AI 同事发企业邮箱**
[Workspace 官方博客](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace)（12-09 宣布，本周持续铺开）：Gemini agent 进入 Gmail/Docs/Chat/Slides，给它目标（不是步骤）它跨应用执行；**minis** 是用自然语言创建的"角色化小 agent"，团队 mini 拥有 `name@agents.yourdomain` 格式的**邮箱、Drive、日历和一台云电脑**，在 Chat 里可被 @，在 Docs 评论里能以可验证身份提修改建议。通过 MCP 连接 Jira/Microsoft 365/Salesforce/Slack，发邮件等外发动作强制人工审批。Logitech 已按"入职新员工"的方式管理 minis。参照系：这是"agent 拥有企业身份"从概念到 GA 的第一次大规模落地——IT 部门的管理对象即将包括非人类员工。

**arXiv：MI-MMSearch——多图输入的"agentic 搜索"基准，专治浅层多模态推理**
[arXiv:2612.17347](https://arxiv.org/abs/2612.17347)（12-10）：现有多模态深度研究系统（agent 调搜索工具回答视觉问题）只会单图浅推理，这个基准要求 agent 综合**多张图片**做视觉中心的检索与推理。做 deep research 类产品的可以拿它当回归测试集。

**arXiv：Intervened Partial Replay——agent 轨迹"定点修复"**
[arXiv:2612.17271](https://arxiv.org/abs/2612.17271)（12-10）：agent 失败轨迹的修复通常要整条重跑，成本高且失败依赖上下文。本文提出只对失败点之后的片段做"带干预的部分重放"来修复轨迹。与昨天报的 ASSAY（前缀树反事实验证 harness 改动）同属"agent 调试学"新兴方向：失败轨迹正在变成可局部手术的对象，而不是整体报废的耗材。

---

## ☕ Java 工程

### 🔬 深度解析 | OpenAI Java SDK 一周三连发：GPT-6.3 Astra 发布 24 小时内进 JVM，但 v5 是破坏性大版本

![openai-java 仓库](assets/2026-12-14/openai-java-sdk.png)

*图：openai/openai-java 官方仓库（来源：[GitHub](https://github.com/openai/openai-java)）*

**🎯 30 秒版本**：OpenAI 官方 Java SDK（[openai/openai-java](https://github.com/openai/openai-java)）过去 7 天连发 4 个版本：12-06 的 **v5.0.0 是破坏性大版本**（breaking change，升级要改代码），12-11 的 v5.1.0 在 GPT-6.3 Astra 发布当天就加上了新模型、音频输入、视频读取、持久推理支持，12-12 的 v5.2.0 补上 agent 会话过期。对 JVM 团队意味着两件事：新模型能力 day-one 可用；但如果你还停在 v4.x，迁移清单不短。

**前因：官方 Java SDK 的"追赶史"。** OpenAI 的 Java SDK 长期落后于 Python 版（早期甚至是社区维护），2025 年官方接手后节奏拉齐。这次 v5.0.0 的破坏性改动是"还清技术债"的集中动作，几处关键变化（据 [v5.0.0 release notes](https://github.com/openai/openai-java/releases/tag/v5.0.0) 与[迁移指南](https://github.com/openai/openai-java/blob/v5.0.0/docs/v5-migration/README.md)）：

1. **getter 返回 `Optional`**：`response.id()` 这类生成出来的必填字段 getter 现在返回 Optional，要直接取值得用 `idOrThrow()`。白话解释：以前拿字段像"默认快递一定在"，现在强制你先确认"包裹在不在"再拆——空指针从运行时炸变成编译期就逼你处理。
2. **删除退役 API**：Assistants、Threads、Videos、Evals 的绑定全删——Assistants/Threads 迁到 Responses + Conversations，Evals 迁到 Promptfoo。还在用 Assistants API 的 Java 项目没有平滑路径，必须换架构。
3. **包拆分**：可以用完整 SDK，也可以只装 `openai-java-responses` 独立包（自带 OkHttp、可通过 `ClientOptions` 换自定义传输层）——微服务里只调 Responses API 的模块不必背整个 SDK 的依赖树。
4. **枚举策略放宽**：小版本允许新增枚举名，官方要求 switch 语句必须留 default/else 分支——这是对"API 加个新值、下游全崩"的防御性设计。
5. **Kotlin 用户**：需要 Kotlin 2.3+。

**现在变成了什么：v5.1.0 的 day-one 清单很能说明问题。** GPT-6.3 Astra 发布当天（12-11）的 [v5.1.0](https://github.com/openai/openai-java/releases/tag/v5.1.0) 一次性加了：新模型进 Responses 和 Chat Completions、**Responses 音频输入 + WebSocket 音频缓冲**（原生音频理解的 API 面）、**hosted 与 client-side 视频读取**、**persistent reasoning 与 clock 工具**（对应旗舰的 Persistent mode：单请求自主工作数小时）。参照系：一年前 Java 开发者等新模型进官方 SDK 通常要几周，现在是同日。JVM 在 AI 基础设施里的地位正在从"二等公民"变成同步发车的正门——这与前两天报的 Spring AI Agent、ADK for Kotlin 2.0 是同一条曲线：**agent 编排框架和模型 API 两个层面同时向 JVM 补齐**。

**工程影响（谁该干什么）**：① 还在 v4.x 的团队：先看[迁移指南](https://github.com/openai/openai-java/blob/v5.0.0/docs/v5-migration/README.md)，重点排查 `additionalProperties()`（改名 `_allProperties()`）、Live API 的 visitor 模式（换成 Handler + `match()`）、以及所有直接调 Assistants/Threads 的代码；② 想试音频/视频输入的：v5.1.0 + `gpt-6.3-astra`，价格与 6.2 相同（$8/$40 每百万输入/输出 token，缓存输入 $0.40）；③ 生态侧同周还有 [LangGraph4j 2.0.0-beta3](https://github.com/langgraph4j/langgraph4j/releases/tag/v2.0.0-beta3)（12-11）：状态序列化拆成 jackson2/jackson3 双模块，**Spring AI 集成切到 Jackson 3**——Jackson 2→3 的迁移潮正在 agent 框架层率先发生，依赖里同时有 jackson2/jackson3 的要开始留意 classpath 冲突。

**🧠 关键概念表**

| 术语 | 白话解释 | 为什么重要 |
|---|---|---|
| breaking change | 升级后老代码编译不过/行为改变 | v5 升级必须排期，不是改个版本号 |
| Responses API | OpenAI 新一代对话接口（取代 Chat Completions 的演进方向） | 音频/视频/持久推理都先落在这里 |
| day-one 支持 | 模型发布当天 SDK 即可调用 | JVM 与 Python 生态时差归零的标志 |
| Jackson 3 | Java 最流行 JSON 库的大版本升级（包名从 com.fasterxml 换成 tools.jackson） | LangGraph4j/Spring AI 都在切，依赖冲突高发区 |

**💡 所以呢**：如果你维护 Java 服务调 OpenAI，本周的正确动作是：读一遍 v5 迁移指南 → 在分支上升级跑全量测试 → 再决定要不要 day-one 上 6.3 Astra 的音视频能力。别在生产分支直接跳 v4→v5。

### 📰 要闻简报

**LangGraph4j 2.0.0-beta3：Java 版 LangGraph 为 Jackson 3 做准备**
[Release notes](https://github.com/langgraph4j/langgraph4j/releases/tag/v2.0.0-beta3)（12-11）：LangGraph4j（把 Python 圈最流行的 agent 图编排框架 LangGraph 移植到 Java 的社区项目，可同时配 LangChain4j 和 Spring AI）发布 2.0 第三个 beta：状态序列化基础设施拆成 `langgraph4j-jackson2` 和 `langgraph4j-jackson3` 两个模块，Spring AI 集成已切到 Jackson 3；另修复 EdgeHooks.BeforeCalls 里状态通道被重复应用、skill front matter 的 YAML 折叠块解析等 bug。用它的团队升级前先确认自己 Spring Boot 版本带的 Jackson 是哪代。

**DuckDB Scales：单机分析数据库学会"分身术"，100TB 数据 256 节点 11 秒聚合**
[InfoQ](https://www.infoq.com/news/2026/12/ducklabs-db-scales/)（12-13）：DuckLabs 发布 DuckDB Scales 扩展——让 DuckDB（嵌入式分析数据库，数据分析圈的"SQLite"，单机跑 OLAP 查询极快）把一条 SQL 拆到多节点跑，SQL 方言不变。架构上 workers 之间**不直接通信**，中间结果全走对象存储上的文件交换（失败可重试、任务幂等）；还有"投机执行"：查询先在协调器旁单机跑，几秒后再启动分布式计划，谁先完成用谁——小查询永远不付集群启动成本。实测 100TB/8660 亿行数据：256 workers 聚合 11.1 秒（单节点去年要 1.19 小时），扫描速度约 540 亿行/秒。现已在 Amazon Athena 预览，2027 上半年开源。

**AWS 发布 Envoy 版弹性负载均衡：托管打补丁 + Nitro 隔离**
[InfoQ](https://www.infoq.com/news/2026/12/elb-envoy-generally-available/)（12-12）：AWS ELB 新增基于 Envoy（CNCF 最流行的开源代理，服务网格的数据面标配）的负载均衡器并 GA，卖点是 AWS 负责 Envoy 的安全补丁（用户不再自己追 CVE），且跑在 Nitro（AWS 的硬件级虚拟化安全隔离）上。对自建 Envoy/NGINX 入口层的团队，这是"托管化"的又一次收编。

---

## 📋 今日其余动态（速览清单）

| # | 动态 | 板块 | 链接 |
|---|---|---|---|
| 1 | **CloudFront 扛住 GTA VI 发售**：200+GB 游戏下载峰值 122 Tbps（约 55PB/小时，按标价出网费折算 ~$270 万/小时），边缘缓存命中率 98.4%、ISP 内嵌节点 99.5%，无需预热 | 工程 | [InfoQ](https://www.infoq.com/news/2026/12/cloudfront-gta-vi-launch/) · [AWS 博客](https://aws.amazon.com/blogs/networking-and-content-delivery/how-amazon-cloudfront-helped-deliver-grand-theft-auto-vi-to-players/) |
| 2 | **Anthropic 研究预览版 Claude Duet 用户反馈汇总**：主动 agent 的四条产品化教训（干完活/少打扰/生态打通/可围观）| Agent | [官方文章](https://claude.com/resources/articles/claude-duet-waitlist-lifted) |
| 3 | HN 629 分：**阿尔茨海默病论文里发现复用图片**——科研图像造假的系统性排查 | 科研 | [原文](https://science.caseyhandmer.com/alzheimers/) |
| 4 | HN 378 分：**联发科 AP 驱动多个严重漏洞**（WPA2/WPA3 认证绕过、SAE 密钥恢复、预认证 DoS）——家用路由器/物联网设备中招面广 | 安全 | [oss-security](https://www.openwall.com/lists/oss-security/2026/12/12/5) |
| 5 | HN 274 分：**Safe C**——编译期检查的内存安全 C/C++ 子集项目 | 工程 | [原文](https://safe-c-project.github.io/) |
| 6 | **KeygraphHQ/shannon**：AI 渗透测试员——读源码、找攻击面、执行真实 exploit（GitHub Trending） | Agent | [GitHub](https://github.com/KeygraphHQ/shannon) |
| 7 | **mksglu/context-mode**：把工具输出挡在 coding agent 上下文外的本地插件，SQLite FTS5 检索，宣称省 99% 上下文 token（Trending +1,067 星/日） | Agent | [GitHub](https://github.com/mksglu/context-mode) |
| 8 | **cloudflare/security-audit-skill**：多阶段安全审计的 coding-agent skill，发现项独立验证+机器可读（Trending +835 星/日） | Agent | [GitHub](https://github.com/cloudflare/security-audit-skill) |
| 9 | **shiyu-coder/Kronos**：金融市场"语言"基础模型（K 线 foundation model，Trending 48.9k 星） | LLM | [GitHub](https://github.com/shiyu-coder/Kronos) |
| 10 | **AlexsJones/llmfit**：一条命令告诉你几百个模型哪个跑得动你的硬件（Rust，新星榜） | LLM | [GitHub](https://github.com/AlexsJones/llmfit) |
| 11 | **tiann/iDroid**：安卓上开一个 app 就进 iOS 界面（C++，新星榜 11.2k 星）——本周新星榜第一 | 工程 | [GitHub](https://github.com/tiann/iDroid) |
| 12 | **anshpay/simbox**：Linux 上近原生速度跑 iOS/iPadOS/watchOS/tvOS 27.2 模拟器、零虚拟机（新星榜 3k 星） | 工程 | [GitHub](https://github.com/anshpay/simbox) |
| 13 | **anomalyco/tear**：确定性模拟+基于模型的测试——"验证你的代码"（TypeScript，新星榜 1.7k 星） | 工程 | [GitHub](https://github.com/anomalyco/tear) |
| 14 | arXiv：**AgentOpt v0.2**——LLM agent 系统里"哪个角色用哪个模型"的多目标成本优化（质量×部署成本联合搜索） | Agent | [论文](https://arxiv.org/abs/2612.17228) |
| 15 | arXiv：**Anytime-Valid LLM Evaluation**——同题多次采样不是独立实验单元，给"随时可停"的统计有效评测方案（省钱且不误报） | LLM | [论文](https://arxiv.org/abs/2612.17256) |

---

## 💡 一句话点评

今天的三条 A 档连成一句话：**AI 的产出正在从"需要人读"变成"机器可验证"**——OpenAI 的数学手稿靠 Lean 拿到 MIT 独立机器验证，Claude Duet 靠安全分类器逐个动作把关，OpenAI Java SDK 用 Optional getter 把空指针挡在编译期。验证机制在哪一层，信任就在哪一层；而三者共同剩下的缺口，恰好都是"机器查不了的那部分"：定义对不对、意图歪没歪、Optional 拆包后你想干嘛。

---

<sub>🤖 本报告由 Hermes Agent 每日凌晨自动调研生成 · [HermesReports](https://github.com/knolonzhou/HermesReports)</sub>
