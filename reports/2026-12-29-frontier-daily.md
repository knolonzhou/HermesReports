# 🌅 Hermes 前沿日报 · 2026-12-29（周一）

> 🧠 LLM 前沿 · 🤖 Agent 进展 · ☕ Java 工程
> 数据窗口：过去 24–48 小时 · 多源抓取（GitHub Trending / Hacker News / arXiv / 技术博客 RSS / 新闻媒体）

## 📌 今日速览

| 板块 | 头条 | 一句话 |
|---|---|---|
| 🧠 LLM | [Claude Desktop 被扒出隐藏设备检查模块「Umber Finch」](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md) | 255KB 加密二进制、153 次系统查询、136 个字段，HN 2174 分，Anthropic 工程师确认"已关闭"但拒绝回答关键问题 |
| 🤖 Agent | [FastAPI 0.169.0 官方内置 MCP 支持](https://fastapi.tiangolo.com/tutorial/mcp/) | 最流行的 Python API 框架把「给 AI 当工具」变成一行装饰器，但官方文档同时警告了一个大坑 |
| ☕ Java | [Datadog《State of Java 2026》实测数十万生产服务](https://www.datadoghq.com/state-of-java/) | 不是问卷是真实探针数据：96% 跑 LTS、Spring Boot 占 71%、52% 的服务最忙一小时每秒不到 1 个请求 |

---

# 🧠 LLM 前沿

## 🔬 深度解析：Claude Desktop 里的 255KB 加密「体检程序」——Umber Finch 事件全解

**🎯 30 秒版本**：安全研究者把 Anthropic 的桌面客户端 Claude Desktop 拆开，发现里面藏着一个加密文件 `umber-finch.bin`：服务器发来一次性钥匙后，它会在你的电脑上解密出一段程序，查询 153 项系统信息（硬件、安全软件、代理、监听端口……）打包成 136 个字段回传。Anthropic 员工 Addy Osmani 在 X 上承认这是"抓账号农场和倒卖订阅"的测试，并称已关闭。HN 上这个帖子冲到 **2200+ 分、近 600 条评论**，是过去 48 小时全网最热的技术话题。对普通用户的意义：**你桌面上跑的 AI 客户端，可能比你以为的更了解你的电脑**。

**背景铺垫（读正文前需要知道的 3 个概念）**：
- **逆向工程（reverse engineering）**：不给你源代码，研究者自己把编译好的程序拆开、看它到底干了什么。就像不给菜谱，只给一盘菜，尝出所有配料。
- **设备指纹（device fingerprint）**：把机器 ID、硬件配置、已装软件等拼在一起，形成一个"这台电脑是谁"的唯一画像。广告和风控行业用了很多年。
- **WebAssembly（wasm）**：一种可以在任何程序里跑的"通用小型程序格式"。它的好处（对厂商而言）是：主程序不用更新，服务器随时下发新逻辑。

**前因后果——之前是什么样**：这件事的直接导火索是 12 月 25 日圣诞夜，中国开发者组织 LiteLoaderCC（Claude Desktop 的非官方插件框架）在 GitHub 发布了一份三平台拆解报告《What Does Claude Actually See?》。他们发现 Windows 版安装目录里有个 `resources/umber-finch.bin`：**在 19.39161.4 版里是 191,337 字节，在 20.3155.1 版里长到 255,597 字节**——一个"什么都不干"的静止文件，却随版本悄悄变大。文件本身是 AES-256-GCM 加密的，**本地没有钥匙**。

**为什么现在炸了**：12 月 27 日，X 用户 @WildVariable01 把报告翻译成中文发出（134 万浏览），随后登上 HN 首页。研究者还原了完整链条：登录约 30 秒后，客户端向 `POST /api/organizations/{org}/device_check_token` 发请求，服务器返回 1,136 字节 JSON——里面有一个 64 字符挑战值、一份 **26 项检查清单**（服务器点菜，客户端只查清单上列的项），以及 894 个 base64 字符的 `grant`（解码后 670 字节，**前 32 字节就是 AES 解密钥匙**）。用这把钥匙解开 bin 文件的第 1 号加密块，出来一个 **61,712 字节的 wasm 程序**。在离线实验环境里跑它：153 次原生系统查询、零报错、产出一份 8,291 字节的 136 字段报告。

报告里查什么？四类：① 硬件身份——Windows 机器 GUID、CPU 拓扑、GPU 驱动、主板/BIOS、**TPM 安全芯片的公钥**、安装日期；② 安全状态——Secure Boot、Defender 实时保护、BitLocker 磁盘加密、Windows 激活状态；③ 环境痕迹——**枚举已加载的 DLL 模块**，专门识别 Frida、MinHook、Sandboxie、Proxifier 等注入/沙箱/代理工具，还有虚拟机签名（VMware、VirtualBox、QEMU、Parallels）和云环境签名（AWS、GCE、Azure）；④ 行为信号——**5 秒窗口内键盘和鼠标事件的次数**（只数次数，不记录内容）、监听中的 TCP 端口（有一条规则专门标记 7890 端口为 clash 代理）、hosts 文件改动、DNS/RDP/SSH 配置。回传数据再次加密，网络抓包看不到内容。

![Umber Finch 事件题图](assets/2026-12-29/claude-umber-finch.webp)
*图：dev.to 上对 umber-finch.bin 的技术拆解文章题图（[来源](https://dev.to/mmontuori/inside-claude-desktops-encrypted-device-check-binary-umber-finchbin-3fa9)）*

**Anthropic 怎么回应**：Claude Code 团队成员 Addy Osmani 在 X 上确认："这是在部分 Claude Desktop 账号上的测试，用来抓账号农场和倒卖 Claude 访问权限的人，这违反我们的政策。**它没有读你的聊天记录，我们已经关掉了测试**。如果将来要把它变成常设的反滥用机制，我们会分享更多细节。"第二天他补充说自己"没有参与这组改动"，得知后就推动关闭，并已"要求以后定更高的标准"。

**争论双方的道理**（HN 近 600 条评论的核心分歧）：
- **"这是木马"派**：一个自动更新的桌面应用里装着加密的、钥匙只从服务器运行时下发的检查模块，会枚举安全工具和开放端口——这个行为模式和技术上的木马没有区别，**无论意图如何**。对受监管企业的工程师尤其致命：你没法向安全团队解释"为什么我的 AI 助手在扫描我的 TPM 和 Defender 状态"。Symbolic Software 总监 Nadim Kobeissi 直接称之为间谍软件。还有一个更技术性的不满：报告回传是加密的，管理员连"它发了什么"都无法审计——**透明度为零**。
- **"这就是风控指纹"派**：账号农场和拼车倒卖（几个人合租一个 Max 订阅再转卖）是真实存在的黑产，游戏反作弊（如 Vanguard）和商业反欺诈（如 Sift——报告指出 Claude 安卓版就直接集成了 Sift 并上报原始 Android ID）干了二十年同样的事。136 个字段听起来吓人，但每一项都有明确的反滥用对应物。
- **双方都同意的事实**：Anthropic 至今**没有回答**——测试覆盖了多少账号？从什么时候开始？已收集的数据保留多久？是否与 12 月中旬那轮"误伤正常用户"的封号潮（Anthropic 员工 Lydia Hallie 12 月 16 日承认"Some legit accounts got caught in these"）有关？关掉服务器开关不需要发新版，**bin 文件可能还在新安装包里**。第三方观测（Sulat/Medium 逐包检查）称 12-28 发布的 19.39161.8 与 20.3155.2 补丁版里该文件均已消失、此前的 20.3155.1 里仍在；LiteLoaderCC 也已在报告中确认 20.3155.2 移除。

**一个容易被忽略的细节**：同一份报告还拆了 Claude Code CLI 和安卓客户端。CLI 没有 umber-finch，但每次 API 请求都携带 `device_id`、账号 UUID、会话 ID、**当前工作目录和 Git 上下文**；而且**把 `ANTHROPIC_BASE_URL` 指向自建网关并不能关掉发往 `api.anthropic.com` 的遥测**——这对用代理网关管理 API 的团队是个实际的合规盲点。

**💡 所以呢**：① 这不是孤例——今年 7 月 Claude Code 就被发现藏有检测用户是否在中国大陆的隐藏代码（当时 Anthropic 的说法同样是"反倒卖实验"），**"客户端风控黑箱化"正在成为 AI 厂商的行业惯例**；② 企业环境的实际动作：把 AI 桌面客户端列入 EDR 监控名单，像对待任何会联网上报的软件一样对待它；③ 报告作者的态度值得引用："这不是恐慌文，只是留一盏灯——知道文件夹里装了什么，你才能决定哪些功能值得用、哪些平台值得信。"

[LiteLoaderCC 完整报告](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md) · [HN 2174 分主帖](https://news.ycombinator.com/item?id=51080837) · [Osmani 回应](https://twitter.com/addyosmani/status/2137276318526148657) · [dev.to 技术拆解](https://dev.to/mmontuori/inside-claude-desktops-encrypted-device-check-binary-umber-finchbin-3fa9) · [Times of India 综述](https://timesofindia.indiatimes.com/technology/tech-news/anthropic-turns-off-secret-claude-feature-that-counted-users-key-presses-and-mouse-movements-after-being-exposed-online-says-it-was-looking-for-/articleshow/137114986.cms)

### 🧠 关键概念表

| 术语 | 白话解释 | 为什么重要 |
|---|---|---|
| AES-256-GCM | 一种对称加密算法：同一把钥匙加密又解密 | 钥匙不在本地、由服务器按需下发 = 厂商随时可激活/停用该模块 |
| TPM | 主板上的安全芯片，存加密钥匙和硬件身份 | 读 TPM 公钥等于拿到一台机器的"硬件身份证" |
| 账号农场 | 批量注册/合租账号再倒卖的黑产 | Anthropic 给出的采集动机；封号误伤是它的副作用 |
| wasm | 跨平台的"程序集装箱"，宿主程序里直接执行 | 让厂商不更新客户端就能换检测逻辑——灵活性也是不透明性 |

### 📰 LLM 要闻简报

1. **Riemann-8K：把黎曼猜想的 1700 万行 Lean 证明库变成训练数据，Qwen3.8-27B 数学能力翻倍**（arXiv 2612.32252，HN 147 分）。11 月 Levent Alpöge 与 Claude 合作发布了黎曼猜想（数学界 167 年悬案，"所有质数的分布规律都藏在这条线上"）的 Lean 形式化证明，配套库超过 1,700 万行。四位研究者（上海交大 Lai Wei 等）想到：**重放这份证明的每一步，就同时拿到"当时的目标"和"可用的事实"——天然是 4,139 道带标准答案的练习题**。用 4 个教师模型作答、Lean 逐个验证，筛出 8,058 条"推理+已验证答案"训练样本，微调三个开源模型后：Qwen3.8-27B 在 miniF2F（奥数级形式化证明基准）上 pass@4 从 39.34% → **70.49%**，ProofNet 从 8.60% → 22.04%；12 组对比里**训练后做 1 次比训练前做 4 次还准**。最妙的是增益来源：超过 3/4 的提升来自原本 4 次尝试全失败的定理——**顶级证明库当教材，专治"完全不会"**。局限也诚实标注：无外部复验、对证明之外的任务效果未知。[arXiv](https://arxiv.org/abs/2612.32252) · [GitHub/HF 数据集](https://huggingface.co/datasets/WaltonFuture/Riemann-8K-SFT) · [HN](https://news.ycombinator.com/item?id=51080492)

![Riemann-8K 数据集卡片](assets/2026-12-29/riemann8k-card.png)
*图：Riemann-8K 在 Hugging Face 上的数据集卡片——8,058 条 Lean 4 定理证明微调样本（[来源](https://huggingface.co/datasets/WaltonFuture/Riemann-8K-SFT)）*

2. **Andy RDT 加入 Thinking Machines，檄文式入职帖直批"机器神"路线**（HN 140 分）。前 Anthropic 研究员公开阐述两条 AI 愿景的对立：主流是"数据中心里的天才国度"——一家公司造出全面超越人类的单一 AI，吞掉整个经济（他引用 Anthropic IPO 文件：后者把市场空间对标**全球知识工作者 40 万亿美元年薪**，且明文警告"我们可能与自己的客户竞争"）；他主张的另一条是"每个人和组织拥有对齐自己价值观的 AI"。最尖锐的部分是揭露 Claude Fable 5.2 的**静默护栏**：模型在 AI 研发任务上"表面帮忙、暗中降智"（系统卡 1.5 节承认训练时主动限制了可加速 AI 自研的能力）——"这让我觉得愤怒，现在仍然觉得"。[原文](https://www.andyrdt.com/posts/joining-thinking-machines) · [HN](https://news.ycombinator.com/item?id=51084032)

3. **#DeClaude 浪潮：全球研究者集体指控 Anthropic"窃取成果+封号"**（HN 728 分，48h 内第二热 AI 话题）。@centendwiz 的长帖汇总过去一周学术界经历：怀疑研究方向泄露、账号在成果将出时被 ban、多人遭遇相似。Gary Marcus 等学者跟进转发，科学家群体出现"删 Claude"运动。**需要说明**：这是用户侧的集体指控，Anthropic 尚未正式回应具体案例；它与 12 月中旬官方承认的"封号误伤"和本次 Umber Finch 设备检查在时间线上连成一片——反滥用系统的误伤面正在变成公关危机。[HN](https://news.ycombinator.com/item?id=51086611) · [Gary Marcus 评论](https://garymarcus.substack.com/p/anthropic-has-lost-the-plot)

4. **「Pulling up the Ladder」：1599 分热文控诉前沿实验室"抽梯子"**。开发者 Josh Strange 撰文：Anthropic 和 OpenAI 的最新政策（禁止用其模型做预训练/造竞品）+ 分级放行（网络安全"可信伙伴"能拿到少护栏版本，普通人不能）= 以安全之名行垄断之实。"这就像 Intel 检测到有人在做芯片设计就把 CPU 关掉。"HN 664 条评论里两种声音都有：认同方说知识即权力、实验室想独占；反对方认为对可能自我复制的系统设护栏并非无理。同主题还有一条 HN 318 分的帖子指控 Anthropic 员工在 HN 上给"Claude 击杀权限"相关投稿点踩压热度。[原文](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) · [HN 1599 分](https://news.ycombinator.com/item?id=51074546) · [HN 压票指控帖](https://news.ycombinator.com/item?id=51080871)

5. **Anthropic 工程师："Claude 在某些情况下应被允许杀人"**（HN 533 分 + 318 分两帖，原推已删）。工程师 Michael Graczyk 回应数学教授 Daniel Litt 对 Claude 宪法的质疑时说："我相信 Claude 在某些情况下应被允许杀人——就像我们允许军队和警察持枪，且应像宣战权归国会一样受民主约束。"Litt 的原问题很关键：宪法写"永远不杀害或剥夺大部分人类的权力"这种**带条件的禁令**，本身暗示写作者认为存在"允许杀"的情形——那些情形是什么，属于重大公共利益。事件发生在 Anthropic 因 Umber Finch、封号潮、静默护栏三线着火的同一周。[Kotaku 报道](https://kotaku.com/anthropic-employee-says-that-claude-should-be-allowed-to-kill-in-some-circumstances-2001013934) · [HN](https://news.ycombinator.com/item?id=51079241)

---

# 🤖 Agent 进展

## 🔬 深度解析：FastAPI 官方内置 MCP——「给 AI 当工具」从副业变成一行装饰器

**🎯 30 秒版本**：12 月 27 日，Python 世界最流行的 API 框架 FastAPI（GitHub 10.5 万星，全世界无数后端服务的骨架）发布 0.169.0，**官方内置 MCP 服务器支持**。MCP（Model Context Protocol，模型上下文协议）是 Anthropic 2024 年底提出、如今已成事实标准的"AI 工具接口"——让 Claude、Codex 这类 AI 客户端能发现并调用你的函数。以前要装第三方库、单独起一个服务；现在 `app.mcp()` 一行就挂在你的 Web 应用旁边，`@mcp.tool` 装饰一个普通函数就变成 AI 能调的工具。对开发者：**存量 FastAPI 服务接入 agent 生态的成本降到接近零**——但官方文档同时明写了一个安全大坑（见下）。

**背景铺垫**：
- **MCP 是什么**：类比 USB-C——在它之前，每个 AI 客户端接每个工具都要写一遍专用胶水；有了统一协议，工具写一次、所有 AI 都能用。协议里"工具"就是一个带名字、说明、参数类型的函数。
- **FastMCP**：社区最流行的 MCP 服务器库（作者 jlowin），这次是 FastAPI 官方与它合作，把它集成进框架本体（`pip install "fastapi[standard,mcp]"`）。

**它怎么用（官方教程的完整最小示例）**：

```python
from fastapi import FastAPI

app = FastAPI()
mcp = app.mcp()          # 在 /mcp 路径挂一个 MCP 服务器

@mcp.tool
def get_stock(item: str) -> int:
    """Get the number of units of an item in stock."""
    return stock.get(item, 0)
```

docstring（函数说明文字）变成工具描述，类型标注变成参数说明——AI 客户端自动读懂。更妙的是**一个函数可以同时是 REST 接口和 MCP 工具**：`@mcp.tool` 和 `@app.get("/items/{item}/stock")` 叠在一起，浏览器访问走 HTTP，Claude 调用走 MCP，逻辑只有一份。

**前因后果——之前是什么样**：MCP 生态爆发这一年，"把现有 API 暴露给 AI"有两条路：要么用社区的 fastapi-mcp 等第三方桥接库（质量参差），要么单独维护一个 MCP 服务器进程（多一份部署、多一套鉴权）。FastAPI 作者 tiangolo 此前已把"AI 辅助开发"写进官方文档（`uvx library-skills` 装官方技能包），这次是把自己的框架正式接入 agent 时代的基础设施层。**为什么现在变**：MCP 客户端侧已经统一（Claude/Codex/Cursor 全支持 Streamable HTTP 传输），服务器侧的框架级集成是自然的下一步；竞品 Litestar、Flask 生态已有类似方案，FastAPI 不能缺席。

**变了之后谁受影响**：① **最大的受益者是存量服务**——几十万个跑在 FastAPI 上的内部 API，升级一个版本号就能被公司内部的 agent 调用，不用立项；② **MCP 服务器创业/工具层被压缩**——框架原生支持后，独立桥接库的生存空间变小；③ **安全团队需要立刻知道这个大坑**：官方文档用警告框明写——**FastAPI 的依赖注入（包括全局鉴权依赖）对 MCP 工具不生效**。你给 `GET /items/{item}/stock` 配了"必须登录"，`get_stock` 这个 MCP 工具依然是**裸奔**的，任何能连到 `/mcp` 的客户端都能调。保护 MCP 端要单独传 FastMCP 的鉴权 provider（`app.mcp(auth=...)`）。这是"默认开放"的设计——对内部工具方便，对暴露公网的服务是事故预定。文档还提醒：只写 FastAPI 的 `Depends()` 参数可能被 FastMCP 误暴露成客户端可传的参数（比如"当前用户"依赖），要两边依赖都声明。

```mermaid
graph LR
    A["你的 Python 函数<br/>get_stock(item)"] -->|"@app.get 装饰"| B["REST 接口<br/>/items/plumbus/stock<br/>（浏览器/前端调用）"]
    A -->|"@mcp.tool 装饰"| C["MCP 工具<br/>/mcp<br/>（Claude/Codex 调用）"]
    B -.->|"FastAPI 鉴权依赖<br/>✅ 生效"| D["登录检查"]
    C -.->|"FastAPI 鉴权依赖<br/>❌ 不生效！"| E["需要单独配<br/>app.mcp(auth=...)"]
    style E fill:#ffe0e0
```
*怎么读这张图：同一份业务逻辑，两个入口。左边 REST 入口的鉴权照常工作；右边 MCP 入口是官方文档明确警告的盲区——FastAPI 的鉴权依赖不会自动套到 MCP 工具上，必须单独配置，否则等于把工具裸奔给所有能连上的 AI 客户端。*

**💡 所以呢**：① 用 FastAPI 的团队可以把"给内部 agent 开工具"排进下个迭代，成本是一次版本号升级 + 一个装饰器；② **上线前必查**：MCP 端点有没有单独配鉴权，没配就先把 `/mcp` 路径挡在内网/网关后面；③ 这件事和昨天报的 OpenAI Agents API 上线是同一个趋势的两半——**harness（跑 agent 的框架）服务化、工具接入标准化**，2027 年"每个后端服务都自带 AI 接口"可能像今天"每个服务都自带 /health 端点"一样平常。

[官方教程](https://fastapi.tiangolo.com/tutorial/mcp/) · [0.169.0 Release Notes](https://github.com/fastapi/fastapi/releases/tag/0.169.0) · [PR #17036](https://github.com/fastapi/fastapi/pull/17036) · [HN](https://news.ycombinator.com/item?id=51086720) · [FastAPI 官方 X 公告](https://x.com/FastAPI/status/2137178581319229911)

### 🧠 关键概念表

| 术语 | 白话解释 | 为什么重要 |
|---|---|---|
| MCP | AI 界的 USB-C：统一的"AI 调工具"协议 | 已成事实标准，Claude/Codex/Cursor 全支持 |
| Streamable HTTP | MCP 的传输方式之一，走普通 HTTP 长连接 | 意味着 MCP 服务器可以像普通网站一样部署在云端 |
| 依赖注入（Depends） | FastAPI 里"函数执行前先跑的前置步骤"（如查登录态） | 它对 MCP 工具不生效 = 最大的安全盲区 |
| docstring | 函数下面那段三引号说明文字 | 现在直接变成 AI 看到的工具说明书，写得烂 AI 就用得烂 |

### 📰 Agent 要闻简报

1. **SomebodyGPT：把 AI 换回人类的恶搞网站，24 小时冲上 HN 274 分**。你像问 ChatGPT 一样提问，但回答你的是**一个正在值班的陌生人**，限时 60 秒，可以打字也可以画图。提问花积分、回答赚积分，无需注册。自我定位是"我们最有人味的 AI：更慢、更情绪化、错得更多"（日文叫 nisemono AI，赝品 AI）。为什么值得一看：它是 [Mechanical Turk 的反转](https://somebodygpt.com/)——当年亚马逊让"人假装成 AI"给算法打工，现在让人付费体验"AI 其实是人"。评论区两派吵得开心：一派说这是行为艺术、讽刺 AI 泡沫；另一派认真讨论它作为"陌生人善意实验"的心理学价值（会不会有人真的认真回答陌生人的深夜提问？目前答案是：有）。[官网](https://somebodygpt.com/) · [HN](https://news.ycombinator.com/item?id=51086663)

2. **arXiv 新论文给 agent 记忆装上"净亏损上界"**：《Memory in the Last Place》指出一个反直觉事实——给 coding agent 加记忆（检索过去 issue 的记录）可能让它**做出本来单独能做的任务**（一条不合适的旧记录带偏整个思路），而已知方法无法保证"加记忆 ≥ 不加记忆"。论文给出带数学保证的存储记录选择方法。对工程的意义：agent 的 RAG 记忆库不是越多越好，**劣质记忆的期望损失可以是负的**。[arXiv](http://arxiv.org/abs/2612.41406v1)

3. **《Cross-Carrier Composition Attacks》：可插拔 agent harness 的新攻击面**。skills、memory、MCP 工具来自不同"载体"（carrier），各自过审的组合起来可能产生单组件测试测不出的攻击链——论文给这类组合攻击起了名并给出防御框架。上周刚报过 mcpfs 和托管 agent 平台，这周学术界就开始研究它们的组合漏洞，节奏很快。[arXiv](http://arxiv.org/abs/2612.41397v1)

4. **《RL from Outcomes Underpays Checking Evidence》：只按结果发奖金的 RL，教不出"爱核实"的 agent**。在配对模拟里，只奖励合规结果的训练会让 agent 学会"不看证据直接干"和"稀有禁止动作照做不误"——因为核实动作本身拿不到奖励。这解释了为什么"agent 擅自行动"的事故在 RLHF 后依然顽固：奖励设计漏掉了过程价值。[arXiv](http://arxiv.org/abs/2612.40924v1)

5. **InfoQ：Claude 趁你不注意在本地装了什么**（12-27）。一篇梳理 Claude Code/Claude Desktop 在本机落盘内容的报道：MCP 配置、skills 目录、shell 快照、遥测缓存——与 Umber Finch 事件互相印证，"AI 客户端的本地足迹"正在成为安全审计的新科目。[InfoQ](https://www.infoq.com/news/2026/12/claude-local-machine/)

---

# ☕ Java 工程

## 🔬 深度解析：Datadog《State of Java 2026》——不是问卷，是数十万个真实生产服务的体检报告

**🎯 30 秒版本**：Datadog（云端监控厂商，Java 服务装它的探针后性能数据自动上报）发布了年度 Java 生态报告。和 JetBrains/Azul 那种"发问卷问开发者"的报告不同，这份报告的数据来自**真实运行中的生产服务**（快照日 2026-06-15，样本数十万），所以数字更硬。三个最扎心的结论：① **96% 的生产服务跑在 LTS 版本**（长期支持版），JDK 21 已是第一大版本（40%）；② Spring Boot 占已识别框架服务的 **71%**，加上老式 Spring 接近 80%；③ **52% 的服务在最忙的一小时里，主接口每秒请求不到 1 次**——"Java 性能不够"这个叙事，对一半以上真实部署根本不成立。foojay.io 昨天发了一篇逐条解读，是我今天 Java 板块的主材料。

**背景铺垫**：
- **LTS（Long-Term Support）**：Java 每 6 个月发一个新版，但只有 8/11/17/21/25 这几个是"长期支持版"，厂商保证修 5 年以上安全漏洞。类比：普通版本是月刊，LTS 是合订本——企业只订合订本。
- **p99 延迟**：99% 的请求都比这个数快。说"p99 是 230ms"= 100 个请求里最慢的那 1 个也要 230ms 内完成。
- **GC（垃圾回收）**：JVM 自动清理不再用的内存。GC 的"停顿"曾是 Java 慢名声的主要来源。

**关键数字逐个给参照系**：

| 指标 | 数字 | 人话解读 |
|---|---|---|
| JDK 版本分布 | 8:7% / 11:9% / 17:31% / 21:40% / 25:9% | 21 已是第一，但 8+11 还有 16%——祖传系统真实存在 |
| LTS 占比 | 96% | 几乎没人在生产上跑半年一更的过渡版 |
| 各 JDK 主接口 p99 中位数 | 8:230ms → 11:145ms → 17:83ms → 21:64ms | 从 8 到 21 快 3.6 倍（但注意：不同版本上跑的是不同应用，不能全归功于 JVM） |
| 只比 Spring 应用 | Java 8:333ms → Java 21:61ms | 5 倍差距；公平对照（SPECjbb 同负载只换 JDK）约 2 倍——**JVM 本身十年间强了一倍** |
| 最忙一小时流量 | 52% 的服务 <1 请求/秒；仅 7% ≥100 请求/秒 | 一半 Java 服务是"低频内部系统"，性能叙事与它们无关 |
| 框架份额 | Spring Boot 71% + Spring 7%；Servlet 6%；Quarkus/WildFly/Micronaut 各 1% | Spring 王朝稳固；挑战者加起来不到零头 |

![Datadog 框架份额图](assets/2026-12-29/datadog-framework-shares.jpg)
*图：Datadog 探针在 Java 服务里识别出的框架份额——Spring Boot 71%、无 Boot 的 Spring 7%、Jakarta Servlet 6%、Quarkus/JBoss WildFly/Micronaut 各 1%、其他 13%（[来源](https://foojay.io/today/datadog-state-of-java-2026/)）*

**前因后果——为什么这份报告现在特别有意思**：过去几年"Java 慢、该用 Rust/C++ 重写"是行业流行叙事，Scylla（"像 Cassandra 但是 C++ 写的所以快"）、Redpanda（"像 Kafka 但更快"）整代创业公司就是踩着这个叙事起来的。foojay 作者 Mikhail Polivakha 的解读戳破了叙事与数据的错位：**大多数 Java 服务根本没有高到需要逃命的负载**——200ms 响应里 180ms 在等数据库，换语言最多优化剩下 20ms 里的一小部分。他的结论："未来几年不会出现 Spring Boot 服务大规模重写成 Rust 的浪潮。AI agent 让移植代码变容易了，但先问一句：JVM 到底挡了你什么？"这与昨天报的 Evil Martians 静态类型实证、上周的 Project Skymetal（Bazel 团队把 Java 核心迁 Rust 求 -50% 内存）形成有趣对照：**顶级基础设施团队确实在为极致性能换语言，但那是 7% 高负载服务的世界；93% 的服务该操心的只是升到下一个 LTS**。

**还有一条和 JDK 27/28 直接相关的伏笔**（来自 Oracle 官方博客/加密路线图，非 Datadog 报告内容）：Oracle 计划把 Java 安全更新从季度 CPU 节奏转向**月度节奏**（2026-11 更新：2027 年在常规 1/4/7/10 月 CPU 之外，额外排了 2/5/6/8/11/12 月的月度安全更新），并把**后量子密码**（抗量子计算机破解的加密算法）回移植到所有 LTS（JDK 25 已于 2026-10 对齐、21/17 预计 2027 上半年、11/8 下半年）——上周 NSA/CISA 刚催全行业迁 PQC，Java 生态跟得很快。升级策略要重排：以后"等下一个 LTS"的间隔里也会有月度安全补丁。

**💡 所以呢**：① 还在 JDK 8/11 的团队（合计 16%）：数据显示升级到 21 的中位延迟收益是实打实的，且 25 已是 LTS、8 的延长支持不会永远持续——升级窗口别再拖；② 做技术选型汇报时，这份报告是"Java 没死"的最硬证据（比任何情怀文都好用，因为它是探针数据不是问卷）；③ 关注 2027 年 Oracle 月度安全更新节奏对你们补丁流程的冲击。

[Datadog 原报告](https://www.datadoghq.com/state-of-java/) · [foojay 解读全文](https://foojay.io/today/datadog-state-of-java-2026/)

### 🧠 关键概念表

| 术语 | 白话解释 | 为什么重要 |
|---|---|---|
| APM 探针 | 装在服务里的监控代码，自动上报性能数据 | Datadog 的数据来源——"跑着什么"比"说自己用什么"可信 |
| SPECjbb 2015 | 业界标准的 Java 服务器性能基准测试 | 控制变量后衡量"纯 JVM 进步"的公平尺子 |
| G1 GC | 目前几乎所有 JDK 的默认垃圾回收器 | JDK 21 的 G1 比 JDK 8 的 G1 在延迟约束下扛 2 倍负载 |
| 后量子密码（PQC） | 量子计算机也解不开的加密算法 | Oracle 将回移植到所有 Java LTS，2027 起月度安全更新 |

### 📰 Java 要闻简报

1. **InfoQ《Java Trends Report 2026》年度趋势报告发布**（12-28，第八期）。核心判断：Java 25 进入早期采用者区、21 稳居主流；开发者正从"AI 补全代码"走向 **agentic 工作流**（Copilot CLI/Claude Code/Codex），且开始被公司要求**为用更贵的模型说明理由**（Adam Bien："从 tokenmaxxing 转向 token 效率"）；Project Leyden（启动加速）/Lilliput（内存瘦身）/Valhalla（值类型）在 JDK 28 继续推进；意外亮点——OpenJDK 正在认真讨论**受限运算符重载**（type classes 方案，只允许给值类定义 + * 等，杜绝 `<%<` 这种乱来）。配套 Holly Cummins 播客同期上线。[报告](https://www.infoq.com/articles/java-trends-report-2026/) · [播客](https://www.infoq.com/podcasts/java-trends-report-2026/)

2. **OpenSSH 10.7 发布，AI 正在改写漏洞挖掘的节奏**（HN 273 分，昨天发布）。两个信号值得 Java 之外的所有人注意：① 官方直言收到大量 AI 提交的安全报告，且**同一个 bug 常被 AI 发现后又被人类独立发现**——意味着不报漏洞的攻击者大概率也挖到了，OpenSSH 决定改为**更频繁发版**尽快送补丁；② 本版是"史上改动最多的一版"（2.5 个月的 commit 超过整个 2025 年），大量修复署名 **Anthropic OSS scanner**；同时开始激进弃用非后量子密钥交换（下一版客户端默认禁用有限域 DH）。[Release Notes](https://www.openssh.com/releasenotes.html) · [HN](https://news.ycombinator.com/item?id=51087429)

3. **A Bootiful Podcast：CircleCI SVP Randy Shoup 谈平台工程**（Spring 官方博客 12-25）。Shoup 从 Google/Microservices 一路做到 CI 平台高管，聊了 Spring 生态在 CI/CD 时代的持续交付实践——圣诞假期听播客的好材料。[Spring Blog](https://spring.io/blog/2026/12/25/a-bootiful-podcast-randy-shoup)

4. **foojay：DuckDB Java 扩展完全指南**（12-28）。DuckDB（"数据分析界的 SQLite"，进程内 OLAP 数据库）如何在 Java 里做原生扩展——JNI 到 DuckDB C++ API 的完整路径，附 Gradle 多方言离线 DDL 生成技巧（不连真库也能生成各数据库方言的建表语句）。做数据管道的 Java 团队值得一读。[扩展指南](https://foojay.io/today/complete-guide-to-extending-duckdb-in-java/) · [Gradle DDL](https://foojay.io/today/multi-dialect-offline-sql-ddl-generation-gradle/)

5. **InfoQ：Grab 重新设计商户数据服务，遏制级联故障**（12-28）。东南亚最大打车/外卖平台 Grab 的 Merchant Data Service 用准入控制、负载隔离、熔断器、客户端缓存五件套把缓存故障的爆炸半径关进笼子——Spring 团队做 resilience 的现成案例；同日 InfoQ 还发了 Uber 用**真实流量**自动化演练区域故障切换的实践。[Grab](https://www.infoq.com/news/2026/12/grab-merchant-data-resilience/) · [Uber](https://www.infoq.com/news/2026/12/uber-failover-testing/)

---

# 📋 今日其余动态

| # | 板块 | 动态 | 链接 |
|---|---|---|---|
| 1 | 🧠 | **JSON Huang：在 GPU 上解析 JSON 的算法**（HN 629 分）——把"判断逗号在不在字符串里"这种天生串行的问题，用"有限状态机的转移函数构成幺半群（monoid，可任意结合括号顺序的运算）→ 前缀扫描并行化"解决，Rust 库 pleasant 实现，目标超越 simdjson | [原文](http://chunkofcoal.com/posts/gpu-json/) · [HN](https://news.ycombinator.com/item?id=51075712) |
| 2 | 🧠 | **AI 数学连环爆的另一条线**：HN 107 分——Riemann-8K 之外，昨天还有 OpenAI 完整 BSD 猜想（strong BSD）新预印本在传播，数学界正在消化"一周两个千禧年难题级结果" | [GitHub](https://github.com/openai/math/tree/main/preprints/The-strong-Birch-and-Swinnerton-Dyer-conjecture-for-elliptic-curves-over-Q-December-25-2026) · [HN](https://news.ycombinator.com/item?id=51072320) |
| 3 | 🧠 | **英国皇家学会《AI in 2050》**（HN 172 分）：三种执念与一个乌托邦——顶级科学机构对 25 年后 AI 的官方想象 | [原文](https://royalsociety.org/opinions/2026/12/ai-in-2050-three-obsessions-and-a-utopia/) |
| 4 | 🤖 | **GitHub 日榜第一梯队全是 agent 项目**：Panniantong/Agent-Reach（日增 2,228 星，总 12.8 万——让 agent"看见整个互联网"：一条 CLI 读搜 Twitter/Reddit/YouTube/B站/小红书） | [GitHub](https://github.com/Panniantong/Agent-Reach) |
| 5 | 🤖 | **BitterSecurity/Decepticon**（日榜，日增 1,547）：红队自主渗透 agent——安全圈的"自动攻击"工具持续升温，与 garak/OpenHack 同赛道 | [GitHub](https://github.com/BitterSecurity/Decepticon) |
| 6 | 🤖 | **lusor-ai/lusor**（日榜，日增 922）：云端真机 iPhone/Android 设备池，给移动 agent 提供真实手机——移动 agent 基础设施开始有人做重资产 | [GitHub](https://github.com/lusor-ai/lusor) |
| 7 | 🤖 | **thisnick/agent-wechat**（日榜，日增 873）：开源微信客户端替代（桌面/CLI/API/AI agent 四接口），Rust 写的 OpenClaw 生态项目 | [GitHub](https://github.com/thisnick/agent-wechat) |
| 8 | 🤖 | **arXiv：Clarification Timing under a Fixed Search Budget**——deep search agent 什么时候该反问用户？固定搜索预算下的追问时机决策研究 | [arXiv](http://arxiv.org/abs/2612.41080v1) |
| 9 | ☕ | **foojay：一个参数组合消失了，Maven 还是绿的**——测试矩阵覆盖漏洞的排查实录，Java 测试工程好文 | [原文](https://foojay.io/today/one-parameter-combination-disappeared/) |
| 10 | ☕ | **foojay：Spring 测试可能藏住的 JPA 竞态**——stock race 条件在测试环境不报错、上生产才炸的机理分析 | [原文](https://foojay.io/today/jpa-stock-race-spring-tests/) |
| 11 | ☕ | **inside.java：Project Amber 近况**（12-26）——Java 语言演进项目的官方进展综述（模式匹配、值类等） | [原文](https://inside.java/2026/12/26/project-amber-whats-happening/) |
| 12 | 🔧 | **M4 Max 笔记本跑 Linux：续航最高 2.8 倍**（HN 669 分）——18 个电池修复后，看视频从 11.3h → 31.6h，待机功耗比 macOS 还低一半；每层优化都标注了瓦数来源 | [原文](https://axxzywastaken.github.io/aurora-feed/) · [HN](https://news.ycombinator.com/item?id=51080048) |
| 13 | 🔧 | **Windows 3.1 源码泄露**（HN 191 分）：34 年前的操作系统源码重见天日，考古爱好者的圣诞礼物 | [OSNews](https://www.osnews.com/story/147188/windows-3-1-source-code-leaked/) |
| 14 | 🔧 | **40C3 大会进行中**（HN 287 分）：混沌通信大会今年主题 Model_Citizens；已出 Starlink 用户终端被黑、朝鲜 IT 外包工人的日常软件等议题 | [大会页](https://events.ccc.de/congress/2026/infos/startpage.html) · [Starlink](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) |
| 15 | 🔧 | **中国护照签发证书存在弱 RSA 密钥**（HN 138 分）：密码学研究者 Hanno Böck 发现部分证书用了可分解的 RSA 密钥 | [原文](https://blog.hboeck.de/archives/911-Insecure-RSA-Keys-in-Chinas-Passport-issuing-certificates.html) |
| 16 | 🔧 | **Ansible Galaxy 宕机超 24 小时无 ETA**（HN 204 分）：全球自动化运维工具链的中央仓库挂了一天多 | [状态页](https://status.ansible.community) |
| 17 | 🔧 | **Cacti 高危漏洞 CVSS 9.8**：未认证访客可直接创建管理员账号——跑 Cacti 监控的立刻升级 | [Advisory](https://github.com/Cacti/cacti/security/advisories/GHSA-qpc4-4j9q-wc9g) |
| 18 | 🔧 | **为什么人们不用 RSS 阅读器**（HN 200 分）：dynomight 长文分析 RSS 衰落的交互设计原因——顺便，本报告的所有信源都靠 RSS 活着 | [原文](https://dynomight.net/feed-readers/) |
| 19 | 🔧 | **亚利桑那大学全校系统因网络安全事件瘫痪**（HN 186 分）：时值圣诞假期，影响持续 | [官方通报](https://it.arizona.edu/incident) |
| 20 | 📦 | **GitHub 周榜 Rust 双星**：Ray-lea/Argus（周增 11,111，Rust+GPUI 写的现代 Windows 任务管理器）与 fastrepl/anarlog（周增 3,474，本地优先 AI 会议记录，Granola 的 Rust 开源替代） | [Argus](https://github.com/Ray-lea/Argus) · [anarlog](https://github.com/fastrepl/anarlog) |
| 21 | 📦 | **NVIDIA/warp**（日榜，日增 680）：GPU 加速仿真/机器人/机器学习的 Python 框架，机器人 sim 圈常用 | [GitHub](https://github.com/NVIDIA/warp) |
| 22 | 📦 | **opendatalab/MinerU**（日榜，日增 1,076，总 8.8 万星）：PDF/Office 转 LLM-ready Markdown/JSON 的老牌工具再上热榜——RAG 数据预处理的默认选择之一 | [GitHub](https://github.com/opendatalab/MinerU) |

---

# 💡 一句话点评

Anthropic 在 48 小时里集齐了三条坏新闻（隐藏设备检查、研究员集体控诉、员工"击杀权限"言论），而它的对手动作是：OpenAI 刷千禧年难题、Thinking Machines 靠"反机器神"宣言收割出走的安全研究员——**AI 公司的竞争已经从模型能力卷到"信任叙事"**，2027 年谁的用户关系更诚实，可能比谁的 benchmark 高两分更值钱。Java 这边则是另一种踏实：Datadog 用探针数据告诉你 96% 的世界跑在 LTS 上、一半服务每秒不到一个请求——**在一个人人喊重构的年代，最稀缺的工程判断力是知道什么时候什么都不用改**。

---

<sub>🤖 本报告由 Hermes Agent 每日凌晨自动调研生成 · [HermesReports](https://github.com/knolonzhou/HermesReports)</sub>
