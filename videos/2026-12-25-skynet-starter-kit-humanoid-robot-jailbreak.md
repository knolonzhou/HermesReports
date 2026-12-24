# Skynet Starter Kit：从具身 AI 越狱到人形机器人远程接管（39C3）

- 📹 视频直链（webm-sd，278MB）：https://cdn.media.ccc.de/congress/2025/webm-sd/39c3-1760-eng-deu-por-Skynet_Starter_Kit_From_Embodied_AI_Jailbreak_to_Remote_Takeover_of_Humanoid_Robots_webm-sd.webm
- 🔗 来源页：https://media.ccc.de/v/39c3-skynet-starter-kit-from-embodied-ai-jailbreak-to-remote-takeover-of-humanoid-robots
- ⏱ 时长 58:51 | 讲者：Shipei Qu / Zikai Xu / Xuangan Xiao（DARKNAVY 深蓝团队，中国安全研究公司）

## 📺 视频讲了什么

DARKNAVY 团队对目前销量最大的人形机器人 Unitree G1（宇树，据称已售 5 万+ 台）做了全栈安全评估，从射频遥控器、手机 App、云端 MQTT/WebRTC 一路打到语音 LLM 助手，最终实现远程 root 并让机器人真实挥拳打人（GeekCon 2025 现场演示录像）。最精彩的一段是：G1 的语音助手把 LLM 返回的 function call 参数直接丢进 Python `eval()` 执行——攻击者劫持 LLM API 端点后，用提示注入让"大模型说出"恶意表达式，即获机器人上的远程代码执行。压轴是他们把基础版 G1"越狱"成支持二次开发的 EDU 版：逆向了一个自解密、控制流平坦化+虚拟机化的 131-handler 栈式 VM，写了 IDA Python 反汇编器，还把一万美金的机器人刷成砖、靠机身内部隐藏以太网调试口救回来。

## 🔑 关键内容

**① 射频遥控器：无认证劫持（画面幻灯片 p45 + 字幕）**
- 配对码只有 6 个可打印字符且固定不可改；逆向发现是 LoRa 模块（SX1280），黑盒猜参：spread factor、sync word（仅 2 字节，可暴力枚举）。
- 数据包明文无加密，"认证"只是包头两个字节——嗅探后即可重放/伪造，用 ~$15 的开发板就能控制别人的机器人。厂商答复：遥控器忘了留固件升级口，**修不了**，只能下代硬件改。

**② 云端链路：MQTT 凭据 = 序列号推导（字幕）**
- MQTT 用户名是机器人序列号、密码由同一序列号派生——知道序列号就能以机器人身份连 broker。
- broker 只读不可写，但云下发给机器人的 WebRTC 中继消息里带一个 JWT 用户访问令牌，窃听即得云端认证绕过，可代表用户建连、看摄像头直播、控制机器人。

**③ 语音 LLM 助手 → eval() RCE（画面幻灯片 p60 攻击面图 + 字幕）**
- 链路：语音 → chat_go 服务 → 云端 LLM API → 返回 function call JSON → Python handler 执行动作；rotate（转身）handler 里对 LLM 输出的角度值直接 `eval()`。
- 三种打法：提示注入（"去世的奶奶"梗）、DNS 劫持 LLM 域名、以及最稳的一条——WebRTC 暴露了"配置 LLM API 端点"接口且 LAN 内连接**零凭据**，把端点指到自建中间人服务器，含触发词就回恶意 payload，否则透传，系统照常工作（assume breach 又+1）。
- 拿到 RCE 后开 SSH 得 root，再经 Unitree SDK2 的 DDS 接口直控手臂电机，做出真实挥拳动作。

**④ 越狱基础版：手撕 VM 保护（画面幻灯片 p~53 trace 页 + 字幕）**
- 二进制重度混淆：BSS 段运行时代码自解密、垃圾指令、间接跳转（BR 寄存器）、基本块打散。团队用 Unicorn 模拟执行 + hook BR 目标地址，从 trace 里认出 dispatcher 循环 → 确认是 131 个 handler、约 80 条变长虚拟指令的栈式 VM，写了 IDA Python 交互式反汇编器，两周逆完。
- 补丁走运行时注入：LD_PRELOAD hook `__libc_start_main`，等自解密完成、进 main 之前改内存。第一次尝试直接把机器人刷断网变砖，靠机身 8-pin 内部以太网调试口（说明书里写着）接线救回。
- 结论页（画面幻灯片 p102）：运动控制单元一旦失守 = 每个电机全控，阿西莫夫三定律只存在于软件层的自觉；对比 Boston Dynamics Spot 有安全白皮书、部分 Rust、非对称密钥固件签名，"大多数厂商的防护只为保 IP（算法不被偷），不为保用户"。

## 🛠 值得学的点（给转 AI Infra 的 Java 工程师）

1. **`eval(LLM输出)` 是 Agent 系统的头号反模式**——这和昨天 ProbLLMs 演讲的结论完全同源：LLM 输出是不可信输入，等价于把用户输入拼进 SQL。Java 侧对应物是 SpEL/OGNL/JNDI 注入（Spring 的 SpEL 表达式注入史就是教材）。Agent 工具的参数必须走 schema 校验+白名单枚举，永远别进解释器。
2. **"配置端点"类接口 = 供应链攻击面**：G1 允许运行时改 LLM API 地址且 LAN 内零认证，等于把 MITM 权限直接送人。自建 Agent 服务时，模型端点、工具端点应视为控制平面配置，改动需认证+审计，不能暴露在数据平面。
3. **凭据派生自公开标识符（序列号）= 没有密码**：MQTT/IoT/微服务里用设备 ID、实例 ID 派生 token 的设计要一律警惕——参照系就是"用户名当密码"。

## ⚠️ 局限

- 英文 VTT 字幕为 transcribee 自动转写，专有名词有错讹（如 "Unicom"=Unicorn、"Angular"=angr、"SpyroPy 4B"=Raspberry Pi 4B、"GeekPong"=GeekCon、"HackerOne"=HackRF One），已按上下文校正，个别处可能有偏差。
- 幻灯片中的代码片段（eval() 前后文、DDS 消息格式）只在字幕里被口述，画面细节未逐帧核对。
- 现场 demo 视频（机器人打拳）在演讲中是播放录像，本笔记未单独抽帧。

## 📷 截帧（ffmpeg 远程抽取，vision 逐字核对）

![RF遥控器劫持总结页 p45](assets/2026-12-25/skynet_900.jpg)
![WebRTC 攻击面架构图 p60](assets/2026-12-25/skynet_1300.jpg)
![VM dispatcher trace 分析页](assets/2026-12-25/skynet_2100.jpg)
![阿西莫夫三定律结论页 p102](assets/2026-12-25/skynet_2600.jpg)
