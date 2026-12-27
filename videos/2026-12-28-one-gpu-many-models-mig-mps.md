# 一块 GPU 跑多个模型：MIG vs MPS 实测翻车记录（FOSDEM 2026）

- **视频**：[One GPU, Many Models: What Works and What Segfaults](https://mirrors.dotsrc.org/fosdem/2026/ud2120/B39JSW-one-gpu-many-models.av1.webm)（FOSDEM 2026，AI Plumbers devroom，UD2.120，20:14，av1.webm 79MB）
- **来源页**：[fosdem.org/2026/schedule/event/B39JSW-one-gpu-many-models](https://fosdem.org/2026/schedule/event/B39JSW-one-gpu-many-models)（附官方[幻灯片 PDF](https://fosdem.org/2026/events/attachments/B39JSW-one-gpu-many-models/slides/266863/one-gpu-m_cuo5ojs.pdf)）
- **讲者**：Yash Panchal（Percona SDET III——正是 12-07 MIG 演讲和 12-27 nvidia-smi/DCGM 演讲的同一人，这是他的"实测翻车篇"，三场凑成 GPU 三部曲）

## 📺 视频讲了什么

在一块 H100（80GB）上同时跑多个视频生成模型（Wan2.2 系列：14B 图+音生视频、5B 文生视频）会怎样？讲者把三种 GPU 共享方案——Time Slicing（时间片轮转）、MPS（Multi-Process Service，软件共享）、MIG（Multi-Instance GPU，硬件分区）——全部实测一遍：哪些配置 OOM 崩了、哪些能跑、每个视频生成花几分钟，最后对比 B200（180GB）。结论：**没有银弹，MIG 隔离好但浪费大，MPS 灵活但会被邻居挤死，错峰启动反而最快**。

## 🔑 关键内容

**画面里看到的（VTT 字幕全文 + 4 帧 vision 逐字转录交叉核对）：**

- 三种共享方式对比表（幻灯片逐字转录）：Time Slicing=整卡轮流用，上下文切换开销大，单负载独占全卡（QoS 有保障）；**MPS**=多进程同时共享整卡，最多 **48 个 client**，无 QoS 保证——"资源敏感"，一个进程吃太多另一个就 OOM；**MIG**=硬件切成最多 **7 个固定分区**，严格隔离、无切换开销、QoS 有保障，但资源固定。消费级 GPU 只支持 MPS 不支持 MIG。
- MIG 切片层级（幻灯片 Figure G/H/I）：先切**内存 slice**（A100 约 1/8 卡=5GB）再配**compute slice**（约 1/7 卡）；组合有讲究——`1c.4g.20gb` 看着是 4 个隔离计算实例，但那 20GB **内存是共享的**，负载一重照样 OOM；而单个 `4g.20gb` 大实例又可能闲置计算。H100 的 1g 档=16 SM、3g 档=60 SM、7g 档=132 SM，"永远有边角料浪费，没有免费午餐"。
- **实测结果表**（Figure P 逐字转录，H100 80GB，480p 视频生成）：
  | 配置 | 方案 | 显存 | 结果 | 每视频耗时 |
  |---|---|---|---|---|
  | 1× Wan2.2 S2V 14B | 整卡 | 恒定~55GB，峰值~58GB | ✅ | 4m5s |
  | 1× Wan2.2 TI2V 5B | 整卡 | 恒定~21GB，峰值~33GB | ✅ | 4m2s |
  | 2× 14B | MPS | OOM | ❌ 一死一活 | 8m50s |
  | 14B + 5B | MPS | ~80GB | ✅（14B 先完成释放显存） | 6m50s / 7m30s |
  | 3× 5B 同时启动 | MPS | OOM | ❌ 一死两活 | 5m45s |
  | 2× 5B | MIG 两实例 | ~80GB | ✅ | 6m50s |
  | **3× 5B 错峰 1 分钟启动** | MPS | ~79GB | ✅ **全活** | **3m20s** |
  | 2× 14B | MIG | — | ❌ 单分区装不下，得上 B200 | — |
- **最反直觉的发现**：3 个 5B 模型同时启动必崩（结尾 30 秒显存从 21GB 冲到 33GB），但**每个进程延迟 1 分钟错峰启动**，3 个视频总共只花 **10m30s**——比任何"整卡串行"方案都快。讲者总结："改变工作流调度策略就能提升吞吐"，不用换硬件。
- MIG+MPS 可嵌套（Figure O）：MIG 实例内部可以再开 MPS daemon 跑多个互信进程，但**顺序有讲究**——先开了 MPS 就不能创建 MIG 实例，必须先停 MPS daemon。
- B200（180GB）对比：显存大但 MIG 分区组合受限，最多切 3 个能用的 profile（14B 模型只能放 2 个）；不过用 MPS 能 3 个大模型并行无压力（12 分钟 3 个视频）、小模型 5 个并行。

**资料补充：**

- Wan2.2 是阿里通义万相开源的视频生成模型；S2V=Speech-to-Video（音频驱动），TI2V=Text/Image-to-Video。
- 讲者当天还有第三场《GPU Virtualization with MIG》（H.2213，18:00），内容与本场 MIG 部分高度重叠，未重复精读。

![三种共享方式对比表](assets/2026-12-28/ogm_300.jpg)

![MIG 分区组合与坑](assets/2026-12-28/ogm_660.jpg)

![性能实测结果表](assets/2026-12-28/ogm_1020.jpg)

## 🛠 值得学的点（写给转 AI Infra 的 Java 工程师）

1. **MPS ≈ 无 QoS 的线程共享，MIG ≈ 硬隔离的容器**：类比 JVM——MPS 像多个线程共享一个堆（谁都能把堆吃爆，OOM 连带崩），MIG 像 cgroup 硬限额（各玩各的，但配额用不完也借不出去）。选型的判断标准一样：负载互信吗？需要 QoS 吗？
2. **峰值显存 ≠ 恒定显存，错峰是免费的扩容**：视频生成负载平时 21GB、最后 30 秒冲 33GB——和 Java 服务的 GC 峰值/大促尖峰同构。与其加机器，先看能不能把多个实例的峰值时段错开（staggered start），实测直接把"必崩"变"最快"。
3. **共享分区的隐藏耦合**：`1c.4g.20gb` 计算隔离但内存共享——买"隔离"时要看清隔离的是哪一层，和云厂商"共享型 vs 独享型实例"的 CPU steal 问题一个套路。

## ⚠️ 局限

- VTT 语音识别错词严重（MIG→"make/mega/make-per-cut"、MPS→"MPR"、Wan2.2→"when 2.2 model"、480p→"4-itip pixels"），本文已按官方幻灯片 PDF 和 OCR 校正；讲者名 VTT 误作 "Josh"，官网核实为 Yash Panchal。
- 音频未直接听；表中 B200 部分数据在视频里讲得快，以幻灯片+字幕为准。最后一张对比图（H100 vs B200 汇总）未单独抽帧转录。
