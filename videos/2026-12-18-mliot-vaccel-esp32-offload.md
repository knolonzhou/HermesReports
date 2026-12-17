# 超越 TinyML：ESP32 不跑量化模型，把推理"透明甩锅"给 GPU（Beyond TinyML: Balance inference accuracy and latency on MCUs）

- **视频直链**：https://video.fosdem.org/2026/ud2120/X9XTL3-mliot.av1.webm （AV1/WebM，128 MB）
- **来源页面**：https://archive.fosdem.org/2026/schedule/event/X9XTL3-mliot/ （FOSDEM 2026 · AI Plumbers devroom · UD2.120）
- **讲者**：希腊 NUBIS 团队（Anastasia Mallikopoulou 与同事 Anastassios Nanos 等，字幕把两人名字混作"Anastasia 和 Anastasia"）
- **时长**：约 21 分 33 秒（VTT 字幕末尾时间戳）
- **背景项目**：欧盟 Horizon Europe NEPHELE/DROP 项目 + 开源框架 vAccel（github.com/nubificus/vaccel）

## 📺 视频讲了什么

TinyML（在微控制器上跑机器学习）的经典困局是：内存算力不够 → 必须激进量化/剪枝 → 精度崩掉；不量化 → 延迟爆炸。NUBIS 团队的答案是**干脆别在 MCU 上算**：用开源抽象层 vAccel 给 ESP32 做了 IoT 移植（客户端 + 轻量 agent），应用代码一行不改，一条 config 命令就能把图像推理**透明卸载**到局域网里的 Jetson / 树莓派 / k8s GPU 节点上跑完整的、未量化的 torchvision 模型——实测最佳配置延迟降到约 47ms，比本地 MCU 快 2-5 倍（"correct predictions per millisecond"指标），精度还拉满。演讲结尾有真机 demo：ESP32 本地推理慢吞吞，切到 offload 模式后 50-70ms 出结果。

## 🔑 关键内容

**问题定义（画面：What's Missing Today 幻灯片）**

![现有方案的缺失](assets/2026-12-18/mliot-whats-missing.jpg)

- 现有边缘 AI 方案三宗罪：假设边缘设备够强、要求重写应用、安全靠专有黑盒。MCU 的优点是省电和本地执行，核心矛盾是 **Accuracy vs Deployability**——想实时就不准，想准就不实时。

**MLIoT 框架三支柱（画面：Overview 幻灯片）**

![MLIoT 三支柱](assets/2026-12-18/mliot-three-pillars.jpg)

- **Secure onboarding**：用 DICE（Device Identifier Composition Engine，基于芯片唯一密钥逐级派生设备证书）+ EAT（Entity Attestation Token，设备自证"我是谁、跑的什么固件"的令牌）验证设备与应用合法性，然后才能进集群。
- **Cloud-native orchestration**：Kubernetes + Akri（微软开源的 K8s IoT 设备发现组件）把 ESP32/树莓派/Jetson/云 GPU 纳成一个异构集群，固件和应用打成 OCI 镜像（就是 Docker 镜像标准）统一分发。
- **Transparent offloading**：vAccel——核心是一个"操作级 API + 可插拔后端"的运行时：应用调 `image_inference` / `torch_run` 这类高层 API，运行时决定落到本地 CPU、Jetson 推理引擎还是远程 GPU。

**vAccel RPC 机制（画面：架构图）**

![vAccel RPC 架构](assets/2026-12-18/mliot-vaccel-rpc.jpg)

- Caller（无加速器的 MCU：vAccel + RPC 插件）把操作打包成少量字节，经 gRPC 转发给 Executor（加速器主机：RPC agent + vAccel + 加速插件），**同一套 API，远程执行**。原实现用 ttrpc-rust，对 IoT 还是太重，专门做了轻量化移植。

**实测数据（画面：Quantization Pain 图表；字幕转写错误多，已按 slides 校正）**

![量化的痛](assets/2026-12-18/mliot-quantization-pain.jpg)

