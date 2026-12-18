# Testing on hardware with Claude AI — 用 Claude 自动跑嵌入式开发板硬件测试（FOSDEM 2026）

- 🎬 视频直链：https://video.fosdem.org/2026/h2213/9SZVST-testing-on-hardware-with-claude-ai.av1.webm （57 MB webm）
- 📄 字幕：https://video.fosdem.org/2026/h2213/9SZVST-testing-on-hardware-with-claude-ai.vtt
- 🏷 来源：FOSDEM 2026 · H.2213（Testing and CI/CD devroom），讲者 Andreea-Daniela Andrisan（Analog Devices / ADI）
- ⏱ 时长：约 15 分 33 秒

## 📺 视频讲了什么

一位 ADI（Analog Devices，做 DSP/嵌入式芯片的厂商）工程师分享她把 **Claude Code CLI 塞进硬件测试流水线**的实践：目标是让 ADI SC5XX 系列开发板（Cortex-A5/A55 + SHARC+ 双核架构的 DSP 板）的验证全流程自动化——从"这块板刷了什么固件"到"串口在哪个 /dev/ttyUSB 上"到"跑完测试出报告"，全部让 AI 自己识别、自己执行、自己写 markdown 测试报告（rubric），最后还接进了 GitHub Actions，PR 触发后无人值守跑完 build → flash → boot → test。

## 🔑 关键内容

**1. 四步流水线（画面幻灯片，逐帧核对）**

![pipeline 概览](assets/2026-12-19/claude_60.jpg)

1. **Identify Flash Project**：`ls /tftpboot/`，解析文件名里的板型（`u-boot-spl-sc594-som-ezkit.elf`、`sc594-som-ezkit.dtb`、`adsp-sc5xx-*.jffs2` 等）→ 判断刷的是 SC594/SC598/SC589 哪块板。
2. **Detect UART Connection**：pyserial 以 115200 baud 逐个探测 `/dev/ttyUSB*`，发 `hostname` 命令，回复匹配（如 `adsp-sc594-som-ezkit`）就锁定端口。**为什么不用 SSH？** 讲者解释：实验室里多块板同时在网，SSH 可能连到同事正在用的板；UART 直连保证测的就是"我刚刷的那块"。
3. **Run Hardware Tests**：Claude 根据她给的 bash 脚本重写成 Python 框架（`run_hardware_tests.py --config configs/sc594-som-ezkit.json --port /dev/ttyUSB0`），跑 9 大类 20+ 项：板卡识别、I2C 三通道扫描、网络（ping/iperf3）、SRAM mmap、GP Timer、ALSA 音频、RPMsg 核间通信、时钟树。

![测试结果与命令](assets/2026-12-19/claude_420.jpg)

4. **Generate Test Rubric**：自动生成 markdown 报告，含总评分。示例板得分 **80%（16/20）**，4 个失败项 Claude 还给出可能原因（I2C 只见 1 通道→设备树/驱动问题；iperf3 超时→服务器没起；SRAM mmap 失败→内核模块未加载；RPMsg 0 设备→SHARC 核固件没起）。

**2. GitHub Actions 集成（画面里的 workflow 流程图与 YAML）**

![workflow 架构](assets/2026-12-19/claude_620.jpg)

`build-linux-images.yml`：蓝色阶段是传统 CI（checkout、reboot board、下 artifact、烧 bootloader、UART 引导 Linux），**橙色阶段调 Claude**：`claude -p "Identify board type from /tftpboot/ filenames"`、`claude -p "Find board on /dev/ttyUSB* at 115200 baud; verify hostname"`、`claude -p "Run hardware tests with matching config, save rubric"`——总共就 4 条 prompt。实测 CI 日志：runner LBX-ND-1 上 3 failures / 7 categories，iperf3 ~94 Mbits/sec，全程无人干预。

**3. 两个 context 仓库分治（画面）**

![context 仓库](assets/2026-12-19/claude_800.jpg)

`claude_context_1`（branch: hardware_identification，含 CLAUDE.md + uart_discovery.py）管识别；`claude_context_2`（branch: hardware_run，含 run_hardware_tests.py）管执行测试。CI 里固定 checkout 特定 commit，保证"用的 context 是验证过的、不会被上次 run 改脏"——这是把 AI agent 当 CI 组件用的关键工程决策。

**4. 背景补充（web_search）**：这类"agentic 硬件测试"在嵌入式圈是 2025-2026 的新趋势（同 devroom 还有 gerrit AI review + HIL 测试的演讲，本站 12-07 已精读）；Claude Code 的 `-p` 非交互模式正是为 CI 场景设计的。

## 🛠 值得学的点（写给转 AI Infra 的 Java 工程师）

1. **Agent 进 CI 的模式 = prompt + 冻结的 context 仓库**。没有魔法：4 条自然语言 prompt、两个带 CLAUDE.md 的 git 仓库、checkout 固定 commit。你在 Jenkins/GitHub Actions 里跑任何 agent 化任务（测试、巡检、发布检查）都可以照抄这个结构——context 版本化、prompt 幂等化。
2. **让 AI 接管"识别与胶水"，人保留"判定标准"**。测试项和期望值写在 JSON config 里（人定的），发现板卡、匹配串口、解释失败原因交给 AI（脏活）。这种切分让结果可复现、可审计——和我们模拟盘 agent 的"门控信号 + 三段式证据"思路同构。
3. **失败报告的"可能原因"是 AI 最便宜的增值点**：即使测试框架本身是传统脚本，让 LLM 对着 fail 日志写一句"可能是 remoteproc 没启动"，对不熟硬件的软件工程师价值极大。

## ⚠️ 局限

- 全程幻灯片 walkthrough，**没有现场 live 终端演示**；所有命令输出是预先截好贴进 slides 的，无法验证 CI 真实运行过程。
- 官方 VTT 字幕机翻质量一般（Claude→"cloth"、Yocto→"yokto"、UART→"you weren't a"），本笔记以 vision 逐帧读幻灯片为准。
- 讲者自述部分测试细节（I2C/crypto 等具体项）是别人写的，她只负责集成，深度有限。
