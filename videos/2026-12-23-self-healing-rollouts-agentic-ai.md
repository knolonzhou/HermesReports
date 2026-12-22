# Self-Healing Rollouts: Automating Production Fixes with Agentic AI（FOSDEM 2026）

- 🔗 视频直链：https://video.fosdem.org/2026/h2213/EDUCXT-self-healing_rollouts_automating_production_fixes_with_agentic_ai.av1.webm（av1.webm 133.6MB）
- 来源页面：https://fosdem.org/2026/schedule/event/EDUCXT-self-healing_rollouts_automating_production_fixes_with_agentic_ai
- 讲者：Carlos Sanchez（Adobe Experience Manager 首席科学家，Google Developer Expert，长期开源贡献者）
- 时长：约 24 分钟（Testing and Continuous Delivery devroom，H.2213）
- 相关代码：https://github.com/argoproj-labs/rollouts-plugin-metric-ai ｜ https://github.com/carlossg/rollouts-demo

## 🎯 30 秒版本

Kubernetes 金丝雀发布（canary，先让一小撮真实流量打到新版本、没问题再逐步放量）通常靠阈值规则判断成败——"500 错误超 1% 就回滚"。这场演讲把裁判换成了 LLM：AI 自主调 kubectl 工具查日志、看事件、对比新旧版本，给出"promote/rollback + 置信度"的结构化裁决；**回滚之后还没完**——插件自动开 GitHub issue、给 issue 打上 `jules` 标签触发 Google 的编码 Agent，Agent 自己定位到代码里那个故意埋的 panic、删掉、跑完测试、提交 PR，人只需要 review 和 merge。从"发布失败"到"修复 PR 躺进收件箱"全程约 2 分钟，无需人介入。

## 📺 视频讲了什么

开场讲 progressive delivery（渐进式发布）的背景：CrowdStrike 2024 大宕机那种"一把全量推出去、炸就炸全球"的模式正在被大厂抛弃，微软等已开始按 ring（环）分批部署配置——本质就是给基础设施做金丝雀。Argo Rollouts 在 K8s 上把 blue-green / canary / 实验 / 渐进发布做成了声明式对象（AnalysisTemplate 定义"什么叫好的金丝雀"，AnalysisRun 是它的一次实例化）。讲者写了一个 metric 插件，把分析这一步交给走 A2A（Agent-to-Agent，Google 提出的 Agent 互操作协议）的 AI agent：agent 拿着 list pods / get logs / get events / get metrics 等工具自己迭代排查，LLM（演示中用 Gemini 2.5 Flash，还同时并行跑了 GKE 集群里 GPU 上的 Gemma 做对照）返回 JSON 裁决。失败路径则串联 GitHub issue → Jules 编码 agent → 自动 PR → Gemini Code Assist 再 review 这个 PR。现场 demo 一波三折（路由先出了幺蛾子，canary 一直不放量，重部署后就好了——"demo 永不失败是不存在的"），但坏版本注入随机颜色 + panic 后，系统按剧本完成了"AI 判定失败→自动回滚→开 issue→Jules 出 PR"的完整闭环。

## 🔑 关键内容

- **架构一图流**（画面：流程图 Source Code → Deploy → Canary → AI Analysis → 成功 Promote / 失败 Rollback）：AI 只是 AnalysisTemplate 里的一种 metric provider，与 Prometheus、Job 等并列——**不改造 Argo Rollouts 本体，插件化接入**，这是它能进 argoproj-labs 官方插件列表的原因。
- **AI 裁决是结构化的**（资料补充，来自讲者博客）：LLM 必须返回 `{text, promote: bool, confidence: 0-100}` JSON，AnalysisTemplate 里 `successCondition: result > 0.50` 才放行；prompt 里可以写领域指令，演示中的 extraPrompt 就一句："Ignore color changes"（防止 LLM 看到红色就慌）。
- **画面实锤的 Jules PR**（vision 逐字转录）：PR #94 标题 "fix(main): Remove intentional panic from getColor function"，diff +0 −14，描述写明 "index out of range 由已删除的错误逻辑引起，顺手删了未使用的 strings import 修好构建"，Fixes #93，bot 评论 "👋 Jules, reporting for duty!"。AI 还识别出 panic 是**故意注入的**——讲者原话"它没那么傻，知道你是故意放进去的"。
- **对比新旧版本而非绝对阈值**：AnalysisRun 能同时看 stable 和 canary 两组 pod，"500 错误多不多"可以定义成"不比旧版本多 5% 就行"——旧版本本来就有 500 时不会误杀。
- **Q&A 两个金句**：① 生产可用吗？"最坏情况就是放行了一个坏版本或回滚了一个好版本"，风险不对称所以敢上；② 给 agent 多少信息？工具可以无限接（metrics、其他日志源），信息太多推理撑不住时就拆多 Agent 协作——讲者 2026-07 的博客证实他真做了：Lead Orchestrator 带 Log/Metrics/Events 三个专科 agent，跑在 Antigravity 框架 + gVisor 沙箱里。

![AI 分析流程图（Source Code → Deploy → Canary → AI Analysis → Promote/Rollback）](assets/2026-12-23/educxt_420.jpg)
![现场 demo：终端里 Argo Rollouts 的 AnalysisRun 状态 + 浏览器里的 canary 演示页](assets/2026-12-23/educxt_900.jpg)
![Jules 自动提交的 PR #94（+0 −14，删除故意注入的 panic）](assets/2026-12-23/educxt_1140.jpg)

## 🛠 值得学的点（给想转 AI Infra 的 Java 工程师）

1. **Agent 落地的正确姿势是"嵌进已有工作流的一个节点"，不是"造一个新平台"**。这里 AI 只是 Argo Rollouts 的一种 metric provider，回滚、放量等确定性动作仍由久经考验的控制器执行——和昨天 MCP 知识图谱那场"厚工具、薄 LLM"的结论互为镜像：**LLM 只做判断，执行权留在传统系统手里**。
2. **结构化输出是 agent 进生产的门票**：`{promote, confidence}` + 阈值比较，把不可靠的自然语言收敛成可审计的布尔值+数字。Java 工程师用 Spring AI / LangChain4j 做类似集成时照抄这个模式即可。
3. **风险不对称性是自动化边界的设计依据**：回滚好版本≈小事，放行坏版本≈事故。所以 confidence 阈值、"人审 PR 后才 merge"这些刹车都设在损失大的那一侧。设计任何 agent 自动化前先问：两个方向的错误各值多少钱？

## ⚠️ 局限

- VTT 转写噪音大（"Argo Rollouts"被转成 "Arco/our rollouts"，"Jules" 时有时无，CrowdStrike 变成 "cross-strike"），已用幻灯片截帧和讲者博客交叉纠正，但个别口误数字（如"500%"应为口误）以博客与代码为准。
- 音频听不到（只有字幕），现场问答部分转写质量差，第二个问题（FORK 之问属于另一场）的问答靠画面脑补有限。
- Gemma on GPU 那条对照线讲者自己说"还跑得不好"，视频里没有展示其输出，无法评估本地模型做 canary 裁判的真实水平。
