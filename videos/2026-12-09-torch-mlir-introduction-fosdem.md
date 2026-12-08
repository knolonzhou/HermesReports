# An Introduction to Torch-MLIR：PyTorch 与 MLIR 之间的官方桥梁（FOSDEM 2025）

- **视频直链**: https://video.fosdem.org/2025/k3201/fosdem-2025-6643-an-introduction-to-torch-mlir.mp4 （462MB MP4，时长 21 分 05 秒）
- **来源页面**: https://archive.fosdem.org/2025/schedule/event/fosdem-2025-6643-an-introduction-to-torch-mlir/
- **讲者**: Marius Brehler（AMD，幻灯片用 AMD 官方模板；项目本身是 LLVM 孵化器项目）
- **场次**: FOSDEM 2025 · Room K.3.201 · 2025-02-01

![Torch-MLIR 架构图](assets/2026-12-09/torch-mlir-architecture.jpg)

## 📺 视频讲了什么

20 分钟的入门级技术演讲，按六段大纲推进：什么是 MLIR → 什么是 Torch-MLIR → `torch` dialect 内部结构 → 项目构建（三种方式）→ 模型导入/转换/运行的完整代码走读 → 如何参与社区。没有任何性能 benchmark，纯粹是架构科普 + 上手教程，适合第一次接触 ML 编译器的工程师。

## 🔑 关键内容

**画面里看到的（视频理解结果）：**

1. **一张架构图讲清定位**（上图为视频第 180 秒截帧）：PyTorch 模型（经 TorchFX 导出）→ **Fx Importer** → **torch dialect**（这两步是 torch-mlir 项目本体，图中蓝色阴影区）→ 下游 **TOSA / Linalg / StableHLO** 等 MLIR dialect。类比：MLIR 世界里"PyTorch 的 Clang 前端"——硬件厂商只需从 torch dialect 往下接自己的后端，不必每家重写一遍 PyTorch 解析。
2. **MLIR 一行 IR 语法解剖**：幻灯片用带箭头标注的示例 `%1 = "new_dialect.new_operation"(%input) {attribute0 = "id0"} : ...` 拆解 Result / Operation / Inputs / Custom Attributes / Custom Types 五要素。MLIR 的核心卖点就是"可扩展 IR"——dialect（方言）可以自定义。
3. **torch dialect 的 ops 大部分是自动生成的**（基于 PyTorch JIT IR operator registry），手写 ops 只有几类：建模 `torch.nn.Module` 对象图的（`torch.nn_module`、`torch.class_type`）、`torch.global_slot`、以及兜底的 `torch.operator`（registry 里还没生成的 op 先塞这里）。画面展示了 TorchOps.td 的 TableGen 定义源码。
4. **ONNX 也走同一条路**：`torch-mlir-import-onnx mnist-12.onnx --opset-version 17` 把 MNIST 模型导入成 `torch.operator "onnx.Add"` / `"onnx.Relu"` / `"onnx.MaxPool"` 形态的 IR（见下图），再经 **TorchOnnxToTorch** conversion pass 逐个改写成 aten op，最后 **DecomposeComplexOps** 把复杂 op 拆成基本 op。
5. **9 条现成 pipeline**（画面列表页）：如 `torch-backend-to-linalg-on-tensors-backend-pipeline`、`torch-backend-to-stablehlo-backend-pipeline`、`torch-backend-to-tosa-backend-pipeline`——从 torch dialect 到三个官方后端各一条流水线，用 `torch-mlir-opt` 即可驱动。
6. **上手成本意外地低**：除了从源码 cmake 构建（monolithic / component 两种方式，红框强调 `-DLLVM_EXTERNAL_PROJECTS="torch-mlir"` 挂接方式），还有最省事的路径——直接 `pip install torch-mlir`（配 PyTorch nightly wheel）。端到端演示：resnet18 → `fx.export_and_import(..., output_type="linalg-on-tensors")` → RefBackend 编译加载执行。

![MNIST 导入后的 MLIR IR](assets/2026-12-09/torch-mlir-mnist-ir.jpg)

**资料补充（非画面内容）：**

- Torch-MLIR 的"backend contract"（后端契约）：进入下游前保证所有 tensor 已转值语义、rank/dtype 已知、部分 op 已分解——这是三个后端能独立实现的关键约定（[architecture.md](https://github.com/llvm/torch-mlir/blob/main/docs/architecture.md)）。
- Linalg 后端最完整（动态 shape 支持最好），StableHLO 更接近 XLA 生态，TOSA 面向嵌入式 NPU。
- 演讲者 Marius Brehler 是 AMD 的 MLIR 方向工程师，Torch-MLIR 也是 IREE、torch_xla 等项目的公共底座。

![9 条转换 pipeline](assets/2026-12-09/torch-mlir-pipelines.jpg)

## 🛠 值得学的点

1. **看懂推理栈的"最底层入口"**：vLLM/SGLang 之下还有 torch.compile → Inductor，而异构硬件（NPU、新 GPU）几乎都从 torch dialect 接入。想搞 AI Infra，这张"PyTorch → torch dialect → Linalg/StableHLO/TOSA → 硬件"的分层图值得刻进脑子——它解释了为什么各家芯片都能宣称"支持 PyTorch"。
2. **"自动生成 + 兜底 op"的工程模式可迁移**：几千个 aten/ONNX 算子不可能手写映射，torch-mlir 的做法是从 registry 自动生成 TableGen 定义，没覆盖到的先落成通用 `torch.operator` 再逐步补 conversion pattern。做协议适配层（比如 Java 里的多版本 API 兼容）同样适用：生成器打底 + 逃生舱 + 增量补全。
3. **动手门槛验证**：`pip install torch-mlir` + `export_and_import` 十几行 Python 就能把一个 nn.Module 打成 MLIR 文本。花半小时跑一遍 SimpleNN 例子、肉眼看 IR 长什么样，比读十篇博客更能建立"编译器视角"的直觉。

## ⚠️ 局限

- 视频理解基于抽帧画面，**无音频**；讲者口头补充的细节（如 Q&A 内容，画面只见回翻 Pipelines 和 AveragePool 两页）无法获知。
- 幻灯片为黑色终端风格、代码字号小，个别长 cmake 命令的 flag 是结合官方 PDF 幻灯片（[链接](https://archive.fosdem.org/2025/events/attachments/fosdem-2025-6643-an-introduction-to-torch-mlir/slides/237934/An_Introd_nnOMKYo.pdf)）交叉核对的。
- 全片无 benchmark/性能数字，无法评估各后端实际编译质量与运行速度。
