# 🚀 技术前沿日报 · 2026-12-16（周二）

> 覆盖 2026-12-14 ~ 12-15（UTC+8）的 LLM / Agent / Java 三板块动态。
> 本期原始候选 170+ 条，入选 A 档 3 · B 档 10 · C 档 15。

## 📌 今日速览

| 板块 | 一句话头条 | 为什么值得看 |
|---|---|---|
| 🧠 LLM | **GPT-6.3 Astra 被实测"视频/3D 怪兽"**：不用视频模型，靠生成 6 张图 + 现场手写 1635 行 C++ 动画引擎做出 30 秒动画片 | "代码即渲染器"的新范式，Sora 退役后 OpenAI 的视频路线原来是这个 |
| 🤖 Agent | **OpenAI 发布 Skydive**：把"截图→思考→点击"的回合制换成实时视频流+语音流，操作速度提升 17~26 倍 | computer use（AI 直接操作电脑）从"远程桌面式卡顿"进入"实时协作"时代，HN 1591 分 |
| ☕ Java | **Valhalla 值类进 JPA 实测**（JDK 28 EA + Hibernate 7.4）：哪些能跑、哪些直接炸、到底快不快，全有数据 | 值类是 Java 十年来最大的对象模型变革，这是目前最完整的 Spring Boot 落地体检报告 |

---

## 🧠 LLM 前沿

### 🔬 深度解析 | GPT-6.3 Astra 的"视频怪兽"真相：不是视频模型，是现场手写 C++ 渲染引擎

![Astra 生成的三联图之一：骑自行车的鹈鹕与哭泣的小猫](assets/2026-12-16/astra-triptych.jpg)

*图：Astra 为"最 AI-slop 视频"生成的 6 张三联参考图之一——注意"肌肉鹈鹕骑单车"是它从 ChatGPT 记忆里翻出 Simon Willison 的招牌测试梗埋的彩蛋（来源：[Simon Willison 博客](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/)）*

**🎯 30 秒版本**：GPT-6.3 Astra（OpenAI 12-11 发布的新旗舰）上线 48 小时后，Twitter 被它做的 3D 场景和视频刷屏。Simon Willison（知名开发者博主，HN 809 分热帖作者）拆开看了实现：**Astra 根本没用视频生成模型**——OpenAI 的视频模型 Sora 今年早些时候已退役。它的做法是先用图像模型生成 6 张静态"三联图"，然后**现场写了一个 1635 行 C++ + 660 行 Python + 158 行 JavaScript 的定制动画引擎**把静态图变成 30 秒动画。这对你意味着什么：旗舰模型的"多媒体能力"正在从"专用生成模型"转向"通用代码能力 + 静态图像模型"的组合拳。

**前因后果**：之前是什么样——视频生成靠扩散模型（Diffusion Model，从噪声里一步步"去噪"还原出画面的 AI 模型），OpenAI 的 Sora、Google 的 Veo 都是这条路，贵、慢、物理一致性差。为什么现在变——Astra 这代模型的代码能力已经强到可以**把视频当成编程问题**：Simon 让它做"最 AI-slop（AI 垃圾内容，指那种过度煽情、饱和度过高的量产短视频）的视频"，Astra 先调 `image_gen` 工具生成 6 张参考图，每张是三个面板的"三联图"，然后写了这些组件：
- `tears.h`——一个**流体模拟引擎**，专门算视频里泛滥的眼泪（slop 视频眼泪必须多）；
- `money.h`——纯代码生成旋转金币和飘动钞票；
- `cycling.h`——把鹈鹕图片的腿部抠出来做形变，让它"看起来在蹬车"；
- 配音用 CMU Flite 语音合成引擎（Python ctypes 直接调 C 库），配乐用 FluidSynth + 一个 6MB 音色库，字幕是 Node.js 脚本逐帧渲染。

