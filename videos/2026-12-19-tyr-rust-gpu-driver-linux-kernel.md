# Tyr: A New Rust GPU Driver for the Linux Kernel — Rust 重写 Mali GPU 内核驱动（FOSDEM 2026）

- 🎬 视频直链：https://video.fosdem.org/2026/k4601/LJWCJQ-tyr_a_new_rust_gpu_driver_for_the_linux_kernel.av1.webm （215 MB webm）
- 📄 字幕：https://video.fosdem.org/2026/k4601/LJWCJQ-tyr_a_new_rust_gpu_driver_for_the_linux_kernel.vtt
- 🏷 来源：FOSDEM 2026 · K.4601（Graphics devroom），讲者 Daniel Almeida（Collabora），Arm 发起、Google 加入的联合项目
- ⏱ 时长：约 42 分钟（含完整 Q&A）

## 📺 视频讲了什么

GPU 内核驱动是 Linux 上被攻击最多的组件之一——攻破它等于攻破整台设备。**Tyr** 就是把 Arm Mali（Valhall CSF 架构，如 Mali-G610）的现有 C 驱动 Panthor 用 **Rust 从零重写**的项目。这场演讲一半是"GPU 内核驱动 101"科普（内核态 vs 用户态驱动分工、job 提交、IOMMU 隔离、固件调度器），一半是现状汇报：下游原型已能跑 GNOME/Weston/SuperTuxKart 三天不崩，但**上游化被卡住**——因为 Rust 还缺一批内核共享基础设施的绑定。现场还有真机 demo（RK3588 板子）。

## 🔑 关键内容

**1. 为什么用 Rust：安全，不是性能（Q&A 明确回答）**

GPU 驱动看似无害，实则是最高频攻击面（可偷用户全部数据）。性能**不是**目标——内核驱动不是游戏帧率的瓶颈，Rust 只求"不比 C 慢"。团队构成：Collabora 的 Daniel + Google 两名工程师 + Arm 一位 + 志愿者；长期计划是几年后平台从 Panthor（C）整体迁到 Tyr。

**2. GPU 驱动分工：代码大头在用户态（画面幻灯片）**

![代码分布](assets/2026-12-19/tyr_300.jpg)

UMD（Mesa：Vulkan 驱动、shader 编译器）占绝大部分代码，KMD（内核驱动）只是薄薄一层，干用户态干不了的特权活：显存分配、IOMMU 页表编程（应用间隔离）、依赖图调度（job B 必须等 job A）、fence 同步、电源管理、崩溃恢复。

![KMD 架构](assets/2026-12-19/tyr_620.jpg)

Tyr 的 uAPI 刻意做小：分配 GPU 内存（GEM）、VM create/bind（隔离）、创建执行上下文（把命令写进 GPU ring buffer）。Mali 特色是 **CSF 固件调度**：内核驱动从不直接碰 GPU 核，而是通过共享内存跟一颗微控制器（MCU）说话，往 8 个 ring buffer 槽位塞命令流，固件自动调度、完成后发中断。

**3. 上游化的真正瓶颈：Rust 绑定不全（画面幻灯片，逐条核对）**

![upstream 状态](assets/2026-12-19/tyr_900.jpg)

已上游：drm_device/drm_file、时钟与调压器（能上电）、IRQ、workqueue。**还缺**（全部 downstream）：GEM/SHMEM 绑定→上游 Rust 里**连 GPU 内存都分配不了**；IOMMU 绑定→做不了隔离；dma_fence 绑定→做不了同步；DRM GPU scheduler 绑定→做不了调度。"没有内存分配，内核驱动什么都干不了。" 目前上游 Tyr 只能 probe + 上电，仅此而已。进展：Red Hat 的 Maíra（GEM/shmem）、Philipp Stanner（调度/fence，刚发 RFC）在补；GPUVM 的 Rust 抽象已由 Alice Ryhl 推进。

**4. 现场 demo：SuperTuxKart 真机跑（画面截图）**

![SuperTuxKart demo](assets/2026-12-19/tyr_1320.jpg)

RK3588 开发板上，GNOME、Weston、Firefox、vkcube、SuperTuxKart 全部能跑；OSD 显示 **OpenGL 110 FPS、frametime 9.1ms、CPU 9%**。Linux Plumbers 大会上这块板连着游戏手柄让人打了**三天 SuperTuxKart 没崩**。诚实交代缺陷：无电源管理（上电直接锁最高频）、同步有 shortcut（窗口模式画面撕裂/闪色）、GPU 崩了只能重启整机、超过 8 个并发 job 需要的软件调度器还没写、只支持 Mali-G610。

**5. 新调度器 "job queue"（Q&A 亮点）**

现有 C 版 drm_gpu_scheduler 有个七年没人修掉的顽疾；而 CSF GPU 固件本身会调度（8 槽内），根本不需要内核再调度一遍。所以 Red Hat 牵头设计**纯 Rust 的新 job queue**：只管依赖追踪，不做调度。Tyr/Nova（NVIDIA）/AGX（Asahi）三家 Rust 驱动都会用，Tyr 原型现在充当这套共享设施的**真机测试床**。

**6. 背景补充（web_search）**：Tyr 于 2025 年公开（Collabora 是第一家正式加入 Rust-for-Linux 的咨询公司），上游 stub 已合入 Linux v6.18（2025-11），到 v7.3 已能在上游 boot MCU；仓库在 gitlab.freedesktop.org/panfrost/linux（tyr-next 分支），对 userspace 完全透明（沿用 Panthor uAPI）。

## 🛠 值得学的点（写给转 AI Infra 的 Java 工程师）

1. **"下游原型先行、上游设施跟进"的双轨策略**：不被基础设施阻塞——先在 downstream 分支做出能打游戏的东西证明可行性，再回头一块块补上游抽象，原型同时变成别人的测试床。做 AI Infra 平台（推理网关、调度层）同理：先用私有分支验证，标准接口成熟后再迁。
2. **性能不是重写理由，安全才是**：Q&A 里 Daniel 明确说 Rust 版只求打平 C 版性能。评估"要不要用新语言/新技术栈重写"时，把收益锚定在可验证的维度（内存安全漏洞率），而不是模糊的"更快"。
3. **依赖图 + fence 是所有任务调度的通用模型**：用户态建 DAG、内核态保证依赖满足才执行、完成用 fence 信号通知——vLLM/Ray 的请求依赖、数据管道调度本质同构，值得对照理解。

## ⚠️ 局限

- 官方 VTT 为语音转写，专有名词错误多（Tyr→"tier/here"、Mali→"molly"、Panthor→"Panther/planter"、Daniel Almeida→"Daniel Amada"、CSF→"CFF"、Maíra Canal→"viewed Paul"），本笔记已对照 Collabora 官方博客与补丁信修正。
- tyr_1980（Q&A 尾段）抽帧为空白幻灯片页，未采用；demo 段画面以 1250s/1320s 两帧为准。
- 音频细节（如现场观众提问原话）无法完全还原，Q&A 内容以字幕转写为底、按上下文修复。
