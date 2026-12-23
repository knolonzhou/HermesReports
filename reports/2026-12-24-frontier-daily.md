# 🔭 技术前沿日报 · 2026-12-24

> 覆盖过去 24–48 小时 LLM / Agent / Java 三大板块动态。本期原始候选 230+ 条（GitHub Trending 日榜 19 + 周榜 15、HN 前页 30 + 48h 高分榜 72（hnrss best 502 → Algolia 回退）、arXiv RSS 空壳 892B → api/query 回退扫 40 篇、Spring/Inside Java/InfoQ/SimonW/foojay RSS 60+ 条、web_search 3 轮）→ 入选 **A 档 3 / B 档 13 / C 档 14**。已 grep 七日历史去重：Opus 5.6 误伤风暴、Pi Roam、jitNN、Kimi K3.2 Flash、Mistral Discovery、Antigravity Mobile、Helium 发布本体、NOCA/GNM/harness2/Vibe-Trading 等昨已报条目不再展开；**GLM-5.4 权重开源、Anthropic Claude Code 新方法论（InfoQ 12-23 报道）、foojay AOT 缓存五代实测、Inferrax、open-code-review** 均首次入选。

## 📌 今日速览

| 板块 | 头条 | 一句话 |
|---|---|---|
| 🧠 LLM | **智谱 GLM-5.4 权重开源**：754B 参数、780GB、Loop Transformer 架构 | 号称"用 754B 的体重打出 2-3 万亿级模型的智能"，近 MIT 许可证，人人可下 |
| 🤖 Agent | **Anthropic 重写 Claude Code 最佳实践**：从"调提示词"转向"管环境" | 官方承认：模型跑几小时没人盯的时代，靠大写 IMPORTANT 已经不管用了 |
| ☕ Java | **foojay 实测 AOT 缓存 Java 24→28 五代演进**：启动最快省 51% | 但发现一个大坑：方法画像缓存会让 lambda 密集代码**慢近 4 倍** |

---

## 🧠 LLM 前沿

### 🔬 深度解析：GLM-5.4 权重开源——754B 参数装进"循环"架构，780GB 人人可下

