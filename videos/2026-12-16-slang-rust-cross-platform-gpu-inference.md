# 一份 GPU 代码全平台跑：Slang + Rust 的单源 LLM 推理实验

- **视频**：Single-source cross-platform GPU LLM inference with Slang and Rust（FOSDEM 2026，AI Plumbers devroom）
- **直链**：https://video.fosdem.org/2026/ud2120/QU9UF3-slang-cross-platform-inference.av1.webm（av1.webm 63.7MB，另有 mp4 411.9MB）
- **来源页**：https://fosdem.org/2026/schedule/event/QU9UF3-slang-cross-platform-inference/
- **讲者**：Sébastien Crozet（Dimforge 创始人，Rust 生态知名库 nalgebra 线性代数 / Rapier 物理引擎的作者）
- **时长**：约 18 分 27 秒（VTT 字幕末条 18:27）

## 📺 视频讲了什么

Rust 圈的"物理引擎大佬" Crozet 跨界做 AI 推理的观察：**现在写一个 GPU 张量算子，要支持几个平台就得重写几遍**（Metal 写 MSL、CUDA 写 CUDA kernel、Web 写 WGSL……），而 GPU 程序员本来就稀缺，这不可持续。他的答案是用 **Slang**——NVIDIA 开发、2024 年底捐给 Khronos（OpenGL/Vulkan 标准组织）的 GPU 编程语言兼编译器：着色器写一次，编译到 SPIR-V/GLSL/HLSL/MSL/WGSL/CUDA/CPU 等一堆目标。演讲展示了他搭的四层 Rust 工具链（编译器绑定 minislang、硬件抽象层 slang-hal、张量库 stensor、推理库 slai），现场代码演示一个 `add_assign` kernel 如何做到"不写绑定组、不选后端"，并坦承现状：实验阶段，slai 只实现了 Gemma 和 Whisper 两个模型。

## 🔑 关键内容

**1. 为什么选 Slang 而不是 WGSL/Naga**（画面：Page 4-5，含 shader-slang.org 架构图和 xkcd 927 "标准增殖" 漫画）
- Slang 既是语言也是编译器：输入 HLSL 2018/Slang/GLSL，输出 SPIR-V、GLSL、HLSL、MSL、WGSL、CUDA、OptiX、甚至 CPU 和 PyTorch 目标（画面里架构图完整列出 9 个输出目标）。
- Rust 生态常用的 WGSL+Naga 走不通：Naga 偏图形渲染，**做不了 compute-only API**（纯计算场景如推理没有"渲染"可言）。
- Slang 优势清单（画面照抄）：开源开放治理、单源全平台、**compute 和渲染都支持**（AI 推理结果直接喂给渲染/物理管线，全程留在 GPU 上无需 CPU 同步）、不像 WebGPU 被"最小公分母"限制、内置自动微分（可能用于训练，讲者没用过）、现代语法、支持反射（编译器自动分配绑定组并告诉你怎么绑）。

**2. 四件套工具链**（画面：Page 6，左列组件右列 crate，施工锥图标标注在建状态）
| 层 | 作用 | crate | 状态 |
|---|---|---|---|
| 编译器绑定 | 从 Rust 调 Slang 编译器 | shader-slang、minislang | 已有，minislang 是讲者写的易用封装 |
| RHI（硬件接口层） | create buffer 等 CPU 侧编排翻译成各平台 API | slang-hal | **在建**，仅支持 compute + WebGPU + CUDA |
| 张量库 | matmul、softmax 等通用算子 | stensor、nexus | 在建 |
| 推理库 | 模型级实现 | slai（另有纯 WebGPU 实验 wgml） | 实验期 |

**3. 代码长什么样**（画面：Page 7-9 代码逐字照抄）
- Slang kernel：`[shader("compute")]` + `[numthreads(64,1,1)]` 属性宏，张量是**函数参数**而非其他着色语言的全局变量（讲者吐槽"2026 年这居然还值得夸"），边界检查用 `a.getCount()`。
- Rust 侧靠 derive 宏衔接：`#[derive(Shader)] #[shader(module="add")]` 生成 `GpuAdd<B: Backend>`，`#[derive(ShaderArgs)]` 生成参数结构体，启动就一行 `self.add_assign.launch(backend, pass, &args, (a.len() as u32,1,1))`——泛型参数 `B: Backend` 决定编译到 WebGPU 还是 CUDA，**绑定组/绑定索引完全不用手写**。
- stensor 已实现算子（画面斜体清单照抄）：relu、leaky_gelu、silu、sigmoid、softmax、matmul、conv2d、layer_norm、rms_norm、RoPE 等。

