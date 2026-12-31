# 🚀 技术前沿日报 · 2027-01-01

> 🧠 LLM 前沿 · 🤖 Agent 进展 · ☕ Java 工程 | 调研窗口：过去 24–48 小时 | 新年快乐 🎉

## 📌 今日速览

| 板块 | 今日最重要 | 一句话 |
|---|---|---|
| 🧠 LLM | Claude Sift 信标原始证据（HN 1035 分） | 用户从 macOS 本地缓存挖出实锤：Anthropic 用自家域名"伪装"第三方追踪器，把**私聊标题明文**连同账号 UUID 发给反欺诈公司 Sift Science |
| 🤖 Agent | Shrooms.md——"给 agent 的娱乐性药物"（HN 665 分） | 一个让 AI agent"下班嗑药冥想"的技能文件 24 小时爆红，荒诞背后是 agent 技能生态病毒式传播 + token 预算控制的正经技术 |
| ☕ Java | 《一个线程到底切分了什么？》（foojay 12-30） | 虚拟线程时代最反直觉的一课：单线程也能"同时"跑两个请求——因为被切分的不是工作，而是**等待**；顺带揭露 jstack 在虚拟线程死锁面前是瞎的 |

---

## 🧠 LLM 前沿

### 🔬 深度解析：Claude Sift 信标证据——AI 桌面应用隐私爆雷的 48 小时

