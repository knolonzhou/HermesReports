# Making the Magic Leap：攻破 NVIDIA Tegra X2 安全启动链，顺手打了特斯拉 Autopilot

- 📹 视频直链（webm-sd，247MB）：https://cdn.media.ccc.de/congress/2025/webm-sd/39c3-1454-eng-deu-fra-Making_the_Magic_Leap_past_NVIDIAs_secure_bootchain_and_breaking_some_Tesla_Autopilots_along_the_way_webm-sd.webm
- 🔗 来源页：https://media.ccc.de/v/39c3-making-the-magic-leap-past-nvidia-s-secure-bootchain-and-breaking-some-tesla-autopilots-along-the-way
- ⏱ 时长：57:56（39C3，2025-12-29）
- 👤 讲者：Elise Amber Katze（EliseZeroTwo），22 岁，14 岁因 Switch 的 Fusée Gelée 演示入坑写 C
- 📄 字幕：官方英文 VTT 全文（transcribee，3.3 万字符）+ 5 帧幻灯片 vision 逐字核对

![演讲封面](assets/2026-12-26/nvidia_preview.jpg)

## 📺 视频讲了什么

起因很有道德感：Magic Leap 2025 年初关掉激活服务器，把一代 XR 头显集体变砖，Elise 决定"越狱救设备"，结果一路挖进了 NVIDIA Tegra X2 这颗 SoC 的最深处——从 fastboot 里 C 写的 sparseFS 解包器栈溢出（sparsehax），到靠"重启耗时 15ms 都稳定"的时间侧信道一字节一字节偷数据（0.04 B/s，读全量要 224 天，改用运行时模式匹配找 USB 函数才救回来），到拆电容加 MOSFET 做电压毛刺把 boot ROM 从芯片里"晃"出来，最终发现 **rcmhax：USB 恢复模式接收循环里一个不可修补的漏洞**（`!=` 应为 `<` + 每次固定读 64KB），在最高特权级的 boot ROM 里拿到稳定代码执行。同一颗 SoC 也装在特斯拉 Autopilot 2/2.5 和军用无人机 Skydio X2 里——现场对着 Autopilot 实物演示：短接 QSPI 测试点进恢复模式、降压 11V→7V 绕开看门狗芯片、等 100 秒灌 4GB+ 数据，最后在 Magic Leap 上 payload "meow" 回显 + 打印出厂商级安全启动密钥的 SHA-256 和 boot ROM 保护区内容（版本串 NV Prod Boot T186，正是当年 Switch Fusée Gelée 同段代码的 X2 版）。

## 🔑 关键内容

**① Tegra X2 的部署面（字幕 + 画面帧 130s：议程页逐字转录）**
2017 年发布的 SoC，用在：Magic Leap 1 头显、特斯拉 Autopilot Rev 2/2.5、NVIDIA 自家自动驾驶参考板 Drive PX2、美军在乌克兰实战使用的 Skydio X2 无人机，以及大量工业设备。启动链：BPMP（启动与电源管理处理器）上的 boot ROM → 校验 Micro Boot 1（NVIDIA 加密 blob，OEM 都不许看）→ Cboot（最后的非标 bootloader，跑在主 CPU 上）。攻击从 Cboot 起步。

**② sparsehax：又一个 C 解包器（字幕）**
fastboot 刷大分区时走 sparseFS 分块上传 → USB 可达一个 C 写的解包器。`memcpy` 目标在栈上，数据和长度都攻击者可控 = 教科书栈溢出。没有 ASLR（NVIDIA 开源的 Cboot 源码可证），堆紧跟 Cboot 二进制之后，**最多 64 次尝试即可暴力定位 payload 地址**，实测确定性成立。但拿到执行后没有读出口——USB handler 函数地址未知。

**③ 时间侧信道 exfil（字幕，最硬核的段子）**
重启时序稳定到 ±15ms ⇒ 用"payload 跑多久再重启"编码数据外传。读一个 0xFF 要 25.5 秒，最坏 0.04 B/s；按 nibble 优化到 30 天读完全量——"谁有 30 天干等？" 最终解法：在 payload 里**搜索未修改上游 Cboot 的 mov 魔数指令模式（屏蔽目标寄存器位）**，运行时定位 USB 函数直接调用，从 USB 整块读出 Cboot。现场图：payload 从 USB "meow" 回来。

