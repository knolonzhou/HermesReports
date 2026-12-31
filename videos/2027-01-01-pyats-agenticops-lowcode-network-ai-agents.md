# n8n + Ollama + pyATS MCP：用低代码工作流搭一个"会审批的网络运维 AI Agent"

- **视频直链**：https://mirrors.dotsrc.org/fosdem/2026/h1302/7HCJGS-drag_drop_and_deploy_low-code_ai_agents_for_network_ops.av1.webm（~98MB，av1.webm）
- **来源页面**：https://fosdem.org/2026/schedule/event/7HCJGS-drag_drop_and_deploy_low-code_ai_agents_for_network_ops/
- **项目仓库**：https://github.com/ponchotitlan/pyATS-loves-agenticops（全部 n8n workflow + MCP server 开源）
- **演讲人**：Alfonso "Poncho" Sandoval Rosas（Cisco DevNet Developer Advocate，常驻里斯本）
- **时长**：约 20 分钟（FOSDEM 2026，H.1302 网络 devroom）

## 📺 视频讲了什么

Cisco 的开发者布道师现场演示了一套完全开源的 "AgenticOps"（用 AI Agent 自动化运维）网络运维栈：**Ollama**（本地跑 LLM 的工具，类比"自己电脑上装的 ChatGPT 引擎"）+ **n8n**（拖拽连线的低代码工作流平台）+ **pyATS MCP server**（把 Cisco 的网络测试框架 pyATS 包装成 MCP 工具，让 AI 能安全地读写真实网络设备）。他在 Slack 里用自然语言让机器人查设备清单、建 VLAN，写操作会先弹出一张"配置计划卡片"等人点确认才执行（human-in-the-loop，人在环审批）；第二个 demo 是定时自动巡检网络设备、生成 Markdown 报告存 GitHub、发现问题自动开 issue。

## 🔑 关键内容

**画面里看到的（VTT 字幕 + vision 逐页转录交叉核对）：**

1. **核心论点**：现在的 LLM 已经很会说"网络工程师的行话"——生成各厂商 CLI 命令、把高层意图拆成命令序列都很流利；但 LLM **不知道你网络里现在是什么状态**。所以架构思路 = LLM 出"语言"+ MCP 工具出"上下文和执行力"。
2. **ChatOps 工作流的 agent 分工**（vision 从 n8n 画布上读出）：
   - **Intent Agent**：先判断这条 Slack 消息是"读"还是"写"意图（本地 Ollama 跑 Qwen 小模型完成分类）；
   - **读路径** → Read Agent（挂 MCP）→ Formatting Agent（把 CLI 输出排版成漂亮表格）→ 回 Slack；
   - **写路径** → Planning Agent（按设备型号/平台生成 CLI 配置提案）→ Slack 弹出 **Configuration Plan 卡片**（含风险等级如 MEDIUM、完整命令清单、Confirm & Apply / Cancel 按钮）→ 人点确认后触发 webhook → **Commit Agent** 执行。
3. **双层护栏（guardrails）**：Commit Agent 被限制"只能下发 Planning Agent 给的命令，不许自己发挥"；更狠的一层在 **MCP server 内部**——关机、删除类危险操作直接在工具层拒绝，AI 说破天也调不动。demo 里 bot 名叫 **packetIT**，在 #fosdem-net-gossip 频道完成"查 inventory → 查 SW1 VLAN 表 → 建 VLAN 30 Mgmt → 审批 → 执行 → 再查表验证生效"的完整闭环。
4. **报告/工单工作流**：GitHub 仓库存放 agent prompt 和报告任务定义（YAML：agent、file prefix、query、intent），Scheduler 定时触发 → Reports Agent 通过 pyATS MCP 依次发 `show interfaces`、`show interface summary`、`show ip interface brief` 交叉核对 → 生成结构化 Markdown 报告（Executive Summary / Environment / Findings / Recommendations，vision 读出报告样例里 Ethernet0/2 admin down 被识别为风险）→ Tickets Agent 判断是否需要人工关注，自动开 GitHub issue。
5. **资料补充（仓库 README）**：demo 用 Cisco DevNet 免费 always-on sandbox（真设备实验室，注册账号即用）；n8n webhook 走 ngrok 公网隧道（讲者原话：n8n 自带的隧道"不靠谱"）；仓库也支持 Anthropic API key 作为云端模型选项，demo 现场则用本地 llama3.1:8b/Qwen。

![ChatOps 工作流截图（官方仓库）](assets/2027-01-01/pyats-slack_chatops_workflow.png)

![demo 现场 n8n 画布关键帧](assets/2027-01-01/v1-frame-600.jpg)

**架构图（官方仓库 banner）：**

![AgenticOps 架构](assets/2027-01-01/pyats-banner_arch.jpg)

## 🛠 值得学的点（给想转 AI Infra 的 Java 工程师）

1. **"意图分类 → 规划 → 审批 → 执行 → 验证"是可以直接抄的写操作 Agent 模板**。做运维/发布类 Agent 时，把 LLM 的产出物限定为"提案"，真正的执行器（这里是 Commit Agent）只接受已批准的提案、且工具层再兜一道黑名单——三层防御纵深，比在 prompt 里写"请不要做危险操作"可靠得多。这个模式和你在 CI/CD 里熟悉的"PR 评审 + 合并保护"一模一样。
2. **MCP 是"给 AI 装上手"的标准插座**。pyATS 本来就是 Python 网络自动化库，用 FastMCP 薄薄包一层（暴露 pyats_list_devices、pyats_run_show_command 等工具）就变成任何 LLM 客户端都能用的能力。Java 侧同理：Spring AI 已支持 MCP server/client，把你现有的内部 API 包成 MCP 工具，就得到了自己的"企业 AgenticOps"底座。
3. **小模型干分类，大模型干生成**。Intent Agent 用本地 8B 级小模型只做读/写二分类，又便宜又快；复杂规划才用更强的模型。这是成本工程的标准套路，和推理服务里的"路由分层"思想相通。

## ⚠️ 局限

- 音频不可用（FOSDEM 录像音轨在 vision 侧无法听取），内容以官方 VTT 字幕全文为准；VTT 是自动转写，专名有错（"PIATS"= pyATS、"NGRACT"= ngrok、"BACC/packet"= packetIT bot、"Olama"= Ollama），已按仓库资料校正。
- 20 分钟的 talk 节奏快，两张 n8n 画布的全景细节（每个节点的具体参数配置）vision 无法全部放大读出；精确 workflow JSON 需去仓库 n8n/ 目录看。
- demo 环境是 Cisco sandbox + IOS-XE 设备，换成其他厂商设备时 Planning Agent 的 CLI 知识质量未验证。
