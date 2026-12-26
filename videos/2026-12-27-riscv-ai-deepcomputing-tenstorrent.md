# RISC-V 全家桶 + AI：DeepComputing 与 Tenstorrent 怎么啃"芯片能跑模型"这块硬骨头（FOSDEM 2026）

- **视频**：[All in RISC-V, RISC-V All in AI: Solving Real AI Compute Challenges with DeepComputing & Tenstorrent](https://mirrors.dotsrc.org/fosdem/2026/ud2120/799WTL-all_in_risc-v_risc-v_all_in_ai_solving_real_ai_compute_challenges_with_deepcompu.av1.webm)（FOSDEM 2026，AI Plumbers devroom UD2.120，20:59，av1.webm 60MB）
- **来源页**：[archive.fosdem.org/2026/schedule/event/799WTL-...](https://archive.fosdem.org/2026/schedule/event/799WTL-all_in_risc-v_risc-v_all_in_ai_solving_real_ai_compute_challenges_with_deepcompu/)
- **讲者**：Danfeng Zhang（DeepComputing，做了全球第一台 RISC-V 笔记本）+ Martin Chang（前 Tenstorrent，现社区开发者）

## 📺 视频讲了什么

两段式演讲：前半 DeepComputing 讲他们做 RISC-V 笔记本时撞上的 AI 生态墙——市面两条路线（外挂 NPU vs 自定义 AI 指令集）各有什么坑，以及为什么最终押注 Modular 的 MAX 框架；后半 Martin Chang 深入 Tenstorrent Tensix 处理器内核，演示"一块 AI 加速核到底难编程在哪"：一个矩阵乘要你手写三个同步运行的 kernel。核心信息一句话：**硬件造出来只是起点，"让普通开发者写得动"才是 RISC-V AI 生态的真瓶颈**。

## 🔑 关键内容

**画面里看到的（字幕全文 + 5 帧 vision 逐字转录交叉核对）：**

- DeepComputing 履历：2021 年基于全志 D1 做出**全球第一台 RISC-V 笔记本**，2025 年推出模块化 Framework 风格 RISC-V 笔记本（4 核 1.5GHz）——然后发现自己不知道用户要多少算力、预算有限还得按时出货，于是"被迫入坑 AI"。
- 路线一：**外挂 NPU（ESWIN EIC7702x 芯片）**——幻灯片标注"全球首款 RISC-V chiplet AI SoC"：双 DIE 封装、2GHz 8 核、64G LPDDR5、**50 TOPS（NPU+GPU+CPU 合计）**、8K@50fps 编码、PCIe 3.0。坑：NPU 工具链私有，TensorFlow/PyTorch 不能直接用，只能跑厂商适配过的特定 Llama，"模型是什么格式我不管，反正 NPU 不认"。
- 路线二：**自定义 AI 指令集（SpacemiT 进迭时空 K3）**——"全球首款自定义 RISC-V AI 指令 SoC"：2 簇 2.5GHz 8 核（A23 profile）、32G LPDDR5、**60 TOPS 全由 CPU 出**、两簇 RVV 1.0 向量宽度分别 256/1024 bit。比 NPU 开放：能跑 ONNX Runtime 全家和 llama.cpp（均非主流分支）。坑依旧：向量长度不统一（同一块板两种 RVV 宽度），软件要写两套。
- 所以 DeepComputing 找上 Modular（Chris Lattner 创立），押注 MAX 框架——理由：有钱、极度开放、编译器到 AI 软件栈全开源。
- Martin 的 Tensix 内核解剖（Tenstorrent 的 AI 加速核）：核内是"网格"，经典 **systolic array（脉动阵列，1980 年代文献里的矩阵乘硬件模式）**直接适用；一个 Tensix 核内有 **5 个 RISC-V 小核**，其中 3 个分别驱动 unpack（解包/反量化）→ math（矩阵引擎）→ pack（打包/量化）三段硬件，**硬件做类型转换省掉反量化周期**。代价：开发者要**同时写 3 个 kernel 且 3 线程同步运行**，源码里满是常量寄存器、循环同步、双缓冲（利用寄存器 bank 切换藏昂贵计算）。
- 最骚的硬件 trick：**Macro Expander（宏展开单元）**——编译器发现循环体里重复的指令序列就压成一条"宏"，8 条指令一次发射，**理论指令吞吐直接翻倍**，几乎不加硬件。代价是源码里出现"莫名给寄存器自增"的怪 pattern（为了喂饱宏展开器生成每轮完全一致的指令序列）。向量循环里插 print 或标量计算会导致分支发散、性能崩掉。
- Martin 的收尾金句（字幕原意）：这些核"袖子里全是把戏，能榨干硅片每一点效率"，但**硬问题是没法要求每个开发者都读到 PhD 才能给芯片写代码**——DeepComputing 选 Modular、他选自己的方案，殊途同归：RISC-V AI 缺的是计算框架层。

**资料补充：**

- Tenstorrent 由 Jim Keller 任 CEO，走"开源 RISC-V AI 芯片"路线，其 TT-Metalium 底层编程模型正是演讲里 unpack/math/pack 三核流水的来源；Tensix 核内 5 个 RISC-V 核为 2×baby-RISC-V（数据搬运）+ 3×控制核。
- SpacemiT K1（2024，8 核 X60，RVV 0.7.1）已有社区跑通 llama.cpp；K3 是其后代，升级到 RVV 1.0 并加自定义 AI 扩展（X60 簇 1024-bit 向量）。EIC7702x 的 NPU 为 PowerVR Series9，走 Imagination 工具链——印证"私有生态"的担忧。

![ESWIN EIC7702x chiplet SoC 框图](assets/2026-12-27/riscvai-225.jpg)

![SpacemiT K3 架构：4 簇异构 + 双向量宽度](assets/2026-12-27/riscvai-340.jpg)

![Tensix 网格与脉动阵列](assets/2026-12-27/riscvai-620.jpg)

![unpack/math/pack 三核流水时序图](assets/2026-12-27/riscvai-790.jpg)

![Macro Expander 硬件框图](assets/2026-12-27/riscvai-950.jpg)

## 🛠 值得学的点（给转 AI Infra 的 Java 工程师）

1. **选型时"生态开放度 > 纸面 TOPS"**：50 TOPS 的私有 NPU 可能不如 60 TOPS 的可编程 CPU 集群有用——和你选消息队列时"社区活跃度 > 压测数字"一个道理。评估国产/新兴 AI 芯片先看：能不能跑 ONNX Runtime/llama.cpp 主线、编译器是否开源。
2. **Tensix 的 unpack→math→pack 是"数据准备与计算分离"的极致硬件化**：Java 里我们用对象池、堆外内存、Netty 的 zero-copy 减少序列化开销，GPU/NPU 上对应的是量化/反量化放硬件做。读推理引擎源码（llama.cpp、vLLM）时，盯住"数据格式转换发生在哪里"就抓住了性能主线。
3. **Macro Expander 说明"指令序列规整性"本身是性能资源**——类比 JIT：HotSpot C2 也会做循环展开/对齐优化。理解"编译器需要看到规整 pattern 才能优化"，能解释为什么 AI kernel 代码写得像天书。

## ⚠️ 局限

- 内容以字幕 VTT 全文为准 + vision 逐字转录 5 帧幻灯片（两颗 SoC 框图、脉动阵列页、三核时序页、Macro Expander 页）；EIC7702x 框图分辨率低，大量引脚标注模糊（vision 输出里标"…"处），仅核对到规格要点。
- 字幕质量较差（语音识别错误多）："OIN AI"=join AI、"Pator"=PyTorch、"Lama"=Llama、"test oriented"≈Tenstorrent、"106 processor"=Tensix processor、"risk 5"=RISC-V、"ISOC"=SoC，笔记均已按上下文+资料纠正，但 Martin 段落个别技术细节（如双缓冲的具体迭代次数）无法 100% 还原。
- 无音频理解能力，讲者语气/现场演示声音信息缺失；QA 环节问题较短，回答里"DeepComputing 也做 AI 软件栈"的信息来自字幕。
