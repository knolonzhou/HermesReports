# 51 Ways to Spell the Image Giraffe：生成式 AI 里隐藏的"token 语言"（39C3）

- 📹 视频直链（webm-sd，137MB）：https://cdn.media.ccc.de/congress/2025/webm-sd/39c3-2361-eng-deu-51_Ways_to_Spell_the_Image_Giraffe_The_Hidden_Politics_of_Token_Languages_in_Generative_AI_webm-sd.webm
- 🔗 来源页：https://media.ccc.de/v/39c3-51-ways-to-spell-the-image-giraffe-the-hidden-politics-of-token-languages-in-generative-ai
- ⏱ 时长 38:28 | 讲者：Leon-Etienne Kühr & Ting-Chun Liu（媒体艺术家，去年 39C3 讲 "arafed" 的两位）

## 📺 视频讲了什么

两位媒体艺术家做了一场"tokenizer 解剖秀"：tokenizer（分词器，把文字切成模型能处理的最小编号单元）不是神经网络，而是 2015 年的 BPE 算法（Byte-Pair Encoding，反复合并语料中最高频的字符对来造词典）——它切出来的 token 只讲统计频率、不讲语义，于是 CLIP 词典（49,407 个 token，Stable Diffusion/Flux 全系共用）里埋进了整个互联网的文化化石：名人推特账号、品牌名、"Monday motivation" 这类话题标签、连打两个的庆祝 emoji。他们 patch 了多个开源模型，让它接受**直接输入 token ID** 而非文本，由此发现一个训练数据里不可能存在的隐藏语言空间：同一个 "giraffe" 拆成 51 种 token 组合，人眼解码后一模一样，模型生成的图却各不相同——有的还是长颈鹿，有的彻底跑偏。最后用 1960 年代的遗传算法反向搜索出一串"人类不可读、但 CLIP 打分超过 ChatGPT 描述"的 token 序列，喂回图像模型能稳定复现原图。

## 🔑 关键内容

- **token ≠ 语素**（画面幻灯片）：morpheme（语素）是"最小有意义单元"（un-happy 的 un 表否定），token 是"最小处理单元"，纯粹为计算效率设计——"giraffe on a surfboard" 被切成 a_/gira/ffe_/on_/a_/surf/board，"ffe" 没有任何含义，只有频率。
- **token 经济学 = 语言不平等**（字幕）：德语 Brandschutzbeauftragter（消防专员）9 个 token，英文 fire safety officer 只要 3 个；繁体中文"长颈鹿"9 个 token，英文 giraffe 只要 1 个；日韩"你好"要 10 个 token。API 按 token 计费、按 token 计延迟、按 token 吃上下文窗口——非拉丁语系用户为同样的意思付 3-9 倍成本，这也是早期文生图对非英语提示词产出刻板印象图的技术根源。
- **绕过路径**（画面 demo）：把 token ID（如 22826 = giraffe）直接注入 patched 模型即可跳过文本 tokenizer；但商用服务的 tokenizer 在你输入之前就把它 sanitize 掉了，且多数审查作用在 embedding 层或出图后，所以这条路对闭源服务基本无效（他们现场答问确认）。
- **反向 prompt**（画面+字幕）：16 token 序列、种群 2048（刚好塞满显卡）、200 代迭代，以 CLIP score（图文匹配分）做适应度；搜出的乱码序列在 SD1.5/SDXL/SD3.5/Flux 上都能复现原图，甚至能"猜出"照片里 Ting 来自台湾。
- **未来已来**（画面幻灯片"The Future"页）：Flux 2 用 Mistral Small 3.1、Qwen-Image 用 Qwen2.5-VL-7B、Z-Image 用 Qwen3-4B 当文本编码器——文本编码器换成 LLM 后，问 Llama3 "what is a g|ir|aff|e?" 它会纠正你"你是想说 giraffe 吧"，说明 LLM 编码器认得 token 语言但拒绝说它；模型能理解乱序 token 却无法复述（训练只见 well-formed 文本），"token 语言"是训练的副产品。

## 🛠 值得学的点（给转 AI Infra 的 Java 工程师）

1. **看懂你的推理账单**：vLLM/SGLang 的吞吐、KV Cache 占用、TTFT 延迟全按 token 计——这场演讲给了最直观的成本模型：同样语义，语言/写法不同 token 数差 3-9 倍。做多语言 RAG 或 Agent 时，prompt 压缩和语言选择是真金白银（类比 JVM：token 就是字节码指令数，BPE 词典就是常量池）。
2. **tokenizer 是安全边界的一部分**：昨天的 HostileShop 演讲证明"指令层级是语义不是语法"，今天这场从正面补充：模型的输入空间比人类可见文本空间大得多（3832 个非英语 token 全部可直连 embedding）。输入校验若只做在字符串层，等于只查了 HTTP header 没查 body。
3. **CLIP score 是个便宜好用的自动裁判**：图文对齐打分可当 eval 指标（对应 HostileShop 用发票状态机做裁判的思路——能用确定性函数判的，别用 LLM 判）。

## ⚠️ 局限

- VTT 为自动转写，术语有错讹（"Stable Fusion"=Stable Diffusion、"CLIPS"=CLIP、"2015 年提出的 BPE"——BPE 用于 NLP 的论文实为 2016 年 Sennrich et al.，演讲者口述 2015 或有出入）。
- 演讲大量展示生成图像对比，笔记只核对了 3 帧幻灯片；51 种 giraffe 拼法的图像矩阵细节未逐一目视。
- 艺术家自述"我们可能犯错，请指正"——部分关于训练数据的推断（如品牌 token 的成因）是合理猜测非实证。

## 📷 截帧（ffmpeg 远程抽取，vision 逐字核对）

![token vs 语素对比页](assets/2026-12-25/giraffe_600.jpg)
![图像生成 pipeline：Prompt→Tokenizer→Embedding→Diffusion](assets/2026-12-25/giraffe_1300.jpg)
![The Future：LLM 作文本编码器](assets/2026-12-25/giraffe_2000.jpg)