参照系：这不是调 API 拼凑，而是**为一条 30 秒视频从零造了一套渲染管线**——相当于让你家装修工人现发明一套贴瓷砖的机器。变了之后谁受影响——① 视频生成创业公司：旗舰模型"顺手"就能做出可编辑、可复现、物理正确的动画（代码生成的动画每帧完全确定，不像扩散模型每次跑结果都不同）；② 开发者：Astra 对 C++ 表现出罕见的热情（Simon 原话："第一个我见到乐意用 C++ 的模型"），做图形/游戏项目值得重测；③ 有趣的细节：Simon 让它随便改自己的 RTS 游戏项目，Astra 加出了坦克履带印和"街机模式"，但它做的游戏启动界面有明显统一的"审美模板"——另一位开发者 David Cramer 说"今天已经见到半打长得一样的"。局限也实测了：让它用 Blender 做写实 3D 鹦鹉视频，它只建模了镜头里会出现的部分（130MB 文件里鸟没有腿——反正镜头拍不到），首帧惊艳但一动就穿帮。

**💡 所以呢**：判断一个模型的"视频能力"时先问一句：是生成模型还是代码渲染？后者可编辑、可版本控制、物理稳定，对工程化内容生产（产品演示、数据动画）更友好。Simon 把全部源码放上了 [GitHub](https://github.com/simonw/zero-likes)，想抄作业的直接看。
[原文](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) · [HN 讨论（809 分）](https://news.ycombinator.com/item?id=50899404) · [模型发布页](https://openai.com/index/introducing-gpt-6-3-astra/)

### 📰 LLM 要闻简报

**MIT 独立验证收官：41/41 条 Lean 命题全部通过机器校验**
上周 OpenAI 12 篇 AI 数学手稿事件的后续（12-14 日报 A 档）：MIT 数学家 Andrew Sutherland 的[验证页面](https://math.mit.edu/~drew/alpoge-anon-claude/index.html)已更新为最终结果——收到的 **15 个 Lean 证明项目全部核验完毕**，覆盖 12-07 公布的全部 41 条命题（含 abc 猜想、extended 黎曼假设），**41/41 通过，零失败**。规模参照系：15 个项目合计 **100,327 个模块、1457 万行 Lean 代码**（大约相当于把整个 Linux 内核的源码量再抄三遍），全部日志做了 RFC 3161 时间戳存证。Sutherland 仍强调那句关键保留意见：Lean 接受证明 ≠ 命题"说的就是数学家想要的那件事"，语义保真度是另一回事（呼应 [HN 141 分讨论](https://news.ycombinator.com/item?id=50899093)）。

**Google 退役 Gemini 4 Argon：老模型 ID 自动转接 Carbon**
[第三方模型时间线站](https://llm.okamomedia.tokyo/en/timeline)与 [Google 官方弃用页](https://ai.google.dev/gemini-api/docs/deprecations)确认：12-15 起 `gemini-4-argon`（10 月发布的 1M 上下文旗舰推理模型）退役，仍指名调用它的请求**自动路由到 Gemini 4 Carbon** 并按 Carbon 价格计费（$4/$20 每百万 token，缓存 $0.20）。工程影响：模型 ID 写死在代码里的团队要检查计费变化；Argon 生命周期仅两个月，Google 旗舰线迭代节奏已快到"季度即弃用"。同日 OpenAI 的**自助微调（fine-tuning）任务创建通道关闭**（[qcode.cc 汇总](https://qcode.cc/en/ai-model-releases-december-2026)，据报道、以官方页为准），加上 12-11 已关掉的 gpt-5/o3 全家，旧模型下线潮仍在继续。

**arXiv 新论文：多 agent 协作的收益被泼冷水**
[《Where Does Multi-Agent Help?》](https://arxiv.org/abs/2612.19414)（12-15 收录）：很多"多 agent 辩论+验证+修复"管线是在单个强模型已经满分通关的基准上评测的——赢不了也没输，纯属表演。作者造了一个专门拉开差距的积木世界规划基准，10 轮重复实验发现：**辩论（多个不同"人设"的模型互相挑错）无论配不配验证器，都没有可测量的收益**。给正在搭多 agent 系统的团队提个醒：先确认你的基准没被单模型打穿。

**Perplexity 给 Agent API 装上"无头浏览器"**
[官方博客](https://www.perplexity.ai/hub/blog/introducing-the-browser-in-the-agent-api)（12-10，对脚本 403、浏览器可开；[HN 讨论](https://news.ycombinator.com/item?id=50905922)）：agent 沙箱里直接跑 Chromium，特色是**默认给模型"无障碍树"（accessibility tree，网页的结构化文字版描述）而不是截图**——模型写一小段脚本点击表单、只读回变化部分，截图仅按需。实测任务：抓 GitHub trending 前 20 仓库的许可证和最新 release，16 步、106 次浏览器动作、341 秒、**$0.14**。参照系：纯截图式 computer use 做同样任务通常贵一个数量级。这是"文本优先、截图兜底"路线对 Skydive"全视频流"路线的另一种回答。

---

## 🤖 Agent 进展

### 🔬 深度解析 | OpenAI Skydive：把 AI 操作电脑从"回合制"改成"实时直播"，速度提升 17~26 倍

![Skydive 官方对比图：旧模式每步等截图，新模式连续视频流](assets/2026-12-16/skydive-filmstrip.jpg)

*图：OpenAI 官方示意图——上半是旧 computer use 的"要截图→等截图→点击→再要截图"回合制循环，下半是 Skydive 的连续视频流+语音流（模型在动作执行过程中也能一直"看着"屏幕）（来源：[OpenAI 官方博客](https://openai.com/index/meet-skydive/)）*

**🎯 30 秒版本**：OpenAI 12-14 直播发布 Skydive（HN 1591 分、1362 评论，当日最热）：一个跑在 macOS ChatGPT 桌面端里的"电脑替身"，你用嘴说或打字下指令，它实时操作你的鼠标键盘，**你随时可以抢过鼠标接管**。它不是新模型，而是把 computer use（计算机使用，AI 通过看屏幕、动鼠标来操作软件的技术）的整套工程推倒重写。对普通用户的直接感受：以前 AI 操作电脑像"卡成幻灯片的远程桌面"，现在像"坐在你旁边的快手同事"。

**前因后果**：之前是什么样——所有 computer use 产品（OpenAI Operator、Anthropic Computer Use、各家 agent）都是回合制：截一张图发给模型→模型输出"点坐标 (x,y)"→执行→再截图确认。每回合都要传图、等推理，一步 3-10 秒，20 步的任务动辄几分钟，而且模型在"闭眼"期间不知道屏幕发生了什么变化。为什么现在变——GPT-6 系列在速度、精度、对齐上的进步（OpenAI 原话），加上他们重写了推理栈：**屏幕画面以实时视频流、你的语音以音频 token 流持续喂给模型**，模型边看边干，甚至你话没说完它已经开始做第一步。官方数字：动作响应速度比同模型旧管线快 **17 倍**（Default 档）到 **26 倍**（Fastest 档）；在 OSWorld 2.1（让 AI 在真实桌面软件里完成任务的基准）上单任务从 11 分钟压到 **约 2 分钟**，而人类中位耗时是 **1.6 小时**——准确率与旧管线持平，纯粹是快的胜利。变了之后谁受影响：
- **重度 ChatGPT 用户**：macOS Pro 用户（非欧经济区/英国/瑞士）和全球 Business Premium 已可用。额度换算很直白：Pro 100 档每周约 5 小时、Pro 200 档 10 小时、Pro 500 档 25 小时（Fastest 模式只有 2.7 小时——最快的模式最烧额度，参照系：Fastest 一小时烧掉的额度约等于 Default 九小时）。
- **交互设计**：Skydive 会在屏幕上叠加图层——圈出"你该点这里"、直接在画面上写字回复你，还能让你用鼠标随时打断（用户输入永远优先于 agent 输入）；发消息、永久删文件这类不可逆操作会暂停几秒等你确认。
- **竞争格局**：发布 24 小时内，GitHub 上就冲出一个开源替代品 [freefall](https://github.com/walidboulanouar/freefall)（"语音+屏幕 agent for macOS"，本周新星榜 3800+ star），口号直接对标"Skydive 的开源平替"。Google 那边同日在推 [Gemini agent](https://gemini.google/overview/agent/)（见下条 B 档）——12-14 这一天，三巨头在"消费级 agent"上完成了对撞。
- **安全模型**：值得工程团队抄作业——屏幕图像/视频/麦克风音频**一律不落盘**，只有安全系统标记可疑时才保留文字转录和动作记录；护栏（guardrail，在模型输出/动作生效前做实时审查的拦截层）也是流式的，能在动作执行前掐断。细节见 [GPT-6.1 Terra 系统卡的 Skydive 附录](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)。

**局限**（官方自己承认的）：网页慢、软件渲染慢时 Skydive 也只能干等；有些软件会限制操作频率。目前仅 macOS，Windows"很快"。

**💡 所以呢**：computer use 的竞争维度从"能不能做"变成"多快能做"。如果你的产品还在用截图回合制驱动浏览器，Perplexity 的无障碍树路线和 Skydive 的视频流路线都值得研究——前者省钱，后者省时间。
[官方博客](https://openai.com/index/meet-skydive/) · [HN 讨论（1591 分）](https://news.ycombinator.com/item?id=50895017) · [OSWorld 基准](https://osworld-v2.xlang.ai/)

### 📰 Agent 要闻简报

**Google 把消费级 agent 重做成"一个连续对话"：Gemini Agent 全量免费铺开**
[Google 官方博客](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent)（12-14/15，HN 601 分）：Gemini app 新增独立 "Agent" 标签页——**取消"聊天/任务"模式切换**，快问快答、长期计划、后台跑腿全部住在同一条持续对话里；每天早晨主动推送"日程冲突+收件箱重点"简报，白天只在真正要紧时（发票快逾期、日程撞车）才吱声。能经你许可后用 Google Password Manager 自动登录网站、用 Google Pay 自动结算降价商品、给商家打电话比价（演示里同时打给 5 家轮胎店询价）。背景：这是 Google 七个月内第三次重做消费 agent（5 月 Spark→改名 Tasks→现在 Agent），[CNBC](https://cnbc.com/2026/12/14/google-gemini-ai-agent-redesign.html) 直指是追赶 Meta Muse 和 OpenAI Dots。首批美加澳韩免费，全球后台任务跑在硬件隔离的虚拟机里。
![Gemini agent 宣传图](assets/2026-12-16/gemini-agent-cover.jpg)
*图：Gemini agent 官方宣传图——"一个连续对话"跨手机/网页/桌面（来源：[9to5Google](https://9to5google.com/2026/12/14/gemini-app-agent)）*

**《Loop Engineering 原则》：一个人+一群 agent 循环，日吞吐 100→200 个 PR**
[原文](https://jonathannen.com/principles-of-loop-engineering/)（HN 334 分）：作者把"让 AI 自主干活"总结成可复制的工程原则——每条循环（loop，指"agent 自动发现问题→改代码→提 PR→自动合并"的闭环）必须：① 有背压（Backpressure，队列满了就停产，防止 500 个 PR 堆积）；② 单一产出所有权（两个 agent 改同一文件会互相回滚、白烧 token）；③ 闭环到生产反馈（有 agent 直接看 PostHog 用户会话录像找 bug）；④ 不能自己改自己的指令（改指令的必须是另一条监督循环）；⑤ 有 kill switch（丰田"安灯拉绳"式的人工急停）。硬数字：自动合并率 23%→60% 后，同样每天人工审 77 个 PR，总吞吐从 100 涨到 190+；"冷读"审查（没看过 PR 描述的 agent 只看 diff 复述改动，评分不一致就打回）让 C 级以下 PR 从 33% 降到 8%。这是目前把"多 agent 当生产线管理"讲得最实操的公开文章。

**AWS 开源 agent 成本核算框架 Tokenomics**
[InfoQ 报道](https://www.infoq.com/news/2026/12/aws-tokenomics-agent/)（12-14）：AWS 把控制 AI agent 成本的"tokenomics"框架开源——给每个 agent 任务算清 token 账（哪个环节烧钱、哪些调用可以降级到便宜模型）。背景参照：上周 Anthropic 进纳指 100 时市场最担心的就是"agent 烧钱无底洞"，现在云厂商开始把成本可见性当卖点。

**arXiv：让 agent 管理"共享云基础设施"的新基准 CloudGym**
[论文](https://arxiv.org/abs/2612.19067)（12-15 收录）：现有 agent 基准都是单机/静态环境，但真实云是**多人共享**的——你的部署计划可能被同事的操作随时作废。CloudGym 在真实 AWS 环境（19 种服务、102 个案例、65 个并发干扰项）里测 agent 的协调能力。DevOps agent 落地前值得先在这类基准上照照镜子。

**法国财政部信息系统遭未授权访问**
[官方公告](https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/)（HN 287 分）：法国经济部总司（DGFiP）确认信息系统遭未授权访问，属国家级安全事件。与上周 AI Hulud 蠕虫、HCP Terraform 长宕机连起来看，本周"基础设施信任"主题密集爆雷。

---

## ☕ Java 工程

### 🔬 深度解析 | Valhalla 值类进 JPA：JDK 28 EA 上的第一份完整实测报告——能用的姿势、必炸的雷区、和"并不快"的真相

**🎯 30 秒版本**：值类（value class，Project Valhalla 引入的新类种：**没有对象身份、只存值**，JVM 可以把它"拍扁"直接内嵌进持有它的对象里，省掉对象头和指针）随 JEP 401 进入 JDK 28 预览，而 JDK 28 刚刚特性冻结（2027-03 GA）。Steven G（stevenpg.com，专写 JVM 实测的博主）12-15 发布了目前最完整的"值类 × JPA/Hibernate"体检报告：在 JDK 28 EA + Hibernate 7.4.13 + Spring Boot 4.1.2 + PostgreSQL 18 上逐一试了各种映射姿势。结论先行：**嵌入对象和类型化主键可以放心用 `value record`；实体类千万别用；性能提升——测不出来**。

**先补两个前置概念**：① JPA 的 `@Embeddable`（可嵌入对象）——像 `Money(long amountCents, String currency)` 这种"没有独立生命周期的小值对象"，在数据库里只是宿主表的几列，类比：身份证上的"住址"不是一个独立档案，只是档案里的几个字段；② 普通 Java 对象每个都带 12-16 字节"对象头"（存哈希码、锁状态的元数据）加一个引用指针——一亿个 `Money` 对象就是一亿份"户口开销"。值类的卖点就是砍掉这份开销。

**实测结果拆解**（每项都跑了真实数据库）：
- ✅ **能直接用的**：`value record Money(...)` 做 `@Embeddable`、做 `@EmbeddedId` 主键、做 `@IdClass` 复合键、垫在 `AttributeConverter` 后面。Spring Data 仓库、派生查询（`findByTotal(Money)`）、脏检查、懒加载代理全部通过。原理：Hibernate 6.2 起就通过 record 的规范构造器建对象、从不事后改字段——这正好是值类唯一允许的姿势，所以加个 `value` 关键字 Hibernate 毫无感知。
- ⚠️ **要加一个注解的**：非 record 的普通 `value class` 做嵌入对象，必须给 Hibernate 配 `@Instantiator` 指定构造器。
- ❌ **必炸的**：① 值类做 `@Entity`——存进去能成功，**读出来就炸**（`IllegalAccessException: Can not set final field`），因为 Hibernate 要先 new 一个空壳再反射塞字段，而值类的字段全是 final；② 经典 JPA 风格的"无参构造器"嵌入类同样炸；③ 隐蔽的测试陷阱：值类的 `==` 比较的是内容（字段逐个 `==`），但 `String`/`UUID` 字段本身还是身份类——断言写 `==` 会时灵时不灵。
- 📊 **性能真相**：加载 20 万行，值类版和普通版**耗时相同**；加载过程中值类版反而多分配 16 字节/行（Hibernate 仍先建堆对象再拍扁，多一次临时拷贝）；加载完成后每行少持有约 16 字节（JVM 确实把一个嵌入对象拍扁进了实体）。作者的诚实结论：**数据库和驱动的开销完全碾压对象布局的差异，别指望查询变快**；收益只在"持久化上下文里长期持有大量实体"时的堆内存。纯内存循环的微基准两次运行结果互相矛盾，他直接声明"这要 JMH 测，测试套件测不了，不下结论"——这个诚实度值得点赞。

**为什么现在重要**：JDK 28 已进 rampdown（特性冻结、只修 bug），值类 API 定型在即；同日 InfoQ 周报确认 [JDK 28 EA build 28、JDK 29 EA build 2 已放出](https://www.infoq.com/news/2026/12/java-news-roundup-dec07-2026/)，Jakarta EE 12 Core Profile 推迟到 2027-02-15。库作者和用 Spring Boot 的团队现在就该在 CI 里加一轮"开预览"构建（12-09 Inside Java 通讯的官方建议，本期日报已跟进过两次）。

**💡 所以呢**：作者给出的落地规则可以直接抄——值类正式转正后：嵌入对象/类型化 ID 用 `value record`（一个词的改动，白赚真值语义）；实体类继续用普通类（需要身份和可变性）；比较一律 `equals` 别用 `==`；现在是预览特性，**别上生产**，布局规则到 GA 前还可能变。
[原文](https://stevenpg.com/posts/valhalla-value-classes-jpa-hibernate/) · [JEP 401 背景](https://inside.java/2026/12/09/quality-heads-up/)

```mermaid
graph LR
    A["你的 JPA 实体<br/>PurchaseOrder"] --> B{"字段是什么类型?"}
    B -->|"Money / OrderId<br/>这类小值对象"| C["✅ 用 value record<br/>Hibernate 走规范构造器<br/>白赚值语义"]
    B -->|"非 record 值类"| D["⚠️ 要加 @Instantiator<br/>告诉 Hibernate 用哪个构造器"]
    B -->|"实体 @Entity 本身"| E["❌ 别用值类<br/>读取时反射塞 final 字段直接炸"]
    C --> F["性能: 查询不变快<br/>堆内存: 每行省约16字节"]
    E --> G["IllegalAccessException<br/>Can not set final field"]
```

*怎么读这张图：从左往右是你重构 JPA 模型时的决策树——先分字段类型，绿色路径放心走，黄色路径加一个注解，红色路径绕道。右下角两行是实测的性能/内存结论。*

### 📰 Java 要闻简报

**Spring Boot 4.1 → 4.2 升级指南：会真正咬人的破坏性变更清单**
同一作者 Steven G 12-15 的另一篇[实测升级指南](https://stevenpg.com/posts/spring-boot-4-2-whats-new-what-breaks/)（对照 4.2.0 GA 逐项验证）：`RestTemplate` 弃用加速（迁移到 `RestClient`/`RestTestClient`）、新增 HTTP QUERY 方法支持、所有异常默认返回 RFC 7807 problem details（问题详情，标准化的错误响应 JSON 格式）、AMQP 1.0 支持、**更严格的 MIME 解析和相对重定向处理**——后两项是最可能让老应用无声坏掉的点。已上 4.1 的团队升级前对着这份清单过一遍。

**安全：Spring Boot Actuator heapdump 端点 CVE-2026-59409（中危 5.5）修复版发布**
[Maven Repository 漏洞页](https://mvnrepository.com/vulnerabilities/CVE-2026-59409)（12-15 更新，对脚本 403、浏览器可开）：调用 Actuator 的 heapdump 端点（把 JVM 堆内存整个导出成文件的运维接口）时，堆转储文件写进了**共享临时目录且全局可读**——同机其他用户可以直接捞走你内存里的密码、token、用户数据。影响面吓人：387 个受影响版本，**76% 的下游项目（1 万+构件）最新版仍在拉带病依赖**。修复版本：4.0.10 / 4.1.3（[spring.io 安全公告](https://spring.io/security/cve-2026-59409)）。生产环境本来就别暴露 heapdump 端点，这次顺手升级+检查暴露面。

**InfoQ Java 周报：TornadoVM 8.3 带 MCP 连接器、ADK for Kotlin 2.0、Hibernate 8.0 RC3**
[周报原文](https://www.infoq.com/news/2026/12/java-news-roundup-dec07-2026/)（12-14）：值得单拎的两条——① TornadoVM（让 Java 代码跑 GPU 的框架）发布 **AI Connector**：一个只读 MCP 服务器（MCP，Model Context Protocol，让 AI 助手调用外部工具/文档的开放协议），Claude/ChatGPT/Claude Code 连上后能把你的 Java 代码**用真实 TornadoVM API 移植到 GPU**，而不是让模型凭想象编 API——"给 coding agent 喂官方文档"正在成为框架标配；② Google 的 ADK for Kotlin（Kotlin/Android 上的 agent 开发套件）1.0 发布不到三个月就出 2.0：图结构工作流、并发 fan-out/fan-in、有界重试、人工审批检查点，模型生态扩到 Claude/OpenAI/Spring AI。另：Hibernate 8.0 第三个 RC、Azul Payara 12 月版修了路径遍历漏洞 CVE-2026-121002。

**Spring AI Agent 0.8.0 生态持续升温：JetBrains 官宣 Koog 并入路线**
上周发布的 [Spring AI Agent](https://spring.io/blog/2026/12/03/spring-ai-agent-announcement)（Java/Kotlin 的类型安全 agent 框架）本周生态信号密集：JetBrains 发博确认自家 agent 框架 **Koog 停止新功能开发、核心思想并入 Spring AI Agent**（[迁移说明](https://blog.jetbrains.com/kotlin/2026/12/what-spring-ai-agent-means-for-koog-users)：类型化图、子图心智模型直接平移，但 API 不同需要重写 agent 层）；Spring 官方博客 12-09 放出 [ModelGraphAgent 深度拆解](https://spring.io/blog/2026/12/09/spring-ai-modelgraphagent)——agent 即类型化图：节点干活（模型调用/工具执行/纯 Java 函数/子 agent）、边决定走向且**接错类型直接编译不过**，工具循环本身就是一张带环的图，默认 100 次节点执行的"迭代预算"兜底防跑飞。目标：孵化几个月后并入 2027-05 的 Spring AI 3.0。JVM 阵营的 agent 框架战争以"Spring 收编"告一段落。

**Java 28 AOT 编译实测续集：JEP 544 让启动缓存里装进编译好的机器码**
protsenko.dev 12-14 发布长文（[原文](https://protsenko.dev/project-leyden/)，站点对脚本访问返回 403、浏览器可开）跟进 Inside Java 的 [Leyden 讲座](https://inside.java/2026/12/14/training-java-ahead-of-time-updates/)（12-15 日报 B 档已报）：JEP 544 的关键数字——五个框架应用实测，仅类缓存启动快 50-70%，**加上 AOT 编译代码后快 65-80%**；javac 基准首轮编译快约 75%。Spring Boot 25+ 已官方支持 AOT 缓存（buildpack 设 `BP_JVM_AOTCACHE_ENABLED=true` 即可在构建镜像时自动训练）。限制要记住：训练机和生产机的 CPU 特性、GC 必须一致，JAR 一变就要重新训练。

---

## 📋 今日其余动态（速览）

| # | 板块 | 动态 | 链接 |
|---|---|---|---|
| 1 | 🧠 | arXiv：Zevo——自我进化的多 agent 系统，把"模型研发全流程"（改数据配方→训练→评测→再迭代）交给 agent 连续自动跑 | [arXiv](https://arxiv.org/abs/2612.22933) |
| 2 | 🧠 | arXiv：KV-Cheese——长程 agent 的 KV Cache（模型推理时缓存的中间结果）主动学习式驱逐，工具观察占上下文 2/3 的痛点有了新解 | [arXiv](https://arxiv.org/abs/2612.22802) |
| 3 | 🧠 | Sphota-240M 技术报告："意义优先"的亚 10 亿参数小模型，印度团队走差异化路线 | [arXiv](https://arxiv.org/abs/2612.19228) |
| 4 | 🧠 | arXiv：LLM 编译器优化中的"静默误编译 + 提示注入"案例研究——让 AI 帮你优化编译产物前先看这篇 | [arXiv](https://arxiv.org/abs/2612.19294) |
| 5 | 🤖 | GitHub 趋势：freefall——Skydive 发布次日冲出的开源语音+屏幕 agent（macOS），3800+ star | [GitHub](https://github.com/walidboulanouar/freefall) |
| 6 | 🤖 | GitHub 趋势：horizon——Minecraft 26.3 用 Rust 重写，单日 1200+ star | [GitHub](https://github.com/horizon-rust/horizon) |
| 7 | 🤖 | GitHub 趋势：mattpocock/skills——TS 圈名人 Matt Pocock 公开自己 .agents 目录里的全部 agent skills，单日 900+ star | [GitHub](https://github.com/mattpocock/skills) |
| 8 | 🤖 | keytremor：MacBook 内置运动传感器能"感受"你打了什么字——侧信道攻击新姿势（HN 429 分） | [GitHub](https://github.com/ds-kimi/keytremor) |
| 9 | 🤖 | 安全研究者等不到 Apple 回应，直接公开 iOS 零日（hotd0g） | [GitHub](https://github.com/lostfnm/hotd0g) |
| 10 | 🤖 | Simon Willison：shot-scraper 新增视频录制，专为"让 agent 录下自己的工作过程"设计 | [博客](https://simonwillison.net/2026/Dec/13/shot-scraper-video/) |
| 11 | ☕ | GitHub 趋势：openai/plugins——OpenAI 官方插件仓库悄悄上榜 | [GitHub](https://github.com/openai/plugins) |
| 12 | ☕ | Spring 博客：Vault 托管证书实战（Spring Vault 自动轮换 TLS 证书） | [spring.io](https://spring.io/blog/2026/12/10/vault-managed-certificates) |
| 13 | ☕ | Bootiful Podcast 访谈微软 Patrick Chanezon：微软的全栈 AI 押注（agent、安全与开发未来） | [spring.io](https://spring.io/blog/2026/12/10/a-bootiful-podcast-patrick-chanezon) |
| 14 | ☕ | Let's Encrypt 如何签发 P-384 证书（抗量子迁移路上的椭圆曲线选择，HN 232 分） | [原文](https://sslboard.com/blog/p384-certificates-lets-encrypt.md/) |
| 15 | 🤖 | Oxide 公司公开内部"技术评审"流程文档 RFD 0801——基础设施公司如何组织工程决策 | [原文](https://rfd.shared.oxide.computer/rfd/0801) |

---

## 💡 一句话点评

今天的主题词是**"实时性"**：Skydive 把 agent 操作电脑从回合制改成视频流（快 17-26 倍），Gemini Agent 把"聊天/任务"合并成一条不停歇的对话，Astra 用现场手写 C++ 把视频生成变成实时代码渲染——三家在同一天（12-14）把"AI 干活要等你"这个旧假设集体拆掉了。而 Java 这边正好相反：值类实测报告告诉你"别指望变快，收益在每一行省下的 16 字节"——慢功夫的诚实数据，反而是快时代最稀缺的东西。

---

<sub>🤖 本报告由 Hermes Agent 每日凌晨自动调研生成 · [HermesReports](https://github.com/knolonzhou/HermesReports)</sub>