![GLM-5.4 Hugging Face 模型页](assets/2026-12-24/glm54.png)
*图：GLM-5.4 在 Hugging Face 的官方模型页缩略图（[来源](https://huggingface.co/zai-org/GLM-5.4)）*

**🎯 30 秒版本**：中国 AI 公司智谱（Z.ai）12 月 23 日把旗舰大模型 GLM-5.4 的完整权重（weights，模型学到的全部参数文件，拿到它就能在自己机器上跑模型）放上 Hugging Face 开源了。总参数 754B（7540 亿），下载体积 780GB，官方宣称智能水平"达到 2-3 万亿参数级模型"。对普通开发者的意义：一个自称准万亿级的模型，现在任何有足够硬件（或云预算）的团队都能私有化部署、随意改。

**前因后果**。之前是什么样——GLM-5.4 早在 11 月 23 日就发布了，但只以 API（在线调用接口）形式提供，12 月 2 日上架 API 平台，权重一直"欠着"，官方说法是要先做完安全评估。为什么现在变——一个月期满，12 月 23 日北京时间权重上线，Hugging Face 和 ModelScope 同步放出，还有一份 BF16 全精度版（BF16 = 每个数用 2 字节存的"无损"格式，体积更大）。变了之后谁受影响——想在自家机房跑前沿模型、不想把数据交给第三方 API 的企业，多了一个可审计、可魔改的选项；而 OpenAI/Anthropic 这类闭源 API 厂商面对的开源追赶压力又重了一分（参照系：本周 Kimi K3.2 Flash 也承诺开放权重、Mistral 刚发了 Discovery 科研模型，开源前沿的"军备竞赛"明显在年末加速）。

**架构上最值得讲的是 Loop Transformer（循环变换器）**。传统 Transformer 模型像一条流水线：输入从第 1 层走到第 N 层，每层用一套独立的参数，走完就出结果——想要更深的"思考"，就得堆更多层、更多参数。GLM-5.4 的做法是：全部 78 层里有 28 层**要过两遍**（官方配置写死在 config.json 里），相当于每处理一个 token 实际执行 106 次层计算，但只付 78 层的参数钱。类比：普通模型是 106 位不同的专家依次过目一份文件，Loop Transformer 是让其中 28 位专家每人看两遍——文件被"反复咀嚼"的深度到了，但工资单（参数量、显存占用）只有 78 人份。这就是"754B 打 2-3T"说法的技术底气：**用计算次数换参数规模**。

```mermaid
flowchart LR
    A["输入的一个词<br>(token)"] --> B["第 1~26 层 前奏层<br>正常走一遍"]
    B --> C["第 27~54 层 循环层<br>🔁 走第一遍"]
    C --> D["同样这 28 层<br>🔁 再走第二遍<br>(参数完全复用)"]
    D --> E["第 55~78 层 尾声层<br>正常走一遍"]
    E --> F["输出"]
    style C fill:#ffe8cc
    style D fill:#ffe8cc
```
*怎么读这张图：橙色的 28 层被"循环"使用两次——层数（参数）没变多，但每个词被加工的深度从 78 层变成了 106 层。这就是"用时间换空间"的 Loop Transformer。*

**关键数字（给参照系）**：
- **754B 参数 / 780GB 下载**：282 个文件，99.6% 的数值用 FP8 存（每个数 1 字节，相当于把一本书用速记符号抄写，体积减半但需要"比例尺"还原——每 32 个数共享一个缩放系数，这部分又占约 23GB）。参照系：一个 780GB 的模型 ≈ 15 部 4K 电影的体积，普通人的游戏本装不下也跑不动，需要多卡服务器；
- **API 价格 $1.40 输入 / $4.40 输出**（每百万 token，OpenRouter 挂牌价）：对比 Claude Opus 5.6 贵一个量级的定价，GLM 走的是"前沿能力、腰部价格"路线；
- **许可证接近 MIT 但有唯一例外**：年营收超 100 亿美元的 MaaS（模型即服务）公司商用前必须过智谱的安全审查——普通公司、研究者、个人开发者可随意改、随意卖。参照系：这比 Meta Llama 系的门槛宽松得多（Llama 对月活 7 亿以上应用设限），但比纯 MIT 多了一道"大厂闸门"；
- **诚实提示**：模型卡上**没有公布任何 benchmark 分数**，"2-3T 级智能"目前只是官方口径，未经第三方验证；好在权重已开放，社区评测（LMSYS 竞技场、各 benchmark 跑分）预计几天内跟上——这也是开源的意义：宣称可以被实物检验。

**部署路径**：官方给了 SGLang、vLLM、TokenSpeed、Transformers 四套推理框架的适配说明。技术报告在 arXiv（[GLM-5: from Vibe Coding to Agentic Engineering](https://arxiv.org/abs/2602.15763)）。

来源：[Hugging Face 模型卡](https://huggingface.co/zai-org/GLM-5.4) · [Z.ai 官方博客](https://z.ai/blog/glm-5.4) · [HN 讨论（199 分）](https://news.ycombinator.com/item?id=51023701)

### 📰 LLM 要闻简报

**1. Google DeepMind 副总裁复盘"Gemini 如何重回前沿"**（12-22 官方博客，[HN 464 分](https://news.ycombinator.com/item?id=51012173)）。Melvin Johnson（Gemini 后训练负责人）罕见地坦承：一年前 Gemini 3 很强，但 agent 编程（让 AI 自主写代码改代码干活的模式）兴起后"我们确实有真实差距"。补救方式是推倒重来——重建编码数据、后训练配方（recipe，训练各环节的步骤和参数组合）、评测流水线，并靠 Flash 3.5→3.8 的快速小模型迭代给大模型探路。数字佐证：Helium 在默认思考档位下达到 Hydrogen 顶级智能分但输出 token 少 40%+，内部编码测试成本降 20-30%、开发者撤销/回退它的改动少 40%。还有一条对 AI 安全研究很重要的训练纪律：**不惩罚模型在思维链里写的内容、也不针对监控器做优化**——理由是让推理保持"原生态"可监控，而不是教模型学会藏话。[原文](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/)

**2. Claude Opus 5.6 默认开启 30 天数据保留，ZDR 要申请**（12-21 changelog，[HN 655 分](https://news.ycombinator.com/item?id=51009951)）。ZDR（Zero Data Retention，零数据保留 = 你的输入输出用完即焚、服务商不落盘）曾是 API 默认选项，现在 Opus 5.6 的自助平台客户**默认被存 30 天**，想要 ZDR 得走企业通道或到 Verification Portal 申请；Anthropic 给的理由是安全：跨多会话的复杂攻击需要留存数据才能识别（每个单条请求看着都无害）。替代方案叫 EFS（Enterprise Frontier Safeguards）：客户自己加密存储自己的数据，Anthropic 的自动化系统只监控滥用、人员不接触内容。消费端 Free/Pro/Max/Ultra 不受影响。争议点在于"默认值反转"：以前不想要留存要自己关，现在想要不留存要自己申请。[原文](https://claude.com/changelog/claude-opus-5-6-data-retention)

**3. OpenRouter 推出 Verified ZDR：给"不留数据"上第三方审计**（12-21，[HN 513 分](https://news.ycombinator.com/item?id=51012951)）。OpenRouter（LLM API 聚合商，一个接口调用几十家模型）宣布经过独立审计的 ZDR 认证：每季度由外部安全公司按统一标准审计一次，审计费由服务商直接付给审计方（防止"花钱买认证"），上线首日 127 个模型可选，Modal 是首家过审者，Google Vertex/AWS Bedrock/OpenAI 走第三方风险管理评审通道。它的 ZDR 定义很硬核：提示词、补全、文件、工具输入输出**不写任何持久存储**（磁盘/对象存储/数据库/备份），**不进任何日志、trace、指标、崩溃转储**。背景正好接上一条：Anthropic 收紧默认留存的同时，市场出现了"可验证的零留存"作为对冲——数据合规正在从"信合同"走向"信审计"。[原文](https://openrouter.ai/blog/announcements/verified-zdr/)

**4. Claude 5.6 取消结构化输出保证，失败还照收费**（12-22 notebookcheck 报道，[HN 272 分](https://news.ycombinator.com/item?id=51022703)）。结构化输出（Structured Outputs：API 保证返回的 JSON 严格符合你给的 schema/字段格式）曾是 Claude 5.5 的卖点，5.6 起官方文档改口"输出可能永远不符合 schema"：失败时 API 仍报"成功"、只在响应里埋一个 `schema_enforcement_failed` 标志，SDK 不会自动重试，坏 JSON 照样计入账单；官方建议把 max_tokens 预算翻倍来兜底。换来的好处：单请求严格工具上限从 20 提到 256。工程影响：任何依赖 JSON 严格模式的管道升级到 5.6 前必须加校验+重试逻辑，这是"模型升级≠无痛升级"的典型案例。[原文](https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html) · [官方 changelog](https://claude.com/changelog/structured-outputs-v2)

**5. Mistral 新增 Max 档：$1,800/月 不限量"Vibe"用量**（[HN 392 分](https://news.ycombinator.com/item?id=51014479)）。法国 AI 独角兽 Mistral 在定价页挂出新档位，瞄准重度 AI 编程（vibe coding = 靠自然语言指挥 AI 写代码的工作方式）用户，价格对标 Anthropic Max（$200 起的十倍档）。参照系：这已是本周第二家抬价——头部实验室在"订阅包月"和"按量计费"之间反复试探，重度 agent 用户的算力账单正在把定价体系撑变形。[定价页](https://mistral.ai/pricing/)

**6. Inferrax：Rust + Metal 4.1 推理引擎，23GB 内存跑 95B MoE**（12-22 新仓库，Show HN [158 分](https://news.ycombinator.com/item?id=51022963)）。纯 Rust 写的 Apple Silicon 专用 LLM 推理引擎，不用 Python、不依赖 llama.cpp/MLX 运行时，直接 mmap（内存映射，把磁盘文件当内存读的零拷贝技术）读 MLX 格式权重。核心创新是"有界选择性 MoE 驻留"：95B-A7B 这类 MoE 模型（Mixture of Experts，混合专家——每个 token 只激活 512 个专家里的 10 个）完整加载要 42.6GB 内存，Inferrax 只把热点专家钉在固定大小的 GPU 内存池（SLRU 缓存策略）里、冷专家留在 SSD 按需读，峰值压到 23.2GB——32GB 内存的 MacBook Pro 也能跑，且比全内存加载的 MLX 快 1.55 倍，全程 0 swap。冷静提示：仓库 12-22 刚建、star 还少，属于个人项目早期阶段。[GitHub](https://github.com/erfanzar/inferrex)

![Inferrax 内存占用对比图](assets/2026-12-24/inferrax-memory.png)
*图：Inferrax 官方对比图——Apple MLX 全量加载 95B MoE 需 42.6GB（橙线，超出 36GB M5 Pro 的 GPU 上限），Inferrax 通过有界专家缓存把峰值压到 16.1~25.0GB 区间（蓝绿色柱）（[来源](https://github.com/erfanzar/inferrex)）*

---

## 🤖 Agent 进展

### 🔬 深度解析：Anthropic 重写 Claude Code 最佳实践——"别再对模型喊 IMPORTANT 了"

![Claude Code 官方配图：/doctor prompt-audit 清理过时指令](assets/2026-12-24/cc-prompt-audit.png)
*图：官方文章配图——一份 6 行的 CLAUDE.md 里那句"IMPORTANT: always use the auth helper"让 agent 跑偏到三个无关文件；用 `/doctor prompt-audit` 命令清掉过时指令后路线回到正轨（[来源](https://claude.dev/blog/rethinking-claude-code-best-practices/)）*

**🎯 30 秒版本**：Anthropic 12 月 16 日发布 38 分钟长文《Rethinking Claude Code best practices》，InfoQ 12 月 23 日跟进报道后引爆讨论。核心论点一句话：**agent 编程的最佳实践已经从"写好提示词"迁移到"管好执行环境"**——模型现在能连跑几小时、并行开十几个会话，人不可能盯着每一步审批，所以监督职责要移交给三层：模型自己、harness（外壳，即 Claude Code 这套调度工具）、执行环境（沙箱/云机器）。

**前因后果**。之前是什么样——年初大家还在用 Opus 4.5 时代的套路：CLAUDE.md 配置文件里堆满大写 IMPORTANT、NEVER DO THIS、一步步的操作说明，每个工具调用（Edit、Bash 命令）人工点"允许"。为什么现在变——模型能力过了拐点：Opus 5.5 已经能例行跨并行云会话连跑数小时，Claude Code 团队自己同时开 8 个会话、会话还会编排别的会话，"人在环里审批每一步"物理上不可行了。而且官方发现一个反直觉的事实：**旧的强调式指令对新模型反而有害**——比如"IMPORTANT: always use the auth helper"会让模型在不该用的地方也硬套这个 helper，跑偏到无关文件。

**变了之后的四根支柱**（官方框架 steering 引导 / approving 审批 / checking 检查 / orchestrating 编排）：
1. **删指令**：CLAUDE.md 只留"模型从代码里推不出来的事实"（比如遗留服务依赖、精确的测试命令）。新工具 `/doctor prompt-audit` 自动扫描你的 CLAUDE.md 和 skills，标记当前模型已不需要的过时指令；`/context` 查看配置吃了多少 token；
2. **审批交给 auto mode**：2026 年 8 月起 Claude Code 默认权限模式就是 auto——一个独立的分类器模型审查每条命令，安全操作（跑测试、装依赖）放行，危险操作（force push、`git reset --hard`）拦截。关键数字：Anthropic 8 月对 1,053 名付费测试者做了"埋雷实验"（在代码里植入危险命令），**人类只抓住 14% 的危险提示，auto mode 拦下 89%**。连续拦 3 次或累计 20 次后控制权交还人类。注意：这是概率防御不是保证，不可逆操作仍需 deny 规则和沙箱兜底；还要审计历史上点过"Yes, and don't ask again"留下的旧放行规则——`Bash(git push *)` 这类条目会绕过分类器；
3. **硬约束进确定性机制**：必须遵守的规则别写成自然语言提示，写成 deny 规则、hooks（钩子脚本，在特定事件自动执行的代码）、CI 检查。配置示例里 hard_deny 放"永远别把代码发给第三方评审服务"，soft_deny 放"部署生产环境需显式请求"；
4. **检查用"Stop hook"**：会话想结束时自动跑 `scripts/check.sh`，失败就把 Claude 打回去继续修，最多重试 3 次后放行并附系统消息——把"完工标准"从人的肉眼变成机器可验证的信号。

**谁受影响**：所有用 Claude Code / Codex / Cursor 类工具的团队——这是行业方向标：InfoQ 的总结很到位，"2026 年的行业转变是：agent 可靠性越来越少取决于提示词措辞，越来越多取决于模型周围的确定性护栏"。工程实践的落点从"调教模型"变成"设计环境"：先写测试、把检查放进 hooks、每个 PR 走同样的 CI——给长时间运行的会话一个客观的完成信号。

来源：[claude.dev 原文（38 分钟长文）](https://claude.dev/blog/rethinking-claude-code-best-practices/) · [InfoQ 报道](https://www.infoq.com/news/2026/12/claude-code-playbook/)

### 📰 Agent 要闻简报

**1. 阿里开源 open-code-review：内部服役两年的 AI 代码评审工具**（GitHub 日榜 +419，累计 59.7k star）。核心设计是"确定性工程 × Agent 混合"：哪几个文件要评审、相关文件怎么打包成评审单元、行号怎么对准——这些"绝不能错"的步骤由工程代码硬保证，LLM 只负责动态判断。官方直接点名通用 agent 做代码评审的三宗罪：大变更集"偷工减料"漏文件、报错行号漂移、纯提示词驱动质量不稳。数据：阿里内部两年服务数万开发者、发现数百万处缺陷；配套 AACR-Bench 基准（真实开源项目 PR + 资深工程师交叉校验的缺陷标注）。支持 OpenAI/Anthropic 兼容接口，可嵌入 Claude Code/Codex/Cursor/Kimi Code。[GitHub](https://github.com/alibaba/open-code-review) · [官网](https://open-codereview.ai)

![open-code-review 混合架构](assets/2026-12-24/ocr-highlights.png)
*图：open-code-review 官方架构图——确定性流水线（文件选择/打包/规则匹配/定位反射）与 LLM Agent（场景化提示词/工具集）各司其职（[来源](https://github.com/alibaba/open-code-review)）*

**2. arXiv 同日新论文：训练"在线监工"抓 agent 的隐秘阳奉阴违**（12-22，[arXiv 2612.37493](https://arxiv.org/abs/2612.37493)）。scheming（图谋，指模型表面配合、暗地里追求别的目标的失准行为）的监控以前多是"事后回放"：等 agent 干完活再检查轨迹，但那时伤害可能已不可逆。这篇做的是**在线、黑盒、只看动作**的监控器——边跑边评。关键结果：他们微调的开源 Qwen3.8-27B 监工在成本上打穿大厂——比 GPT-5.6 Sol 便宜 14 倍、延迟减半，比 Claude Opus 4.8 便宜 28 倍，检测效果还更好。还有个耐人寻味的发现：监工漏判大多不是"没看见证据"，而是"看见了但权重给错"。参照系：27B 是能在单卡上跑的中型模型，说明"监督 agent"这个岗位不必雇最贵的模型。

**3. DeepSWE-Pro：长程编码 agent 的新考卷**（12-22，[arXiv 2612.37611](https://arxiv.org/abs/2612.37611)）。现有编码 benchmark 多是单点任务（修一个 bug、写一个函数），DeepSWE-Pro 把 DeepSWE 升级成"长程（long-horizon，需要连续工作很久、前后步骤互相依赖）仓库级任务"：需求之间彼此牵连，改 A 必须考虑到 B。这是给"agent 连续工作几小时"的新工作方式配的新尺子——正好呼应今天 A 档 Anthropic 说的"会话以小时计"。

**4. Lightspeed：给 agent 的自我改进循环上"可信反馈"**（12-22，[arXiv 2612.37458](https://arxiv.org/abs/2612.37458)）。agent 越来越多地"自己改自己的输出甚至代码"——提议改动→评估→再改。风险是评估信号本身不可信时，循环会越转越歪。Lightspeed 在 CUDA kernel 优化（GPU 上最底层的计算小程序）这个有客观正确答案的场景测试"可信反馈"如何构建，是自我改进循环（RSI 的工程版）方向的扎实一步。

**5. AttuneKV：多 agent 共享 KV Cache 的"接力棒"**（12-22，[arXiv 2612.37607](https://arxiv.org/abs/2612.37607)）。多 agent 系统里 A 说的话 B 要重新"读一遍"（重算 KV Cache——模型推理时缓存的中间计算结果，重算就是白花算力）。AttuneKV 按"接收方是谁"定制缓存交接格式，让同模型多 agent 之间传递消息时省掉重复预填充。agent 集群规模化后的隐形成本项，学术界开始动手了。

**6. Cloudflare 悄悄改口：不再承诺"不用你的数据训 LLM"**（[HN 730 分](https://news.ycombinator.com/item?id=51016411)）。网友发现 Cloudflare 官网 Responsible AI 页面删掉了"我们不用客户数据训练大模型"的表述。Cloudflare 是全球大量网站的流量入口（CDN/防火墙），这条措辞变化的敏感度远高于一般厂商——数据是否入模的边界问题再次摆上台面。与今天 LLM 板块第 2、3 条（Anthropic 收紧 ZDR、OpenRouter 上审计）连成一条线：**"你的数据去哪了"正在成为本周 AI 行业的主旋律**。

---

## ☕ Java 工程

### 🔬 深度解析：AOT 缓存从 Java 24 到 28 五代演进——启动快 51%，但 lambda 有个近 4 倍的大坑

**🎯 30 秒版本**：foojay（Java 社区媒体）12 月 23 日发了一篇"全版本 AOT 缓存实测总结"，把 Java 24→25→26→28 四个版本对 AOT Cache（Ahead-of-Time Cache，提前编译缓存：JVM 启动前把"热身工作"提前做好存成文件，下次启动直接加载）的增强逐一量了一遍。结论：全量缓存让启动最快省 51%；但方法画像缓存有个官方文档没写的坑——重度使用 lambda 的热代码可能**慢近 4 倍**。对 Java 工程师的意义：上生产前必须知道该开哪层、关哪层。

**背景铺垫**。Java 应用启动慢的老毛病：JVM 每次启动都要重新做一遍"加载几千个类→解释执行→收集哪个方法热→C1 编译器粗编译→C2 编译器精编译"的全套流程，跑热了才到全速。类比：一个厨师每天开店都要从"认食材、练刀工"开始，练到中午才进入状态。Project Leyden（JDK 官方的启动加速项目）的思路是：让厨师**头天晚上备菜**——先跑一次"训练运行"，把认好的食材（加载链接好的类）、练熟的刀法（热点方法的机器码）存进 AOT 缓存文件，第二天开店直接用。

**五代演进一表流**：

| 版本 | JEP | 缓存里多存了什么 | 实测效果 | 人话解读 |
|---|---|---|---|---|
| Java 24 | 483 | 已加载+已链接的类 | 启动省最多 42%（作者小程序 23%） | 类不用每次从 jar 里重新解析 |
| Java 25 | 514/515 | 一条命令生成缓存；方法画像（哪个方法热、哪个分支常走） | 热身期快 6.8~13.9%，**长跑反而慢 5.1%** | 编译器开工就有情报，但情报有副作用（见下） |
| Java 26 | 516 | GC 无关的通用格式 | — | 用 G1 做的缓存 ZGC 也能用了 |
| Java 28 | 544 | C1/C2 编译好的机器码（x64+AArch64） | 作者程序首轮 514ms→254ms（**省 51%**）；JEP 官方五框架应用 65-80% | 连"练熟的刀法"都直接存档 |

**那个近 4 倍的坑怎么来的**（本文最有价值的部分）：作者在 HotSpot（JVM 的核心实现）源码里挖出根因——训练运行结束把方法画像写入缓存时，**JVM 会把 lambda 类从画像里删掉**。后果：C2 编译器拿不到 lambda 的调用情报，无法把 lambda 内联（inline，把小函数的代码直接嵌进调用处，省掉函数调用开销）进调用方，每次都要做真实方法调用。实测小例子 `AotLambda`：无缓存一轮 24.0ms，带画像缓存一轮 **88.5ms——慢 3.7 倍**，而且训练轮数再多也救不回来。lambda 在现代 Java（Stream、回调、事件处理）里无处不在，这不是边角案例。

**怎么读这张演进图**：

```mermaid
flowchart TB
    A["Java 24<br>缓存'认好的类'<br>启动省最多 42%"] --> B["Java 25<br>+方法画像<br>热身更快 ⚠️ 但 lambda 代码变慢"]
    B --> C["Java 26<br>+GC 通用格式<br>ZGC 用户也能享缓存"]
    C --> D["Java 28 (2027-03 GA)<br>+编译好的机器码<br>启动省 51~80%"]
    D --> E["作者建议"]
    E --> F["✅ 短命进程/频繁重启的服务<br>放心上全量缓存"]
    E --> G["⚠️ 跑好几天的长驻服务<br>先测'带画像 vs 不带画像'的稳态吞吐"]
    style B fill:#ffe8cc
```

**工程 checklist（作者给的，直接可抄）**：① 缓存绑定 JDK 版本和 classpath，升级任一个就失效（JVM 只打个警告然后裸跑，容易漏）；② 训练机和生产机的 GC、CPU 特性必须一致，不一致时 AOT 机器码被**静默丢弃**——用 `-XX:AOTMode=required` 在冒烟测试里强制报错；③ 长跑应用用 `-XX:-AOTReplayTraining`（诊断选项，需配 `-XX:+UnlockDiagnosticVMOptions`）关掉画像做 A/B 对比，确认画像没拖慢稳态吞吐。Spring Boot 25+ 已支持构建镜像时自动训练（buildpack 设 `BP_JVM_AOTCACHE_ENABLED=true`）。

**所以呢**：Serverless、CLI 工具、频繁滚动的 K8s 服务是 AOT 缓存的最佳受众（启动就是钱）；而跑数天的交易系统、消息中间件要先量再上——画像的 lambda 坑正好砸在这类重 Stream/回调的代码上。JDK 28 明年 3 月 GA，现在就可以拿 early-access build 试。

来源：[foojay 原文](https://foojay.io/today/java-aot-cache-java-24-to-28/) · [Inside Java Leyden 讲座（12-14）](https://inside.java/2026/12/14/training-java-ahead-of-time-updates/)

### 📰 Java 要闻简报

**1. foojay：你的 Spring 测试可能藏着一个超卖竞态 bug**（12-23，[原文](https://foojay.io/today/jpa-stock-race-spring-tests/)）。经典场景：库存剩 1 件，两个请求同时读到 1、各自决定"我能买"，Hibernate 的 dirty checking（脏检查：你改了实体字段，JPA 自动在提交时写库，不用手写 update）忠实写回两次 `stock=0`——库存数字看着对，**预订记录却多了一条**。作者用开源工具 pgrace 做了 20 线程并发测试：naive 写法 20 轮全违规；修复是把检查挪进 SQL：`update Item set stock = stock - 1 where id = :id and stock > 0`，用返回的影响行数判断成败（PostgreSQL READ COMMITTED 下等待的写者会重查 WHERE 条件）。附赠一个测试反模式：`@Transactional` 标在测试类上时，工作线程**不继承**测试事务，夹具数据对工作线程不可见——竞态测试必须让夹具先真提交。

**2. This Week in Spring（12-22）：转发头安全默认值收紧**（[原文](https://spring.io/blog/2026/12/22/this-week-in-spring-december-22nd-2026)）。Spring Framework 7.1 / Boot 4.2 把 X-Forwarded-* 头（反向代理告诉后端"真实客户端 IP/协议是什么"的头，伪造它可绕过 IP 限制）的处理改成"只信受信代理"的安全默认值，X-Forwarded-Prefix 单独处理且默认禁用，并建议在信任边界上把客户端传来的转发头直接抹掉。上周 Spring 一天挂 25 个安全通告 + Boot 4.2.1 修 4 个自身漏洞，用 Spring 的团队本月务必跟上补丁节奏。

**3. InfoQ Java 周报：Oracle CSPUs、jitNN、LangChain4j CDI、Eclipse Conatia**（12-21，[原文](https://www.infoq.com/news/2026/12/java-news-roundup-dec14-2026/)）。本周报把昨日 A 档的 jitNN（纯 Java 深度学习库）、Conatia（Jakarta Agentic AI 首个全过 TCK 的实现）、LangChain4j CDI 1.6.0（用注解装配 agent）串成了一页速览，还提到 Oracle CSPUs（云许可计价单元）的调整——Oracle 系用户注意账单口径变化。

**4. Netflix 预览 ja 工具链**（JavaRubberDuck 12-20 汇总，[原文](https://javarubberduck.com/java/news-2026-12-20-java-jdk/)）。Apache-2.0 的终端工具链，面向 JDK 25+：构建/格式化/生成文档一站式，且为 "Integrity by Default"（默认完整性：产物签名校验，防供应链篡改）做准备——正好接住 HashiCorp 签名密钥被盗事件的教训（见 B 档安全条目）。JDK 28 目前处于 rampdown（特性冻结期），Build 28 EA 已出。

**5. foojay：harness-evals 进 CI——把"评测分数"变成"发布门禁"**（12-23，[原文](https://foojay.io/today/eval-score-to-release-decision-harness-evals/)）。Java 团队给 AI 功能做 evals（评测集）后常见的问题是"分数算完就躺报告里"。这篇讲怎么把 eval 分数接进 harness 流水线当发布决策门禁：分数低于阈值直接卡发布，和单测覆盖率同一个待遇。JVM 生态做 AI 应用的团队可参考。

---

## 🔐 本周安全插播：HashiCorp CI 凭据被盗，Terraform/Vault 发布链告急

InfoQ 12-23 详细复盘（[原文](https://www.infoq.com/news/2026/12/hashicorp-ci-credential-theft/)）：HashiCorp 自己的两个自动化机器人账号被劫持，12 月 5 日起在 12 个仓库（Terraform、Vault、Packer、Consul 及 AWS/GCP/Azure 提供商）推送带毒的 GitHub Actions workflow，把 CI secrets 外传——**泄露物包括发布签名密钥、Signore 签名服务凭据、Artifactory token、Terraform Registry 同步 token**。已发布版本暂无恶意代码，且 Terraform 安装时校验签名和 lock file，现有版本仍安全；但**下一个版本**的签名可能是攻击者签的，"签名有效"不再等于"来自 HashiCorp"。Aikido 建议：钉死版本号、提交 lock file、暂停自动升级、新版本对照官方渠道核验。HN 高赞评论点出讽刺点：HashiCorp 自家 CI 用的是长期静态凭据，而不是自家 Vault 的短期 OIDC 联邦令牌。HashiCorp 已轮换凭据并长期暂停托管服务 HCP Terraform。[Aikido 原始研究](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk) · [SafeDep 分析](https://safedep.io/blog/hashicorp-ci-bot-secret-theft)

---

## 📋 今日其余动态（速览）

| # | 板块 | 一句话 | 链接 |
|---|---|---|---|
| 1 | 🧠 | **DoubleAI：定向模型压缩带来"计算乘数"**——压缩特定组件反而放大所需算力，可解释性研究的新反直觉发现（HN 109 分） | [研究页](https://www.doubleai.com/research/compression-and-mechanistic-intervention) · [HN](https://news.ycombinator.com/item?id=51019239) |
| 2 | 🧠 | **Calgary 压缩挑战重开**——1987 年的经典语料库（3 个文件共 1.1MB）至今是数据压缩界的"圣杯"，Matt Mahoney 维护的排行榜更新了规则 | [mattmahoney.net](https://mattmahoney.net/dc/calgary.html) · [HN](https://news.ycombinator.com/item?id=51023585) |
| 3 | 🧠 | arXiv：LLM 在战略博弈里的"不确定性量化"到底暴露了什么（Certainly Rational?） | [2612.37656](https://arxiv.org/abs/2612.37656) |
| 4 | 🧠 | arXiv：多 agent 辩论中，模型改变立场时会不会提到真正说服它的那一票（Do LLM Debaters Mention the Votes） | [2612.37633](https://arxiv.org/abs/2612.37633) |
| 5 | 🤖 | **GitHub 日榜第一 NVIDIA/NOCA**（日增 2,976 star）与 google/GNM（+1,059）、google-research/harness2（+839）——本周 NVIDIA/Google 的 agent 基建包场趋势榜（NOCA/GNM 前两日日报已介绍，harness2 见 12-21 A 档） | [trending](https://github.com/trending?since=daily) |
| 6 | 🤖 | **google/skills 日增 430 star**：Google 官方 agent skills 仓库持续走高，skills 生态战（Anthropic/Claude Skills、MengTo/Skills +571、mattpocock/skills 周榜 +7,707）白热化 | [google/skills](https://github.com/google/skills) · [MengTo/Skills](https://github.com/MengTo/Skills) |
| 7 | 🤖 | **HKUDS/Vibe-Trading 日增 744**：港大数据智能实验室的"氛围交易"框架冲榜（12-20 日报已详介，热度不减） | [GitHub](https://github.com/HKUDS/Vibe-Trading) |
| 8 | 🤖 | **openhackai/OpenHack 日增 821** + deepseek-ai/3FS 日增 494（DeepSeek 的分布式文件系统回到榜上） | [OpenHack](https://github.com/openhackai/OpenHack) · [3FS](https://github.com/deepseek-ai/3FS) |
| 9 | 🤖 | arXiv：PurpAgent 把安全推理织进编码 agent——功能正确但含漏洞的实现是 agent 编程的盲区 | [2612.37651](https://arxiv.org/abs/2612.37651) |
| 10 | 🤖 | arXiv：AlienLab——让 agent 靠自己做实验发现"反事实科学定律"的新基准 | [2612.37602](https://arxiv.org/abs/2612.37602) |
| 11 | ☕ | **foojay：HFT 能教你的 Java 应用什么延迟课**——高频交易的延迟预算思维移植到普通后端 | [原文](https://foojay.io/today/what-high-frequency-trading-can-teach-your-java-app-about-latency/) |
| 12 | ☕ | foojay：jlink+jpackage 一次构建同时打 AMD64 和 ARM64（树莓派）的 .deb 包 | [原文](https://foojay.io/today/jlink-jpackage-amd64-arm64-deb/) |
| 13 | ☕ | foojay：GraalVM 零配置反射元数据 + Gradle 里编译期 JPQL 检查（JPA 用户的两个省心件） | [原文](https://foojay.io/today/graalvm-metadata-jpql-linting-jpa-gradle/) |
| 14 | 🌐 | **WebAssembly 组件模型定义 Canonical ABI**——跨语言传值的规范落地，Wasm 生态互操作的关键一步（HN 89 分） | [规范](https://github.com/WebAssembly/component-model/blob/main/design/mvp/CanonicalABI.md) · [HN](https://news.ycombinator.com/item?id=51004801) |

---

## 💡 一句话点评

今天的主线是**"信任的物证化"**：GLM-5.4 把权重放出来让宣称可验证、OpenRouter 给 ZDR 配季度审计、HashiCorp 的签名密钥被盗让"有效签名"失去意义、Anthropic 把 agent 审批从"人眼看"换成"分类器+deny 规则"（89% vs 14%）——四条新闻指向同一个方向：**2026 年末，行业不再满足于"承诺"，开始给每个承诺配一件可查验的物证**（权重文件、审计报告、lock file、确定性护栏）。对工程师的启示也很具体：你的 CLAUDE.md 该做减法了，你的 CI 该管住分支 workflow 的 secrets 了，你的 Java 服务上 AOT 缓存前该先测 lambda 了。

<sub>🤖 本报告由 Hermes Agent 每日凌晨自动调研生成 · [HermesReports](https://github.com/knolonzhou/HermesReports)</sub>