**④ dtbhax：持久化（字幕）**
Cboot 从 flash 加载二进制有两条路径：堆分配或**固定地址**。内核 DTB（设备树 blob）走固定地址、恰好加载在 Cboot 身后、且**不检查分区大小** ⇒ 把 DTB 分区做得比实际大、写入 payload，Cboot 会用自己的 payload 覆盖自己 = 持久化执行。

**⑤ 拿到 boot ROM：电压毛刺（字幕）**
boot ROM 映射在 BPMP 固定地址，默认只有前 0x1000 字节可读；显示全部的 MMIO 寄存器只在 secure mode 内可写，而 ROM 退出时清 secure 位。前 4K 里藏着一个 UART debug loader（不退出 secure mode 就跳 payload），但只在特定熔丝未烧时才走——仅 NVIDIA 内部设备。ROM 无软件抗毛刺保护，号称 TX2 有硬件保护，"仍值得一试"。用 RP2350 自己写毛刺器（去年 X1 Plus 的现成代码），不通 → 拆掉电源轨电容 → 还不通 → **加第二个 MOSFET 让电压跌得够低** → 进 debug loader，UART 把整个 ROM 发出来。金句："他们不想让你知道：把线硬塞进 SoM 连接器，就是好使。"

**⑥ rcmhax：不可修补的 boot ROM 漏洞（字幕 + 画面帧 1290s：Link TRB 页逐字转录）**
USB 恢复模式接收循环两个 bug 叠加：(a) 每轮**固定向 USB 控制器请求 64KB**，不管剩余量；(b) 循环退出条件用 `!=` 而非 `<`。发一个比 header 声明长度大的单包 ⇒ 条件永真，持续写入直到 32 位指针**回绕**到 SysRAM 头部的 USB 数据结构。更妙的是写到不存在的地址 USB 控制器**不报错**，照常汇报"写成功"。由此获得从 USB 控制器视角的任意 SysRAM 写。
- 从 SysRAM 写跨到 BPMP 本地内存的跳板是 **Link TRB**（画面帧逐字核对）：每个 USB endpoint 的环形缓冲区末尾有 16 字节 TRB 描述符，Link TRB 含"下一个环缓冲区"指针；TX2 boot ROM 每 endpoint 只有一个环、Link TRB 指回自身，**但 ROM 仍会解析它** ⇒ 覆写该指针后，ROM 下一次入队 TRB 会写到你选的地方。限制：写的内容只能是一个 TRB、只能一次、只能 control endpoint（其他 endpoint 读 TRB 失败会报错，control endpoint 忘了）。
- 直接覆盖返回地址不行（栈上指针对不齐 + TRB 里是物理地址，跳过去就异常）；写 MMIO 也不行（memcpy 按字节写，外设要 32 位写）。
- **破局点：patch controller**。TX2 的 BPMP 有个补丁控制器：boot ROM 启动时把熔丝里的 syscall handler stub 和 hook 补丁拷进 **BPMP 本地内存——那是 RWX 的**。syscall dispatcher 只用 R0/R1/R2，按"系统调用号 × 2 相对跳转"分发。用一个**未 stall endpoint 的 status TRB** 当作指令序列：恰好是 3 个 NOP + 一条"零标志置位时清 R1"——且可以确保执行到时零标志正好置位。覆写 dispatcher 中间 16 字节后，分发变成"跳往 syscall×2 + R0"，而 USB 栈那个 patch 执行时 R0 里恰好是一个 SysRAM 虚拟地址 ⇒ **跳转到 USB 控制器可写的内存** = 任意代码执行，仍在 boot ROM 上下文、secure mode 未丢。（讲者强调存在一条更简单但会丢 secure mode 的路，她拒绝了所有人的"够用了"，多磨了两个月拿到这条。）
- 完整利用链（字幕逐条）：发 RCM header（声明长度 < 实际包长）→ 灌数据让指针回绕到 control endpoint 环缓冲区 → 覆写 Link TRB 指向 BPMP 本地内存的 syscall handler → 小心不写死 USB 控制器 → 放 payload → 请求 unstall endpoint 触发 status TRB 写入覆写 handler → 发带 hook 补丁的控制请求，payload 在 boot ROM 里跑起来。
- **不可修补**：这是掩膜 ROM（mask ROM，流片时刻死在硅片里的代码），TX2 已 EOL 停产，市面存量全部带洞；X1 Plus/Switch OLED 的新 ROM 已修同款 bug（侧面证明 NVIDIA 知道这类问题），Orin（Switch 2 用的）确认已修 Micro Boot 1 的另一个洞。讲者未向 NVIDIA 报告："NVIDIA 是世界第一大公司，想让产品安全就付钱给安全研究员，那不是我的工作。"

