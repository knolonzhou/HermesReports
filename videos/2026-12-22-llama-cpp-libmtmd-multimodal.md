# llama.cpp 的多模态重生：一个 libmtmd 库如何统一图像/音频/视频输入

- **视频**：[llama.cpp multimodal support](https://video.fosdem.org/2026/ud2120/LRZJEH-llama-cpp-multimodal.av1.webm)（FOSDEM 2026，AI Plumbers devroom，UD2.120，约 19.6 分钟，66MB av1.webm）
- **来源页**：[fosdem.org/2026/schedule/event/LRZJEH-llama-cpp-multimodal](https://fosdem.org/2026/schedule/event/LRZJEH-llama-cpp-multimodal/)
- **讲者**：Xuan-Son Nguyen（Hugging Face 软件工程师，llama.cpp 核心维护者之一）
- **理解方式**：官方 VTT 字幕全文 + vision 逐页读幻灯片（7 帧转录），交叉核对 ✅

## 📺 视频讲了什么

llama.cpp（最流行的本地跑大模型的 C/C++ 项目）曾经支持过多模态（模型不只吃文字，还能看图、听音频），但老架构太丑被删掉了。讲者过去一年做了个新库 **libmtmd**，用一个统一的"单一公开 API"把多模态能力带了回来：现在图像、音频、视频输入都走同一套接口。他还讲了下一步计划——让模型能**输出**图像/音频（多模态输出）和视频的流式解码，最后给了 3 条给贡献者的实在建议（包括"AI 写代码可以，但别让它重新发明矩阵乘法"）。

## 🔑 关键内容

**画面里看到的（VTT + vision 转录）：**

- **历史时间轴**（history 页逐字转录）：2023.10 首次支持 LLaVA（libllava 库）→ 2024.5 从 llama-server 移除 😢 → 2024.1-2025.3 支持的模型越来越多但 UX 碎片化（每个模型要配自己的命令行工具）→ 2025.5 引入 libmtmd 恢复 server 的视觉支持，随后很快加了音频输入 → 2025.12 多模态进入 llama-cli。
- **老架构的病根**：Image input → clip.cpp → Embeddings 回环 → libllama → Text out，思考气泡写着 "Costly to maintain 2 public APIs"（要同时维护两套公开 API）。新架构：User input ⇄ **libmtmd** → libllama → Text out，气泡 "Now: one single public API"。
- **tokenizer API 设计**（vision 逐字转录了 C 函数签名和注释）：`mtmd_tokenize(ctx, output, text, bitmaps, n_bitmaps)` —— 输入文本里放媒体标记（默认 `<__media__>`），bitmap（位图，可以是图像也可以是音频）会被替换进标记位置；文本+媒体可混排；标记数必须等于 bitmap 数；函数线程安全。返回码 0/1/2 分别对应成功/数量不匹配/预处理失败。
- **未来方向 1——多模态输出**：让 llama.cpp 主库产出 embedding（嵌入向量），再解码成音频或图像。音频解码器难度分级：卷积式 easy、transformer 式 medium、扩散式 hard；视觉解码器只有扩散式，hard++（现有的 diffusion.cpp 项目不好直接搬进来）。生成中途要处理"开始生成 token → 切到解码器 → 停止 token → 切回来"的状态机，复杂。Q&A 里讲者估计音频输出 **1-2 个月**内能有能跑的版本，图像生成要更久。
- **未来方向 2——视频输入的流式 API**：视频 = 逐帧图像 + 音频，但一小时视频全解码进内存会爆。图示（vision 转录）：Video file → Video codec → frame → mtmd，且 mtmd 有一条 "Request frame" 反向箭头——按需拉帧而不是全量解码，还要考虑用什么解码库（ffmpeg 等）。
- **贡献者 3 条建议**：①先逛代码库、复用已有抽象（大多数视觉编码器是 ViT，已抽象成 `build_vit()`；LFM2.5-Audio 需要新预处理器，先开 issue 讨论、拆成 3 个 PR）；②可以用 AI 探索代码库，但"codebase 对 AI 来说太大了"，讲者见过 AI 生成的 PR 重新实现矩阵乘法、还弄坏其他模型；③Keep things simple（幻灯片上 "and stupid" 被划掉），mtmd 还年轻，拒绝 use-case 特化和模型特化的 PR，保持 model-agnostic。
- **Q&A 干货**：单 GPU 跑多用户的调参思路——在并行请求数和 context length（上下文长度）之间做平衡实验；推荐的音频输入模型提到 Mistral 系（VTT 转写为 "Miss Tang"，应为 Mistral，此处转写不确定）；FFmpeg 被选作依赖"就因为它最出名、排第一"，是否改为可选依赖还没计划。

**资料补充**：libmtmd 源码在 [llama.cpp/tools/mtmd](https://github.com/ggml-org/llama.cpp/tree/master/tools/mtmd)（幻灯片上给出的官方链接）；与 12-20 读的 llama.cpp Vulkan 后端、API remoting 两场演讲同属一个项目生态。

![libmtmd 历史时间轴](assets/2026-12-22/mtmd-history-timeline.jpg)
![老架构 vs 新架构](assets/2026-12-22/mtmd-architecture.jpg)
![mtmd_tokenize API](assets/2026-12-22/mtmd-tokenizer-api.jpg)
![视频输入流式 API](assets/2026-12-22/mtmd-video-streaming-api.jpg)

## 🛠 值得学的点（给转 AI Infra 的 Java 工程师）

1. **统一门面（Facade）治碎片化**：libmtmd 干的事和 Java 世界 SLF4J 统一日志门面一模一样——底层实现（clip.cpp 视觉、whisper 音频）各自演化，对外只暴露一套 API，用户代码不用跟着模型换代重写。设计多组件系统时先问"能不能只留一个 public API"。
2. **媒体标记的模板化设计**：`<__media__>` 占位符 + 按序替换，就是 `String.format` 的多模态版。做 RAG/Agent 的 prompt 模板时，把"哪里插检索结果、哪里插图片"做成显式 marker，比字符串拼接健壮得多。
3. **对 AI 生成 PR 的防御姿态**值得抄：维护者明确说见过 AI 重写矩阵乘法、弄坏其他模型的 PR。你 review AI 代码时同样要盯"是否重复造轮子、是否破坏了没动的路径"——先让它读代码库找已有抽象，再让它写。

## ⚠️ 局限

- VTT 是语音自动转写，噪音不小：模型名 "Mistral" 被转成 "Miss Tang"、"libmtmd" 被转成 "empty empty"、libllava/clip.cpp 被转成 "La Mado CDP"——本文关键名词已用 vision 读幻灯片原文纠正，但 Q&A 里的人名/模型名仍可能有误。
- demo 环节（llama-cli 传图片问"这是什么"）只有画面和口述，具体命令行参数没截到，未转录。
- 现场提问音频质量一般，个别问答靠上下文推断。
