# Xous：纯 Rust 重写的嵌入式操作系统，以及为它造一颗自己的芯片（Baochip-1X）

- 📹 视频直链（webm-sd，178MB）：https://cdn.media.ccc.de/congress/2025/webm-sd/39c3-1317-eng-deu-pol-Xous_A_Pure-Rust_Rethink_of_the_Embedded_Operating_System_webm-sd.webm
- 🔗 来源页：https://media.ccc.de/v/39c3-xous-a-pure-rust-rethink-of-the-embedded-operating-system
- ⏱ 时长：39:24（39C3，2025-12-28）
- 👤 讲者：Andrew "bunnie" Huang（知名硬件黑客，《The Art of Hardware Architecture》/ Xbox 逆向者）+ Sean "xobs" Cross
- 📄 字幕：官方英文 VTT 全文（transcribee 自动转写，3.9 万字符）+ 5 帧幻灯片 vision 逐字核对

![演讲封面](assets/2026-12-26/xous_preview.jpg)

## 📺 视频讲了什么

嵌入式设备（智能灯泡、门锁、传感器）普遍没有内存保护，一个驱动的野指针就能搞死整个系统——这不是技术做不到，而是 ARM 故意不做：MMU（内存管理单元，负责虚拟地址翻译和页级隔离的硬件）在芯片上只占 2-3% 面积、专利早已过期，但 ARM 坚持只把它放进贵的 Cortex-A 系列（要跑 Linux 就交"Linux 税"），Cortex-M 系列永远没有，只给你功能更弱的专有 MPU 加深锁定。bunnie 的破局思路是"搭便车"：开源 RISC-V 核随便加 MMU，把 5 颗开源 CPU（1 颗带 MMU 的 VexRiscv + 4 颗 PicoRV32）塞进商业芯片流片的边角空余硅面积（逻辑在先进制程上很稀疏，加 4 颗核 <2% 面积、零额外成本、零授权费），做出了 22nm 的 Baochip-1X；操作系统 Xous 则由 xobs 用纯 stable Rust 从零写起——微内核 + 消息传递，把 Rust 的所有权语义直接交给 MMU 硬件强制执行。

## 🔑 关键内容

**① 恶性循环与"Linux 税"（字幕 + 画面：Cortex-A/M 分裂史）**
MMU 1960 年代就有、386 起集成进 CPU，但 IoT 时代 ARM 7TDMI 这类只有几 KB RAM 的核（出货 100 亿颗，塞进 Nokia 手机/GameBoy/iPod）装不下 MMU → 软件生态习惯了无内存安全 → 厂商继续造无 MMU 的芯片。想给 Cortex-M 加 MMU？ARM 不允许，因为那会侵蚀 Cortex-A 的溢价。"他们还要你帮忙挖护城河，然后过桥时照样收费。"

**② Xous：MMU 强制执行 Rust 所有权（字幕 + 画面帧 620s：`sender.send(0x39c3)` 代码页）**
- 每个进程是独立的 4K 页世界，**全部链接在同一虚拟地址**上（因为完全隔离，互不冲突）；连内核也不能不重写页表就偷看进程内存。
- 消息类型直接对应 Rust 语义：`move`（内存页从发送方页表摘除、挂到接收方——发送后你就再也摸不到这块内存）、`lend`（借用，清 W 位硬件拒绝写）、`lend_mut`、`scalar`（5 个整数往返，阻塞）。**move/lend 非阻塞**——页都交出去了，没什么可等的。
- 妙处：MMU 描述符里的 valid/W/R/X 位让**硬件代替编译器强制 Rust 规则**——想把栈页 lend 出去搞出违规？直接触发 page fault 崩给你看，不用 RefCell。
- 副产品：MCU 外设本身就是内存地址，"一个地址单一所有者" ⇒ **驱动天然被单进程独占**，不用额外设计。
- 服务器地址 128 bit（16 个 ASCII 字符，如 `tick timer-server` 恰好 16 位）；可以是**随机 128 bit** = 无法被枚举发现的隐身服务（capability 思想）。
- 抢占式调度不在内核里：一个用户态 tick-timer 进程持有硬件定时器，到点给内核发 `ReturnToParent` 系统调用说"换下一个进程"。sleep()、printf（log server）全部是用消息原语搭出来的普通用户服务——**内核小到"连我这种硬件佬都能放心维护"**。
- Rust 生态：Tier 3 target、**纯 stable Rust**（需要 nightly 特性时推动上游稳定）、自带 Rust 标准库（每 6 周随 Rust 版本重新构建）、无需任何 C 编译器/链接器。