**4. Slang 的摩擦点与下一步**（画面：Page 11）
- 没有包管理器、**CPU/GPU 不能共享代码**（Slang 和 Rust 是两种语言，结构体定义两边各写一份容易 mismatch 且难调试）、IDE 支持只有 VSCode。
- 因此最后一个实验是 **rust-gpu/rust-cuda**：直接用 Rust 写 shader 编译成 SPIR-V/CUDA，天然共享 cargo 包管理和 CPU/GPU 类型定义。年底会有更多进展。
- 另一个方向：用 GPU 物理模拟生成嵌入式 AI 数据集（他的老本行物理引擎 + 新方向 AI 的交点）。

（资料补充：philpax.me 的现场笔记证实 Q&A 还聊到 Bevy 集成——Bevy 只走 WebGPU，Slang 可生成 WGSL 直接喂给它；Khronos 在 SIGGRAPH 2025 有 Slang BoF 演讲，PDF 在 khronos.org。）

![Intro：nalgebra/Rapier/Parry/slai 四个库与讲者目标](assets/2026-12-16/slang_90.jpg)
![The old new solution: Slang——输入 HLSL/Slang/GLSL，输出 9 种后端目标](assets/2026-12-16/slang_240.jpg)
![Why Slang?（xkcd 927 标准增殖漫画 + 优势清单）](assets/2026-12-16/slang_390.jpg)
![Kernel launch 代码：AddArgs + launch 一行启动](assets/2026-12-16/slang_800.jpg)
![Slai (Slang AI)：三个 GitHub 仓库与算子清单](assets/2026-12-16/slang_860.jpg)
![What's next：Slang 的摩擦点与 rust-gpu 实验](assets/2026-12-16/slang_900.jpg)

## 🛠 值得学的点（给想转 AI Infra 的 Java 工程师）

1. **"单源多后端"你在 Java 里天天见**：slang-hal 这层 RHI 就是 JDBC 驱动的 GPU 版——`B: Backend` 泛型 ≈ `interface Driver`，写一次业务代码换底层实现。看懂这个类比，AI Infra 的抽象分层（kernel → 张量库 → 推理引擎 → 服务层）就不神秘了。
2. **CUDA 锁定的破解思路值得跟踪**：vLLM/TensorRT 都深度绑 NVIDIA；Slang 编译到 Metal/Vulkan/WebGPU 意味着 Mac、手机、浏览器都能跑同一份推理 kernel。哪怕 slai 现在很初级，这条"标准化"路线是理解未来跨平台推理格局的钥匙。
3. **别忽视"物理引擎作者转 AI"这个信号**：nalgebra/Rapier 的作者带着一整套高性能计算功底进场，说明 AI Infra 竞争正从"会调 PyTorch"下沉到"会写 GPU 底层"。Java 工程师的补课路径：先懂张量算子（matmul/softmax 在 GPU 上怎么并行），再懂内存层级（为什么 KV cache 管理是核心）。

## ⚠️ 局限

- 音频不可听，靠官方 VTT 字幕；转写错误密集（Slang→"slang/sling/slanks"、Khronos→"Kronos"、nalgebra→"in algebra/Lina min France"、stensor→"tensile"、WGSL→"WJSL"、CUDA→"QDA/Q-der"），已用 vision 读屏（幻灯片文字为准）和 philpax.me 笔记交叉校正。
- vision 逐页读完全部 13 页幻灯片，代码块逐字照抄；但 Page 6 表格右列部分 crate 名（nexus、slosh）仅从画面辨认，未逐一在 GitHub 验证是否存在。
- 无现场运行 demo（本场是纯幻灯片演讲），"5 个算子已实现、Gemma/Whisper 两模型"等进度数字来自讲者口述，未独立验证。
