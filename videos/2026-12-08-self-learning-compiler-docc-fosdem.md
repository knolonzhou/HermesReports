# DOCC：会自己学习的 AI 加速器编译器（FOSDEM 2026）

- **视频直链**: https://video.fosdem.org/2026/ud2120/DKKE8W-self-learning-compiler-docc.mp4 （417.9MB MP4；另有 56MB 的 AV1/WebM 版）
- **来源页面**: https://archive.fosdem.org/2026/schedule/event/DKKE8W-self-learning-compiler-docc/
- **时长**: 约 19 分钟（1144 秒，AI Plumbers devroom，2026-01-31 13:30–13:50）
- **讲者**: Ramon Wirsch（Daisytuner，源自 TU Darmstadt 研究；该公司 2026-11 刚拿 €6M 种子轮）

## 📺 视频讲了什么

AI 加速器种类爆炸（GPU、TPU、RISC-V NPU…），但编译器技术栈里**最影响性能的一层——"Mapping"（决定循环怎么切分、数据怎么搬到哪级内存、哪个核跑哪块）——恰恰是各厂商私有、没有标准工具的空白**。DOCC（Daisytuner Optimizing Compiler Collection）想填这个坑：用结构化数据流 IR（SDFG）表达代码，把优化手段抽象成可组合的"Recipe"（配方），再用一个**自学习闭环**——机器农场自动跑 profiling、结果上传到共享缓存、用神经网络按"循环嵌套相似度"检索最佳配方——让编译器随新代码和新硬件自我进化。全程为幻灯片讲解，无实机 demo。

## 🔑 关键内容

**画面里看到的（视频理解结果）**：

- **技术栈定位图**（下方第一张配图）：从 PyTorch/C++ → MLIR/TVM → Clang/GCC → **Mapping** → 硬件专用编译器 → ISA，演讲用"???"和箭头标注 Mapping 层"对性能影响巨大"却缺工具——这是全场论点的地基。
- **SDFG IR**（Structured Stateful DataFlow MultiGraph，结构化有状态数据流多图）：基本元素是 Access Node（变量/数组）、Tasklet（运算）、Memlet（带类型和偏移的 load/store 边）、Map（数据并行循环）。关键卖点是"Structured"：循环是一等公民、无不规则控制流，所以易做依赖分析和多面体优化。
- **Performance Meta-Programming**：把"手动内核工程"的经验（循环平铺 LoopTiling(32)、循环交换 Loop Interchange、数据布局变换等）抽象成 Recipe = 变换种类 + 作用对象 + 参数 + 顺序。
- **NPBench 加速比热图**（下方第二张配图）：vs numpy 基线，sequential 多数 0.3–2.4×；OpenMP 最高约 **30×**；CUDA 单核最高约 **55×**（小 kernel 因传输开销反而低至 0.06×）；"能 offload 就 offload" 的 greedy 策略最高约 **440×**。
- **自学习闭环**：本地 autotuning 搜索低效 ⇒ 全局 Tuning Result Cache（"run once, use everywhere"）；同 ISA 不同微架构最佳配方也不同 ⇒ 用嵌入向量做相似度最近邻检索（散点图上 CPU/GPU/NPU 按厂商聚类）；Transfer-Tuning 用神经网络对循环嵌套分类，查已知配方库直接套用。
- **Transfer-Tuning Showcase**（Polybench-large，对比 docc+vectorized=1.00）：约 **0.37×–2.03×**——部分 kernel 超向量化基线 2 倍，个别回退。讲者坦承配方数据库还很小，属进行中工作。

![技术栈与 Mapping 层](assets/2026-12-08/docc-tech-stack.png)

![DOCC 三栏架构](assets/2026-12-08/docc-architecture.png)

![NPBench 加速比热图](assets/2026-12-08/docc-npbench-heatmap.png)

**资料补充（非画面内容）**：

- SDFG 并非 Daisytuner 发明——它来自 DaCe 项目（SPCL/ETH 的开源数据流框架），DOCC 复用了 sdfglib 做 IR；PyTorch/ONNX 前端经 IREE 生成 SDFG（来自 FOSDEM 演讲摘要页）。
- 项目已开源：github.com/daisytuner/docc，PyPI 上有 `docc-compiler`（视频结尾页给出）。

## 🛠 值得学的点（给想转 AI Infra 的 Java 工程师）

1. **"配方缓存 + 相似度检索"是个通用架构模式**：同一份优化知识，按代码结构相似度跨硬件迁移——这和你熟悉的"规则引擎 + 案例库"思路同构。AI Infra 里大量问题（调度参数、量化配置、batch 策略）都在走"autotune 一次、全局复用"的路线（如 vLLM/torch.compile 的 autotune cache），DOCC 把它做成了显式的分布式闭环。
2. **看懂 Mapping 层 = 看懂性能差距的来源**：为什么同一模型在不同硬件差 10 倍？大多不是 ISA 的锅，而是循环切分/数据搬运策略的锅。NPBench 热图里 CUDA 小 kernel 0.06× 的惨案就是数据搬运开销吃掉算力的直观教材——这个直觉对做推理服务容量规划同样适用。
3. **结构化 IR 的价值**：SDFG 用"限制表达力"换"可分析性"（无不规则控制流）。对照 JVM 世界：Graal 的 Sea-of-Nodes 也是同样哲学。做 Agent/LLM 工程时同理——把 workflow 约束成结构化 DAG 才好做静态分析和优化。

## ⚠️ 局限

- 视频理解基于画面帧（我抽了 8 个时间点关键帧核对），**音频未听取**，讲者口头补充无法获知。
- 热图数字是从投影画面目读的近似值（如 440.71、55.42），个别格子可能有 ±1 位误差；该演讲无幻灯片 PDF 附件可交叉验证。
- 无实机演示，"自学习闭环"的实际运转效果只有 Showcase 热图佐证，无法从视频判断端到端延迟/吞吐的工程成熟度。

## 链接

- 摘要页: https://archive.fosdem.org/2026/schedule/event/DKKE8W-self-learning-compiler-docc/
- GitHub: https://github.com/daisytuner/docc | SDFG: https://github.com/daisytuner/sdfglib
- 8 分钟精华版（YouTube，未看）: https://www.youtube.com/watch?v=PkI-E_LZ3PI