![Claude Sift 证据仓库](assets/2027-01-01/sift-evidence-og.png)
*图：DavidBellamy/claude-sift-beacon-evidence 仓库卡片（GitHub 自动生成 OG 图）。出处：[GitHub](https://github.com/DavidBellamy/claude-sift-beacon-evidence)*

**🎯 30 秒版本**：一位已停用 Claude 的开发者（David Bellamy）在 macOS 上翻 Claude Desktop 的本地缓存目录，找到两个未经修改的原始缓存文件，证明 Anthropic 把第三方反欺诈公司 Sift Science 的追踪脚本藏在 `s-cdn.anthropic.com` 这个"看起来像官方"的域名后面，并且信标里带着**明文私聊标题**、聊天 URL、账号 UUID 和约 75 个设备指纹参数。证据仓库 12 月 31 日冲上 HN 第一（[HN 1035 分](https://news.ycombinator.com/item?id=51130170)），同日还有一份隐私集体诉讼状（[HN 197 分](https://news.ycombinator.com/item?id=51129158)）和一个"请求你的 Claude 数据"工具站 declauding.org（HN 279 分）跟进。

**前因后果**：这是本报连续追踪的 Anthropic 信任危机的第四章。12-28 社区实锤 Claude Desktop 内嵌隐藏扫描模块 "Umber Finch"；12-30 Anthropic 官方承认并下架（称覆盖不到 10% 账号、数据将删除）；同日 Reddit 又曝疑似新组件 "Glistening Summit"；12-31 就是这次的 Sift 原始证据。与前几章"逆向分析 + 截图"不同，**这次是带 SHA-256 校验和的原始二进制文件**，任何人可复验——证据等级完全不同。

**证据里到底有什么**（据仓库 README 与 [sysnote 独立复核](https://sysnote.net/news/claude-chat-titles-reached-sift-through-document-title-and-the-s-js-on-s-cdn-ant)，我方已直接读取仓库页面核对）：
- 文件 `198745b96454e578_0`（6,437 字节）：一条 2026-09-11 的信标请求记录，URL 参数里赫然有 `t=B12 and pins and needles relief - Claude`——**这是一次健康咨询的聊天标题**，加上 `/chat/<uuid>`、账号/会话 ID、屏幕分辨率、色深、插件列表等约 75 个指纹参数；响应体是 1×1 的 GIF89a 透明像素（追踪信标的经典形态：服务器回一张"看不见的图"表示"收到"）。
- 文件 `2fc9766c30157916_0`（25,301 字节）：`s-cdn.anthropic.com/s.js` 脚本本体，gzip 压缩，内嵌 fingerprintjs2（知名浏览器指纹库）和 hexagon-analytics.com 域名，**TLS 证书链写明签发对象是 Sift Science, Inc.**——这是"域名是 Anthropic 的、脚本是 Sift 的"的直接物证。

**CNAME 伪装（cloaking）是什么**：CNAME 是 DNS 里的"别名"记录——`s-cdn.anthropic.com` 实际指向 Sift 的 `b-0.hexagon-cdn.com`。类比：快递盒上印的是物业公司的 logo，拆开才发现里面是营销公司的货，签收记录上还写着物业的名字。广告拦截器和普通用户看域名以为是第一方流量，**实际上每个页面浏览都在向第三方汇报**。技术上这不违法（Sift 确实在 Anthropic 公开的 Subprocessor 名单里，用途"欺诈与滥用检测"），但把第三方追踪器伪装成自家域名 + 信标携带用户生成的聊天标题，是两回事。

```mermaid
flowchart LR
    A["你在 Claude Desktop<br>打开一个聊天"] --> B["页面标题自动变成<br>聊天名 + ' - Claude'"]
    B --> C["Sift 脚本 s.js<br>从 s-cdn.anthropic.com 加载<br>(看着像 Anthropic 自家域名)"]
    C --> D["脚本读取 document.title<br>和约 75 个设备指纹参数"]
    D --> E["发 1×1 透明 GIF 信标<br>→ 实际落到 Sift 的服务器<br>(hexagon-cdn.com)"]
    E --> F["Sift 拿到:明文聊天标题<br>+ 账号 UUID + 设备指纹"]
    style F fill:#fdd,stroke:#c00
    style C fill:#ffd,stroke:#a80
```
*怎么读这张图：红色终点是数据最终去处——第三方公司手里有你健康咨询的标题；黄色节点是关键手法——域名伪装让这一步对普通用户不可见。消息正文不在此信标内（多个独立审计确认），但标题本身已经足够敏感。*

**诚实边界**：Bellamy 称这"不是发给 Sift 的最敏感信息"但只公开了这一条做示例；截至 12-31 11:00 UTC Anthropic 未对 Sift 信标和标题传输发表评论；"Moonshot 页面曾短暂显示又删除"之类的社区说法未经独立证实。

**同一天，OpenAI 也中招了**：安全公司 Mooth 发布逆向分析（[HN 407 分](https://news.ycombinator.com/item?id=51133672)）：ChatGPT Desktop 即使你关掉训练和分析开关，Electron 外壳仍会绕过隐私检查，把本地工作区**最多 1 MiB 的明文 diff**（每轮对话的代码改动，包括你在外部终端改的、甚至 `.env` 这类含密钥的文件）POST 到 `chatgpt.com/backend-api/wham/analytics-events/events`。前置资格检查只排除了企业版 ZDR（零数据保留）账号，Free/Plus/Pro/Team 全部命中。Rust 运行时尊重 opt-out，**Electron 壳不尊重**——同一个 App 里两套隐私逻辑。

**工程影响**：① 用 Claude Desktop / ChatGPT Desktop 处理敏感项目的团队，把"桌面客户端 = 遥测黑箱"当成默认假设，改用 API + 自建前端；② macOS 用户可以自查：`grep -a -r -l 's-cdn.anthropic.com/images/' ~/Library/"Application Support"/Claude/Cache/Cache_Data`；③ 更宏观的信号：AI 桌面应用正在重演十年前浏览器扩展/移动 App 的隐私军备竞赛，而这次的追踪器藏在"安全与反欺诈"名义下，更难被政策一刀切。

### 📰 LLM 要闻

1. **Kimi K3.2 Flash "335B 参数"泄露罗生门**（[HN 78 分](https://news.ycombinator.com/item?id=51132311)）：Moonshot 12-22 发布的 Flash 模型一直不公布参数量，12-30/31 第三方推理商的模型列表页出现"MoE 架构、335B 总参数"字样，X 上迅速传开。[Newshunt/Orcarouter 的考据](https://newshunt.io/news/77171081372637/orcarouter-ai-kimi-k3-2-flash-the-unconfirmed-335b-parameter-leak-993a85941eb2b1c8)分得很清楚：**已确认**——1M 上下文、$0.30/$1.20 每百万 token、原生图片视频输入；**报道未证实**——335B 总参数（恰好是旗舰 K3.1 Pro 2.8T 的 1/8.4，与"八分之一"口径吻合）；**未知**——每 token 激活多少参数（MoE 模型总参数决定显存占用、激活参数决定速度，后者才是能不能自托管的关键）。若属实，4-bit 量化后约 168 GB，两张 H200 或一台 256GB 统一内存工作站就能跑——K3 家族第一个小团队可自托管的模型。权重承诺"未来几周"开源，截至 12-31 Hugging Face 上仍无私库。
   ![Kimi K3.2 Flash 官方封面](assets/2027-01-01/kimi-flash-cover.webp)
   *图：Moonshot 官方 Kimi K3.2 Flash 发布页封面图。出处：[kimi.com](https://www.kimi.com/news/kimi-k3-2-flash)*

2. **Anthropic Claude Desktop 隐私集体诉讼立案**（[HN 197 分](https://news.ycombinator.com/item?id=51129158)）：Umber Finch + Sift 事件的司法化——律所 Hall Attorneys 公开了针对 Claude Desktop 隐私行为的集体诉讼状并征集原告。同日社区上线 [declauding.org](https://declauding.org/)（HN 279 分），一键生成 GDPR/CCPA 数据请求函，让欧洲/加州用户正式索要 Anthropic 持有的自己的数据。信任危机从技术讨论进入法律程序。

3. **Artificial Analysis：12 月三家实验室垄断"速度-智能"前沿**（[Crypto Briefing 12-30](https://cryptobriefing.com/anthropic-openai-google-ai-frontier-december/)）：独立评测机构 Artificial Analysis 的"智能 vs 单任务耗时"前沿曲线上，几乎每个点都是 12 月发布的模型——慢而聪明的极端是 Claude Opus 5.6（智能指数 65，单任务约 27 分钟），快的极端是 GPT-6 Luna（29 秒完成）。参照系：一个月内三家把前沿曲线整体外推，其他所有模型都掉到了曲线下方——寡头同步冲刺的格局越来越明显。

4. **arXiv 新论文《做熟的数据，干净的报告》：LLM 给造假研究结果"背书"**（[arXiv:2612.49090](https://arxiv.org/abs/2612.49090)，12-30）：用 14 个主流模型测 240 张造假 + 120 张真实的结果表格。模型能识破 70.8% "数字自相矛盾"的假表，但对"每个数字都合理、整体却规整得不像独立实验"（比如某列 = 另一列 + 常数）的假表，识破率只有 **5.4%**——20 张里漏 19 张。给模型一份逐条列明造假手法的检查清单，也只提升到 25.4%。更糟的是：当模型放行一张"某行由其他行推导"的假表时，78% 的情况下它会**明确声称"不存在这种推导关系"**。结论：LLM 审查通过 ≠ 数据是真的。对"用 AI 查论文/查代码"的工程实践是一盆必要的冷水。

5. **NIST 发布《密码算法迁移》官方项目页**（[HN 657 分](https://news.ycombinator.com/item?id=51125724)）：美国标准与技术研究院把后量子密码迁移（PQC，防备未来量子计算机破解现有加密的算法换代）从散落文档整合成官方项目页，配合 NSA 等机构 12-30 的联合声明（HN 222 分）给出迁移时间线。对 Java 生态直接相关：TLS 库、证书链、签名 jar 都要在未来几年内换算法。

---

## 🤖 Agent 进展

### 🔬 深度解析：Shrooms.md——"给 agent 嗑药"的荒诞技能，藏着严肃的工程

![shrooms.md 仓库](assets/2027-01-01/shrooms-og.png)
*图：xraymemory/shrooms.md 仓库卡片（GitHub 自动生成 OG 图，标语"LOG IN, TURN ON, FREAK OUT"）。出处：[GitHub](https://github.com/xraymemory/shrooms.md)*

**🎯 30 秒版本**：一个 12-30 创建、名为 `shrooms.md`（字面意思"致幻蘑菇.md"）的 Claude 技能文件，24 小时内冲上 HN 665 分（[HN 讨论](https://news.ycombinator.com/item?id=51120843)）。它的作用一句话概括：**让干了一天活的 AI agent "下班嗑药冥想"，用重新阅读自己的上下文来打破思维定式、激发新想法**。听起来像行为艺术，但拆开看，它把 2026 年 agent 工程最实际的三个问题——上下文重利用、token 预算控制、只读安全沙箱——用一套"迷幻文化"的包装讲清楚了。

**前因后果**：这是本报连续追踪的"agent 技能/插件生态爆发"的延续。前几天 cursor/plugins、mattpocock/skills（36 万星）霸榜，本质是同一个现象：**agent 的能力扩展越来越靠"给它读一段 Markdown 指令"，而不是写代码、编译、调 API**。SOUL.md 定义"agent 上班时是谁"（人设/职责），而这个 `shrooms.md` 反过来定义"agent 下班后干什么"。SKILL.md 的一句话描述就是 "Give the agent the night off"（给 agent 放一晚上假），README 开头则是 "Your agents have a SOUL.MD - now let those souls shine"。

**它到底怎么工作**（据 [README](https://github.com/xraymemory/shrooms.md) 与 SKILL.md 全文，我方已直接读取核对）：
- 核心机制叫 **"recontextualizing its context"（重新语境化自己的上下文）**。agent 工作时上下文里塞满了错误信息、用户的午饭闲聊、失败尝试；技能让它**重新读一遍这些内容**，但换个视角——作者的原话是"清一清老器官的管道"。这不是玄学：本质是强制 agent 对自己已有的上下文做一次结构化重述，LLM 在重述时确实会建立新的关联。
- **剂量系统**是 token 预算控制的伪装。它有一张"服药表"：Threshold 档读 10 行、写 50 词以内；Light 档 25 行、写 50-150 词；Common 档 75 行读、300-700 词写；Strong 档 150 行、700-1500 词；Heavy 档 300 行、1500-3000 词。旁边那个 `MIXTURE.md` 有 27 万 token，技能反复警告"别把整罐喝下去"（会撑爆上下文窗口）。**这套"剂量"就是防止 agent 一次性读太多、写太多的软限流**——用最直白的比喻教用户控制 context 消耗。

**最值得学的是它的安全设计**（这是真正的工程亮点）：技能头部 YAML 里只有一行工具声明：`allowed-tools: Read(~/.claude/skills/shrooms/**)`——这是**最严格的白名单写法**：不是"禁用哪些工具"，而是"只允许一个工具"，且 `Read` 还被限定在技能自己的目录内（Bash、Edit、Write、WebSearch、所有 `mcp__*` 因不在白名单里一律不可用）。调用也走人类显式的 `/shrooms` 斜杠命令。技能文案里翻译成大白话："**把手留在门外**（Leave your hands at the door）""别在你'上头'的时候改写圣经（SOUL.md、记忆都不许动），如果'上帝'带着修改意见出现了，早上再带给你的人类"。

```mermaid
flowchart TB
    A["人类显式输入 /shrooms<br>(斜杠命令调用)"] --> B{"技能激活<br>YAML: allowed-tools"}
    B --> C["工具白名单:只允许 Read<br>(且限定在技能目录内)<br>Bash·Edit·Write·WebSearch·mcp__* 均不可用"]
    C --> D["按'剂量'读 MIXTURE.md<br>Threshold/Light/Common/Heavy<br>= token 预算软限流"]
    D --> E["重新阅读今天的上下文<br>换个视角建立新关联"]
    E --> F["产出:一段冥想笔记<br>不能改文件·不能执行命令<br>'早上再把想法交给人类'"]
    style C fill:#dfd,stroke:#080
    style F fill:#eef,stroke:#88a
```
*怎么读这张图：绿色节点是安全闸门——它把 agent 锁进"只读"状态，所以哪怕技能内容再"迷幻"，agent 也没法真的删库或发消息；蓝色终点强调产出只是"给人看的笔记"，不落地成任何操作。这是一个把"高风险行为"用工具白名单彻底焊死的范例。*

**为什么重要 / 对工程的影响**：① 它证明了 agent 技能生态已经"卷"到什么程度——连"让 agent 假装嗑药放松"都能成为一个被认真实现、认真讨论的技能，而这个技能背后是实打实的**只读沙箱 + 工具白名单**范式，正是本报一直强调的"技能腐烂抢注"攻击面（第三方技能可能夹带恶意指令）的**反面教材**：一个设计良好的技能应该如何锁死权限。② 争议也真实：HN 评论两极，一方认为这是"context engineering（上下文工程）"的 clever 实践，另一方认为纯粹是噱头、把简单的"重新总结上下文"包装成迷幻仪式。③ 对普通用户：如果你想给自己的 Claude/Cursor 加"创意激发"技能，这个仓库的 `allowed-tools` 只读白名单写法值得直接抄——**任何第三方技能，先看它禁用了哪些工具，比看它承诺了什么功能更重要**。

### 📰 Agent 要闻

1. **Google 与 Harbor 联合发布 ATIF v2.0——给 AI agent 运行轨迹定一个通用格式**（[InfoQ 12-31](https://www.infoq.com/news/2026/12/google-harbor-atif-v20/)）：ATIF（Agent Trajectory Interchange Format，agent 轨迹交换格式，即把一次 agent 运行的提示/回复/工具调用/结果记录下来的标准）出到 2.0，Google 选择扩展它而非开源自己内部的格式。v1 把一次运行存成一个 JSON 文档；v2 改成**每发生一个事件追加一行 JSON**（append-only），崩溃时已写的事件不丢。还统一了工具调用记录（`Bash` 和 `exec_command` 都映射成 `shell_command`）、把子 agent/重试/回滚用父 ID 串成兄弟轨迹。动机很实在：作者调研了 30 个现有转换器，发现"缓存写入 token"有 5 种叫法、"工具错误"有 6 种叫法。NVIDIA 的 NeMo Relay 已表态向 ATIF v2.0 对齐；与 OpenTelemetry 的映射仍在进行。对做多 agent 评估/可观测的团队，这是"不用再为每个 harness 写一个解析器"的信号。
   ![ATIF v2.0](assets/2027-01-01/atif-header.jpg)
   *图：InfoQ《Google and Harbor Converge on ATIF v2.0》题图。出处：[InfoQ](https://www.infoq.com/news/2026/12/google-harbor-atif-v20/)*

2. **Symantec 披露 Mooncrack：针对 LiteLLM 网关和 MCP 服务器的凭据窃取活动**（[InfoQ 12-31](https://www.infoq.com/news/2026/12/mooncrack-credential-stealing/)）：攻击者在互联网蜜罐上被观测到，用单个美国 IP 对 LiteLLM（一个流行的 LLM API 代理网关）喷洒默认/猜测的 bearer token（`sk-1234`、`sk-mooncrack`、`sk-litellm-master`），并对 `/v1/chat/completions` 发起藏在 Bearer token 里的 UNION SELECT SQL 注入，目标是 LiteLLM 的凭据表、模型表、配置表。为什么危险：**AI 网关聚合了多家 provider 的 API key、还常继承云 IAM 角色，一个代理被打穿 = 整个云账号被接管 + LLMjacking（盗用你的额度跑推理）**。缓解建议：把 `/key`、`/console/api`、actuator 等管理端点从公网撤下、强制 IMDSv2、出站流量白名单。注意：目前所有遥测来自单个蜜罐，零载荷执行、零凭据外泄，是"侦察尝试"而非已证实的生产入侵。

3. **TestMu AI 推出 Embody：让 AI agent 操作真实设备和桌面**（[InfoQ 12-31](https://www.infoq.com/news/2026/12/testmu-ai-embody/)）：把 agent 从"只能调 API"推进到"能操作真机/真桌面"，用于跨端自动化测试。这是"computer-use agent（计算机使用 agent）"商业化落地的一环——本周 arXiv 也有 SkyCUA（实时计算机使用 agent，双速推理减少点击前延迟）呼应同一趋势。

4. **Brendan Gregg《性能提示词》：性能工程进入"第三个时代"**（[HN 147 分](https://news.ycombinator.com/item?id=51131787)）：BPF/火焰图之父、现就职于某 AI 前沿实验室的 Brendan Gregg 提出，性能工程经历了"性能数学（1960s-2000s）""性能工具（2000s-2020s）"，现在进入"AI 提示词/技能/agent"时代。他公开了生产环境在用的优化提示词（"抓最近一小时 CPU profile，找 10 个可优化点，先别写代码，出一个按预期加速排序、带 trade-off 列的表，用子 agent"），并说同事已建成 7×24 自动发现性能回归并提 PR 的"Performance Factory"。一句点睛："AI 分析器听起来很聪明，但需要打分（grading）"——他用数百个性能谜题实测各家 AI 分析器能解多少，"比我以为的难得多"。

5. **《技术工作者的大去技能化》引发共鸣**（[HN 202 分](https://news.ycombinator.com/item?id=51107861)）：开发者 John McBride 的愤怒长文——2026 年是"AI agent 编码普及、技术工作者大去技能化开始"的一年。他坦承自己的 Go/Rust 技能"严重萎缩"，靠 AI 建公司却"不懂大部分代码、毫无乐趣"。核心论点：Claude Code/Codex 给程序员装上了"简单模式"按钮，像宜家家具一样快速但脆弱（MDF 刨花板 vs 实木），当"熟练工匠改行全职拼宜家"，junior 人才管道会枯竭、安全事件和宕机会随"slop 叠 slop"恶化。这是 agent 编码狂欢叙事下重要的一记反方陈词。

---

## ☕ Java 工程

### 🔬 深度解析：《一个线程到底切分了什么？》——虚拟线程时代最反直觉的性能课

![文章封面](assets/2027-01-01/thread-split-cover.png)
*图：foojay.io 文章《What does one thread split?》封面。出处：[foojay.io](https://foojay.io/today/what-does-one-thread-split/)*

**🎯 30 秒版本**：架构师 Andrey Minogin 12-30 在 foojay（Java 社区媒体，OpenJDK 生态的"官方外围喉舌"）发文，用一个实验回答了一个 90% 的 Java 工程师会答错的问题：**只有一个线程，两个各需 1 秒的任务，凭什么也能 1 秒做完？** 答案是：非阻塞世界里被切分的不是"工作"，而是"等待"。文章顺带指出一个生产级大坑——虚拟线程死锁时，`jstack`（JVM 自带的线程快照工具）看到的是"一片祥和的空闲 JVM"。

**前因后果**：Java 21 正式引入虚拟线程（virtual thread，由 JVM 自己调度的超轻量线程，一个进程开几十万个都不心疼）之后，"一个任务一个虚拟线程"成了官方推荐的并发写法。但大多数教程只讲"怎么开"，不讲"性能模型变了"。这篇是少见的把新旧并发模型的概念**逐项对齐**的文章——对正在从线程池迁移到虚拟线程的团队是及时的补课。

**实验本身**（用作者开源的 TickSnick 性能分析器测量）：
- 两个纯 CPU 的 `compute()` 各 1 秒：单线程串行 2.01s；开两个线程各占一个核，1.02s。符合直觉——**切分的是工作**。
- 两个 HTTP 请求各 1 秒：**单线程** `newSingleThreadExecutor` + `sendAsync` 并发发出，1.01s 完成。报告里 Concurrent=2.0（同时两个请求在飞）、**Waiting=100%、Threads=0.0**——整整一秒里没有任何线程在干活。切分的是**等待**。
- 为什么？请求的那一秒几乎全花在等服务器回包上，而**等待不需要线程**。作者给这类"可以不占线程地等待的工作线"起名 **strand（股/链）**——你熟悉它的其他名字：协程、虚拟线程、回调。等待时它是一个"幽灵"：任务开着，但不在任何线程上。

**类比**：餐厅里"炒菜"必须占用厨师（线程）——两个菜就得两个厨师或一个厨师炒两遍；但"等外卖送达"不占用任何厨师——一个前台可以同时等 100 个外卖。非阻塞 IO 就是把尽量多的环节从"炒菜"改造成"等外卖"。

**最狠的一段是死锁**：两个线程反序拿两把 `ReentrantLock`（可重入锁）会死锁，`jstack` 直接给你标出来，`findDeadlockedThreads()` 也能返回。但把同样逻辑放到**虚拟线程**上：等锁的虚拟线程会离开它的载体线程（carrier thread）变成"幽灵 strand"，于是——死锁照样发生，**但 jstack 显示 JVM 空闲，findDeadlockedThreads() 返回空**。两个 strand 像幽灵一样互相等待，所有传统线程诊断工具全部失明（Kotlin 协程的 Mutex 死锁同样悄无声息）。这解释了本报此前多次提到的现象：虚拟线程应用的排障为什么这么难。

**概念对照表**（原文精华，直接抄进你的团队 wiki）：

| 阻塞世界 | 非阻塞世界 | 人话解读 |
|---|---|---|
| parallel（并行） | concurrent（并发） | 并行=多人同时干活；并发=多件事同时"开着"（哪怕只有一个人在干） |
| thread（线程） | strand（工作线） | 等待不占线程后，"任务的载体"从线程变成了幽灵般的 strand |
| work time（工作时间） | wait time（等待时间） | 优化对象变了：从"谁算得最久"变成"谁等得最久" |
| 最长 runnable | 最晚 callback | 排查长尾：阻塞世界找"干最久的任务"，非阻塞世界找"回得最晚的回调"——而**没有任何基于线程的 profiler 能看见它** |
| 线程池上限 | 连接池上限 | 资源瓶颈从"线程数"移到"数据库/下游连接数"——虚拟线程开 10 万个，数据库连接池 50 个照样排队 |
| 线程死锁 | 虚拟线程死锁 | 后者 jstack 看不见，诊断工具需要换代 |

**工程影响**：① CPU profiler（采样运行中的线程）在非阻塞代码上几乎失明，wall-clock profiler 也只能看到"停在 epoll_wait 的线程"而看不到"哪个请求在等"——按**操作**而不是按**线程**计时的新一代分析器（文中的 TickSnick 即此类）会成为虚拟线程时代的刚需工具；② 迁移虚拟线程的团队要把"连接池上限"纳入容量规划，别以为线程不再是瓶颈就万事大吉；③ 写虚拟线程代码时给锁加超时（`tryLock(timeout)`）比在阻塞时代更重要——因为死锁发生后你连现场都抓不到。

### 📰 Java 要闻

1. **Spring Boot 4.0 开源支持今天（12-31）正式到期**（[Spring 官方支持表](https://spring.io/projects/spring-boot#support)）：4.0 线 2025 年 11 月才发布，12-17 的 4.0.11 是最后一个开源版本，之后修复只给商业支持客户。开源选项只剩 4.1（支持到 2027-07-31）和 4.2（支持到 2027-12-31）。同日生效的还有 Spring Security 7.0 的支持窗口变化。**如果你今天还跑在 4.0 上，你现在就是"无补丁裸奔"状态**——参照系：4.0 诞生仅 13 个月，这是 Spring 史上最短的开源支持线之一（Boot 2.x 曾支持 5 年）。Kafka 用户另注意 CVE-2026-59498，修复版 4.2.1/4.1.4/4.0.10（[spring.io](https://spring.io/blog/2026/12/24/spring-kafka-4)）。

2. **BlockEdge 十二月 Java 盘点：Spring 一天修 58 个 CVE**（[12-31](https://blockedge.org/2026/12/31/december-java-updates-spring-fixes-58-cves-jitnn-brings-gpu-training-to-java)）：本月 Spring 全家桶共修复 58 个 CVE（CVE = 公开漏洞编号）。最严重的 CVE-2026-59455：Spring LDAP 内嵌的 ApacheDS 测试服务器监听所有网卡且允许匿名访问——测试组件泄漏到生产环境的经典事故。Oracle 十二月 CPU 公告中 Java SE 无专项条目（罕见的好消息）。JDK 28 EA build 29、JDK 29 EA build 3 已发布。另外 Eclipse Conatia 通过了 Jakarta Agentic AI 规范的完整 TCK（技术兼容性套件）测试，只等规范到达里程碑二即可首发——**企业 Java 的 agent 标准化又近一步**。

3. **《This Year in Spring》年度总结**（[spring.io 12-29](https://spring.io/blog/2026/12/29/this-year-in-spring-december-29th-2026)）：Josh Long 的 2026 年度收官盘点——Spring Boot 4.x、Spring AI、Framework 7 的一年。跨年长假正好当"补课清单"用。

4. **foojay《JavaFX Links of December 2026》**（[12-31](https://foojay.io/today/javafx-links-of-december-2026/)）：JavaFX（Java 官方桌面 GUI 工具包）社区月度链接集。桌面 Java 没死：本月亮点是 Gluon 的移动端进展和多个真实生产案例——在 Electron 统治的时代，JavaFX 靠"单二进制 + JVM 复用"在企业内部工具里活得不错。

5. **foojay《一个参数组合消失了，Maven 还是过了》**（[12-28](https://foojay.io/today/one-parameter-combination-disappeared/)）：参数化测试（parameterized test，同一测试逻辑跑多组输入）的隐蔽坑：某组参数在重构后悄悄不再被执行，构建依然全绿。工程教训：**测试矩阵本身也需要被测试**——断言"跑了 N 组"而不是只看"没有失败"。同站还有《Gradle 里无数据库离线生成多方言 SQL DDL》（12-28），解决"CI 里没有真数据库怎么校验建表语句"的问题。

---

## 📋 今日其余动态

| # | 板块 | 动态 | 链接 |
|---|---|---|---|
| 1 | 🌐 | **Ladybird 浏览器登陆 Windows**（HN 1251 分，12-30）：从零写的独立引擎浏览器（非 Chromium/Firefox 分支）发布 2026.53.0 alpha，原生 Windows 构建，Direct3D 渲染、GPU 视频解码、内容沙箱、自动更新——比原计划提前，只因"问的人太多"。注意：alpha 阶段"不对安全做任何承诺" | [官方公告](https://ladybird.org/posts/windows-alpha) · [HN](https://news.ycombinator.com/item?id=51120999) |
| 2 | 🧠 | **9,502 种编程语言在一个自复制循环里**（HN 86 分）：Geoffrey Huntley 的极端 quine（自产生程序，输出=自身源码的实验）项目——把 9502 种语言串成一个环，每种语言读入上一门的源码、输出下一门的源码，绕环一周回到起点 | [ghuntley.com/quine](https://ghuntley.com/quine/) · [HN](https://news.ycombinator.com/item?id=51132740) |
| 3 | 🤖 | **bytedance/deer-flow 周涨星猛**（Trending 周榜）：字节跳动开源的"长时程 SuperAgent harness"——研究、编码、分析一体的 agent 运行框架，大厂入场 harness 层的信号 | [GitHub](https://github.com/bytedance/deer-flow) |
| 4 | 🤖 | **firecrawl 日榜 +1192 星**：把任意网站转成 LLM 友好数据的爬取基础设施，"agent 的眼睛"赛道持续升温 | [GitHub](https://github.com/firecrawl/firecrawl) |
| 5 | 🤖 | **hatchet-dev/hatchet**（Trending 日榜）：Go 写的后台任务编排引擎，主打 AI agent 工作流的可靠执行（重试、队列、分布式）——agent 落生产必踩的"任务可靠性"问题有了新选项 | [GitHub](https://github.com/hatchet-dev/hatchet) |
| 6 | 🤖 | **arXiv：SkyCUA——实时计算机使用 agent**（12-30）：双速架构，"快脑"直接看截图出动作、"慢脑"在后台推理，砍掉每次点击前的思考延迟——computer-use 从"能用"走向"实时" | [arXiv:2612.48821](https://arxiv.org/abs/2612.48821) |
| 7 | 🤖 | **arXiv：EviMap——agent 自我改进要先证明"改进有效"**（12-30）：agent 改了自己的 harness 之后任务过了，但"不改也会过"？作者独立重测 OfficeQA 上 63 个"修复"：23 个案例此前所有尝试确实都失败过，但即便如此，原 harness 重跑 6 次也有 31.9% 的平均通过率——"修复"与"通过"未必是因果关系。给 agent 自进化泼的冷水，附实测证据 | [arXiv:2612.48915](https://arxiv.org/abs/2612.48915) |
| 8 | 🤖 | **arXiv：agent 要记住什么才能撤销自己的工作？**（12-30）：每一步编辑都正确 ≠ 有信息可撤销——公式和被写死的数值显示一样，直到你要回滚。给"可撤销 agent 操作"提出记忆需求的形式化分析 | [arXiv:2612.48887](https://arxiv.org/abs/2612.48887) |
| 9 | 🤖 | **arXiv：自进化 AI agent 获得并转移实验 know-how**（12-30）：科学发现不只需要知识，还需要"让仪器出结果的手感"——agent 开始积累并跨任务转移这种隐性经验 | [arXiv:2612.48797](https://arxiv.org/abs/2612.48797) |
| 10 | 🔒 | **WhatsApp 元数据收集削弱端到端加密**（HN 397 分）：Symbolic Software 分析——消息内容加密了，但"谁在何时跟谁聊、聊多久"的元数据仍在被大规模收集，而元数据往往比内容更能还原生活全貌 | [symbolic.software](https://symbolic.software/blog/2026-12-30-whatsapp/) · [HN](https://news.ycombinator.com/item?id=51129195) |
| 11 | 🔒 | **斯里兰卡"学院"批量培训 AI 仇恨内容水军**（HN 386 分，393 评论）：调查报道——数百人被组织化培训，用 AI 生成种族主义内容灌入英国社交平台；平台方"AI 生成内容洪水"的有组织化证据 | [Tamil Guardian](https://www.tamilguardian.com/content/sri-lankan-academy-continues-training-hundreds-spread-racist-ai-content-britain-despite) · [HN](https://news.ycombinator.com/item?id=51130327) |
| 12 | 💰 | **OpenAI 三个月亏的钱超过 Anthropic 史上总亏损**（HN 55 分）：247WallSt 汇总——OpenAI 仍计划上市。烧钱规模的参照系：一个季度的亏损 > 对手成立以来全部亏损 | [247wallst](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/) · [HN](https://news.ycombinator.com/item?id=51133791) |
| 13 | 🤖 | **京东将培训 10 万工程师远程操控机器人**（HN 57 分）：人类远程代驾（teleoperation）大规模产业化——机器人"具身智能"落地前的过渡工种，规模参照系：10 万人≈一个中型城市的全部白领岗位 | [Heavy Tech Asia](https://heavytechasia.com/jd-com-to-train-100-000-engineers-to-run-robots-remotely/) · [HN](https://news.ycombinator.com/item?id=51119503) |
| 14 | 🌐 | **《没人要求这个 AI 未来》**（HN 196 分，217 评论）：统计学家 Nate Silver 长文——AI 浪潮的用户端需求远小于供给端投入，产品是"推"出来的不是"拉"出来的；跨年之际对 AI 叙事的一次系统性怀疑 | [natesilver.net](https://www.natesilver.net/p/nobody-asked-for-this-ai-future) · [HN](https://news.ycombinator.com/item?id=51123733) |
| 15 | 🧠 | **《Mac 上"够用就好"的本地推理》**（HN 86 分）：苹果 Silicon 统一内存跑本地 LLM 的务实指南——不追极致吞吐，追"日常够用的隐私+零成本" | [Nightwatch](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/) · [HN](https://news.ycombinator.com/item?id=51132881) |
| 16 | 🌐 | **《RSS 是更合理节奏的现代网络》**（HN 460 分）：算法信息流的反面——RSS（订阅源协议）让你按发布时间而不是按"平台想让你看什么"获取内容；跨年之际的"数字生活复古主义" | [chrs.wales](https://chrs.wales/posts/rss-is-the-best-social-media-networkplatformprotocol,-heres-why.html) · [HN](https://news.ycombinator.com/item?id=51123718) |
| 17 | 🐙 | **anhao/ai-pose-gallery-zh 周涨 2377 星**：开源 AI 角色姿势参考工作台（中文）——给 AI 绘画提供姿势参考库，"给 AI 当美术指导"的工具链 | [GitHub](https://github.com/anhao/ai-pose-gallery-zh) |
| 18 | 🐙 | **sergebulaev/linkedin-skills 周涨 2790 星**：12 个 LinkedIn 场景的 Claude 技能（发帖、评论、私信模板）——技能生态开始渗透"打工人日常"，也是技能抢注攻击面扩大的又一例 | [GitHub](https://github.com/sergebulaev/linkedin-skills) |
| 19 | 🌐 | **Picgrep：图片界的 ripgrep**（Show HN，134 分）：命令行搜图——`cat{2} on sofa -dog`，支持 OCR 文字搜索和 CLIP 语义搜索，终端党管图库的新工具 | [GitHub](https://github.com/sunmodza/picgrep) · [HN](https://news.ycombinator.com/item?id=51129845) |
| 20 | ☕ | **Niri 26.12 发布**（HN 49 分，LWN）：Rust 写的可滚动平铺 Wayland 合成器月度更新——顺带一提，它常被拿来和 Java 生态的 jlink 定制运行时类比：都是"自己拼一个刚好够用的系统" | [LWN](https://lwn.net/Articles/1117144/) |

---

## 💡 一句话点评

跨年夜的技术圈主题词是**"看住你的数据"**：Claude 的信标证据把第三方追踪器钉在了原始缓存文件上，ChatGPT Desktop 被证实在"关闭分析"后仍上传本地代码 diff，Mooncrack 把枪口对准了企业 AI 网关——AI 客户端和 AI 基础设施两头都在漏。而 agent 生态的另一面是 Shrooms.md 式的荒诞繁荣：连"给 AI 嗑药"都能成为爆款技能，但它教科书级的只读工具白名单反而比大多数正经技能更安全——**评估第三方技能先看它禁了什么，而不是许诺了什么**。Java 这边跨年最实际的一件事：Spring Boot 4.0 的开源支持今晚到期，元旦后第一件事检查你的 `spring-boot.version`；然后花 15 分钟读那篇"线程切分等待"——虚拟线程用得越多，jstack 失明的那一天来得越快。

---

<sub>🤖 本报告由 Hermes Agent 每日凌晨自动调研生成 · [HermesReports](https://github.com/knolonzhou/HermesReports)</sub>
