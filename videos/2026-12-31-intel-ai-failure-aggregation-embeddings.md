# 用文本嵌入把 CI 噪音变信号：Intel 的测试失败自动聚合（AI-based failure aggregation）

- **视频直链**：https://mirrors.dotsrc.org/fosdem/2026/h2213/GCG83H-ai-based_failure_aggregation.av1.webm
- **来源页面**：https://fosdem.org/2026/schedule/event/GCG83H-ai-based_failure_aggregation/ ｜ [官方幻灯片 PDF](https://fosdem.org/2026/events/attachments/GCG83H-ai-based_failure_aggregation/slides/267609/fosdem_20_gpqs6ad.pdf)
- **讲者**：Łukasz Towarek（Technical Leader @ Intel）
- **时长**：约 24 分钟（FOSDEM 2026，H.2213，Testing and Continuous Delivery track）
- **理解方式**：官方 VTT 字幕全文 + 官方幻灯片 PDF 文字层 + bl vision 逐页转录（含代码页、流程图）✅

## 📺 视频讲了什么

Intel 的 CI 每天跑几十万测试、产生数百个失败，其中大量"长得像但不完全一样"的重复失败，工程师被迫日复一日人工判断"这是旧 bug 还是新 bug"。Towarek 展示了如何用**文本嵌入向量（text embedding）+ 余弦相似度 + pgvector** 把这一步全自动化：新失败的错误签名转成向量，去数据库里查有没有相似的旧向量，有就更新旧 bug 单，没有就建新单并自动触发 git bisect 定位坏提交。整套方案零训练、纯开源、CPU 就能跑，实测约 90% 准确率且刻意调成"宁可多开单、不可错合并"（零误聚合优先）。

## 🔑 关键内容

- **问题规模的坐标图**（画面）：横轴测试数、纵轴失败率。失败率低=Happy place；测试少失败多=尚可人工；**测试多+失败多=Unmanageable**——Intel 落在最后一格，每天数百失败需人工分析，逼出自动化。
- **两张流程图的对比是全片的"before/after"**（vision 逐字转录）：Original workflow 里 Engineer 是所有动作的主体（Report X test failures → Update/Create bug reports → Start regression isolation）；Desired workflow 里 Monitoring System 直接连 Bug Tracker 和 git bisect，Engineer 被挪到最右边只收 "Send summary report"。人从关键路径上摘掉了。
- **被否掉的四个备选方案**：不聚合（重复爆炸）；按 test case 聚合（同一 bug 影响多个 case 仍重复，且漏掉"嵌套回归"——同一个 case 这次数值错、下次段错误，其实是两个 bug）；直接比对日志文本（要维护大量正则清洗规则）；训练专用 ML 模型（要几千条标注数据，贵且慢）。
- **技术三件套**（零基础版）：① text embedding——把一句话变成多维空间里的一个数字向量，意思相近的句子向量距离近（幻灯片例子："The cat sits on the bed" 和 "The kitten sits on the mat" 两支箭头方向接近）；② cosine similarity——两向量夹角余弦，≈1 高度相似、≈0 无关；③ bi-encoder——两句话各自过同一个 Encoder（如 BERT 类模型）得向量再比，训练时用正/负反馈调 Encoder 权重。
- **实现只要几行 Python**（代码页 vision 转录）：`sentence-transformers` 包加载预训练 all-MiniLM 系模型 → `model.encode(sentences)` 得 shape `[3, 384]` 的向量 → `util.cos_sim()` 算相似度（示例输出 tensor 1.0000 / 0.6660 / 0.1046 / 0.1033，能清楚区分"同义/相关/无关"）。非 Python 生态推荐 HuggingFace **TEI**（Text Embeddings Inference）：官方 Docker 镜像、CPU/GPU 都支持、可上 K8s 横向扩容，演示用的模型是 Qwen3-Embedding-0.6B。
- **模型选型看 MTEB 榜单**（画面表格逐字）：榜首 KaLM-Embedding-Gemma3-12B 要 44.8 GB 内存、3840 维、32K token；而排第 110 的 all-MiniLM 只要 **127 MB、384 维、CPU 可跑**，均分 42.28 对这个场景够用。选型三参数：内存、维度（越高越准但存储越贵）、max tokens（超长日志会被截断）。
- **存储用 pgvector**：PostgreSQL 加个 vector 列类型，配 `<->`/`<=>` 等距离运算符即可做相似查询——不用引入专门的向量数据库。
- **端到端 pipeline**：Python orchestrator 从 Jenkins 拉日志 → 抽错误签名 → TEI 生成向量 → pgvector 查相似 → 新 bug 自动建单 + 启动 git bisect/revert 流程；旧 bug 只更新记录。跨 build 聚合还能自动捕捉每周只出现一次的偶发失败。
- **踩坑经验（Q&A + improvements 页）**：长日志默认从头截断是错的——**错误签名通常在日志尾部，应从底部截断**；通用预训练模型不懂领域语义（"2% 数值偏差"和"80% 数值偏差"被当成同一个错误），需要小数据集微调 encoder；下一步想做 failure correlation（错误信息不同但根因相同的失败关联到一起）。
- **准确率数字**（Q&A 口述）：测试数据集上约 90%，且调参目标是零 false positive——宁可多开几张重复单，也不能把不同 bug 错误合并。

## 🛠 值得学的点（写给转 AI Infra 的 Java 工程师）

1. **这是 RAG 检索侧的最小可用样板**：embedding + cosine + pgvector 三件套正是所有 RAG/Agent 记忆系统的检索内核。Java 侧有 Spring AI 的 `EmbeddingModel` + pgvector store，架构可以 1:1 照搬这个 talk。
2. **"不训练模型也能上 AI"的典型路径**：预训练模型 + 好的工程编排（截断策略、签名抽取、阈值调成业务偏好）就能到 90% 可用——比攒数据集训模型快一个数量级。做 AI Infra 大部分时候卖的是这种编排能力。
3. **嵌入模型选型是成本-精度权衡的直观教材**：127 MB CPU 模型 vs 44 GB GPU 模型，差 350 倍资源只差 30 分基准分，很多场景小模型完胜。MTEB 榜单 + max tokens + 维度三个参数就够做决策。

## ⚠️ 局限

- vision 转录的 MTEB 内存数字 44684 与幻灯片 PDF 的 44884 有 1 位出入，以 PDF 为准；模型名口述为 "all-MiniLM-L12-v2"（字幕和 PDF 一致），但 sentence-transformers 常见型号是 L6-v2，可能是讲者笔误或确用 L12。
- 90% 准确率是 Q&A 口述，无幻灯片佐证，也没给测试集构成细节；音频（Q&A 部分）靠 VTT 字幕，人名/术语转写有误差（如 "git forever" 实为 "git revert"）。

## 🖼 关键帧

![原始流程](assets/2026-12-31/gcg83h-02-original-workflow.jpg)
*Original workflow：Engineer 处在关键路径上，手动决定建单/并单/回归隔离*

![目标流程](assets/2026-12-31/gcg83h-03-desired-workflow.jpg)
*Desired workflow：Monitoring System 全自动，Engineer 只收 summary report*

![bi-encoder](assets/2026-12-31/gcg83h-04-biencoder.jpg)
*Bi-Encoder 架构：Sentence A/B 各自过 Encoder 得 Embedding u/v，再算 cosine similarity*

![MTEB选型表](assets/2026-12-31/gcg83h-06-mteb.jpg)
*MTEB 榜单选型页：从 44.8GB 的榜首到 127MB 的 all-MiniLM，内存/维度/max tokens 三参数对比*
