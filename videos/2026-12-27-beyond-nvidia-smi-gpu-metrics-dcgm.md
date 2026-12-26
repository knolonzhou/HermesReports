# 别只盯着 nvidia-smi：用 DCGM 看穿 GPU 真实性能（FOSDEM 2026）

- **视频**：[Beyond nvidia-smi: Tools for Real GPU Performance Metrics](https://mirrors.dotsrc.org/fosdem/2026/h1301/BBYZLU-gpu-performance-monitoring.av1.webm)（FOSDEM 2026，H.1301，14:44，av1.webm 50MB）
- **来源页**：[archive.fosdem.org/2026/schedule/event/BBYZLU-gpu-performance-monitoring](https://archive.fosdem.org/2026/schedule/event/BBYZLU-gpu-performance-monitoring/)
- **讲者**：Yash Panchal（Percona 质量工程师，测试数据库出身——正是 12-07 那场 MIG 演讲的同一位讲者，这是他预告的"monitoring 篇"）

## 📺 视频讲了什么

一场"GPU 监控新手避坑指南"：为什么 `nvidia-smi` 显示 100% 利用率却不代表 GPU 真在干活？如何用 NVIDIA 的 DCGM（Data Center GPU Manager，数据中心 GPU 监控工具）拿到 Tensor Core、SM（Streaming Multiprocessor，GPU 计算核心组）级别的细粒度指标，判断负载是"忙"还是"空转"，并估算实际 TFLOPS。全程真实命令行演示 + 指标速查表，是 AI Infra 运维视角的实用 15 分钟。

## 🔑 关键内容

**画面里看到的（字幕全文 + 4 帧 vision 逐字转录交叉核对）：**

- 核心反例：同一个 H100 上跑 FP32 和 FP16 两个负载，`nvidia-smi` 都显示 100% 利用率；换 `dcgmi dmon` 一看，FP32 的 **Tensor Core 利用率是 0**（H100 的 FP32 默认不走 Tensor Core，落在普通 CUDA core 上），FP16 才真正把 Tensor Core 打满。结论：**GPU utilization ≠ GPU efficiency**，只看 nvidia-smi 决定"要不要加卡"会白花钱。
- Tensor Core（张量核心：NVIDIA 在硬件里实现的矩阵乘加单元，AI 负载的加速来源）监控四指标（幻灯片逐字转录）：`DCGM_FI_PROF_PIPE_TENSOR_ACTIVE`（code 1004，总活跃度）、`..._IMMA_ACTIVE`（1013，INT8）、`..._HMMA_ACTIVE`（1014，FP16/BF16）、`..._DFMA_ACTIVE`（1015，FP64）；外加 `SM_ACTIVE`（1002，warp 是否在跑）和 `SM_OCCUPANCY`（1003，活跃 warp / SM 总 warp 容量）。
- 数量级差距（引用 NVIDIA H100 官方 spec 表，画面逐字转录）：H100 SXM5 的 FP16 CUDA core 峰值 **120 TFLOPS**，FP16 Tensor Core 峰值 **1000 TFLOPS**（稀疏化可到 2000）——**8~10 倍**。所以推理负载第一优先级是确认 Tensor Core 真的被用上；已有 FP32 负载可考虑转 TF32（TensorFloat-32，Tensor Core 支持的"截断版 FP32"格式）。
- TFLOPS 估算公式（幻灯片原文）：`PEAK TFLOPS × SM ACTIVITY × SM OCCUPANCY × TENSOR ACTIVITY`。稳定负载估得准，突发型负载因指标是时间平均而失真。
- 诊断组合拳：**高 SM occupancy + 低 SM activity + 高 VRAM 占用 = SM 被占着但在等数据**——典型瓶颈是 CPU→GPU 的数据搬运（PCIe 传输），不是算力不够。讲者原话：如今 compute 涨得飞快，卡脖子的是内存带宽和主机传输。
- `dcgmi` 还有 policy 功能：注册"温度超 60°C 告警"之类的策略，后台每 5 秒巡检、越界即在终端通知，替代人肉 `watch nvidia-smi`。生产监控走 dcgm-exporter + Prometheus/Grafana 建 dashboard。Nsight Compute/System 更细但闭源；DCGM 是 open core（exporter 可贡献）。

**资料补充：**

- DCGM 指标默认采样间隔内做平均，所以看到的 1002/1003/1004 都是"这段时间的比例"，不是瞬时值——和 JVM 里 JFR 的采样式 profiler 一个道理。
- `dcgmi dmon -e 1004,1002,1003 -d 1000` 即可复现演示（-e 指标码、-d 毫秒间隔）。

![dcgmi 安装与 client-server 工作流](assets/2026-12-27/gpuperf-310.jpg)

![Tensor Core 四指标 DCGM code 速查表](assets/2026-12-27/gpuperf-434.jpg)

![H100 spec 表 + TFLOPS 估算公式](assets/2026-12-27/gpuperf-595.jpg)

![完整 DCGM code 参考表](assets/2026-12-27/gpuperf-762.jpg)

## 🛠 值得学的点（给转 AI Infra 的 Java 工程师）

1. **把"利用率"当谎言，先问指标语义再下结论**——`nvidia-smi` 的 100% 只表示"有 SM 在忙"，不表示忙到什么程度；正如 Java 里 CPU 100% 不等于业务吞吐正常，GC 时间占比、锁等待才是真相。上生产 GPU 池前把 DCGM exporter 接进现有 Prometheus 体系即可。
2. **occupancy/activity 分离是通用的资源诊断思维**：occupancy 高 + activity 低 = 资源被占住但在等 IO。同构于线程池满但 QPS 低（都在等下游）。排查 GPU 推理慢先套这个公式，再决定是加卡还是修数据管道。
3. **精度选择直接决定 8~10 倍性能差**：Java 工程师熟悉"选对数据结构差一个数量级"，GPU 上是"选对精度格式差一个数量级"——部署模型时确认权重/激活量化到 FP16/BF16/INT8 并验证 HMMA/IMMA 指标非零，比任何 kernel 优化都先做。

## ⚠️ 局限

- 内容以字幕 VTT 全文为准 + vision 转录了 4 张关键幻灯片（指标表、spec 表、工作流图）；190-203 秒附近的"FP32 vs FP16 对比"演示页抽帧两次 OCR 均失败，该页数字未能逐字核对（但字幕已描述其结论）。
- 音频中部分专有名词被字幕转错（如 "matrix" 实为 "metrics"、"DRM" 实为 "DRAM"），笔记已按上下文纠正；讲者口音下个别命令参数未逐字确认。
