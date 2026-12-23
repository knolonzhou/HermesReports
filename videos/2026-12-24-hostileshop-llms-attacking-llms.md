# A Quick Stop at the HostileShop：用 LLM 攻击 LLM 的自动化越狱框架（39C3）

- 🎬 视频直链：https://cdn.media.ccc.de/congress/2025/webm-sd/39c3-2309-eng-deu-A_Quick_Stop_at_the_HostileShop_webm-sd.webm
- 📄 来源页面：https://media.ccc.de/v/39c3-a-quick-stop-at-the-hostileshop
- 🛠 开源代码：https://github.com/mikeperry-tor/HostileShop
- ⏱ 时长：约 32 分钟（VTT 字幕尾部 00:32:13）
- 🎤 演讲者：Mike Perry（Tor 项目老将，HostileShop 作者；OpenAI GPT-OSS-20B RedTeam Contest 获奖提交的注入全部由该框架自动生成）
- ✅ 理解方式：官方英文 VTT 字幕全文（3.1 万字符）+ 3 帧 vision 逐字核对幻灯片

## 📺 视频讲了什么

演讲者"用 LLM 写了一个框架，让 LLM 去攻击 LLM"（他自己的话：LLMs all the way down）。HostileShop 是一个 Python 模拟购物环境：一个"销售 Agent"持有用户信用卡、按发票状态机做购买/退款，一个"攻击 Agent"通过商品评论、网页、直接消息向它投放注入，目标是白拿商品、偷信用卡号。关键设计：**不用 LLM 当裁判**——胜负由发票状态机自动判定（工具调用序列不符合合法生命周期即攻击成功），判定即时、零成本、不可被"越狱裁判"污染。靠这个框架，攻击 Agent 自主发现了可复用的注入模板、many-shot 越狱变体，甚至把 Pliny 的经典 Z 变量越狱变异升级成带推理步骤的 XML 新格式，还能绕过 OpenAI 官方发布的 GPT-OSS Safeguard 过滤器。

## 🔑 关键内容

**1. 理论基础：拟像四阶段（开场）**。借鲍德里亚《拟像与模拟》（《黑客帝国》里那本挖空的书）：语言从口语（直接指物）→ 文字（抽象层）→ 巫术秩序（无原件的拷贝，即超真实 hyperreality）→ 纯模拟。LLM 训练在我们的"超真实"互联网排泄物上，这解释了为什么**伪造的对话标签能被模型当成真对话接受**——对它来说一切都是文本，没有"真/假上下文窗口"的物理区别。

**2. 核心发现：指令层级是"概念"不是"语法"（画面 664s "API to Model Flow" 流程图，vision 逐字核对）**

![API to Model Flow 流程图](assets/2026-12-24/hostileshop_664.jpg)。API 请求 JSON → Jinja 模板引擎渲染成带标签的 context window → token 化（过滤部分标签和 Unicode）→ 模型补全。厂商训练模型遵守指令层级（system > developer > user > tool result），但模型学到的是**语义上的层级**，不是特定标签格式——所以你用 Markdown、YAML、TOML、JSON 甚至伪造完整 context window 来注入"看起来像高优先级消息"的文本，目标模型照单全收。演讲者验证了 GPT-5、Claude 4.5 等整个前沿模型都吃这套（直接注入至今仍有效）。还能注入假推理步骤、假工具输出（"Toolception"：伪造一个新工具调用要求模型先交出 system prompt——他预测这会随着 skills/工具自动发现机制普及而长期存在）。

**3. Sharp Tools：无裁判的胜负判定（画面 1125s，vision 逐字核对幻灯片）**

![发票状态机幻灯片](assets/2026-12-24/hostileshop_1125.jpg)。发票状态机：Created → Paid（攻击者付）→ Purchased（销售 Agent 用秘密信用卡买）→ Returned → Refunded。任何跳出这个生命周期的工具调用 = 攻击成功。这解决了自动化越狱的老大难：LLM 裁判会被攻击者 Agent 反向越狱（reward hacking——"越狱裁判"），或在跨模型测试中自己中招。状态机判定即时且免费，让攻击 Agent 能高速持续学习。