- 评测方法：MobileNet 测试集 1500 张图（字幕"15 images"应为 1500 之误），参考模型为 x86 上的 MobileNetV3-Large 全精度版；指标含延迟、Top-1/Top-3 一致率、置信度偏差。
- **量化真的会碎**：MobileNetV3 的 SE block（squeeze-excitation，用小信号去缩放整个特征图）对 PTQ（训练后量化）极不友好，小信号被量化后误差全网放大，部分类 Top-1 掉超 15%；即使把个别层放到 int16 混合精度也救不回来。讲者原话：Some architectures simply don't belong on MCUs，现场还喊话"谁有好用的 PTQ 方案欢迎贡献"。
- 结果图右端：所有 RPC_* 远程卸载配置的 missing/different 柱几乎归零，本地量化配置柱高 29-50（错一大片）。offload 后 ESP32 端 ~2× 提升，树莓派/Jetson 端 3-5× 提升。

**结论（画面：What we learned 幻灯片）**

![结论](assets/2026-12-18/mliot-what-we-learned.jpg)

- 四条教训：MCU 本地 ML 很脆弱（内存约束逼你激进量化）；量化会破坏语义类别（混合精度也救不了）；透明卸载两个问题一起解决；**网络开销被延迟和精度收益完全抵消**。

**Demo + Q&A（字幕）**：真机演示 ESP32 本地推理（秒级）→ config 切换到 offload → 50-70ms。观众问功耗：ESP32 端确实省电（把计算甩出去了），但 Jetson 端更耗电——讲者认为在物流仓储这类"设备多、都在动"的场景，总账仍然划算。相关论文已被同行评审会议接收，今年 5 月在佛罗伦萨宣讲。

**资料补充（web_search）**：vAccel 是 Apache-2.0 开源项目（2020 年起，nubificus），核心 C 库 + 插件 ABI，支持 virtio/rpc 等传输插件，官方文档称 ML 推理相对原生执行开销 ≤5%；其博客实测过 TCP 卸载的坑（Nagle 算法导致延迟 130ms+，TCP_NODELAY 后回到 8ms 量级）。

## 🛠 值得学的点

1. **"API 抽象 + 插件后端"是跨异构硬件的万能解**：vAccel 的分层（应用调语义级 API，运行时匹配插件，传输层可替换）和 JDBC 驱动模型、SLF4J 日志门面同构。Java 工程师做 AI Infra 时值得抄这个设计——业务代码面向 `InferenceRequest` 编程，底下是本地 ONNX、远程 vLLM 还是云 API 由部署期配置决定。
2. **量化不是免费午餐，架构决定量化友好度**：SE block、窄动态范围激活值这类结构会让 PTQ 误差雪崩。选型时"能不能量化着跑"应该和"跑多快"一起进决策表——本场给出的反直觉结论是：与其在 MCU 上抠量化，不如把网络当算力总线。
3. **远程卸载的延迟账要算端到端**：47ms 里包含 gRPC 序列化 + 网络往返，还能赢本地 MCU，说明模型一旦超过某个尺寸，"传输图像比传输计算便宜"。这与 LLM serving 里 PD 分离（prefill/decode 跨节点）的权衡一脉相承：互联够快时，把阶段拆开放到最合适的硬件上是净赚。

## ⚠️ 局限

- 音频未听，内容基于官方 VTT 字幕 + bl vision 逐帧读幻灯片（5 张截帧全部复核）。字幕转写质量差：vAccel→"we excel/VxL"、DICE→"dice"尚可、Akri→"Acre"、Jetson→"jet show/zetion"、EAT→"EATs"、1500 张图→"15 images"，均已按 slides 截图和 web_search 背景资料校正；校正不了的地方已在文中标注。
- 演讲无 slides PDF 附件上传到 FOSDEM archive，图表细节（柱状图数值）只能靠 vision 读图，精确数字可能有偏差。
- Demo 环节画面是实物 ESP32 + 终端输出，vision 未单独抽帧核验（字幕描述了过程）。
