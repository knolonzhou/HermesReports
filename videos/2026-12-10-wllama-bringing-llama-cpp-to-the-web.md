# wllama：把 llama.cpp 塞进浏览器（FOSDEM 2025）

- **视频直链**：https://video.fosdem.org/2025/ub2252a/fosdem-2025-5154-wllama-bringing-llama-cpp-to-the-web.mp4
- **来源页面**：https://archive.fosdem.org/2025/schedule/event/fosdem-2025-5154-wllama-bringing-llama-cpp-to-the-web/
- **讲者**：Xuan-Son Nguyen（llama.cpp 主要贡献者之一）
- **时长**：约 16 分 44 秒（FOSDEM 2025-02-02，UB2.252A Lameere 厅，Low-level AI DevRoom）
- **项目地址**：https://github.com/ngxson/wllama

## 📺 视频讲了什么

一场"好玩但有真材实料"的演讲：llama.cpp 贡献者 Xuan-Son 讲他如何用 emscripten 把 llama.cpp 编译成 WebAssembly，做出 wllama 这个 TypeScript 库——让 LLM 推理**完全跑在浏览器标签页里**，不需要任何后端服务器或 GPU。演讲按 "whoami → 动机 → 现场 Demo → 实现原理与四大挑战 → TODO" 五段展开，中间穿插了一个复古"大眼夹 Clippy"聊天 demo 和 HF Space 在线演示，后半程是干货密集的技术走读：JS↔WASM 绑定、文件系统/mmap 拷贝、浏览器离线存储、SIMD 性能优化四个坑各给了一个解法。最出圈的一点：他用 DeepSeek-R1 写出了 WASM SIMD 优化 PR，让推理速度翻倍。

## 🔑 关键内容

**以下均来自视频画面识别（bl vision describe + 本地截帧核对）：**

1. **架构极简**："Compiled with emscripten → Same with whisper.cpp. That's it. Simple, right?"——但紧接着反转："Not that straight-forward"，列出 4 个坑：① 低层绑定难 ② 文件系统和 mmap 低效 ③ 离线存储受限 ④ 还是慢。
2. **JS↔WASM 绑定**：自写薄包装层 wllama.cpp，链路是 `JS world ⇄ JSON ⇄ wllama.cpp ⇄ API call ⇄ llama.h`；演讲时正在把 JSON 协议换成受 protobuf 启发的二进制协议（后已落地，repo 里 "Version 2.0" PR 即此事）。对外暴露为强类型 npm 包 `@wllama/wllama`，零运行时依赖，React/Vue/原生 JS 都能用。
3. **模型加载与内存**：demo 代码里 `loadModelFromHF('bartowski/Llama-3.2-1B-Instruct-GGUF', '...Q4_K_M.gguf', { n_ctx: 2048, progressCallback })` 直接从 HuggingFace 拉模型。naive 路径下 Blob 要从主线程拷进 Worker、mmap 再拷进 WASM 堆——两次冗余拷贝。解法：自研 HeapFS（用 Stream API 直接写进 wasm 堆）+ patch 掉 mmap 直接返回堆内指针（零拷贝）。
4. **离线存储选型**（幻灯片表格原文数字）：localStorage 10MB 上限、CacheStorage 约 250MB、IndexedDB 上限未知、**OPFS（Origin Private File System）无上限且支持流式读写** → 选 OPFS，顺带解锁"选择本地 gguf 文件"功能。
5. **单线程/多线程双构建**：多线程需要 SharedArrayBuffer，即服务器必须发 COOP/COEP 跨域隔离头；库按浏览器支持自动切换。
6. **SIMD 提速 2 倍，代码是 DeepSeek-R1 写的**：开了 `-msimd128 -O3` 编译器仍无法向量化 `ggml_vec_dot_q5_K_q8_K` 这类函数，他只有一个周日的时间，于是让 DeepSeek-R1 用 wasm SIMD intrinsics 重写，产出上游 PR ggml-org/ggml#11453 "ggml: x2 speed for WASM by optimizing SIMD"，幻灯片原话："Surprisingly, 99% of the code in this PR is written by DeepSeek-R1… 证明 LLM 已经能写出好的低层代码，甚至能优化自己的代码"（配 "_yes?" 的自嘲）。
7. **现场 Demo**：Firefox 里跑 demo-llm-clippy.pages.dev（系统提示词设定"现在是 1998 年"），Llama-3.2-1B-Q4_K_M 流式回答；HF Space 上算 12+34=46、写诗。推荐模型列表：DeepSeek-R1-Distill-Qwen-1.5B、MiniThinky-v2-1B、SmallThinker-3B。
8. **TODO**（演讲时）：WebGPU 后端（WGSL kernel，POC 阶段）、移动端浏览器修复、WASI 兼容（跑在 Node/Deno/Bun）、LoRA、多模态。

**资料补充（非画面内容）**：演讲一年后的今天，wllama v4.0 已把 TODO 大部分兑现——WebGPU/CPU 混合推理、>4GB 模型跨多个 wasm 实例自动切分、OPFS 缓存加速加载、投机解码（MTP/Eagle3），Chrome CPU 上 prompt 处理提速最高 2.8 倍（来源：GitHub releases 页）。

![Clippy 浏览器内推理 demo](assets/2026-12-10/wllama-clippy-demo.jpg)
![JS world ⇄ JSON ⇄ wllama.cpp 绑定架构](assets/2026-12-10/wllama-js-wasm-binding.jpg)
![mmap 两次拷贝问题与 HeapFS 解法](assets/2026-12-10/wllama-mmap-heapfs.jpg)
![浏览器离线存储对比表（OPFS 胜出）](assets/2026-12-10/wllama-storage-opfs.jpg)

## 🛠 值得学的点（写给想转 AI Infra 的 Java 工程师）

1. **"把 X 编译到 Y"的工程模式值得内化**：wllama = C++ 引擎 + 薄绑定层 + 类型化前端 API，和 Java 世界里 JNI/JNA 包装 native 库是同构问题。区别在于 WASM 没有高效的文件系统和线程原语，所以存储（OPFS）、拷贝（HeapFS）、并发（SharedArrayBuffer + COOP/COEP 头）都要自己重新发明——这三样正是 AI Infra 里"IO 路径决定性能"的绝佳小样本。
2. **零拷贝思维贯穿一切**：Blob→Worker→WASM 堆的两次拷贝被逐一消灭的手法（流式直写、返回堆内指针），与 JVM 里 DirectByteBuffer/堆外内存、以及 vLLM 的 paged KV-cache 想解决的问题本质相同：**内存搬运是推理延迟的大头**。
3. **LLM 写低层代码已到"可上游合并"水平**：ggml#11453 证明 AI 辅助编码不再局限于业务胶水层，SIMD kernel 优化这种活也能干——但人负责验证正确性和跑 benchmark。做 AI Infra 的人应该把"用 LLM 生成 kernel + 严格测试"纳入日常工作流。

## ⚠️ 局限

- 本笔记基于视频画面理解（qwen3-vl-plus 采样帧），**听不到音频**：讲者口头补充的细节、观众提问内容无法覆盖。
- 幻灯片文字识别整体清晰，但个别代码截屏（VS Code 走读部分）字号小，可能有误读；模型文件大小数字（308.5MB/776.3MB 等）取自画面 OCR，未与 HF 页面逐一核对。
- 视频拍摄于 2025 年 2 月（wllama v2 时代），文中"现状"部分来自 GitHub 公开资料的补充，已单独标注。
