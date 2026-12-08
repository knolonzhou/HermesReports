# Llamagator：在自己电脑上跑通 LLM-as-a-Judge（FOSDEM 2025）

- **视频直链**: https://video.fosdem.org/2025/ub2252a/fosdem-2025-5584-how-llamagator-helps-to-implement-llm-as-a-judge-concept-on-your-local-machine.mp4 （91MB MP4，时长 4 分 15 秒）
- **来源页面**: https://archive.fosdem.org/2025/schedule/event/fosdem-2025-5584-how-llamagator-helps-to-implement-llm-as-a-judge-concept-on-your-local-machine/
- **讲者**: Sergy Sergyenko（Cybergizer CEO，AIFoundry.org 社区）
- **场次**: FOSDEM 2025 · Low-level AI Engineering and Hacking Devroom · 2025-02-02

![Llamagator 幻灯片](assets/2026-12-09/llamagator-slide.jpg)

## 📺 视频讲了什么

一个 4 分钟的闪电演讲，主题是「怎么用两个开源小工具，在自己笔记本上搭一套模型自动评测流水线」。前半段介绍工具定位（NekkoAPI：给 llama.cpp 套一层 OpenAI 兼容 API；Llamagator：LLM 评测管理台），后半段是完整的 Web UI 现场演示：让本地小模型 smolm2 回答"月球距离多远"，再让 GPT-3.5 当裁判打分，全程不写一行评测代码。

## 🔑 关键内容

**画面里看到的（视频理解结果）：**

1. **两个工具的分工**（幻灯片标语）：
   - **NekkoAPI** = "OpenAI compatible web API server for llama.cpp" —— 把本地 llama.cpp 模型（演示用 smolm2，一个几亿参数的小模型）包装成 OpenAI 格式的 HTTP 接口，跑在 Docker 里（`host.docker.internal:80`）。
   - **Llamagator** = "LLM-as-a-Judge made easy" —— 一个 Rails Web 应用（localhost:3000，docker compose 部署），统一管理本地和云端模型。
2. **LLM-as-a-Judge（LLM 当裁判）的具体实现**：Llamagator 里的"断言"（Assertion）不是正则表达式，而是一段自然语言指令。演示中的裁判 prompt 原文（画面高亮可见）：*"Return "true" if the answer close to 238,855 miles or 384,400 kilometers. Acceptable Approx +/- 10%... Otherwise return "false""* —— 即让 GPT-3.5 判断被测模型的自由文本回答是否"数值上接近正确、允许 ±10% 误差"。
3. **完整评测闭环演示**：建模型 → 建 prompt（"What is the distance to the Moon?"）→ 建断言 → 创建 test run（可配调用次数、通过阈值、手动/自动执行）→ 点 Run → 状态从 Pending 变绿 **Passed (100.0)%**。被测模型答 "238,957 kilometers (149.6 miles)"（单位换算其实是错的），裁判仍判通过——±10% 容差 + 裁判只看数字量级。
4. 侧边栏六模块：Dashboard / Prompts / Assertions / Test results / Test runs / Compare page；Dashboard 统计卡显示 2 models、1 prompt、14 test runs。

**资料补充（非画面内容）：**

- Llamagator 与 Rspec-Llama（RSpec 扩展，用测试 DSL 断言 LLM 输出）同属 [aifoundry-org](https://github.com/aifoundry-org/llamagator)，Apache-2.0 协议，源自 2024 年 AIFoundry "AI Hack Lab" 的 prompt 自动化测试实验。
- 演讲摘要提到 llama.cpp 在 CPU 上跑 Llama/Qwen/Mistral 量化模型的流程（获取→构建→量化），视频因时间短只演示了结果。

![演示：断言与测试结果](assets/2026-12-09/llamagator-demo-ui.jpg)

## 🛠 值得学的点

1. **评测断言用自然语言写，而不是正则**——这是 LLM 应用测试与传统单测最大的范式差异。自由文本输出（换行、单位、措辞都不稳定）用规则匹配必挂；用一个便宜模型当裁判 + 明确容差（±10%），是回归测试 LLM 输出最实用的低成本方案。Java 工程师做 AI 网关时可以直接照搬：Assertion 表 + TestRun 表 + 异步执行器，就是两张表加一个 worker。
2. **"OpenAI 兼容层"是解耦的关键设计**：NekkoAPI 让本地 llama.cpp 和云端 OpenAI 在应用侧完全同构，生产代码零改动切换后端。这与 vLLM/SGLang 的 `--served-model-name` + OpenAI API 兼容是同一思路——做推理服务，先兼容事实标准协议。
3. **警惕裁判的宽容度陷阱**：演示里 smolm2 把 238,957 "kilometers (149.6 miles)" 单位都写错了还判 Passed。LLM-as-a-Judge 的误判率本身需要校准（通常再抽样人工复核，视频里也保留了五星人工评分入口）——上线评测体系前先测"裁判"准不准。

## ⚠️ 局限

- 视频理解基于画面帧，**听不到音频**；演讲口语内容参考了 FOSDEM 官方 VTT 字幕镜像（mirror.dotsrc.org）交叉验证，字幕为自动转写、有错词（如把 NekkoAPI 转成 "Neko API"）。
- 演示 UI 字体较小，个别表格字段（如 Compare page 细节）未展示或未识别。
- 4 分钟闪电演讲，llama.cpp 量化/构建部分只在摘要中提及，画面未展开。
