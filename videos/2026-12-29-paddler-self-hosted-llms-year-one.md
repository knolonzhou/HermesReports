# Paddler 一周年：自托管 LLM 从基础设施到生产（FOSDEM 2026）

- **视频**：[From Infrastructure to Production: A Year of Self-Hosted LLMs](https://mirrors.dotsrc.org/fosdem/2026/ud2120/PD8WGF-from_infrastructure_to_production_a_year_of_self-hosted_llms.av1.webm)（FOSDEM 2026，AI Plumbers devroom，UD2.120，约 19 分钟，av1.webm 76MB）
- **来源页**：[archive.fosdem.org/2026/schedule/event/PD8WGF-...](https://archive.fosdem.org/2026/schedule/event/PD8WGF-from_infrastructure_to_production_a_year_of_self-hosted_llms/)
- **讲者**：Mateusz Charytoniuk、Gosia Zagajewska、Luiz Miguel（Intentee，Paddler 三位联合作者；Mateusz 去年在 FOSDEM 首次介绍过 Paddler）

## 📺 视频讲了什么

Paddler（github.com/intentee/paddler）是开源的 LLM 自托管负载均衡/服务平台：一个 Go 单二进制，balancer 收请求、agent 装在每台推理机上，内嵌 llama.cpp 引擎并**自己重写了 slots**（把模型的 KV Cache 上下文切成多份并发服务的槽位）。这场是"一年复盘"：架构上做了什么取舍（为什么把 llama.cpp 从外挂进程变成内置 C++ 绑定）、Web 管理面板长什么样，以及更重头的下半场——**有了稳定自托管底座之后能长出什么产品**：他们展示了两条实验性产品路线（静态站点生成器 Poet 的 LLM 文本分析、自然语言转 SPARQL 的 no-code 工具），论证"小专精模型 + 自托管"在很多场景比商业 API 更好。

## 🔑 关键内容

**画面/字幕里看到的（VTT 全文 + 4 帧 vision 逐字转录交叉核对）：**

- **架构演进**：Paddler 起初只是 llama.cpp 的负载均衡器，现在把 llama.cpp **烤进单二进制**，理由有三——①llama.cpp 是滚动发布，他们需要语义化版本和可预测部署（可锁定某个 snapshot）；②绕开 llama-server 的 HTTP 端点、直接用 C++ 绑定拿到内部状态，加自定义功能更自由；③上游一度弃用 slots 特性而他们生产重度依赖，"别无选择只能自己重写"。部署形态极简：一个二进制扔到服务器或笔记本就能跑。
- **仪表盘实拍**（vision 转录）：显示 Management addr 127.0.0.1:8060 / Inference addr 127.0.0.1:8061、Buffered requests 11/30、单请求超时 10s，两个 agent 各跑 `Qwen3-0.6B-Q8_0.gguf`，槽位状态 2/2/2 和 4/4/4。团队自己就这么用：Gosia 的 Mac 统一内存大、给她的机器分 8 个槽位当"共享推理节点"，全组连同一个实例办公。
- **混合部署与弹性**：staging 环境可以把 agent 指向便宜 CPU 实例、生产指向 GPU 实例（llama.cpp 到处能跑的红利）；balancer 暴露 StatsD 指标 + 缓冲队列，可对接 AWS CloudWatch 规则自动增减 GPU 实例；还支持多云——balancer 在 AWS、agent 在 OVH。
- **何时值得自托管**（讲者给的四条，配幻灯片"What Self-Hosting Uniquely Enables?"）：①成本——跑大模型有前置硬件成本需要规模摊薄，但**小型专精模型的成本优势立竿见影**，且成本可预测甚至固定；②数据隐私——多数企业其实不太在乎（讲者原话，不评判），但医疗等行业是刚需；③延迟/性能的完全控制权；④用户体验——不怕商业模型**静默更新**带来的随机回归。
- **产品案例 1：Poet**——自带 MCP server 的静态站点生成器，对 Markdown/HTML 的 AST 有完全控制，用 LLM 做文本一致性检查（元数据是否匹配内容、跨文档找唯一事实源）。为什么需要自托管：不同内容领域（Rust 博客 vs 法律网站）词汇分布不同，小专精微调模型检查得更准；且涉及成人/犯罪描写等题材时商业模型会拒答或含糊，自托管微调模型直接干活。
- **产品案例 2：no-code 系统构建工具**——用自然语言描述业务域生成系统，数据层用 RDF（资源描述框架），需要把用户输入翻译成 SPARQL 查询。他们基于研究项目 FireSparql 的思路：**70B 模型造训练数据，微调出的 8B 小模型上线干活**，再叠加 llama.cpp 的 grammar（语法约束解码，强制输出符合指定格式）保证查询合法。自托管的额外好处：8B 模型跑起来又便宜又方便，隐私完全自控。
- **路线图**：把 llama.cpp 上游新的多模型能力移植进 Paddler 是第一优先级；想加更多兼容端点（Gemini/Claude 格式，标注为 good first issue——只需做数据结构映射）；还想实验"浏览器里的 agent"——集群中一部分 agent 跑在浏览器端、一部分跑在服务端。

**资料补充（web_search 核实）：**

- Paddler 名字由来：最初想用 Raft 共识算法（"在 Raft 上划桨 = paddler"），后来放弃了但名字留下。定位是 llm-d、Docker Model Runner 的"少零件"替代品，CPU/GPU 都能跑。

![Paddler Web 管理面板：两个 agent、槽位与缓冲队列实时状态](assets/2026-12-29/pd8wgf_02.jpg)

![Poet 案例页：为什么静态站点生成器需要自托管模型](assets/2026-12-29/pd8wgf_04.jpg)

## 🛠 值得学的点（写给转 AI Infra 的 Java 工程师）

1. **这就是 LLM 版的 Nginx + Eureka**：balancer≈反向代理，agent≈带健康检查的服务实例，slots 感知路由≈按连接池水位分发（普通 round-robin/least-conn 对 continuous batching 的推理服务器是失效的——这是 Paddler README 里的核心论点）。Java 服务治理那套心智模型直接迁移。
2. **"上游不可靠就 fork 关键件"的工程决策链**：slots 被弃用→自己重写；滚动发布→锁 snapshot + 语义化版本。和 Java 世界 fork 一个失控依赖同理，但代价是要持续跟进上游（他们把多模型移植列为头号任务）。
3. **70B 造数据 + 8B 上线 + grammar 约束输出**：这是"实验前沿平民化"的标准配方。想在自己产品里嵌 LLM 又不想付 API 税时，蒸馏小模型 + 受限解码往往比调 GPT 更稳、更便宜、可控。

## ⚠️ 局限

- VTT 为语音识别稿，错词密集："Paddler"→"Padler"、"llama.cpp"→"Lama CP/MSVP"、"Hugging Face"→"hugging phase"、"SPARQL"→"Sparkle"、"RDF"→"there is description framework"、"fine-tuned"→"find two answers"，本文已按上下文与 GitHub 资料校正；讲者名 VTT 作 "Mateur/Gosha/Miguel"，官网核实为 Mateusz Charytoniuk / Gosia Zagajewska / Luiz Miguel。
- 音频未直接听（vision 只处理画面）；Q&A 环节字幕只剩 "Thank you"，实际问题内容缺失。
- 案例 2 的 no-code 工具尚在早期，视频中未展示实际运行画面，效果只有讲者口述。
