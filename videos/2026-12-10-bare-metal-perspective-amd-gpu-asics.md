# GPU 就是 CPU：AMD 工程师的"裸金属"GPU 编程观（FOSDEM 2025）

- **视频直链**：https://video.fosdem.org/2025/ub2252a/fosdem-2025-6241-the-bare-metal-perspective-on-amd-s-gpu-asics.mp4
- **来源页面**：https://archive.fosdem.org/2025/schedule/event/fosdem-2025-6241-the-bare-metal-perspective-on-amd-s-gpu-asics/
- **讲者**：Jon Chesterfield（AMD 工程师，长期做 LLVM amdgcn 后端与 OpenMP offload）
- **时长**：约 18 分 16 秒（FOSDEM 2025-02-02，UB2.252A Lameere 厅）

## 📺 视频讲了什么

一场只有 11 页幻灯片的"观点演讲"：Jon 用一个模仿数学证明的结构——**坏公理 → 定理 → 推论 → 历史归因 → 替代方案**——论证 CUDA/HIP 这类 GPU 专用语言是历史包袱而非必需品。核心主张：现代 GPU 剥掉"着色器"外衣后本质就是一台吞吐导向的 CPU（一大堆各自带程序计数器的执行单元），既然 AMD 的 ISA 是公开文档化的、LLVM 已经能为它生成机器码、驱动就在 Linux 内核里，那就应该"像编程 CPU 一样编程 GPU"。全程无 benchmark、无代码，是理解 AI Infra 底层世界观的优质思想片。

## 🔑 关键内容

**以下幻灯片标题与要点均为画面识别所得（视频理解 + 本地截帧核对）：**

1. **"Bad axiom: GPU languages are how to use GPUs"**（坏公理）：把"GPU 语言 = 使用 GPU 的方式"当作不证自明的前提是错的。配图是一座钞票护城河环绕的城堡——暗指大量资金浇灌出了这套语言生态。
2. **"Theorem: GPUs are CPUs"**（定理）：裸金属视角下 GPU 的定义被直接写在幻灯片上："Many copies of program counter with: Scalar unit(s) / Vector (SIMD) unit(s) / Memory load/store(s) / Register file(s)，Supported by: Lots of memory / Cache hierarchy / Interconnect to outside world"——即大量并行的硬件执行上下文，每个都有自己的 PC、标量单元、SIMD 单元、读写通路和寄存器堆。配图是掀盖的 AMD Instinct 加速卡渲染图。
3. **"Corollary: GPU languages are accidental complexity"**（推论）：GPU 专用语言是"偶然复杂性"而非本质复杂性。配图极狠：那座城堡沉在黑色沥青坑里，周围满是动物骸骨。
4. **"Memory latency strategy"**（内存延迟策略）：单进程怎么办？CPU 的招数是"Speculative execution / Branch prediction / Register renaming / Transactional rollback"（投机执行、分支预测、寄存器重命名、事务回滚）；多进程怎么办？GPU 的答案只有一条——"**Run a different coroutine**"（换另一个协程跑）。这就是 occupancy（占用率）隐藏延迟的本质：不靠猜，靠切换。
5. **"Path dependency"**（路径依赖）：历史复盘——约 2000 年并行编程兴起时，原始 GPU 没有标量单元，控制流只能靠掩码 SIMD 实现（"Control flow by masking SIMDs"），于是诞生了 SIMT（Single Instruction Multiple Thread）。幻灯片给出全场最尖锐的一句断言："**SIMT is the bad thing**"。
6. **"The alternative to GPU languages"**（替代方案）：四条要素——"Public, documented ISA（公开文档化的指令集）/ Scalar unit for control flow（标量单元管控制流）/ Vector types and intrinsics（向量类型与 intrinsics）/ Lots of processes（大量进程）"，结论三句："**Program it exactly like a CPU**"、"**Using LLVM would make that easier**"、"**Targeting from ML framework also good**"（ML 框架直接生成目标代码也不错）。

**资料补充（非画面内容）**：这套主张对应 AMD 的现实布局——CDNA/RDNA ISA 手册公开可下载，LLVM 的 amdgcn 后端是 ROCm/HIP 和 OpenMP offload 的共同底座；"Targeting from ML framework" 可对应 OpenAI Triton、PyTorch inductor 这类直接生成 GPU 机器码的路线。讲者 Jon Chesterfield 正是 LLVM amdgcn/OpenMP offload 方向的活跃开发者。

![GPU 的裸金属定义：一堆带 PC 的执行单元](assets/2026-12-10/amd-silicon-interpreter.jpg)
![内存延迟策略：CPU 靠投机，GPU 靠换协程](assets/2026-12-10/amd-memory-latency.jpg)
![替代方案：像 CPU 一样编程 GPU](assets/2026-12-10/amd-alternative-gpu-languages.jpg)

## 🛠 值得学的点（写给想转 AI Infra 的 Java 工程师）

1. **用 JVM 类比秒懂 GPU**：wavefront ≈ 一个虚拟线程/协程，SM/CU ≈ 载体线程池，occupancy ≈ 并发度——GPU 隐藏访存延迟的方式（stall 就切别的上下文）和虚拟线程 park 时让出载体线程是同一个思想。理解 LLM 推理为什么吃"大 batch"，从这个模型出发最自然。
2. **分清本质复杂性与偶然复杂性**：CUDA 的线程块/warp 语义很大程度是历史遗留（掩码 SIMD 时代）的抽象。看 Triton、TVM、Mojo 乃至 torch.compile 这些"绕过 GPU 语言"的项目时，Jon 的框架能帮你快速判断它们在赌什么。
3. **"公开 ISA + LLVM 后端"是 AMD 对 NVIDIA 的差异化武器**：做 Infra 选型时，这意味着 AMD 生态理论上更容易出现"不经过 ROCm 用户态栈"的激进优化路径（裸内核驱动、自研 runtime）。值得跟踪 amdgcn 工具链的成熟度。

## ⚠️ 局限

- 基于视频画面理解（qwen3-vl-plus），**音频不可用**：这类观点演讲的很多论证细节在口头展开，幻灯片只是骨架，笔记无法覆盖讲者的即席论述与 Q&A（结尾讲者回翻幻灯片答问，内容未能识别）。
- 录制有瑕疵：约 05:20-05:47 处屏幕共享黑屏，闪过讲者的 macOS 锁屏（"Sunday, February 2, 4:06"），随后恢复。
- 幻灯片以比喻性 AI 生成配图为主，无数据图表，本笔记中的技术映射（wavefront/occupancy/ROCm 对应关系）均为资料补充，已单独标注。
