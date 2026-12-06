# GPU 切片分租：用 MIG 把一张 H100 当多张卡卖给 AI 推理

- **视频**：[GPU Virtualization with MIG: Multi-Tenant Isolation for AI Inference Workloads](https://mirrors.dotsrc.org/fosdem/2026/h2213/7UVSNE-gpu-virtualization-with-mig.av1.webm)（FOSDEM 2026，Virtualization & Cloud Infrastructure track，H.2213，约 22 分钟）
- **来源页**：[fosdem.org/2026/schedule/event/7UVSNE](https://fosdem.org/2026/schedule/event/7UVSNE-gpu-virtualization-with-mig/)
- **讲者**：Yash Panchal（Percona SDET III）

## 📺 视频讲了什么

一张 H100 有 80GB 显存，但很多推理任务根本用不完——问题是多个任务混跑时互相抢资源、一个 OOM（Out Of Memory，显存爆掉）全崩。这个演讲系统讲了 NVIDIA MIG（Multi-Instance GPU，多实例 GPU：把一张物理卡在硬件层面切成多个互相隔离的"小 GPU"，A100/H100/B200 支持）的原理、分区怎么切、哪些切法浪费资源，并用视频生成模型 Wan2.2 在 H100/B200 上做了 Full GPU vs MPS vs MIG 三种模式的实测对比。

## 🔑 关键内容

**画面里看到的：**

- GPU 共享三分类：Time Slicing（时间片轮转，上下文切换开销大）、MPS（Multi-Process Service，软件层让多进程共用 GPU，最多 48 个 client，但隔离是"软"的）、MIG（硬件隔离，最多 7 个分区，有 QoS 保证——带宽和算力都是独占的）。
- A100 的切法很直白：**内存切成 8 份（每份 10GB）、算力切成 7 份**，先切内存再分配算力，顺序不能反。H100 的 profile 命名如 `3g.40gb` = 3 个算力 slice + 40GB 显存。
- 切片有 overhead：H100 上 1g=16 个 SM（Streaming Multiprocessor，GPU 里的计算核心组），但 3g=60 SM 而不是 48——因为切得越大，额外引擎资源分配越多。
- 会浪费资源的坑：**2×3g.40gb 只用掉 6/7 算力，白白浪费 14%**；7×1g.10gb 算力用满但第 8 份内存闲置。幻灯片给出了 H100 全部"零浪费"组合清单（19 种 profile 配置表）。
- 实测环节：Wan2.2 S2V 14B（约 55GB 显存）和 Ti2V 5B（约 21GB）跑视频生成。MPS 模式下两个 14B 并跑直接一个 OOM；MIG 模式 2×Ti2V 5B 稳定跑通但比整卡慢（6m50s vs 4m2s）——换来的是" Guaranteed"隔离。B200（180GB）在 MPS 下能并跑 5 个 Ti2V，明显强于 H100。
- 操作命令很简单：`nvidia-smi -i 0 -mig 1` 开 MIG → `nvidia-smi mig -cgi 9,9 -cci` 建分区 → `CUDA_VISIBLE_DEVICES=MIG-<UUID>` 跑任务。监控走 dcgm-exporter + Prometheus/Grafana。

**资料补充：**

- MIG 从 A100 引入，是云厂商做多租户 GPU 池的基石（GKE/AKS 的 GPU 共享都基于它）。MIG 和 MPS 可以嵌套（MIG 实例内再跑 MPS），但 MPS 已启用时不能创建 MIG 分区。
- 讲者来自 Percona（数据库公司），所以这个视角偏"DBA 式容量规划"：把 GPU 当资源池切分、算浪费、上监控——和 Java 工程师熟悉的 JVM 容器资源限额（cgroup limits）思路同构。

![GPU 共享方式分类：时间共享 vs 空间共享](assets/2026-12-07/gpu-sharing-methods.jpg)

![三种共享方式对比表，MIG 红框标出](assets/2026-12-07/sharing-comparison.jpg)

![Wan2.2 视频生成模型三种模式实测对比表](assets/2026-12-07/wan22-benchmark.jpg)

## 🛠 值得学的点

1. **MIG 是 AI Infra 岗位高频考点**：面试聊"GPU 利用率优化"时，能分清 Time Slicing/MPS/MIG 三者适用场景（不稳定负载→MPS 弹性共享；稳定多租户→MIG 硬隔离）就已经超过大多数候选人。
2. **"切分即碎片"的工程直觉**：MIG 的 7 算力/8 内存不对齐导致组合浪费，和 JVM 内存分页、K8s node 资源碎片是同一类问题——任何静态切分方案都要先算清楚"切不整除时浪费多少"。
3. **监控栈直接复用 Java 经验**：dcgm-exporter→Prometheus→Grafana 和 JVM 应用的 micrometer→Prometheus→Grafana 完全同构，Java 工程师转 AI Infra 这块几乎零成本迁移。

## ⚠️ 局限

- 视频理解基于画面抽帧，**音频内容（讲者口述的细节、Q&A）未覆盖**；实测表格中的部分数字来自 AI 读图，个别数值可能有识别误差（如 4m5s/4m2s 这类小字）。
- 演讲没有现场 live demo，都是终端截图，命令输出的完整内容未在报告中逐字还原。
