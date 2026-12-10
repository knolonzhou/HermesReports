# 实时语音 AI Agent 简史（FOSDEM 2025 RTC）

- **视频直链**：https://video.fosdem.org/2025/k3601/fosdem-2025-6180-a-long-short-history-of-realtime-ai-agents.mp4
- **来源页面**：https://fosdem.org/2025/schedule/event/fosdem-2025-6180-a-long-short-history-of-realtime-ai-agents/
- **讲者**：Rob Pickering（40+ 年实时通信/网络软件老兵，Aplisay 框架作者）
- **时长**：约 11 分 07 秒（FOSDEM 2025-02-01，Room K.3.601，Real Time Communications track）
- **幻灯片 PDF**：https://archive.fosdem.org/2025/events/attachments/fosdem-2025-6180-a-long-short-history-of-realtime-ai-agents/slides/238234/FOSDEM25_pvyqr8e.pdf

## 📺 视频讲了什么

一句话：怎么搭一个能接电话、能进浏览器的**开源语音 AI Agent**。讲者用自己做的 Aplisay 框架串起一条"进化史"——2023 年只能把 STT（语音转文字）+ LLM + TTS（文字转语音）三段拼成流水线（pipeline），延迟高、每步都可能出错；2024 年 OpenAI 发布 GPT-4o 实时语音后风向变了，开源的 Fixie.ai Ultravox 也带来了"端到端语音到语音"模型，架构从"三段接力"升级成"实时音频模型 + 多种接入 worker"。全程靠幻灯片架构图和真实 JSON/React 代码讲，没有空谈。

## 🔑 关键内容

**以下均来自视频画面识别（bl vision describe + 本地截帧核对）：**

1. **2023 年的老架构**（01:11 架构图）：左边一堆模型（OpenAI GPT、Google、Anthropic、Llama/Mistral/Gemma，画面标 "**15 Models**"），SIP Carrier 经 STT/TTS 接到 **Jambonz**，再和模型一起汇入中央 **aplisay**（标 "**One infrastructure**"），最后连到业务 API。核心思想是"把一堆碎片化能力收敛成一套统一基础设施"。
2. **转折点 "Then this happened…"**（02:27）：直接放 OpenAI "Spring Update" 发布会画面（GPT-4o 实时语音 demo），下一页引出开源替代 **Fixie.ai Ultravox**。
3. **新架构 "Adding Realtime Audio Models"**（04:26 架构图）：左列 Text Models / STT,TTS / RT Models 三类能力，中列四种 worker——**Jambonz Worker、Livekit Worker、Ultravox Worker、Livekit RT Worker**，外加一个浅蓝的 "**The Next Thing**"（暗示可插拔扩展），右接 **SIP Carrier / WebRTC Client**，底部黑色 "Agent Definition" 代码块用箭头接入整套体系。
4. **Agent 就是一段 JSON**：画面里的 `Robo EMF` agent（曾部署在 EMF2024 现场）用 `"modelName":"openai/gpt-4o"`、`"voice":"google/en-GB-Neural2-F"`，靠 `"implementation":"rest"` 的 `get_villages`/`get_schedule` 函数调 EMFCamp 的 API。
5. **函数调用 demo**：Aplisay playground（llm.aplisay.com）表单里配 `get_weather` → open-meteo 天气 API；`Presentation` agent 用 `"modelName":"ultravox/fixie-ai/ultravox-700"`、`"voice":"ultravox/Emily-English"`，让语音 AI "Emily" 当联合讲者读幻灯片备注，client 端函数是 `get_current_slide`/`get_next_slide`。
6. **前端集成**：一个 `<AplisayWidget clientFunctions={{get_current_slide, get_next_slide}} … />` React 组件就把语音 agent 嵌进网页。

![Voice AI is cool / Open Source Voice AI is coolerer](assets/2026-12-11/rt-agents-voice-ai-cool.jpg)
![2023 老架构：15 Models → One infrastructure](assets/2026-12-11/rt-agents-2023-architecture.jpg)
![新架构：Realtime Audio Models + 多种 Worker](assets/2026-12-11/rt-agents-rt-models-architecture.jpg)
![Aplisay playground 配置 get_weather 函数调用](assets/2026-12-11/rt-agents-function-call-form.jpg)

## 🛠 值得学的点（写给想转 AI Infra 的 Java 工程师）

1. **语音 AI 的架构范式转移**：从 STT→LLM→TTS 三段串联（每段加延迟、加错误）到端到端 speech-to-speech 模型，本质和"多个微服务串行调用 → 单一融合服务"是同一回事。做 Infra 的人要意识到：**模态融合的端到端模型正在吃掉流水线**。
2. **Worker + Agent Definition 的抽象层**：aplisay 把 Jambonz(SIP)、LiveKit(WebRTC)、Ultravox(实时语音模型) 全藏在一套统一 JSON 定义和可插拔 worker 背后——这就是 Spring 的"声明式配置 + 多实现"思路搬到语音 AI，Java 工程师可直接借鉴。
3. **Function calling 是 agent 接业务的唯一正道**：无论语音还是文字，agent 的"能力"都来自 REST 函数调用（get_weather、get_schedule）。这和我之前读的 vLLM tool use、Llamagator 完全一致——**语音只是另一种 I/O 模态，底层永远是 LLM + tools**。

## ⚠️ 局限

- 讲者本人在 schedule 页注明 "The talk recording didn't work out to great"。录像基本是**投影幕录屏 + 会场画中画**，讲者口头讲解音频几乎不可用，我的理解全部基于幻灯片文字/架构图/代码 + 官方幻灯片 PDF 交叉核对，现场口述的细节、玩笑、demo 实况未能捕获。
- "Lets hand over to Emily" 那段语音 agent 现场 demo 应是实时 WebRTC 通话，录屏里没清楚录到画面。
