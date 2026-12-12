# TT-Boltz：在 Tenstorrent 硬件上跑药物发现（FOSDEM 2026 AI Plumbers）

- **视频直链**：https://video.fosdem.org/2026/ud2120/AJLNVH-tt-boltz.mp4
- **来源页面**：https://fosdem.org/2026/schedule/event/AJLNVH-tt-boltz/
- **讲者**：Moritz Thüning（Tenstorrent 高级 FAE，慕尼黑工业大学硕士论文即"把 Boltz-2 移植到 Tenstorrent 加速器"）
- **时长**：17 分 54 秒（FOSDEM 2026-01-31，AI Plumbers devroom 当日收官场）
- **项目**：https://github.com/moritztng/tt-boltz（MIT 开源）｜论文：https://moritztng.github.io/thesis/thesis.pdf

## 📺 视频讲了什么

TT-Boltz 把 Boltz-2（生物大分子结构预测模型，可理解为"开源版 AlphaFold 3 加强版"）移植到 Tenstorrent Blackhole p150 加速卡上，用于预测蛋白质 3D 结构和"小分子药物-蛋白质结合强度"。这个项目 2024 年 11 月还是大学生课业之余的 hobby project，一年后讲者靠它直接拿到了 Tenstorrent 的 offer——现场还跑了真机 demo（SSH 终端推理 + 网页端可视化），是少见的"从爱好到职业"完整故事。幻灯片讲解 + 双 demo，全程有官方 VTT 字幕。

## 🔑 关键内容（VTT 字幕 + bl vision 逐页读幻灯片交叉核对）

1. **背景科普**（画面页 6）：蛋白质 = 氨基酸链（序列）→ 折叠成 3D 结构 → 结构决定功能。预测结构是困扰生物学界 50 年的问题，AlphaFold2 因此拿了 2024 诺贝尔化学奖。Boltz-2 沿袭 AlphaFold 3 架构并**新增结合亲和力预测**（药物分子能不能"卡住"有害蛋白、卡多紧），且完全 MIT 开源——据讲者口述，如今生物科技实验室实际都用 Boltz 而不再用 AlphaFold（官方未证实，是讲者观点）。资料补充：Boltz-2 出自 MIT Jameel Clinic，亲和力预测精度逼近传统物理仿真 FEP 方法但快 1000 倍（https://boltz.com/boltz2）。
2. **硬件**（画面页 4-5，实物照片）：Blackhole p150 是当前 Tenstorrent 最强 PCIe 卡，32GB GDDR6 + **210MB 显式可控 SRAM**（scratchpad，程序能精确决定数据在里面停留多久——对比 GPU 的 cache 只能隐式控制，这是架构级差异）。每个 Tensix core = 5 个 RISC-V 核 + 矩阵计算单元 + 双路由器 + 1.5MB L1，整颗芯片就是 core 网格。讲者用的是装 4 卡的 QuietBox 工作站，下一步计划扩到 32 处理器的 Galaxy 服务器。
3. **模型为何难移植**（画面页 7-9）：Boltz-2 = 48 层 Pairformer（含 3 次 recycling）+ 扩散模块（200 步迭代）+ MSA/Template/Confidence/Affinity 模块。最麻烦的是 **pair representation**（成对表示，N×N×C 的三维张量，记录"每对氨基酸之间"的关系）：激活内存随序列长度**平方**增长、Triangle Attention/Multiplication 时间复杂度**立方**增长——大分子跑起来内存大头是激活值不是权重。移植方式（画面页 10 代码）：用 TTNN 重写大模块，再套一层 PyTorch wrapper（`class PairformerModule(TorchWrapper)`），上游代码无感替换。
4. **性能优化四板斧**（画面页 11-12）：① FlashAttention-2 集成——Triangle Attention 本质就是把标准注意力公式里的 attention mask（所有 head 共享，沿 head 维广播）换成 triangle bias（每个 head 不同，需沿 batch 维广播），先试了置换维度太慢，最终给 FA2 kernel 加了 batch broadcast 支持直接复用；② 算子融合（QKV 三个线性变换合成一个大矩阵乘，提高算术强度喂饱矩阵单元）；③ chunking（激活值切块以塞进 SRAM）；④ 混合精度（默认 BF16，Triangle Attention 可全用 block FP8）。
5. **跑分**（画面页 13-15，柱状图数字照抄）：推理时间 Blackhole vs AMD Ryzen 5 8600G CPU：128 氨基酸 8.0s vs 51.0s，1024 氨基酸 106.7s vs 9284.6s（87 倍）。**性价比**对比更有意思：按"每美元每小时预测数"，p150（$1400）在 128/256/512 长度全面碾压 RTX 5090（$3000），1024 长度被小幅反超——讲者坦言大蛋白还有 bug 待修。运行时分布图：序列越长 Pairformer 占比越高（约 20%→72%），因为只有它含立方复杂度模块。
6. **真机 demo**（画面页 16-18）：终端 SSH 推理血红蛋白，日志可见 Diffusion 200 步用时 59s、总计 "Inference complete in 64.31 seconds"；Web App 输入氨基酸序列点 "Run Prediction"，右侧实时渲染蓝色预测 vs 绿色实验真值叠加的丝带模型，指标卡显示 CONFIDENCE 0.91 / PLDDT 0.92（画面读数）。Q&A 确认：NVIDIA 对比同为 BF16，但未用 FP8。

