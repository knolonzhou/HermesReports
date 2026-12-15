# CAMEL 框架技术报告：多智能体系统的"操作系统"，想找出 Agent 界的 Scaling Law

- **论文**：[CAMEL Framework: A Comprehensive Framework for Scaling Agent Systems and Applications](https://arxiv.org/abs/2612.18082)（arXiv:2612.18082，2026-12-11 提交）
- **代码**：[github.com/camel-ai/camel](https://github.com/camel-ai/camel)（18.1k stars / 2.2k forks，Apache-2.0）+ [实验代码仓库](https://github.com/camel-ai/benchmarks-and-applications)
- **Venue**：arXiv 技术报告（cs.CL/cs.AI/cs.MA），当日 HuggingFace Daily Papers 热榜第 5
- **作者机构**：CAMEL-AI.org 牵头，**166 位作者、50+ 机构**联署——牛津、斯坦福、KAUST、北大、复旦、NUS 等。这种名单规模本身说明：这是"社区共建三年"的总结性技术报告，而非单点创新论文。

## 🎯 30 秒版本

这是 CAMEL 多智能体框架三年演进的官方技术报告：把 Agent（模型+记忆+工具）像搭积木一样组合，用 Workforce（劳动力引擎）协调器自动拆任务、派任务、收结果，在 30+ 基准上验证。它重要的原因是：CAMEL 团队押注"Agent 也有 Scaling Law（规模定律）"——多堆 Agent、多造环境、让 Agent 持续进化，性能就能像当年 GPT 堆参数一样涨——这篇论文就是为这个假设修的第一份"基础设施说明书"。对读者的用处：搭多 Agent 系统时，这是与 LangGraph/AutoGen 同级的开源选型，浏览器/终端工具链、MCP 双向集成、RL 环境均原生支持，还附 30+ 基准实测数字可抄作业。

## 📚 读前须知

**1. 什么是多智能体框架？** 单个 LLM Agent 像全栈工程师：自己看需求、写代码、测试。多智能体框架像一家软件公司：产品拆需求、程序员写码、测试验收。框架解决"公司怎么开"：谁拆任务、活派给谁、怎么传话、干砸了怎么办。

**2. 什么是 Scaling Law？** 2020 年 OpenAI 发现：参数、数据、算力每翻倍，GPT 损失（错误率）按固定数学规律下降——"越大力出奇迹"的数学依据。本文野心是把规律搬到 Agent 层面：**Agent 数量、环境丰富度、进化轮数**上去，智能会否也按规律涌现？（剧透：论文承认未严格证明，只有初步证据。）

**3. 什么是 MCP？** Model Context Protocol（模型上下文协议），Anthropic 推出的"AI 工具插座标准"——像 USB-C 统一充电口一样，统一了"模型调用外部工具"的接口，工具和客户端两边遵守即可互插。

## 🎯 解决什么问题

现有主流框架（LangGraph、AutoGen、LlamaIndex、smolagents）都是"推理时执行器"：你画好流程图，它们照着跑。痛点很具体：

1. **任务是死的，世界是活的**。LangGraph 要求预先定义状态机——"先搜索→再总结→再回答"。但真实任务没法预知路径：搜一次不够怎么办？需要临时找个会写 SQL 的 Agent 怎么办？论文对比表里 LangGraph 的"异步通信通道"、LlamaIndex 的"动态任务协调"直接是 ✗ 或 ∼。
2. **工具链是拼凑的**。浏览器、终端这些 Agent 刚需，多数框架要么没有、要么靠外部集成。比如网页 DOM（Document Object Model，网页的结构化描述树）随时在变，Agent 上一步记住的按钮引用下一步就失效——这种脏活没框架愿意做。
3. **训练和评测是断层的**。想给自己的 Agent 做 RL（强化学习，让模型在环境中试错、按奖励信号改进策略）训练，主流框架全不支持（对比表中 RL Support 一列，五家只有 CAMEL 打勾）；想跑标准 benchmark 也得自己搭评测管道。

## 🔬 核心方法：逐步拆解

CAMEL 四原则：**可进化（Evolvability）、可扩展（Scalability）、有状态（Statefulness）、代码即提示（Code-as-Prompt）**。最后一条值得展开：每行代码、每条注释都同时写给"人类开发者"和"会读改代码的编程 Agent"看——因为未来很多用户本身就是 Agent。

### 第 1 步：原子单位 ChatAgent（一个会思考-行动的循环）

**输入**：system message（角色设定）+ 模型 + 工具列表 + 记忆。**处理**：每次 `agent.step(msg)` 内部是 ReAct 循环（Reason-Act，先推理"该干嘛"再行动"调工具"，看结果再推理）：取记忆 → 把工具 schema（JSON 参数说明书）塞给模型 → 模型返回工具调用 → 执行 → "调用+结果"成对写回记忆 → 下一轮。**输出**：最终回答，或迭代到上限。

**为什么**：推理与执行彻底解耦。`BaseModelBackend` 统一接口屏蔽 OpenAI/Anthropic/Gemini/Ollama/vLLM 等 40+ 后端的格式差异，换模型不改 Agent 逻辑。记忆也可组合：`ScoreBasedContextCreator` 按相关性打分过滤上下文（防对话太长撑爆 token 上限），`WorkflowMemoryManager` 把解题套路存成 markdown，遇同类任务直接复用。

### 第 2 步：Workforce——自动开工的"项目公司"（本文最核心创新）

**输入**：一句自然语言任务描述（比如"调研日本老龄化消费市场并出报告"）。**处理**分五个动作：

1. **任务分解**：内置 TaskAgent 把大任务递归拆成树状子任务（GAIA 实验中典型拆成 5-10 个）。某个子任务失败了？再拆细，树上长出新枝。
2. **派活**：Coordinator Agent（协调者）看每个 worker 的能力描述，把子任务"扔进"异步通道（channel），最合适的 worker 监听并认领——不是写死的"步骤1给A、步骤2给B"，而是运行时动态匹配。
3. **干活**：每个 worker 可以是单个 ChatAgent，也可以是一对角色扮演 Agent（一个演"用户"提需求、一个演"助手"干活，即 CAMEL 2023 年成名作 Role-Playing 机制），每个子任务最多 15 步推理/工具调用预算。
4. **失败兜底**：超过失败阈值就换人、重规划，或**现场新造一个 Agent**顶上。
5. **聚合**：子任务结果逐层汇总成最终答案。

**输出**：最终结果 + 完整执行日志（每个子任务谁干的、干了几步、为什么重试）。

![Workforce 架构图：协调者派任务进通道，workers 监听认领](assets/2026-12-16/workforce-architecture.png)

*图：论文 Figure 2。任务从顶部进入，Task Agent 拆树，Coordinator 把子任务投递到异步通道，worker 监听认领并回传，逐层聚合。*

**怎么读这张图**：抓三条线——任务分解（大任务→树）、通道（任务包收发站，解耦"派活的"与"干活的"）、聚合（结果逐层上汇）。异步通道是与其他框架最大差异：AutoGen 靠轮流发言，LangGraph 靠预定义边，Workforce 里 worker 是"守着邮箱等活"的，天然支持并行和动态增减人手。

```mermaid
flowchart TB
    A[用户丢来一句话任务] --> B[任务拆解员<br/>把大活拆成小树]
    B --> C[调度员<br/>看谁会干这活]
    C -->|任务包扔进通道| D[通道<br/>worker 守着监听]
    D --> E[浏览器工人]
    D --> F[写代码工人]
    D --> G[读文档工人]
    E & F & G -->|干完回传/干砸举手| H{子任务成功?}
    H -->|失败超次数| I[换人/再拆细/现场新招一个工人]
    I --> C
    H -->|成功| J[结果逐层汇总]
    J --> K[最终答案 + 完整执行日志]
```

*读图要点：两条回路——"失败→换人/新招人→重新派活"是容错环，"成功→汇总"是产出环；全流程没有任何一步是预先写死的。*

### 第 3 步：两大"脏活"工具链——浏览器与终端

**浏览器（HybridBrowserToolkit）**：Agent 看网页有两种方式——读 DOM 文本快照（省 token 但看不到布局）和看 SoM 截图（Set-of-Mark，给截图上每个可点元素画框编号，模型说"点 17 号"而非猜坐标），两种都给。最见功力的是**引用恢复系统**：每次交互前后各拍一次快照，比对差异判断"元素还在不在、挪没挪"，失效引用自动重定位——DOM 变动是网页 Agent 稳定性的头号杀手。架构上 Python+TypeScript 混合、WebSocket 通信，把 DOM 解析、遮挡检测等重活丢给浏览器侧 JS，避开跨进程开销，共 23 个工具。

**终端（TerminalToolkit）**：给 Agent 一个真 shell，关键是两种模式——阻塞式（`ls` 这种秒回命令）和非阻塞式（`npm install` 这种几分钟长任务，Agent 不干等，回头用 `shell_view` 看输出）。支持本地或 Docker。

### 第 4 步：Agent as MCP——双向插座

消费端：JSON 配置里写几个 MCP server 地址，`MCPToolkit` 自动连接抓 schema，远程工具变原生工具，零胶水代码。服务端：任何 toolkit 一行 `toolkit.mcp.run(mode)` 变 MCP server；**整个 Agent 也能导出为 MCP server**——Claude Desktop 可以把一个"会思考的 CAMEL Agent"当普通工具调用，相当于把"公司"做成可被外包调用的"员工"。

### 第 5 步：RL 环境——为"环境 Scaling"铺路

CAMEL 提供 Gym 风格环境接口（setup/reset/step/is_done，同强化学习经典库 Gymnasium），并把**环境与训练解耦**：rollout（Agent 在环境里跑一遍收集轨迹）由独立 worker 执行，训练交给 Verl/Slime/AReaL 等主流 RL 框架。此前 agentic RL 框架把推理和训练耦合，遇到复杂工具依赖就被拖垮；解耦后训练不被 rollout 卡脖子。配套数据合成管道（CoT、Self-Instruct、Source2Synth 多跳问答）可批量造训练题+环境。

## 📊 关键数字

30+ 基准验证，挑最有代表性的五组：

| 基准（测什么） | CAMEL 成绩 | 对比对象 | 人话解读 |
|---|---|---|---|
| **Terminal Bench 2.0**（89 个真实终端任务：装环境、修配置、找文件） | **46.5%±2.4**（Claude Sonnet 4.5） | Goose 43.1%、Terminus2 42.8%、OpenHands 42.6%、Claude Code 40.1%（同模型） | 同一个大脑（模型），装上 CAMEL 的手脚后比 Block 的 Goose 高 3.4 个点、比 Anthropic 自家 Claude Code 高 6.4 个点——工具链和调度本身就能拉开差距 |
| **GAIA**（人类觉得简单、AI 觉得难的真实助手问题，需浏览+读文档+多源综合） | **69.70**（OWL Workforce + Claude-3.7 + retry） | OpenAI Deep Research（o3）67.36；同框架单 Agent GPT-4o 只有 37.58 | 开源方案超过 OpenAI 闭源 Deep Research。同模型对照最说明问题：1 个 Agent→2 个角色扮演→Workforce，37.58→58.18→60.61，**多 Agent 架构贡献 +23 分，约等于换了个更贵的模型** |
| **PopQA**（冷门实体知识问答，考检索） | 0.438 EM（Qwen3-8B + Workforce RAG 管道） | 裸模型直接答只有 0.173；普通 RAG 基线 0.392 | 裸答 100 题只对 17 题，加检索对 39 题，再用多 Agent 编排（查询扩展+RRF 融合+证据校验重试）对 44 题。编排增益 +1.1 个点不大，但注意这是 7B 级小模型 |
| **Terminal Bench 1.0 环境 Scaling**（Qwen3-8B 做 RL） | Pass@16：基座 2.9% → 400 个合成环境训完 4.9% → **1376 个环境训完 11%** | 自己的基座模型 | 全文最接近"Agent 界 Scaling Law"的证据：训练环境数量 ×3.4，通过率 ×2.2（2.9%→11%）。11% 的绝对值仍很低，说明终端任务对小模型依然很难，但趋势清晰 |
| **网页搜索五连测**（SimpleQA/FRAMES/WebWalkerQA/X-Bench/BrowseComp） | Eigent-Search（GPT-4.1-mini）：SimpleQA 86.7%、FRAMES 62.5%、BrowseComp 3.2% | 只给搜索工具：63.7%/51.3%(Exa Auto)/1.5%；DeepDive(GPT-4o) BrowseComp 1.9% | 小模型+全家桶工具（搜索+浏览+终端+笔记）打赢大模型+单一搜索。BrowseComp 3.2% 听着惨，但该基准 SOTA 也才 5% 上下——每题平均要 50+ 次搜索 |

成本参照系：论文披露单个 GPT-4.1-mini Agent 跑一遍 SWE-bench 约 $100，Google Search API 每次 $0.005——多 Agent + 重搜索是真金白银烧出来的。

## 🛠 对工程实践的启发

1. **"调度+容错"比"更多 Agent"值钱**。GAIA 消融：去掉 retry/重规划，69.70 掉到 53.33（-16 分）；RAG 检索只贡献约 8 分。**可复用模块**：`camel/societies/workforce/workforce.py`（6300+ 行，Workforce 主循环，失败处理集中在 `FailureHandlingConfig`）+ `task_channel.py`（异步任务通道），失败重试、动态造 worker 的逻辑都在里面，可以直接抄思路到自己的编排层。
2. **长命令别阻塞 Agent**。TerminalToolkit 的阻塞/非阻塞双模式 + `shell_view` 回看输出，是终端类 Agent 的正确姿势：长任务后台跑、按需查看，而非同步干等。参考 `camel/toolkits/terminal_toolkit/`。
3. **网页 Agent 稳定性靠"快照 diff + 引用恢复"，不是靠更强的模型**。HybridBrowserToolkit（`camel/toolkits/hybrid_browser_toolkit/` + `hybrid_browser_toolkit_py/`，Python+TS 双端）把"元素引用失效自动重定位""视口过滤省 token""SoM 一次 JS 注入完成标注"做成了工程标配——自己写浏览器 Agent 时这三件事值得逐一对照。

## ⚠️ 局限与争议

**论文自己承认的（附录 D，写得相当诚实）**：
- **Scaling Law 没证出来**："本文并未严格建立这样的定律"——只有初步证据（多 Agent>单 Agent、环境越多 RL 越强），且"领域目前缺一个能同时验证三个维度 scaling 的基准"。标题里的野心大于结论。
- **级联失败没根治**：大规模多 Agent 系统中工具报错、环境异常、模型输出不稳会连锁传播，Workforce 级和 Agent 级的 retry 只是缓解。
- **复现烧钱**：SWE-bench 单模型跑一遍 ~$100，搜索 API、GAIA 数据协议都是门槛。

**社区视角**：HN 上 CAMEL 生态（Eigent 发布帖）有两条质疑值得记录——(1) 宣传"GAIA 第一"但官方 leaderboard 查无此成绩，作者回应排名来自旧项目 OWL、Eigent 尚未重新送测；(2) 有人指出该帖"正面评论几乎全来自 1 karma 新账号"，疑似水军——社区热度需打折看。更普遍的批评：token 成本随 worker 数线性涨，简单任务 Workforce 不如单 Agent 划算；且"技术报告"体裁本质是产品说明书+成绩单，多数对比数字搬自他人论文、非同一环境复现。

## 🧠 关键概念表

| 术语 | 白话解释 | 为什么重要 |
|---|---|---|
| Multi-Agent Framework（多智能体框架） | 让多个 LLM Agent 分工协作的"公司管理制度"软件 | 决定了拆任务、派活、容错怎么做 |
| Workforce | CAMEL 的协调引擎：拆任务树→通道派活→失败换人→汇总结果 | 本文最核心创新，动态编排 vs 别家的静态流程图 |
| Role-Playing（角色扮演） | 两个 Agent 一个演用户一个演助手，对话推进任务 | CAMEL 成名机制，GAIA 上单→双 Agent 涨 20.6 分 |
| Scaling Law（规模定律） | "投入翻倍，性能按固定规律提升"的数学关系 | 论文标题级野心：想在 Agent 数量/环境/进化三维复现 GPT 式定律（未证成） |
| MCP（模型上下文协议） | AI 工具界的 USB-C：统一的"模型调用外部工具"接口 | Agent as MCP 让 CAMEL Agent 既能插别人的工具，也能被别人当工具插 |
| RAG（检索增强生成） | 回答前先去资料库查相关内容，带着资料作答 | PopQA 实验里从 17% 拉到 39% 的关键 |
| DOM | 网页的结构化描述树，浏览器里每个元素都是树上节点 | 浏览器 Agent 的"文本视角"；DOM 频繁变动是稳定性头号难题 |
| SoM（Set-of-Mark） | 在网页截图上给可交互元素画框编号，模型按编号点 | 避免模型猜像素坐标，大幅降低点击错误 |
| RL rollout | 让 Agent 在环境里实际跑一遍任务、记录轨迹供训练 | CAMEL 把 rollout 与训练解耦，环境 Scaling 实验（2.9%→11%）的基础 |
| Terminal Bench | 89 个真实终端任务基准（装依赖、改配置、搜文件） | 当前最热 Agent 基准之一，CAMEL 46.5% 第一 |
| GAIA | "人类容易 AI 难"的助手问题基准，分 3 级难度 | 多 Agent 编排价值最好展示场：+23 分 vs 单 Agent |

## 💡 所以呢

- **选型参考**：需要动态编排、浏览器/终端工具链、MCP 双向集成或 RL 训练 → CAMEL 是开源阵营覆盖最全的；只要一条固定管道 → LangGraph 更轻。
- **抄作业入口**：配套 [benchmarks-and-applications](https://github.com/camel-ai/benchmarks-and-applications) 仓库给了 30+ 基准可运行代码和结果，省几周搭管道功夫。
- **保持清醒**：这是 166 人的"成绩单式"技术报告——对比数字多搬自他人论文、Scaling Law 只是假设、社区热度有水分嫌疑。当基础设施说明书读价值最大，当科学结论读要打折。
- **值得跟进**：路线图里的"环境 Scaling + 多 Agent RL + 自进化"，以及他们承认缺失的"能同时验证三维 scaling 的基准"——谁先做出来，谁就拿到 Agent 时代的 MMLU。

---
*选题：HF Daily Papers 12-15 榜；基于 arXiv HTML 精读 + camel 源码对照（workforce.py 6314 行实测核对）。*
