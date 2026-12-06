# AI 当代码评审员 + 硬件在环测试：Gerrit/Jenkins 流水线实战

- **视频**：[CI/CD with Gerrit, AI-Enhanced Review, and Hardware-in-the-Loop Testing in Jenkins Pipelines](https://mirrors.dotsrc.org/fosdem/2026/h2213/89X8KV-cicd_with_gerrit_ai-enhanced_review_and_hardware-in-the-loop_testing_in_jenkins_.av1.webm)（FOSDEM 2026，Testing & Continuous Delivery devroom，H.2213，约 27 分钟）
- **来源页**：[fosdem.org/2026/schedule/event/89X8KV](https://fosdem.org/2026/schedule/event/89X8KV-cicd_with_gerrit_ai-enhanced_review_and_hardware-in-the-loop_testing_in_jenkins_/)
- **讲者**：Michael Nazzareno Trimarchi（Amarula Solutions，嵌入式 Linux 老兵，Linux 内核 scheduler/U-Boot NAND 子系统维护者）

## 📺 视频讲了什么

一场面向开源嵌入式团队的"CI 全家桶"实战分享，核心是两件事：一是把 LLM 塞进 Gerrit 代码评审流程（AI 像一个真实的评审用户一样读 diff、提意见、投票、回答追问）；二是用 Labgrid 管理远程实体开发板，让 Jenkins 流水线在固件合并前先在真机上跑测试（HIL，Hardware-in-the-Loop）。再加一个 Explain Error 插件用 AI 翻译晦涩的构建失败日志。

## 🔑 关键内容

**画面里看到的：**

- **ReviewAI Gerrit 插件**（amarula/reviewai-gerrit-plugin）架构图：Gerrit 收到评论或 `@gpt` 命令 → 触发 ReviewAI Plugin → 双向连 ChatGPT/Gemini/Ollama（本地模型也行）。AI 以"虚拟 Gerrit 用户"身份活动：真实截图里 `gpt` 用户投了 `Code-Review -1`，指出 commit message 不合模板、`dma_configure()` 缺 NULL 检查；开发者在代码行内追问"这个空指针怎么正确处理"，AI 回复带代码块的方案。支持按文件扩展名/作者/组/topic 过滤哪些提交需要 AI 评审。
- **Labgrid 架构**：Python 库，三个概念——Targets（被测设备）、Resources（串口/电源等）、Places（设备在实验室的物理位置）；Exporter–Coordinator–Client 三组件用 gRPC 通信，自带资源锁（两个 job 不会抢同一块板子）。YAML 声明设备，pytest fixture 里 `target.get_driver("ShellDriver")` 拿到串口 shell 跑断言。
- **真实流水线截图**：unit test pipeline 从 Repo sync → Build firmware → Check Formatting/memcheck/Unit tests 全绿；硬件测试 pipeline 跑 Ethernet/WiFi/Video tests，其中 `Device imx28` 环节被 skip 也有明确标记。
- **Explain Error 插件**：构建失败时点"Explain Error"按钮，LLM 读 console 日志给出人话解释和修复建议，支持 OpenAI/Gemini/Ollama，还能用 regex 先去噪再喂给模型。
- **测试策略页**：changeset 每次提交自动测；merge 后 QA topic build；保证 bisectability（每个提交都可构建可二分）；topic build 类似 PR——整个变更集一起验证。

**资料补充：**

- Gerrit 是 Google 主导的代码评审系统（Android/AOSP 就用它），投票语义 `Code-Review +2/-2`、`Verified +1/-1`；Jenkins 的 Gerrit Trigger 插件监听这些事件自动跑构建。
- Warning-NG 插件把 SonarQube/CodeChecker/Valgrind 等静态分析结果聚合成统一质量门，讲者是插件贡献者。
- ReviewAI 插件的 roadmap：读仓库里的 `ai-instructions.md` 定制评审风格、界面内一键应用 AI 建议、接入新的 Gerrit AI API。

![ReviewAI 插件架构：Gerrit 评论触发，双向连接多种 LLM](assets/2026-12-07/reviewai-workflow.jpg)

![unit test 流水线全绿截图](assets/2026-12-07/unit-test-pipeline.jpg)

![Labgrid 架构图：Exporter-Coordinator-Clients](assets/2026-12-07/labgrid-architecture.jpg)

## 🛠 值得学的点

1. **AI 评审的工程化姿势**：不是把 diff 贴给 ChatGPT 那么简单——过滤规则（哪些文件/作者/topic 需要 AI 看）、以虚拟用户身份参与投票、保留交互历史做上下文，这套设计和企业里落地 AI code review 的难点完全对应。Java 团队用 Gerrit 的话可以直接抄这个插件。
2. **Labgrid 的"资源锁 + 远程真机"模式**值得借鉴：任何需要独占物理/昂贵资源的测试（GPU 集群、加密机、真机矩阵）都是这个套路——声明式资源清单、gRPC 协调器、pytest 集成，比自己在 K8s 上手搓 device plugin 轻得多。
3. **Explain Error 是"AI 帮人读日志"的最小可行产品**：regex 去噪 → LLM 解释 → 修复建议，三步就能给自家 Jenkins 加一个，对新人排查构建失败的效率提升立竿见影。

## ⚠️ 局限

- 视频理解基于画面抽帧，**音频未覆盖**（讲者口述细节和 Q&A 缺失）；截图中的 Gerrit/Jenkins 界面小字（具体 diff 内容、日志文本）未能逐字还原。
- 无现场 live demo，所有演示都是生产系统的静态截图；Labgrid 的 YAML/pytest 代码只展示了片段，完整配置需查 GitHub 仓库。