**③ Baochip-1X：搭便车造芯片（字幕 + 画面帧 1800s：彩色时钟域 SoC 框图逐块转录）**
- 先进制程芯片里逻辑只占 ~20% 面积且稀疏，"逻辑像气体，会填进所有空隙"——把 4× PicoRV32 + 1× VexRiscv 塞进商业流片的空余面积 <2% die，不增加流片成本。
- 配置（框图逐字核对）：VexRiscv RV32IMAC **350MHz + Sv32 MMU** + 8 项 TLB、16 路 I-cache/4 路 D-cache、4MiB RRAM（非易失，类 Flash）+ 2MiB SRAM、四核 PicoRV II 700MHz 做 BIO I/O 引擎、密码加速器（AES/SHA256-512/SM3/Blake2/3/ECC/ECDSA）、TRNG、USB HS、camera、glitch sensor、always-on 岛（RTC/WDT/PV 传感器）。
- 开源边界：**会计算数据的部分全开源**（5 颗 RISC-V 核、BIO、密码加速器、多数 IO、全部固件/bootloader）；不开的只是总线、模拟块、PDK。片上原有 Cortex-M7 在 Baochip 版本**熔丝烧断禁用**——不给 ARM 生态留后门。
- RTL 开源的杀手级用途：Verilator 全仿真"上帝模式时间旅行调试"（所有寄存器、分支预测器状态可前进/回退；bunnie 还扩展了 GTKWave 让波形悬停直接对齐汇编行），并能**周期级证明加密代码是常数时间**（两条分支路径逐周期对齐，不靠跑基准猜）。
- IRIS（Infra-Red in situ，38C3 讲过的红外透视术）：芯片焊在板上也能无损红外透视内部晶体管（画面帧 1500s：粉色红外照片）。

**④ BIO：开源版树莓派 PIO（字幕 + 画面帧 1990s：寄存器映射表逐字转录）**
PIO 被树莓派专利垄断，bunnie 的 BIO 用 4 颗 PicoRV32 核（各 4KiB 私有 RAM，跑 RV32E，兼容 GNU 工具链、可在 Rust 里内联汇编）实现软件定义 IO，能模拟任何 <25MHz 翻转率的协议（CAN、LED 灯带、空调红外协议）。最骚的设计：**RV32E 只有 x0-x15 共 16 个寄存器，bunnie 把不存在的 x16-x31 直接映射到硬件**——`mv x21, x1` 就翻转 GPIO。和普通 load/store 的区别：不走 AXI 总线不会被总线忙阻塞，**寄存器写 = 零抖动周期精确 GPIO**。核间通信用 32-bit 宽 FIFO：FIFO 写满发送方阻塞、读空接收方阻塞——3 个核读空 FIFO 挂起、第 4 个核丢一条消息，四核瞬间同步步（lockstep），不用自己数周期。
- 现场 Q&A：页转移 TLB 失效开销？SRAM 在片上，填 TLB 走页表只要几个周期，片上还有 TLB cache，实测可接受。对 CHERI 的态度？bunnie 博士论文就写 capability/tagged pointer，很爱，但等它 tape-out 级成熟；现在要的是"今天就能用"的标准件。

## 🛠 值得学的点（给想转 AI Infra 的 Java 工程师）

1. **move/lend/lend_mut = Rust 所有权搬到进程间**，这套"把语言级安全语义下沉为硬件强制"的思路，正是 AI Infra 里最该抄的架构观：vLLM 的 PagedAttention 用页表管理 KV Cache、RDMA 用注册内存区（MR）做零拷贝，本质都是"单一所有者 + 显式转移/借出"。理解了 Xous 就理解了为什么零拷贝传输必须把所有权语义讲清楚——模糊的所有权在分布式系统里等于野指针。
2. **微内核 + 消息传递 vs 你的微服务**：Xous 把 sleep/printf/调度器全做成用户态消息服务，随机 128-bit 服务名 = capability URL。这和 service mesh 的 SPIFFE/mTLS 身份是同一族思想：不要靠网络可达性做权限（那是防火墙=MPU），要靠不可猜的凭据（那是 capability=128bit name）。Agent 系统的工具授权同理。
3. **BIO 的"寄存器即外设"是异构计算的极致简化**：4 颗小核 + FIFO 同步 = 一个可固件升级的硬件外设。AI Infra 里对应的是 DPU/NPU 的 doorbell+ring buffer 机制（NVMe、RDMA QP 全是这套）——读一遍 BIO 就等于上了一堂 doorbell 编程入门课。

## ⚠️ 局限

- VTT 为 transcribee 自动转写，专有名词有错讹（"cherry"=CHERI、"RISC-5"=RISC-V、"Baochip Reg Z1E-09"疑为框图上小块名的误读、"120 bit"口误/转写错，应为 128 bit），已按上下文校正。
- 幻灯片只抽了 5 帧核对（VexRiscv GitHub 页、send 代码页、IRIS 页、SoC 框图、BIO 寄存器表）；中间大量代码页（create_server/connect API、log server 实现）只有字幕口述，未逐帧核对。
- 芯片演示（Baochip 实机跑 Xous）在字幕里被压缩成"short demo"，视频末段实际演示画面未细看。

## 📚 延伸

- Baochip-1X 官方页 + Dabao 评估板（Crowd Supply 预售）：https://baochip.com/dabao-intro
- bunnie 博客长文（比演讲更细的芯片规格）：https://bunniestudios.com/blog/2026/baochip-1x-a-mostly-open-22nm-soc-for-high-assurance-applications
- Coder's guide（寄存器级文档 PDF）：https://baochip.github.io/baochip-1x/pdf/baochip-1x.pdf
- Xous 书：https://betrusted.io/xous-book/ ｜ 源码：https://github.com/betrusted-io/xous-core
