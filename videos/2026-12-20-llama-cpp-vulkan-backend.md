# llama.cpp 的 Vulkan 后端：不靠 CUDA/ROCm，一张"游戏卡"也能跑大模型

- **视频**：[Vulkan API for Machine Learning? Competing with CUDA and ROCm in llama.cpp](https://video.fosdem.org/2026/ud2120/CZSPSC-llama-cpp-vulkan.av1.webm)（FOSDEM 2026，AI Plumbers devroom，UD2.120，约 22 分钟）
- **来源页**：[fosdem.org/2026/schedule/event/CZSPSC-llama-cpp-vulkan](https://fosdem.org/2026/schedule/event/CZSPSC-llama-cpp-vulkan/)
- **讲者**：Ruben Ortlam（Red Hat 机器学习工程师，llama.cpp Vulkan 后端主要维护者，第二年来讲这个主题）

## 📺 视频讲了什么

大多数 LLM 工具链绑死 CUDA（N 卡专用），AMD 靠 ROCm 追赶，而 Vulkan——这个为游戏而生的图形 API——其实也能当通用 GPU 计算接口用，任何厂商的卡都能跑。讲者回顾了过去一年 llama.cpp Vulkan 后端的三大优化（Flash Attention、DP4A 整数点积、算子融合），并用 llama_bench 实测对比 CUDA/ROCm：结论是 **Vulkan 在 N 卡上比 CUDA 慢但不多，在 AMD Strix Halo（128GB 显存的核显）上 prefill 甚至反超 ROCm**。

## 🔑 关键内容

**画面里看到的（VTT 字幕 + vision 逐页读幻灯片交叉核对）：**

- Vulkan 的定位：图形 API 的后继者（OpenGL 之后），但"不用图形部分、只用 compute shader 就能当 CUDA kernel 的替代品"。llama.cpp 的后端列表已有 CPU/CUDA/Metal/Vulkan/ROCm/OpenCL/CANN/WebGPU/BLAS/ZenDNN。
- **Flash Attention 三个变体**：scalar（无矩阵加速硬件的卡也能跑）、VK_KHR_cooperative_matrix（跨厂商标准，AMD/Intel 现代卡可用）、VK_NV_cooperative_matrix2（N 卡专属）。原理是把 attention 的多个算子融成一个 kernel，省掉巨大的中间缓冲——**128K 长上下文下性能提升巨大**，这是过去一年 Vulkan 后端最大的性能来源。
- **DP4A/Int8**：一条指令算 4 个 int8 点积累加进 int32，一个时钟周期完成。量化模型（如 Q4_0×Q8_1）的矩阵乘大量是 int8 乘加，所以这条老指令（GTX 1000 时代就有）在 Nvidia Pascal、AMD Vega20（矿卡 MI50）、Intel 核显上是"最划算的加速"——代码只写一遍，全都能跑。
- **算子融合**：大算子后面跟着几个小的标量变换时，把变换塞进大算子，省掉 GMem 读写往返。但目前是手工针对特定模型做的，新架构模型来了就得重新找融合点——讲者说"有更动态的方案想法，但没人有时间做"。
- 其他改进：BFloat16 支持、按需编译 shader（省掉 dry-run 全图两遍的开销）、"early fence + busy-idle"技巧（CPU 睡太久醒来反而慢，于是在图早期放 fence 然后忙等）。
- **实测数字**（llama.cpp b7871，Y 轴 tokens/s，X 轴 KV cache 上下文深度 0→30K）：RTX 3090 上 prefill Vulkan 虚线始终贴着 CUDA 实线但略低（llama-8B 约 5200→2500 vs 4800→1800，vision 目测）；解码差距更明显。AMD RX 8060S（Strix Halo 核显）上 **gpt-oss/DeepSeek 类 MoE 大模型 prefill Vulkan 反超 ROCm**。Intel A770 出现"上下文越长反而越慢"的悬崖曲线，幻灯片直接标注 "What is going on here?"——是 Linux Vulkan 驱动没优化好的锅。
- 结论对比表：Vulkan vs 厂商 API——开发难度 Hard vs Easier、工具 Limited vs Better、**硬件兼容 Broad vs Limited、二进制体积 Small vs Large**（CUDA 版 PyTorch 要带几个 GB 的预编译 device code，Vulkan shader 运行时按需编译）、性能 Great vs Ideal。

**资料补充（web 检索）：**

- 讲者提到的 AMD 优化"有人报告推理快了 4 倍"指的是近期针对现代 AMD 硬件的 Flash Attention 优化。
- MoltenVK（把 Vulkan 翻译成 Apple Metal 的库）不支持 cooperative matrix，这也是隔壁"macOS 容器跑 llama.cpp"演讲（见同日另一篇笔记）绕开 Vulkan 的直接原因——两场演讲互相呼应。

![llama.cpp 支持的后端列表](assets/2026-12-20/vulkan-llamacpp-backends.jpg)

![DP4A：4 个 int8 点积累加进 int32，一个时钟周期](assets/2026-12-20/vulkan-dp4a-int8.jpg)

![RTX 3090 prefill 实测：CUDA 实线 vs Vulkan 虚线](assets/2026-12-20/vulkan-bench-rtx3090-prefill.jpg)

![结论对比表：Vulkan vs 厂商 API](assets/2026-12-20/vulkan-conclusion-table.jpg)

## 🛠 值得学的点（写给转 AI Infra 的 Java 工程师）

1. **"通用接口 vs 厂商接口"的取舍和 JDBC 一个道理**：Vulkan 之于 CUDA ≈ JDBC 之于各家数据库原生驱动——牺牲一点峰值性能和开发体验，换来"一份代码到处跑"。llama.cpp 的 ggml 后端抽象层（计算图发给不同 backend，还能拆分到多个 backend）就是 AI 界的"驱动 SPI"，读它的接口设计比读单个 kernel 更有架构价值。
2. **性能优化三板斧在任何计算栈通用**：减少内存往返（算子融合 ≈ 批量 SQL 替代逐条查询）、用好硬件指令（DP4A ≈ 向量化/SIMD）、减少同步开销（fence 策略 ≈ 线程池与 busy-spin 的取舍）。Java 工程师看 LTO/disruptor 的经验可以直接迁移。
3. **跨平台性能测试要盯"异常曲线"而不只是均值**：Intel A770 那条"越长越慢"的曲线说明同一份代码在不同驱动上行为可以完全不同——AI Infra 的容量规划必须按 (硬件×驱动×后端) 矩阵实测，不能拿一家数据外推。

## ⚠️ 局限

- 音频无直接转写，内容依据官方 VTT 字幕（机器转写质量一般：Vulkan 被转成 "Vulcan/working"、llama.cpp 转成 "Lama CPP/learn a CPU"、gpt-oss 转成 "GPTOS S"、Strix Halo 转成 "IX-86 years"，均已按上下文修正，个别模型名如 "year and 4.7" 无法完全确定，疑指 DeepSeek 新版本，存疑不引用）。
- benchmark 图表数字是 vision 从低分辨率曲线目测的近似值，趋势可靠、精确数字请以 llama.cpp 仓库 llama_bench 复现为准。
- 20 分钟演讲无 Q&A 环节（时间到直接切下一场）。
