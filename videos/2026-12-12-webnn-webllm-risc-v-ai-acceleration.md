# WebNN 与 WebLLM 上 RISC-V：用 RVV 和 Tenstorrent 补齐 AI 加速短板（FOSDEM 2026 AI Plumbers）

- **视频直链**：https://video.fosdem.org/2026/ud2120/E7WQQX-webnn_and_webllm_on_risc-v_closing_the_ai_acceleration_gap_with_rvv_and_tenstorr.mp4
- **来源页面**：https://fosdem.org/2026/schedule/event/E7WQQX-webnn_and_webllm_on_risc-v_closing_the_ai_acceleration_gap_with_rvv_and_tenstorr
- **讲者**：Yuning Liang（DeepComputing 联合创始人，硬件侧）+ Petr Penzin（WebAssembly 子组主席、wasm 向量提案推动者，前 Mozilla V8 工程师，软件侧）
- **时长**：约 15 分 24 秒（FOSDEM 2026-01-31，AI Plumbers devroom）

## 📺 视频讲了什么

双人接力：前半 DeepComputing 秀 RISC-V AI PC 硬件路线图（DC-ROMA 系列主板、ESWIN 7702x chiplet SoC、SpacemiT K3 自定义 AI 指令 SoC），后半 Petr Penzin 剖析**为什么浏览器里的 AI（WebNN/WebLLM）在 RISC-V 上几乎跑不动**：Chromium 的原生后端在 Linux 侧还是 "TBD"，wasm SIMD 只有 128 位定长向量、对不上 RISC-V 的 RVV（可变长向量指令），需要给 WebAssembly 加"虚拟向量"提案才能补齐。全程幻灯片架构讲解，无实机 demo、无 benchmark 数据。

## 🔑 关键内容（画面识别 + VTT 字幕交叉核对）

1. **硬件路线图**（画面）：DC-ROMA II 主板（2025-10，ESWIN 7702x：全球首款 RISC-V chiplet AI SoC，双 die、8 核 2GHz、64G LPDDR5、50 TOPS）；DC-ROMA III（2026-03 目标发售，SpacemiT K3：全球首款自定义 RISC-V AI 指令 SoC，2 集群×8 核 2.5GHz、60 TOPS、RVV 1.0 VLEN 256/1024）；还有 Framework 模块化笔记本的 RISC-V 主板（可自行安装/维修/换 ISA）。字幕吐槽：2020–2023 造"$5000 只 4 核"的笔记本进了博物馆，现在 DDR 涨价一块板 BOM 就 $1000。
2. **浏览器 AI 现状图**（画面 06:38）：Web App→JS ML 框架→WebNN/WebGPU/wasm→原生层（macOS CoreML、Windows DirectML、Android NNAPI 都有，**Linux 和 ChromeOS 标 "TBD"**，红手指图标点名这是缺口）→硬件。Chromium 3600 万行代码、市占约六七成（Statista 2025 面积图），所以"Chrome 是 RISC-V 平台上最大的应用"。
3. **两条推理路线**（字幕+画面）：WebNN 是图 API——网页搭计算图，浏览器把整图下发给设备加速器，适合 NPU；wasm/WebGPU 路线（WebLLM 属此类）逐算子跑，通用但 NPU 吃不到。Linux 上 WebNN 的现实路径：LiteRT（即 TFLite 更名版，仅 Linux/Android 支持）→XNNPACK（rv64gcv 向量化）或自定义 delegate→SpacemiT/ESWIN NPU、Tenstorrent。Petr 直言这条路"要么给 Chromium 集成新 runtime，要么写 delegate"，都是苦力活。
4. **wasm SIMD 的坑**（画面 10:37）：wasm 只有 128 位定长向量操作，而 RISC-V RVV 是可变长（K3 到 1024 位）；把 1024 位寄存器切成 8 份 128 位跑反而可能更慢（字幕："fractional vector operations don't necessarily have higher throughput"）。解法是**给 wasm 加 virtual vectors（字节码级变长向量）提案**，Petr 是 champion，下一步做 V8 运行时原型（V8 已支持 RISC-V）。
5. **诚实的收尾**（字幕）：Petr 原话大意——"这不是'我们修好了'的 demo，是问题现状；希望明年能回来展示修好了一部分"。

![ESWIN 7702x chiplet SoC 框图](assets/2026-12-12/webnn-eswin-soc.jpg)
![SpacemiT K3 自定义 AI 指令 SoC](assets/2026-12-12/webnn-spacemit-k3.jpg)
![Chromium AI 分层现状：Linux 后端 TBD](assets/2026-12-12/webnn-chromium-stack.jpg)
![wasm SIMD→RVV 映射与 128 位定长限制](assets/2026-12-12/webnn-wasm-rvv-mapping.jpg)

## 🛠 值得学的点（写给想转 AI Infra 的 Java 工程师）

1. **端侧 AI 的瓶颈在软件栈不在芯片**：TOPS 数字早就够跑 14B 模型，但浏览器→OS→NPU 的链路每一层都要有人写适配（delegate/driver/runtime）——和 Java 世界"JDBC 驱动生态决定数据库能否流行"一个道理，做 Infra 选边时看生态成熟度比看硬件参数重要。
2. **指令集抽象不匹配的代价**：wasm 128 位定长 vs RVV 可变长，是"平台无关抽象层拖累目标硬件性能"的经典案例，与 JVM 字节码在某些平台跑不过原生代码同源；理解"抽象层在哪漏水"是跨栈工程师的核心技能。
3. **关注 WebAssembly 向量提案**：若通过，浏览器端 LLM 推理（WebLLM 类）在 RISC-V/ARM 上的性能上限会被显著抬高，端侧 Agent 会更可行。

## ⚠️ 局限

- 无实机演示、无 tokens/s、无加速比——全场唯一图表是浏览器市场份额图，性能数字均为 SoC 厂商标称 TOPS。
- 标题里的 Tenstorrent 在幻灯片 delegate 列表中仅出现名字，未给出板卡型号或集成进展；讲者也承认"问题清单为主，方案在路上"。
- VTT 字幕转写质量差（人名、"WebAssembly"多处错漏），硬件规格数字以画面幻灯片原文为准；Yuning 部分口音较重，个别叙事细节（如博物馆收藏故事）按上下文推断。
