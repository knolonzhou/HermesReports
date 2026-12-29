# Slang + Rust：GPU kernel 写一次到处跑，做跨平台 LLM 推理（FOSDEM 2026）

- **视频**：[Single-source cross-platform GPU LLM inference with Slang and Rust](https://mirrors.dotsrc.org/fosdem/2026/ud2120/QU9UF3-slang-cross-platform-inference.av1.webm)（FOSDEM 2026，AI Plumbers devroom，UD2.120，周六 13:05-13:25，约 20 分钟，av1.webm 64MB）
- **来源页**：[fosdem.org 日程页](https://fosdem.org/schedule/event/QU9UF3-slang-cross-platform-inference)
- **讲者**：Sébastien Crozet（sebcrozet@dimforge.com，Rust 生态老兵：nalgebra 线性代数库、rapier 物理引擎作者，现转向 GPU 科学计算）

## 📺 视频讲了什么

一句话：现在做 GPU 计算，每个后端（CUDA/Metal/Vulkan/WebGPU）都要把同一个 kernel 重写一遍，Crozet 用 Khronos 的 Slang 语言解决"写一次到处编译"的问题。Slang 既是 GPU 编程语言又是编译器，一份 shader 源码能编译成 WGSL（Web）、MSL（Metal）、PTX（CUDA）甚至 CPU 代码。他在其上搭了一套 Rust 栈：minislang（编译器封装）→ slang-hal（硬件抽象层 RHI，最难的部分）→ stensor（GPU 张量库，"nalgebra on the GPU"）→ slai（推理库，已实现 Gemma + Whisper）。项目还很早期，下一步实验是 rust-gpu（直接拿 Rust 写 shader）——而且这个预告后来真的应验了（见文末）。

## 🔑 关键内容

**画面/字幕里看到的（VTT 全文 + 6 帧 vision 逐字转录交叉核对）：**

- **动机页**（vision 转录）：标题 "Writing tensor operators on the GPU is hard (╯°□°)╯︵ ┴─┴"，痛点是 "Dominated by per-backend implementations"，目标是 GPU 界的 "Write once run anywhere"——配的是那张著名的 imgflip 套娃梗图（LINEAR ALGEBRA → SCIENTIFIC COMPUTING → GPU SCIENTIFIC COMPUTING → CROSS-PLATFORM GPU SCIENTIFIC COMPUTING，越套越大）。
- **Slang 的来历**：NVIDIA 开发多年，**2024 年底捐给 Khronos**，开源+开放治理，社区友好度大增。Why Slang 页（vision 转录）直接放了 xkcd #927 漫画自嘲标准泛滥，然后列优势：单一源码全平台、compute+渲染都支持（推理结果不用同步回 CPU 就能喂给渲染/物理）、不像 WebGPU 被"最低公分母"限制（可在原生后端走更高效实现）、内建自动微分（可能用于训练）、现代语法（比 WGSL/GLSL 舒服得多）、支持反射（让编译器自动分配 binding，不用手管寄存器位置）。
- **技术栈分层**（vision 逐字转录的架构图）：Slang shader 编译器（C++）→ 官方 Rust bindings `shader-slang` → 作者的小封装 `minislang` → **`slang-hal`（RHI，硬件接口抽象）**——这是最难的部分：shader 解决了，但 CPU 侧编排（建 buffer、launch kernel）也要写一次跑到处，`create_buffer` 在 Metal 上调 Metal API、在 CUDA 上调 cudaMalloc。→ 上面是 `stensor`（张量运算）和 `slai`（推理）/`slosh`（物理）。刻意不做 candle/burn 的 Slang 后端，因为张量算子要跨 AI/物理/科学计算多领域复用。
- **代码演示页**（vision 转录）：Slang kernel 的张量 A、B 是**函数参数**而不是其他 shading 语言里的全局变量（"今天还要强调这点有点可笑"，但对可维护性是质变）；Rust 侧 `#[derive(ShaderArgs)]` 定义 kernel 参数结构体，`launch` 泛型 `<B: Backend>`，调用处看不到任何 binding group/index——全由 Slang 反射自动处理。
- **现状很诚实**：slai 仅实验阶段，实现了 Gemma、Whisper 等少数模型；Slang 的短板：没有包管理器、**不能 CPU/GPU 共享代码**（Slang 和 Rust 是两种语言，结构体定义对不上时极难调试）、IDE 支持只有 VSCode。
- **Q&A**：泛型支持到什么程度？答：语言层泛型不用管（Slang 编译器代劳），Rust 侧目前泛型只到后端选择，还不能参数化 workgroup size。

**资料补充（web_search 核实）：**

- [dimforge/slang-hal](https://github.com/dimforge/slang-hal) README 的后端支持矩阵很说明问题：WebGPU ✅ compute、CUDA 部分✅、**Vulkan/Metal/DirectX/CPU/PyTorch/OptiX/OpenCL 全 ❌**——"写一次跑到处"目前实际是"跑 WebGPU + CUDA"。
- **预告应验**：[dimforge/nexus CHANGELOG](https://github.com/dimforge/nexus/blob/main/CHANGELOG.md) v0.4.0（2026-07）记录了一次完整重写——物理引擎全面转向 **rust-gpu**（Rust 直接编译成 SPIR-V），`slang-hal`/`stensor` 被 `khal`/`vortx` 取代。也就是说讲者结尾说的"最后一个实验：rust-gpu，年底见分晓"，几个月后他真把主力路线切换过去了——CPU/GPU 同语言共享代码这个 Slang 死穴是主因之一。

![动机：GPU tensor 算子难写，全是 per-backend 重复实现](assets/2026-12-30/q180.jpg)

![技术栈分层：slang compiler → minislang → slang-hal(RHI) → stensor/slai](assets/2026-12-30/q600.jpg)

![Rust 侧 kernel launch 代码：ShaderArgs derive + 泛型 Backend](assets/2026-12-30/q780.jpg)

## 🛠 值得学的点（给想转 AI Infra 的 Java 工程师）

1. **RHI（硬件抽象层）是跨平台推理栈的咽喉**。shader 语言解决"算子写几次"，RHI 解决"编排代码写几次"。Java 圈类比：JDBC 就是数据库界的 RHI——接口统一、各厂商 driver 实现。看 AI Infra 框架（vLLM 的 platform 层、ONNX Runtime 的 EP）也是同一分层思路，读懂这个模式读什么框架都快。
2. **"单一源码"的隐性成本清单值得记住**：无包管理器、无跨语言代码共享、IDE 支持残缺。任何 cross-platform 抽象（Slang、rust-gpu、甚至 Java 的 GraalVM native-image）都要用这个清单去审。nexus 后来整体迁到 rust-gpu 就是"代码共享"这一条压倒性获胜的实例。
3. **关注 dimforge 这条线的后续**：khal/vortx（rust-gpu 版 RHI + 张量库）代表"用系统语言直接写 GPU"的最新实验，对 JVM 工程师理解"Rust 在 AI Infra 的渗透路径"是好样本。

## ⚠️ 局限

- 音频未直接转录，内容基于官方 VTT 字幕全文（覆盖完整）+ vision 抽帧逐字转录幻灯片，两者交叉核对，可信度高。
- VTT 字幕对专有名词有语音识别噪声（"Slang"被转成 "slang/Slang/SLean" 混写、"CUDA"→"QDA"、"Khronos"→"Kronos"、"RHI"→"i-ch i"），已按 vision 转录的幻灯片原文校正。
- 抽帧 6 张（30/180/420/600/780/900s），stensor 演示 kernel 的 Slang 源码页可能未抽到全貌。