![Blackhole p150 卡与 QuietBox 实物照](assets/2026-12-13/ttb_hw.jpg)
![Boltz-2 pipeline：Pairformer 48 blocks + 扩散 200 步](assets/2026-12-13/ttb_pipeline.jpg)
![Triangle Attention：mask 换成 per-head bias](assets/2026-12-13/ttb_triattention.jpg)
![Blackhole vs CPU 推理时间柱状图](assets/2026-12-13/ttb_cpu_perf.jpg)
![每美元每小时预测数：p150($1400) vs RTX 5090($3000)](assets/2026-12-13/ttb_priceperf.jpg)
![Web App demo：预测 vs 实验真值叠加](assets/2026-12-13/ttb_webdemo.jpg)

## 🛠 值得学的点（写给想转 AI Infra 的 Java 工程师）

1. **"换后端不换接口"的 wrapper 模式**：TTNN 重写内核 + PyTorch 外壳，等价于你写 JDBC 驱动适配层——底层从 MySQL 换成 TiDB，业务代码零改动。移植/替换推理后端时这是标准打法，值得记住这个分层。
2. **显式内存（scratchpad）是新一代加速器的共同趋势**：GPU cache 由硬件隐式管理，Blackhole 的 210MB SRAM 由软件显式调度。类比：从"JVM 帮你 GC"到"手动管理 off-heap 内存"——控制力换性能，也换复杂度。理解这点才能看懂为什么各家 AI 芯片（Groq、Cerebras、Tenstorrent）都押注 SRAM。
3. **性能分析思路通用**：先看运行时分布（哪个模块占比随输入规模增长）再决定优化目标——和 Java 里先火焰图后优化的纪律完全一致。立方复杂度模块在大输入下必然吃掉一切，优化小模块只在小输入场景有意义。

## ⚠️ 局限

- 性价比柱状图无数字标签，柱高为 bl vision 目测估值（±10% 级误差）；"Boltz 已成行业标准"为讲者口述，未经第三方证实。
- VTT 为机器转写，专有名词错漏多（Tenstorrent→"Ben Storin/Tense-Dorin"、Blackhole→"black hole"、FP8→"block f p8"），已按上下文和幻灯片原文纠正；口述细节可能有偏差。
- Web demo 指标卡第三个标签小字模糊（疑似 pair 相关指标），未能读出；多卡扩展（QuietBox 4 卡/Galaxy 32 处理器）只是路线图，无数据。
