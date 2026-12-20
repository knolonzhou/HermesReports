# 给 vLLM 提速的两把刀：量化 + 投机解码（什么时候用哪把，数据说话）

- 🎬 视频直链（AV1/WebM，99.1 MB）：https://video.fosdem.org/2026/aw1120/WJUJ3R-accelerating_vllm_inference_with_quantization_and_speculative_decoding.av1.webm
- 📄 来源页面：https://fosdem.org/2026/schedule/event/WJUJ3R-accelerating_vllm_inference_with_quantization_and_speculative_decoding
- ⏱ 时长：约 27 分 34 秒（ffprobe 实测 1654s）｜🎤 讲者：Eldar Kurtić（Red Hat 首席研究科学家 / ISTA，vLLM 量化与投机解码方向核心贡献者）
- 🏷 会场：FOSDEM 2026 · Open Research track（AW1.120）

## 🎯 30 秒版本

vLLM（社区事实标准的开源 LLM 推理引擎）默认配置已经很快，但还有两条正交的提速路径：**量化**（把权重/激活从 BF16 压到 FP8/INT8/INT4，有损但精度损失可控）和**投机解码**（小模型起草、大模型验证，无损加速）。这场演讲最有价值的不是概念，而是"什么时候用哪个"的实测数据：低 QPS 用 INT4 纯权重量化、高 QPS 用 W8A8、投机解码在低负载区最赚（2-2.7x）而高负载可能反而变慢。配套工具链 llm-compressor / speculators / GuideLLM 全部开源在 vLLM 项目下。

## 📺 视频讲了什么

讲者先用一页讲清 vLLM 的地位（Berkeley 学生项目起家，如今 NVIDIA/AMD/TPU/Neuron/Gaudi 各家硬件团队都参与适配，模型厂商配合做 day-0 支持）。然后从推理的物理过程切入：一次 forward pass 就是"把权重从 HBM 搬进 tensor core 算一下再写回"，循环上百次——所以优化只有两个方向：**少搬字节**（weight-only 量化）或**算得更快**（weight+activation 量化，把矩阵乘推进 FP8/INT8 tensor core，H100 上 FLOPS 直接翻倍）。量化部分给了 llm-compressor 的完整代码演示、DeepSeek-R1-Distill 全家族 6 个模型的精度对比柱状图、以及一张决定性的 latency-vs-QPS 曲线图。投机解码部分讲原理（speculator 起草 3-5 个 token，verifier 一次 forward 验证，接受几个就白赚几个）、代价（speculator 模型需要训练）和适用区间（低 RPS 区 2-2.7x 加速，高 RPS 区可能 <1x）。

## 🔑 关键内容

**1. 量化的两个正交收益（口述 + 金字塔图）**
- Weight-only（W4A16）：只压权重 → 减少 HBM→tensor core 的搬运字节，**memory-bound 场景**（低并发）受益；
- Weight+Activation（W8A8）：矩阵乘两个操作数都压 → 用上 FP8/INT8 tensor core（H100 上 BF16 约 2000 TFLOPS，FP8/INT8 翻倍），**compute-bound 场景**（高并发）受益。
- 是否需要校准数据：激活里的 outlier（个别通道数值比其他大几个数量级，会把小值全挤成 0）是主要难点，需要一小批校准 token 跑 forward 定位 outlier 再用 SmoothQuant 之类算法处理；不需要校准的动态 FP8 甚至能在 CPU 上做。

**2. 精度损失到底多大？（vision 逐页转录的柱状图，评测 = AIME 2024 + MATH-500 + GPQA-Diamond 平均分）**
| 模型 | BF16 | FP8-W8A8 | INT8-W8A8 | INT4-W4A16 |
|---|---|---|---|---|
| Llama-8B | 61.5 | 61.5 | 60.7 | 61.1 |
| Llama-70B | 76.2 | 76.6 | 76.6 | 75.0 |
| Qwen-1.5B | 50.5 | 51.2 | 49.4 | **40.6** |
| Qwen-7B | 65.9 | 66.7 | 66.5 | 64.7 |
| Qwen-14B | 72.8 | 73.4 | 73.2 | 72.8 |
| Qwen-32B | 77.4 | 77.9 | 77.8 | 76.8 |

结论（口述）：FP8/INT8 与 BF16 几乎不可区分，精度恢复 95-100%；INT4 小模型（Qwen-1.5B 掉了约 20%）要小心，但团队做了上百万次评测（论文 "Give me FP8 or give me death"）**从未遇到过精度恢复低于 90% 且无法靠调校准修复的案例**。

**3. 决定性的一张图：latency vs QPS（vision 转录，Llama-3.1-8B-Instruct，1×A6000，docstring 生成）**
三条曲线：BF16（1 QPS 时 ≈27ms）、W8A8-INT（≈18ms）、W4A16-INT（≈12ms 起步最低）。**W4A16 绿线在 ≈4 QPS 处出现拐点开始陡升**，≈5.4 QPS 时与 BF16 汇合（≈93ms）——之后 weight-only 量化反而比不量化更慢（dequantize 开销白付）。W8A8 黄线则一路平缓延伸到 ≈7.5 QPS（≈70ms），是高负载下的最优解。实操含义：**部署前先搞清楚自己的服务落在曲线哪一段**，用 GuideLLM（vLLM 项目的基准测试工具）模拟真实负载画出自己的这张图再选方案。

