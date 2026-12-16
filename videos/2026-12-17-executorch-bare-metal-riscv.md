# 没有操作系统也能跑 PyTorch：ExecuTorch 上裸机 RISC-V 微控制器（FOSDEM 2026）

- **视频**：Bringing up bare metal ExecuTorch on RISC-V / ExecuTorch on Small Bare-Metal Microcontrollers（FOSDEM 2026，AI Plumbers devroom）
- **直链**：https://video.fosdem.org/2026/ud2120/Z3TEMS-executorch-for-bare-metal-microcontrollers.av1.webm（av1.webm 58.7MB，另有 mp4 467.5MB）
- **来源页**：https://fosdem.org/2026/schedule/event/Z3TEMS-executorch-for-bare-metal-microcontrollers/
- **讲者**：Embecosm 团队四人——William Jones、Jeremy Bennett、Shane Slattery、Pietra Ferreira
- **时长**：约 21 分 9 秒（VTT 字幕末条 21:09，含 Q&A）

## 📺 视频讲了什么

AI 数据中心现在一年吃掉约 50 太瓦时电，2030 年估计冲到 400 太瓦时（开场数字，参照系：50 TWh ≈ 一个中等国家全年用电），传 1GB 数据到云还要 0.03 度电——所以"把 AI 拉回本地"是本届 devroom 的主旋律，而 Embecosm 把它推到了最极端：**连操作系统都没有的微控制器**。他们 2025 年把 ExecuTorch（PyTorch 的嵌入式推理版）移植到基于 OpenHW Group CORE-V CV32E40Pv2 核的裸机多核 RISC-V 微控制器（配定制 NPU，与瑞士 Mosaic SoC 合作），本场讲移植全过程：剥离 OS 依赖、在慢主存和快本地存之间做内存管理、tiling+多核算子优化、INT8 量化——目标是让别人也能照着把 ExecuTorch 拉上自己的裸机芯片。

## 🔑 关键内容

**1. ExecuTorch 是什么**（画面：PyTorch/ExecuTorch 对比圆 + 架构图）
- PyTorch：通用 ML 框架，Python，训练+推理都行；ExecuTorch 是它的"轻量兄弟"——PyTorch 扩展、面向资源受限设备、**只做推理**。
- 推理执行路径（架构图照抄）：模型表示为图 → Graph Evaluator 遍历图做张量分配和算子求值 → Dispatcher 分发给最佳硬件（CPU 或加速器）；运行前可在图层面做化简/融合变换。

![PyTorch vs ExecuTorch：训练+推理 vs 仅推理](assets/2026-12-17/executorch-pytorch-vs-executorch.jpg)

**2. 构建管线：AOT 把 Python 全部剥掉**（画面：流程图）
- `PyTorch model → ExecuTorch AOT（提前编译，桌面上跑）→ .pte 文件 → 设备上 ExecuTorch runtime → Result`。
- .pte 是 ExecuTorch 的"通用语言"：打包了计算图+权重+指令；AOT 阶段预先算好内存偏移，芯片运行时不用再动态规划。
- 裸机约束（画面+口述）：内存以 MB 计而非 GB、没有 Linux/文件系统/动态链接器——runtime **静态链接进二进制**，因其模块化无依赖，.pte 模型可以直接"跑在金属上"。讲者强调结果："Success with minor changes"（改动不大就成功了）。

![ExecuTorch 构建管线：model→AOT→.pte→runtime](assets/2026-12-17/executorch-build-pipeline.jpg)
![RISC-V 平台约束：几 MB 内存、无 OS、无标准 IO](assets/2026-12-17/executorch-riscv-constraints.jpg)