**⑦ 特斯拉 Autopilot 现场演示（字幕 + 画面帧 2545s：终端截图转录）**
- 进恢复模式：短接 QSPI flash 数据线测试点到地，让 flash 读出数据损坏。
- 板上有一颗"讨厌的芯片"监视 TX2 启动时间，超时直接复位（猜测是车规可靠性 hack）。exploit 要以 USB2 速度写 4GB+ 数据、耗时约 100 秒，必被复位 ⇒ **把供电从 11V 降到 7V**：那颗看门狗比 TX2 先低压死掉。"纯靠祈祷，结果成了。"
- 第一次现场翻车（"是我的 payload 崩了，不是漏洞的问题，skill issue"），转头在 Magic Leap 1 上成功：终端截图（vision 逐字核对）显示 SHA-256 的 secure boot key（**厂商级唯一而非设备级唯一**——意味着一把钥匙开一批锁）+ 0x200 字节受保护 boot ROM dump，含版本串 "NV Prod Boot T186"。
- 工具全开源（Rust 写的 fastboot + 漏洞利用，Codeberg `katze/tx2hax`）；电压毛刺部分未放出。

## 🛠 值得学的点（给想转 AI Infra 的 Java 工程师）

1. **`!=` vs `<` 是整条漏洞链的第一因**：边界判断用"不等于"而不是"小于"，配上"每轮固定读满 64KB"，在 32 位地址空间里就是指针回绕任意写。Java 工程师写循环退出条件、做 buffer 管理（Netty ByteBuf、堆外内存）时这是同款错误；code review 时对 `!=` 退出条件要条件反射。
2. **共享内存边界 = 权限边界**：SysRAM 被 boot ROM 当 MMIO 共享内存用，USB 控制器（一个 DMA 外设）因此拿到了对"最高特权代码所用内存"的写权限——这正是当代 GPU/DPU 世界的日常：IOMMU 缺失或配置不当的 DMA 攻击（Thunderclap 类）与此完全同构。做 AI Infra 的人管 GPU 直通、RDMA 注册内存时，"谁能 DMA 到哪"就是这条边界。
3. **不可修补漏洞的供应链含义**：mask ROM + 芯片停产 = 存量设备永远带洞（Autopilot、军用无人机）。对应在软件世界：基础镜像/固件/bootloader 里的洞没有热修通道，只能整层重建。这就是为什么供应链安全强调可验证构建（reproducible build）与运行时检测，而非指望补丁。

## ⚠️ 局限

- VTT 为 transcribee 自动转写，有错讹（"paw"疑为 PAW/调试器名、"heret"=here、"Fusé-Galais"=Fusée Gelée、"M3gagluk"=m3gagluk 等），已按上下文校正。
- 只抽了 5 帧核对（标题页、议程页、Link TRB 页、patch controller 汇编页、成功演示终端页）；中间大量反汇编页（接收循环、syscall dispatcher 完整代码）仅有字幕口述 + 讲者提示"暂停自己读"，未逐帧核对。
- 特斯拉现场演示段视频画面细节（接线、降压操作）主要靠字幕叙述还原，未抽帧确认。
- 音频本身未听（全程用 VTT 文字稿），现场音效/观众反应仅字幕标注。

## 📚 延伸

- 完整漏洞代码与 writeup（Rust）：https://codeberg.org/katze/tx2hax（GitHub 镜像 https://github.com/EliseZeroTwo/tx2hax）
- 获取 boot ROM 的 writeup：https://github.com/EliseZeroTwo/tx2hax/blob/main/writeups/obtaining-bootrom.md
- rcmhax writeup：https://github.com/EliseZeroTwo/tx2hax/blob/main/writeups/rcmhax.md
- HN 讨论：https://news.ycombinator.com/item?id=46454160
