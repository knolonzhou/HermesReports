# 从零到矩阵乘：把 1024 核 RISC-V 众核芯片榨到理论峰值（Zero to matmul with the ET-SoC-1）

- **视频直链**：https://video.fosdem.org/2026/ud2120/T3PSFN-zero_to_matmul_with_the_et-soc-1.av1.webm （AV1/WebM，189.9 MB）
- **来源页面**：https://archive.fosdem.org/2026/schedule/event/T3PSFN-zero_to_matmul_with_the_et-soc-1/ （FOSDEM 2026 · AI Plumbers devroom · UD2.120）
- **讲者**：Peter Cawley（LuaJIT 社区知名开发者，博客 corsix.org）
- **时长**：约 24 分 29 秒（VTT 字幕末尾时间戳）
- **官方讲者 slides（含全文讲稿）**：https://archive.fosdem.org/2026/events/attachments/T3PSFN-zero_to_matmul_with_the_et-soc-1/slides/267107/zerotomat_asnyquu.pdf

## 📺 视频讲了什么

一场教科书级的"性能优化现场秀"：讲者拿到一块 PCIe 加速卡——ET-SoC-1（Esperanto Technologies 的众核芯片，1093 个 RISC-V 核，2025 年被 AINekko/AI Foundry 接手并全面开源），目标是把最朴素的 512×512 fp32 矩阵乘法从 **7 MFLOP/s** 一路优化到芯片理论峰值 **10.6 TFLOP/s**，全程 20 分钟、分三幕："Going Parallel → Being Clever → Magic Hardware"。每一步都给出实测数字：7 MFLOP/s → 3.4 GFLOP/s → 13.1 GFLOP/s → 104 GFLOP/s → 312 GFLOP/s → 1.64 TFLOP/s → 2.94 TFLOP/s → 7.05 TFLOP/s → **10.25 TFLOP/s**，提速约 **150 万倍**，距理论峰值仅差几个百分点。

## 🔑 关键内容

**硬件底子（画面：开发板实物照片 + 框图，slides 转录）**

![ET-SoC-1 开发板](assets/2026-12-18/etsoc1-board.jpg)

- 芯片含 1093 个 RISC-V 核（RV64IMFC + 自定义扩展）：去掉 5 个特殊核（4 maxion + 1 service processor）、32 个良率备份核、32 个跑默认固件的核，剩 **1024 个 "minion" 核**；每核 2 hart（类似超线程），共 2048 个可编程 hart，固定 650 MHz 跑分保证可复现。
- 每核 8 条向量 lane（自定义 SIMD，**不是** RVV 标准向量扩展），每条 FMA 算 2 个 fp32 操作 → 理论 10.6 TFLOP/s。板载 4 GiB×4 LPDDR4x，PCIe Gen4 x8。
- 全栈开源在 GitHub（aifoundry-org）：软件、固件、手册、**完整模拟器**都有，RTL 据称"很快开源"。

**第一幕 Going Parallel：没有缓存一致性的世界**

![内存层次结构](assets/2026-12-18/etsoc1-memory-hierarchy.jpg)

- 用 `mhartid`（RISC-V 的 hart 编号 CSR，类比 CUDA 的 threadIdx/blockIdx）并行化循环。坑：并行内层 j 循环结果**算错**——因为芯片有多达 2465 个 cache 且**互相之间没有任何一致性**（GPU 程序员习以为常，CPU 程序员会震惊）。两个 hart 各写同一条 64 字节 cache line 的不同字，后 flush 的整行覆盖先 flush 的。
- 解法：芯片提供自定义 "L"（发到最近 L2$）和 "G"（按地址选 cache、表现出一致性但更慢）内存指令；用 `store_l()` 写入即得正确结果（3.4 GFLOP/s）。
- 用满 2048 hart → 13.1 GFLOP/s；再用满 8 向量 lane（编译器还不支持 fp32x8，代码是手工汇编的，讲者现场喊话 LLVM hacker 来接活）→ **104 GFLOP/s**。