**4. 投机解码：无损但有前提（口述 + vision 转录图表）**
- 原理图（"Once upon a time" 例子）：小 speculator 起草 2 个 token → 大模型 verifier 一次 forward 验证 → 接受前缀继续。文本输出与不用时**逐 token 保证一致**（无损），代价是要训练一个 speculator 模型（EAGLE/EAGLE-3/HASS 算法，speculators 库支持，RedHatAI Hub 有现成的）。
- 批处理开销柱状图（vision 转录，Llama-3.3-70B）：batch 1-4 验证几乎无额外开销（100%），batch 64 时 slowdown ≈150%。
- 两张 Qwen3-32B 延迟曲线（vision 转录）：Math Reasoning 场景低 RPS 区加速最高 **≈2.0x**；Coding 场景 **RPS ≈0.18 是交叉点**，更高负载投机解码反而劣化（speedup <1）。口述总结：整体 2-5x 取决于模型大小和 speculator 质量，低延迟场景最赚。
- vLLM 里的用法（Q&A）：单实例内挂 speculator，`vllm serve` 加个参数即可，tensor parallel 只切大模型，speculator 太小不值得切。

**5. Q&A 里的两个彩蛋**
- 校准 token 数：约 500K-1M token 之后收益趋近于零，再多是浪费；
- llama.cpp 的 GGUF 量化模型能否进 vLLM：能加载但"不是充分测试的路径，性能不佳"，Red Hat 有新团队专门做 llama.cpp 一等公民支持（与 12-20 读的 API remoting 演讲呼应）。

![精度对比柱状图 "…but what about accuracy?"（12:15 处截帧，vision 核对）](assets/2026-12-21/vllm-735.jpg)
![latency vs QPS 图 "…but what about speedups?"（15:00 处截帧，vision 核对）](assets/2026-12-21/vllm-900b.jpg)
![投机解码 Qwen3-32B 延迟/加速比曲线（20:50 处截帧，vision 核对）](assets/2026-12-21/vllm-1250.jpg)

## 🛠 值得学的点（写给想转 AI Infra 的 Java 工程师）

1. **"瓶颈在哪一层决定优化手段"是通用工程思维**：推理慢分 memory-bound（搬数据慢）和 compute-bound（算得慢）两种病，药方完全不同——低并发用 W4A16 省搬运、高并发用 W8A8 省计算，用错药反而更慢。等价于 Java 里"先 profiler 定位是 IO 密集还是 CPU 密集再决定加缓存还是加线程"，别凭直觉优化。
2. **无损加速的本质是"便宜的预计算 + 一次性批量验证"**：投机解码利用大模型 forward 一次验证 N 个 token 的成本 ≈ 生成 1 个 token（batch 维度有富余算力）。这个模式可迁移到任何"验证比生成便宜"的系统——乐观锁、批量预取、CDN 预热都是同一族。
3. **别信通用结论，画自己的曲线**：演讲反复强调 4 QPS 拐点这类数字是"这个模型+这块卡+这种负载"的产物，换个部署就变。GuideLLM 这类压测工具应该进你的部署 checklist，就像上线前必跑 JMeter。

## ⚠️ 局限

- 内容基于官方 VTT 字幕全文（约 2.76 万字符）+ bl vision 两轮逐页幻灯片转录（第一轮拿到投机解码部分 Slide 10-13 全文，第二轮拿到量化部分 Slide 9-10 的完整图表数值；Slide 1-8 的转录被工具输出截断，其内容以 VTT 口述为准）交叉核对。
- vision 自报代码页有 1-2 字符辨识误差；柱状图/曲线图数值是模型对像素的估读，与论文原值可能有 ±1 以内偏差（图注标明来源论文：Kurtić et al. 2025 两篇）。
- 演讲时间被压到 27 分钟（原定 30），speculative decoding 的结果页讲者自己说"skip through the results"，部分数字来自 Red Hat 官方博客补充（1.5-2.5x 典型加速、Llama-4-Maverick 高吞吐区最高 4.9x），已在文中标注来源。

## 🧠 关键概念表

| 术语 | 白话解释 | 为什么重要 |
|---|---|---|
| 量化 | 把权重从 16 位浮点压成 8 位/4 位，用精度换体积和速度 | 显存和带宽是推理最贵的资源 |
| BF16 | 当前 LLM 训练/推理的标准浮点格式 | 量化的基线 |
| W8A8 / W4A16 | 权重8位+激活8位 / 权重4位+激活16位 | 前者省计算，后者省搬运 |
| tensor core | GPU 里专做矩阵乘的硬件单元，精度越低算得越快 | H100 上 FP8 比 BF16 快一倍 |
| 校准数据 | 一小批代表性 token，跑一遍模型找出激活 outlier | 决定量化后精度能否恢复 |
| outlier | 激活里个别通道数值大几个数量级的现象 | 量化的头号敌人 |
| 投机解码 | 小模型起草多 token、大模型一次验证，无损加速 | 低并发场景 2x+ 提速 |
| speculator/verifier | 起草的小模型 / 验证的大模型 | speculator 要专门训练 |
| memory-bound / compute-bound | 瓶颈在搬数据 / 在算数 | 选量化方案的判断依据 |
| GuideLLM | vLLM 官方压测工具，模拟真实负载画延迟曲线 | 部署前定位自己在曲线哪段 |
