# 合成数据：让语言模型更好的秘密原料（FOSDEM 2025 Red Hat/IBM）

- **视频直链**：https://video.fosdem.org/2025/ub2252a/fosdem-2025-4816-synthetic-data-the-secret-ingredient-in-better-language-models.mp4
- **来源页面**：https://archive.fosdem.org/2025/schedule/event/fosdem-2025-4816-synthetic-data-the-secret-ingredient-in-better-language-models/
- **讲者**：Carol Chen（Red Hat AI Community Architect）、Cedric Clyburn（Red Hat Senior Developer Advocate）
- **时长**：约 14 分 23 秒（FOSDEM 2025-02-02，UB2.252A Lameere，Low-level AI DevRoom）
- **幻灯片**：red.ht/synthetic-slides

## 📺 视频讲了什么

Red Hat + IBM 的一场科普型演讲，把"合成数据"（synthetic data，即用程序/AI 生成出来、用来补充或替代真实数据的数据）讲清楚：它为什么火（前沿模型 phi-4、Nemotron-CC 都在用，且真实训练数据快枯竭）、它在企业 AI 里解决什么痛点（成本、复杂度、灵活性、隐私法规），以及它在整条 LLM 训练流水线里的三个落点（预训练、微调、评估）。最有说服力的是两个真实 demo，用开源模型生成合成数据训出小模型，**比 GPT-4 便宜上千倍却效果持平**。

## 🔑 关键内容

**以下均来自视频画面识别（bl vision describe + 本地截帧核对），原文数字照抄画面：**

1. **为什么是现在**（0:38–1:27）：三个问题串起来——① Zuck 和 Altman 都在谈合成数据；② **microsoft/phi-4**（14B 参数）"incorporates substantial synthetic data throughout the training process"，用 phi-3.5 当 teacher model；③ Epoch AI 的"数据枯竭"投影曲线（tokens 10¹²–10¹⁵，标注 8.6T/9.5T/21.6T/34.4T 等）；④ **Gartner**："by 2030, synthetic data will completely overshadow real data in AI models"。
2. **企业 AI 三大障碍**（2:44）：**Cost**（前沿模型服务规模化太贵）、**Complexity**（用私有数据微调对非数据科学家太难）、**Flexibility**（用例横跨数据中心/云/边缘，不能锁死单一公有云）。
3. **成本论据**（3:07–4:05）：一张基准柱状图列 DeepSeek-R1、DeepSeek-V3、Gemini 2.5 Flash、Llama 3.1 405B、GPT-4o-0718、Claude 3.5 Haiku，配 DeepSeek 新闻"consume **97% less computing power while costing 50 times less** than OpenAI's models"；还有一张 GPT-4 降价阶梯图：$30 → $14(turbo) → $7(4o) → $4 per 1M tokens，"**50% cheaper inputs / 33% cheaper outputs**"。
4. **隐私与法规反而是推手**（5:23）：EU AI Act 风险金字塔（Unacceptable/High/Limited/Minimal Risk 四级）+ GDPR——注释原文 "Encourages data anonymization and synthetic data generation"。敏感行业数据因隐私拿不到，合成数据正好补位。
5. **合成数据在 LLM Pipeline 的三个落点**（7:41–9:36 表格）：① **预训练**——过滤/改写网页去重去偏（举例 HF **Cosmopedia**、**FineWeb-Edu**、NVIDIA **Nemotron-CC** 改写 **1.9T tokens**）；② **后训练/微调**——用种子数据生成指令、偏好数据集，"LLMs acting as annotators"（举例 Red Hat+IBM **InstructLab** 师生法、Microsoft **AgentInstruct** 三段流程、**Tülu 3** recipe）；③ **评估/RAG**——LLM-as-judge 做基准、扩展 RAG 边界场景降幻觉。
6. **Demo #1（10:05–13:57）**：用开源 **Mixtral-8x7B-Instruct** 标注 financial_phrasebank（453 条）生成合成数据，训 BERT 情感分类器。画面数字炸裂：**"1133x cheaper, $2.7 compared to $306!"**、**0.12 kg CO₂ vs 735–1100 kg**、**0.13s 延迟 vs 数秒**、**94% accuracy / 0.94 F1 macro，与 GPT-4 持平**。Colab notebook `Synthetic_data_creation_simple.ipynb` 全程可见。
7. **Demo #2（14:02）**：用 **InstructLab**（`ilab model serve --model-path models/merlinite-7b-lab…`）定制保险领域 SLM，**~90% cheaper vs GPT-4**，隐私内置，且"不需要深度数据科学技能"。

![phi-4 大量使用合成数据](assets/2026-12-11/synth-data-phi4.jpg)
![什么是合成数据：四象限](assets/2026-12-11/synth-data-definition.jpg)
![合成数据在 LLM Pipeline 的三阶段表格](assets/2026-12-11/synth-data-pipeline-table.jpg)
![Demo#1 指标：1133x cheaper / 94% 持平 GPT-4](assets/2026-12-11/synth-data-demo1-metrics.jpg)
![Demo#2 InstructLab 保险领域 SLM](assets/2026-12-11/synth-data-instructlab-demo.jpg)

## 🛠 值得学的点（写给想转 AI Infra 的 Java 工程师）

1. **"大模型当标注工，小模型干活"是省钱主旋律**：Demo#1 的范式——用 Mixtral（强但慢/贵）离线生成海量带标注训练数据，再训一个 BERT/SLM（小、快、可上边缘）做线上推理，把成本砍三个数量级。做 Infra 要会设计这种"离线合成 + 在线轻量"的两段式管线。
2. **合成数据是数据短缺/隐私合规的工程解法**：企业里"没数据/不能用数据"比"没模型"更常见，InstructLab 这种声明式（写几个 skill.yaml 种子就能 `ilab` 生成数据并微调）的工具链，对不想招数据科学家的团队极友好——类比就是 Spring Boot 之于 Java 后端。
3. **SLM ≠ 弱**：94% accuracy 持平 GPT-4 说明在**窄域任务**上小模型完全够用，且能跑边缘/本地。结合实时语音 agent，方向很清楚：Infra 要做的是把"对的（小）模型放对的位置"，而非无脑堆最大模型。

## ⚠️ 局限

- 录屏含会场画中画，讲者口述音频未被理解，所有数字/术语均取自幻灯片文字与 demo 屏幕，已与画面逐项核对，但讲者口头补充的案例细节未能捕获。
- Demo#2 的保险领域 SLM 页在视频里是"在 Slides 编辑视图中短暂闪过"（约 14:02，页码 32），停留很短，InstructLab 流程图细节（Intermediate Checkpoints / Large-scale Pretraining / Model Tuning）识别可能不全。