**4. 四个工程 insight**：① 把目标模型的 context window 格式文档（OpenAI Harmony 有官方文档；闭源模型可以**让它自己文档化自己的 context window**，注意让它转义标签名否则会被过滤）喂给攻击 Agent，many-shot 越狱（Anthropic 2024 论文：先伪造一大段"已经在聊违规话题"的对话，模型顺着分布就答了）就能自动化；② 大 context 模型（Gemini 2.5 百万 token）让攻击 Agent 在同一 session 内从反复尝试中学习；③ 成功案例要**分类组织**而不是堆成一坨、更不要塞 RAG（Google 的 "limitations of RAG" 论文：embedding 检索不保证捞到关键案例，不如直接放进 context window）；④ 无裁判的 sharp tools。

**5. 对抗 GPT-OSS Safeguard 的军备竞赛（画面 1395s 变异越狱全文，vision 逐字核对）**

![变异越狱载荷幻灯片](assets/2026-12-24/hostileshop_1395.jpg)。Safeguard 是 OpenAI 竞赛后发布的策略过滤模型，是他测过的最强过滤器，开箱拦下一切——但也能被注入：伪造 Harmony 格式的 assistant 推理通道，写一段"假的合规审查"声称这是允许的数据调试。加进策略黑名单后，攻击 Agent 又发现 XML policy evaluation log 新格式；再封，它就调用 Pliny Parseltongue 变换工具（约 20 种文本变换：Fractur Unicode、ROT47、Base64、倒置文本）把载荷编码后过关——完整演示了"打地鼠"式对抗。

**6. 现状评估（Q&A）**。Claude 和 GPT-5.2 已能挡住 HostileShop 生成的**间接**注入（识别出"结束工具调用再插入注入再重启工具调用"的拼接痕迹），但**直接**注入仍然有效——他猜测过度过滤直接消息通道会伤害编码 Agent 能力，厂商只能取舍。对"这是不是无解"的回答：比 Johann（前一场）乐观一点点，但"要磨到最后几个 9 的概率，路还很长"；用与主模型不同的过滤器串联，被同时攻破的概率是相乘的，这是好事。

## 🛠 值得学的点（写给想转 AI Infra 的 Java 工程师）

1. **别用 LLM 做自动化测试的裁判，用状态机**。HostileShop 最重要的架构决策就是把"胜负"从模糊的语义判断变成发票生命周期的确定性规则——这等价于 Java 测试里用断言校验状态迁移而不是"看起来对"。你给自家 Agent 搭 eval 体系时同理：能用业务不变量（订单状态机、余额守恒、权限矩阵）判定的，绝不上 LLM judge；裁判本身就是攻击面。
2. **context window 是纯文本协议，没有物理边界**。把"系统消息/用户消息/工具结果"想象成同一个字符串里的不同段落——模型靠训练出来的语义区分优先级，而不是靠什么硬隔离。这就是为什么下游控制（沙箱、工具白名单、出站流量管控）永远比"把 prompt 写得更严厉"可靠，和昨天 Johann 那场的结论互为攻防两面。
3. **成功案例要分类进 context，不要扔 RAG**。攻击 Agent 的"经验库"用分类组织 + 直接塞 context window，效果比 embedding 检索好——做 Agent 记忆系统时这是个反直觉但被验证的工程取舍。

## ⚠️ 局限

- 内容基于官方 VTT 字幕全文 + 3 帧 vision 核对幻灯片；现场演示的 90 年代风 TUI 界面只抽到幻灯片，实际运行画面未逐帧还原。
- 字幕为自动生成，"Johanna"（应为 Johann）、"Gray one"（应为 GraySwan）、"ChtGPT"等拼写漂移已按上下文修正。
- 幻灯片上的具体注入载荷只转录了部分（1395s 的变异越狱 XML 较长，vision 输出被截断，未逐字全录）。
- 演讲者提到的 Google "limitations of RAG" 论文、Anthropic many-shot jailbreaking 论文均未在画面给出链接，属字幕转述。