**3. 定制性能三板斧：tiling → 多线程 → 量化**（画面：Optimization Strategies 动画逐层叠加）
- **Tiling**：把问题切成小块以便并发；**Multithreading**：把 tile 分给多核 CPU/集群；**Quantization**：float32 张量压成 8-bit 整数（画面里数据块从标"32"变标"8"），嵌入式平台上 int8 运算远快于浮点。
- **内存层次**（画面框图照抄）：`Main Memory ↔ DMA ↔ Closely Coupled Memory（紧耦合本地快存）↔ Processor Cores`。张量常驻 L2（容量大），用 DMA 把 tile 搬进小 L1 算——图像卷积这类规则循环可预取。
- **DMA 双缓冲流水线**（画面时序图）：`Load tile n+1` 与 `Compute tile n` 重叠 → 同步屏障"Wait for results" → `Store result tile n` + `Load tile n+2` + `Compute tile n+1` 交错——计算和搬运互相打掩护，核不空转。

![内存层次：Main Memory/DMA/紧耦合存储/处理器核](assets/2026-12-17/executorch-memory-optimization.jpg)
![DMA 双缓冲：装载 n+1 与计算 n 重叠](assets/2026-12-17/executorch-dma-double-buffering.jpg)

**4. 性能数字**（画面：柱状图，Y 轴 Time µs 0–2000）
- Conv2d：baseline ≈ 1650–1700 µs → 优化后 ≈ 480–500 µs，**约 3.5×**；Softmax：≈250 µs → ≈100–120 µs，**至少 2×**（张量越大收益越高，口述）。baseline 是 ExecuTorch 自带算子实现，对比是他们手写优化版。

![性能对比柱状图：Conv2d 与 Softmax](assets/2026-12-17/executorch-performance-benefit.jpg)

**5. Q&A 干货**（口述）
- 量化精度损失？——"数字看起来不错，但还不能断言解决了大家头疼的问题"；注意对比是量化 vs 量化，量化 vs 非量化会差更多。
- 能扩到大 RISC-V 系统吗？——不会用 ExecuTorch 这套做大规模（那是 PyTorch 的地盘，看过千核系统），ExecuTorch 专攻微控制器级。
- 算子覆盖？——ExecuTorch 把 PyTorch 庞大算子集映射到一个较小核心集，理论上全覆盖，但"still rough around the edges"（还在积极开发，毛边不少）。

## 🛠 值得学的点（写给转 AI Infra 的 Java 工程师）

1. **AOT+静态链接 = 你熟悉的 Native Image 思路**：ExecuTorch 的 .pte 预编译管线和 GraalVM Native Image 是同构的——把动态性（Python/反射）在构建期消灭，换取运行期的确定性。Java 工程师理解"闭世界假设"就理解了 ExecuTorch 的设计哲学，反过来这也解释了为什么 Java 系推理框架在 MCU 级没戏（要 JVM 就要 OS）。
2. **双缓冲 DMA 流水线是 AI Infra 的"基本功原型"**：数据中心 GPU 推理里的 P/D 分离、KV cache 分层存储（HBM↔CPU DRAM↔SSD）、prefetch 调度，本质都是这场 20 分钟演讲里 `Load n+1 / Compute n` 那张时序图的放大版。在小系统上把 memory hierarchy 想透，看大系统的调度论文会快很多。
3. **动手入口真实存在**：CV32E40Pv2 的 Verilog RTL 开源（github.com/openhwgroup/cv32e40p），ExecuTorch 开源（github.com/pytorch/executorch），FPGA 上复现这条链路是低成本学习"AI 芯片+编译器+运行时"全栈的好项目。

## ⚠️ 局限

- 字幕转写错误极多（ExecuTorch→"executive torch/Zacot torch"、PTE→"PTF"、quantization→"authorization"、RISC-V→"rest five"），本文全部以官方 slides PDF（38 页，pdftotext 提取）+ bl vision 逐页转写校正。
- 具体硬件平台（CORE-V CV32E40Pv2、核数、内存大小、NPU 规格）视频里没给数字，来自 FOSDEM 日程页摘要补充；定制 NPU 的指令集/算子映射细节未展开。
- 柱状图数字是从画面读的近似值（vision 报告 ≈1650/≈490 等），非精确标注；幻灯片本身没写具体数值。
- 讲者口误"50 terawatt hours"，slides 上的 "50" 未标单位（应为 TWh/年量级），按口述记录。