**第二幕 Being Clever：指令配比决定性能**

![FMA 占比](assets/2026-12-18/etsoc1-fma-percent.jpg)

- 把 a/b 矩阵预置进 L2Scp（scratchpad，可当普通内存用的 SRAM，延迟同 L2$）→ 3× 提速至 312 GFLOP/s。
- 核心洞察：内层循环只有 **14.3% 是 FMA**，57.2% 是"其他"指令 → 用分块（blocking）把每次外层迭代工作量 ×4：1×8 → 2×16 分块，FMA 占比升到 32% → **1.64 TFLOP/s**；再来一次到 4×32，FMA 占比 62.8% → **2.94 TFLOP/s**。
- 彩蛋：汇编里有条看似莫名其妙的 `fsgnjx.s` 指令，实为 A0 版硅片（首批流片，必有 bug）的软件 workaround。

**第三幕 Magic Hardware：张量单元 + 软件流水线**

![张量硬件框图](assets/2026-12-18/etsoc1-tensor-hardware.jpg)

- RISC-V 前端每周期只能发射 1 条指令，但芯片另有三个"绿色盒子"——Tensor Compute / Tensor L1 Load / Tensor L2 Load——**各自也能每周期发射 1 条指令，与前端并行**。一条标量 `csrw` 就能给 Tensor Compute 排队最多 512 条指令，异步执行。
- 通过 CSR 写内联汇编驱动（`aif.tensor_load/fma/wait/store`），跑 16×16 fp32 matmul accumulate → **7.05 TFLOP/s**。

![张量内联汇编](assets/2026-12-18/etsoc1-tensor-asm.jpg)

- 最后一招是**软件流水线**：把首个 A-type load 剥离到循环前、末尾 FMA 剥离到循环后，循环体内 FMA 与 load 互不依赖可并行，还省掉一条 wait → **10.25 TFLOP/s**，"sufficiently close to my goal"，收工。

**资料补充（web_search）**：Peter Cawley 即 corsix.org 博主，2025-10 写过《Esperanto lives on at AINekko》报道此芯片开源；LLVM 已在 2026-01 合并了 ET 扩展的 RISC-V 后端 PR（llvm-project#174571）；德国 GWDG 有 4 节点×8 卡的 ET-SoC-1 集群对研究者开放。

## 🛠 值得学的点

1. **"指令配比"是性能优化的第一性视角**：不看 IPC、不看火焰图，先数内层循环里 FMA/Load/Other 各占多少，把 FMA 占比从 14% 堆到 63% 就直接换来 20× 提速。这个思路对 Java 工程师同样成立——热路径里"真正干活的字节码"占比是多少？其余都是边界检查、装箱、间接调用？
2. **无一致性缓存 + scratchpad 是 AI 芯片的常态**：GPU/NPU 编程模型（显式内存、无缓存一致性、软件流水线）才是 AI Infra 的"普通话"。这场演讲是理解 GPU 为什么长这样的绝佳 CPU 视角对照——你亲手写过 `store_l` 之后，就懂了 CUDA 为什么要区分 shared memory 和 global memory。
3. **异构发射的调度思想**：一条标量指令给协处理器排 512 条异步指令，本质是"批量提交 + 等待栅栏"（类比 JDBC batch execute）。做 AI Infra 的 serving 层（如 vLLM 的 continuous batching）玩的是同一套哲学：摊薄提交开销、让主循环永不为辅路等待。

## ⚠️ 局限

- 音频未听，内容基于官方 VTT 字幕 + 讲者上传的 slides PDF（含全文讲稿）交叉核对，可信度高；字幕把 matmul 转写成 "Matmo"、firmware 转写成 "rmware" 等已按 slides 校正。
- 两个 slides PDF 附件中较大的那个（23 MB，疑为含图版）下载超时损坏，只成功解析了 8 页文字版；框图细节以 bl vision 逐帧识别为准（5 张截帧全部 vision 复核）。
- 现场 Q&A 无（演讲卡点结束），讲者提到"细节可下载 slide deck 对照硬件手册"。
