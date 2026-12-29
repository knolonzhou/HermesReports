# ExecuTorch 上裸机 RISC-V 微控制器：没有 OS 也能跑 PyTorch 模型（FOSDEM 2026）

- **视频**：[Bringing up bare metal ExecuTorch on RISC-V](https://mirrors.dotsrc.org/fosdem/2026/ud2120/Z3TEMS-executorch-for-bare-metal-microcontrollers.av1.webm)（FOSDEM 2026，AI Plumbers devroom，UD2.120，周六 12:15-12:35，约 21 分钟，av1.webm 59MB）
- **来源页**：[archive.fosdem.org 日程页](https://archive.fosdem.org/2026/schedule/event/Z3TEMS-executorch-for-bare-metal-microcontrollers/)
- **讲者**：Embecosm 团队四人——Dr. William Jones、Jeremy Bennett（Embecosm 创始人，GNU 工具链/RISC-V 社区知名人物）、Shane Slattery、Pietra Ferreira

## 📺 视频讲了什么

一句话：2025 年 Embecosm 把 ExecuTorch（PyTorch 官方的嵌入式推理子项目）移植到一颗**没有操作系统、没有文件系统、只有几 MB 内存**的裸机多核 RISC-V 微控制器（CORE-V CV32E40Pv2 + 自研 NPU）上，本演讲复盘全过程：去掉 OS 依赖、AOT 编译把 Python 全剥掉、用 tiling + 多线程 + int8 量化把算子提速（Conv2d 约 3.5x、Softmax 2x+）。开场立论也很硬核：全球 AI 数据中心耗电约 50 TWh/年、2030 年预计冲 400 TWh，传输 1GB 数据还要 0.03 kWh——很多场景根本不该把数据送云端，本地推理是唯一解，而微控制器级工具链正是最缺的一环。

## 🔑 关键内容

**画面/字幕里看到的（VTT 全文 + 7 帧 vision 逐字转录交叉核对）：**

- **为什么关心微控制器**（开场，William Jones）：AI 数据中心 50 TWh → 2030 预计 400 TWh；传 1GB 数据 ≈ 0.03 kWh。"Own your own AI" 的工具链在服务器/桌面已成熟，但 MCU 级（无 OS、无文件系统）"nascent and underdeveloped"——能做但很难，这正是本工作的定位。
- **PyTorch vs ExecuTorch**（vision 转录页）：PyTorch 是 Python 系通用框架、训练+推理全包、对嵌入式太重；ExecuTorch 是"轻量小弟"，只管推理，目标是把 PyTorch 训好的模型塞进资源受限设备。流程：**AOT（提前）编译**在桌面端做重活——图变换/算子融合/剥掉 Python——序列化成 **PTE 文件**（ExecuTorch 的"通用语言"：图+权重+指令）；设备端 runtime 静态链接进二进制，读 PTE、分配内存、执行。因为 runtime 模块化零依赖，**没有 OS 也能跑**，把芯片变成专用 AI 引擎。
- **平台约束页**（vision 逐字转录）："Our Experience: A RISC-V Platform"——Memory: a few Megabytes / little fast memory；Compute: few cores / few accelerators；**No OS** 大圈内三条：No standard I/O、No multi-core support、No run-time code loading。内存用 AOT 阶段预计算偏移，芯片运行时零分配开销。
- **定制手段两种**：①drop-in replacement——手写优化 kernel 在构建时替换默认算子（如卷积）；②图级优化——融合层。加上 backend delegate 机制（AOT 阶段声明哪些子图不走 CPU 而打包给专用加速器），把硬件独特能力插入 ExecuTorch。
- **优化三板斧**（Shane Slattery，vision 转录了架构图）：**tiling**（切块并发）→ **multithreading**（tile 分到多核/cluster）→ **quantization**（fp32 → int8，算 scaling + offset 参数后 post-training 量化，嵌入式上整数运算远快于浮点）。
- **内存优化页**（vision 转录）：架构 Main Memory ↔ DMA ↔ Closely Coupled Memory ↔ Processor Cores；张量住 L2（大），用 DMA 把 tile 预取进 L1（小快）；**双缓冲**——算 tile n 的同时另一核 DMA 加载 tile n+1，卷积这类规则循环算法可完美预取。
- **性能页**（vision 转录）："The Performance Benefit"，坐标 Time (μs)，0-2000 刻度，Conv2d 和 Softmax 两组柱：绿=ExecuTorch 原生算子 baseline，蓝=自优化版。字幕给的数字：**Conv2d ≈ 3.5x，Softmax ≥ 2x（tensor 越大收益越高）**。
- **Q&A 两个好问题**：①int8 量化精度损失怎么样？答：还在早期，"numbers look good" 但没到能宣布解决了业界难题的程度；追问者指出图上对比是量化 vs 量化（若量化 vs 非量化差距会更大）。②算子覆盖率？答：ExecuTorch 把 PyTorch 巨大算子集映射到较小核心算子集，理论上全覆盖，实际"still early days，有点糙边"（rough around the edges）。大 RISC-V 系统（千核级）不用 ExecuTorch，那是 Python 级工具链的活。

**资料补充（web_search 核实）：**

- 这套经验已固化成正式文档：[Embecosm EAN 16《Howto: Bringing up ExecuTorch on a Bare Metal Microcontroller》](https://embecosm.com/downloads/application-notes/)（2026-09 发布），逐步讲 CORE-V 后端怎么写（backends/corev 目录、CMakeLists 等）——想复刻的人直接照做。
- 目标芯片 CORE-V CV32E40Pv2 是 OpenHW Group 的开源四核 RISC-V 处理器（工业级、确定性），NPU 为 Embecosm/Mosaic 合作方提供。

![平台约束：几 MB 内存、无 OS、无标准 I/O 的 RISC-V 裸机](assets/2026-12-30/e420.jpg)

![内存优化：Main Memory → DMA → 紧耦合内存 → 多核，双缓冲预取](assets/2026-12-30/e720.jpg)

![性能收益：Conv2d ~3.5x、Softmax ≥2x（绿=baseline 蓝=优化版）](assets/2026-12-30/e940.jpg)

## 🛠 值得学的点（给想转 AI Infra 的 Java 工程师）

1. **AOT + 中间产物文件 = 嵌入式推理的标准形态**。PTE 文件（图+权重+指令打包、离线编译、设备端零 Python）和 GraalVM native-image 把 Java 提前编译成二进制是同构思路：把动态性全部挪到构建期，换运行期的确定性和零依赖。理解 ExecuTorch 的 AOT export，就理解了边缘推理一半的工程范式（另一半是 ONNX/TFLite，Q&A 里也做了对照：算子映射机制类似，训练期算子同样不支持）。
2. **双缓冲 + DMA 预取是所有内存层级优化的原型**。L1/L2/主存的 tile 预取，在 GPU 上是 shared memory/HBM，在 JVM 世界里对应堆外内存 + 批处理。"计算 tile n 时加载 tile n+1"这个 pipeline 模式在 vLLM、TensorRT、甚至数据库 buffer pool 里反复出现。
3. **量化的诚实态度值得学**：int8 的 scaling/offset 映射讲得简单，但精度损失他们拒绝打包票——评审任何"量化提速 Nx"的宣传时，先问对比基线是不是量化 vs 量化（Q&A 提问者就是这么干的）。

## ⚠️ 局限

- 音频未直接转录，内容基于官方 VTT 字幕全文 + vision 抽帧逐字转录幻灯片交叉核对。字幕人名转写噪声大（"Pietra Ferreira"被转成 "Pietro/Pietra tuners"、"Shane Slattery"→"Shane/Sean Lattery"），已按 FOSDEM 日程页校正。
- 抽帧 7 张（60/240/420/600/720/850/940s），性能柱状图的具体数值只能读出坐标轴刻度（0-2000 μs）和倍数结论（来自字幕），单根柱的精确高度 vision 无法给出。
- 演讲未展示端到端模型（如完整 LLM/KWS）在该芯片上的实测 demo，主要是算子级 benchmark；EAN 16 文档里应有更多细节。
