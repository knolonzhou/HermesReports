# NPU 在 Linux 上到底能不能用？——内核+用户态软件栈全景盘点（FOSDEM 2026）

- **视频**：Review of kernel and user-space Neural Processing Unit (NPU) chips support on Linux（FOSDEM 2026，AI Plumbers devroom）
- **直链**：https://video.fosdem.org/2026/ud2120/QGKD3P-review_of_kernel_and_user-space_neural_processing_unit_npu_chips_support_on_linu.av1.webm（av1.webm 56.7MB，另有 mp4 441.9MB）
- **来源页**：https://fosdem.org/2026/schedule/event/QGKD3P-review_of_kernel_and_user-space_neural_processing_unit_npu_chips_support_on_linu/
- **讲者**：Jakov Petrina Trnski（Byte Lab，嵌入式 Linux 工程师，做了近十年嵌入式，原网络方向，最近转向底层硬件 enablement）
- **时长**：约 20 分钟（VTT 字幕末条 19:56，日程 18:15–18:35）

## 📺 视频讲了什么

一场"NPU 生态体检"：过去十年 AI 加速硬件军备竞赛从 VPU（视觉处理单元）打到 TPU 再到 NPU（神经处理单元），但讲者关心的不是芯片本身，而是**它们在 Linux 上的软件栈长什么样**——内核驱动怎么写的、用户态 API 暴露成什么样、是开源还是闭源固件黑盒。逐家盘点 Google/Rockchip/Intel/AMD/NVIDIA/Tenstorrent/Qualcomm/MediaTek/Apple 之后，结论扎心：**全栈极度碎片化**，每个厂商自己一套内核分支、SDK 甚至模型格式；唯一一条"从框架到硬件全开源"的路目前只有 Rockchip。

## 🔑 关键内容

**1. 先分场景：训练 vs 推理，云 vs 边**（画面+口述）
- 训练要反向传播，GPU 能干但浪费（片上 3D 图形单元闲置）；推理只需要矩阵乘/卷积/激活函数，更轻。
- 边缘/本地 AI = 轻量推理，**<10 TOPS**（TOPS：每秒万亿次整数运算，衡量 NPU 算力的单位）就够用——比如摄像头物体检测跑 YOLO"效果惊人地好"（Q&A 原话）。

**2. 内核侧有统一基础设施吗？有，但很弱**（画面：Kconfig 截图）
- Linux 内核有 `drivers/accel`（CONFIG_DRM_ACCEL，"Compute Acceleration Framework"），类似交换芯片的 switchdev 之于网络 ASIC。
- 通常走 DRM render-node 风格接口（`/dev/accel/accel0` 这种设备节点），但有时干脆跳过内核直接怼硬件——如 Tenstorrent 的 TT-Metalium。

![内核里的 DRM_ACCEL Kconfig 片段](assets/2026-12-17/npu-linux-drm-accel-kconfig.jpg)

**3. 厂商逐家盘点（画面照抄关键路径）**

| 厂商 | 内核路径/设备节点 | 备注 |
|---|---|---|
| Google | gasket+apex 驱动（Coral Edge TPU v1，已弃用） | 转向 LiteRT（原 TensorFlow Lite）的 delegate 机制，意外支持高通/联发科/苹果硬件 |
| Rockchip | FOSS：`uapi/drm/rocket_accel.h`；闭源：`rk-6.1-rkr5.1/drivers/rknpu` | 双轨并行，见下 |
| Intel | `drivers/accel/ivpu` → `/dev/accel/accel0` | 认真用了新 accel 框架，但固件 blob 闭源 |
| Tenstorrent | tt-kmd → `/dev/tenstorrent/%d` | 绕开框架直连硬件 |
| Qualcomm | `drivers/media/platform/msm/npu` → `/dev/msm_npu`；新硬件走 `drivers/char/adsprpc.c` FastRPC | NPU 是从 Hexagon **DSP** 继承来的，所以驱动挂在 media 而不是 DRM 下 |
| MediaTek | 自己的驱动 | 彩蛋：Airoha "NPU" 其实是 **Network** Processor Unit，做包加速的，别搞混 |
| Apple | Neural Engine | "Haha no…" 社区逆向中 |

