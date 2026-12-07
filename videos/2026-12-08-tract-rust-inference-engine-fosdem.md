# tract：Sonos 用了 9 年的 Rust 神经网络推理引擎（FOSDEM 2026）

- **视频直链**: https://video.fosdem.org/2026/ud2120/YJJQTD-tract-and-torch-to-nnef.mp4 （约 287MB，MP4）
- **来源页面**: https://archive.fosdem.org/2026/schedule/event/YJJQTD-tract-and-torch-to-nnef/
- **时长**: 约 20 分钟（11:25–11:45，AI Plumbers devroom，2026-01-31）
- **讲者**: Julien Balian、Mathieu Poumeyrol（Sonos Voice Control 的 ML 软件工程师；Mathieu 是 tract 作者）

![标题页](assets/2026-12-08/tract-title.png)

## 📺 视频讲了什么

这场演讲介绍 Sonos 开源的 **tract**——一个纯 Rust 写的神经网络推理引擎，2018 年起步、如今已在 Sonos 数百万台音箱上跑唤醒词和流式语音识别。演讲分两半：前 15 分钟讲 tract 本体（模型解析→图优化→SIMD/GPU 内核全栈自研），后 5 分钟讲配套项目 **torch-to-nnef**（把 PyTorch 模型导出成 tract 首选的 NNEF 格式）。核心主张是"translate-once / ship-tiny-runtime"：训练完一次性转换格式，设备端只带极小的运行时。

## 🔑 关键内容

**画面里看到的（视频理解结果）**：

- **全栈自研**："tract all the way down"——从 ONNX/NNEF 解析到 ARM32/ARM64/x64/WASM SIMD/Metal/CUDA 的优化内核全是自己的，没有繁重第三方依赖；提供 C API 和 Python bindings（`pip install tract`）。
- **CPU vs GPU 实测数字**（幻灯片演示，MobileNet-v2）：CPU bench `39.493 ms/iteration`，CUDA bench `2.204 ms/iteration`——约 **18 倍**加速。演示还展示了 `--cost --profile` 逐算子耗时分析，各算子吞吐达 34~41 GF/s。
- **LLM 也能跑**：现场 dump 了 `Llama-3.1-8B-Instruct-f16f16.nnef.tgz` 的计算图，画面可见 RmsNorm、ApplyRope、DynamicKeyValueCache 等 LLM 专用算子和符号维度（1,S,2048,F16）——模型结构不硬编码，靠通用算子 + SDPA（Scaled Dot-Product Attention，注意力核心计算）支持。

![GPU bench 页](assets/2026-12-08/tract-gpu-bench.png)

![Llama-3.1-8B 图 dump](assets/2026-12-08/tract-llama-dump.png)

- **NNEF 是什么**（Neural Network Exchange Format，Khronos 联盟制定的推理侧交换格式，相当于"推理界的 ONNX"）：文本可读的图结构、量化元数据独立存 `.quant` 文件、张量存二进制 `.dat`。torch-to-nnef 补上 PyTorch→NNEF 的桥，还能带出量化配置并在导出时校验输出正确性（`check_io=True`）。

**资料补充（非画面内容）**：

- tract 的杀手锏之一是 **pulsification**（把整段序列处理的模型自动改造成"每次只吃一小块"的流式模型），这是它做唤醒词/流式 ASR 的根基（来自 GitHub README）。
- 浏览器可直接体验：demo.tract.rs 上有 WASM/WebGPU 跑文生图、OCR、流式语音识别的 live demo。
- 项目现状：Apache2/MIT 双许可，rustc ≥1.91，`tract` crate 是唯一稳定 API。

## 🛠 值得学的点（给想转 AI Infra 的 Java 工程师）

1. **推理引擎的本质是"图 + 内核"两层**：tract 的 dump 演示直观展示了模型就是算子 DAG，优化就是对图做重写（常量折叠、算子融合）。这和 Java 世界 JIT 的 IR 优化思路完全同构，有 JVM 背景的人理解起来有天然优势。
2. **"转换一次、运行时极小"是边缘部署的核心工程模式**：训练格式（ONNX/PyTorch）又大又乱，生产端只带解析 NNEF 的小运行时。类比你不会把 Maven 全家桶塞进嵌入式设备——构建期做重活，运行期轻装上阵。
3. **符号形状（symbolic shape）处理**值得细看：LLM 的序列长度是变量，tract 用符号表达式（S、S+P）表达动态维度——这是所有推理框架绕不开的设计题，对照 vLLM 的 CUDA Graph 方案看会很有收获。

## ⚠️ 局限

- 视频理解基于画面（幻灯片+终端演示截屏），**音频内容未听取**——讲者的口头补充、语气强调无法获知。
- 终端演示输出在投影上字号较小，个别 profiling 数字可能有识别误差（已核对幻灯片 PDF 原文交叉验证关键数字）。
- CPU bench 的硬件型号在画面中未见明确标注，39ms vs 2.2ms 的对比只能定性理解为"同模型 CPU 与 CUDA 的差距"。

## 链接

- 幻灯片 PDF: https://archive.fosdem.org/2026/events/attachments/YJJQTD-tract-and-torch-to-nnef/slides/266716/tract-and_l9xkrho.pdf
- GitHub: https://github.com/sonos/tract | https://github.com/sonos/torch-to-nnef