![Rockchip 内核双轨：FOSS rocket 驱动 vs OEM 闭源固件](assets/2026-12-17/npu-linux-rockchip-kernel-case.jpg)

**4. 全开源栈只有一条：Rockchip 路线**（画面：分层栈图）
- 五层从上到下：TFLite/LiteRT → Mesa3D "Teflon" delegate → Mesa3D "Rocket" 用户态驱动 → 内核 `drivers/accel/rocket` → RK3588 的 rknn-core 硬件。
- 内核驱动是 Tomeu Vizoso 逆向 Rockchip 约 6 TOPS NPU 的成果（2024-06 首发 patch，2025-07 已到 v9）；闭源那条路则是"NPU 上跑的代码本质是固件 blob，由用户态上传"——讲者类比自己做过的 Marvell Prestera 交换芯片："没人愿意暴露核心"。

![唯一的 FOSS 全栈：LiteRT→Teflon→Rocket→drivers/accel→rk3588](assets/2026-12-17/npu-linux-foss-stack.jpg)

**5. 三条 Takeaway（配 XKCD"标准增殖"漫画，画面）**：①全栈极度碎片化——"ASIC 能被通用化吗？"②厂商各自为政、极少 mainline，连模型格式都自带（如 airockchip/rknn-toolkit2 强制 RKLLM 格式）；③推理和训练分野明显——边缘推理能用商品硬件本地跑，高性能训练基本全闭源。"我不认为会看到训练的全开源软件栈"（Q&A 原话）。

![Takeaways 页 + XKCD 14 个标准变 15 个漫画](assets/2026-12-17/npu-linux-takeaways-xkcd.jpg)

![AI 加速时间线：CPU→GPU→NPU 复杂度上升](assets/2026-12-17/npu-linux-ai-accel-timeline.jpg)

**6. What's next**（画面）：领域专用 ASIC（"Language PU"，Transformer 优化）；社区逆向势头正劲——Tomeu Vizoso 继续搞 Rockchip rocket + VeriSilicon Vivante NPU（etnaviv），Arm Ethos-U 也有 accel RFC patch；AIFoundry.org 的 ET platform（开源众核 ASIC 平台，昨天 slang 那场提过它）。

## 🛠 值得学的点（写给转 AI Infra 的 Java 工程师）

1. **选型视角**：这页厂商对照表就是"边缘 AI 选型避坑指南"。做 AI Infra 方案时，"硬件算力"只是入场券，真正的成本在软件栈——有没有 mainline 内核驱动、用户态 API 是不是标准 DRM/accel 节点、框架层（LiteRT delegate/ONNX Runtime EP）能不能复用。类比 Java：这就像比较 JVM 移植——有的平台 JIT 全开，有的只能解释执行还锁供应商 SDK。
2. **delegate/backend 模式的普适性**：LiteRT 的 delegate、ExecuTorch 的 backend、ONNX 的 Execution Provider 本质是同一个设计模式（策略模式+SPI，Java 里 `ServiceLoader` 那一套）。看懂一个就看懂全部，读源码可以从 `docs.mesa3d.org/teflon.html` 这条 FOSS 链入手。
3. **逆向工程正在改写格局**：Rockchip 案例证明社区逆向能把 6 TOPS 边缘 NPU 拉进全开源栈。关注 Tomeu Vizoso 的 rocket 驱动合入进度，是观察"边缘 AI 的 Linux 时刻"的最佳风向标。

## ⚠️ 局限

- 字幕转写质量差（ASIC→"Asik"、accel→"Excel"、LiteRT→"light RT"、Rockchip→"Rochtchip"），本文技术名词一律以官方 slides PDF（archive.fosdem.org 附件，23 页，已 pdftotext 提取全文）和 bl vision 逐页转写为准校正。
- 幻灯片中的时间线图（Google TPU timeline、Tenstorrent timeline）只有图片无文字，具体代际年份未展开。
- 无现场演示；唯一的"代码"是静态 Kconfig 截图，vision 已确认。
