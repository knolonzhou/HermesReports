# Java Memory Management in Containers：JVM 在容器里到底吃多少内存（FOSDEM 2026）

- 📹 视频直链：https://video.fosdem.org/2026/ua2118/QQFMBG-java-container-memory-management.av1.webm
- 📄 来源页面：https://archive.fosdem.org/2026/schedule/event/QQFMBG-java-container-memory-management/ ｜ [官方 slides PDF（22页，含演讲者备注）](https://fosdem.org/2026/events/attachments/QQFMBG-java-container-memory-management/slides/266659/fosdem26_8xcn0lw.pdf)
- ⏱ 时长：20 分 07 秒（1207 秒）｜讲者：Jonathan Dowland（OpenJDK + 容器方向十年，原 Red Hat 现 IBM，Containers devroom，UA2.118 Henriot）

## 📺 视频讲了什么

一场"不需要深厚 Java 背景"的科普向演讲：JVM 放进容器（Kubernetes 或普通 Docker）后，内存到底怎么算、怎么调。讲者先澄清"哪个 Java"（OpenJDK 只是源码，Oracle/Red Hat/Temurin 各家发行版特性不同），再画出 JVM 内存全景（堆之外还有 Metaspace、线程栈、native 堆，容器里还有 K8s 探针、`kubectl exec` 等额外消耗者），解释为什么 JVM 默认只敢用容器内存限制的 **25%** 做堆（Red Hat 发行版把默认提到 80%），然后过了一遍垃圾回收器选型和近几年"白拿"的内存改进：Elastic Metaspace（JDK16）、AOT class loading（JDK24）、**Compact Object Headers（JDK24，省 10-20% live heap）**。收尾推荐容器内 profiling 工具 Cryostat。

## 🔑 关键内容

1. **JVM 是"容器感知"的**（画面代码框 `-XX:+UseContainerSupport`）：JDK8 起就默认开启，能读 cgroup v1/v2 的内存限制。但"感知"≠"全知"：JVM 不知道容器里还会跑 livenessProbe/readinessProbe/startupProbe、`kubectl exec` 进来的 shell、`Process exec()` 起的子进程——这些都算进同一个 cgroup 限额，超了就被 OOMKill。所以默认堆只给 25%（留 headroom），Red Hat 镜像里是 `-XX:MaxRAMPercentage=80.0`。
2. **LTS 时间线墓碑图**（画面）：JDK8 2014–2030、JDK11 2018–**2026（今年停）**、JDK21 2023–2031、JDK25 2025–2033。还在 JDK8/11 的应用拿不到后面所有内存改进。
3. **GC 选型三栏表**（画面原文）：吞吐优先 `UseSerialGC`（<2 CPU 或 <2G 堆时反而合适）/`UseParallelGC`；均衡 `UseG1GC`（JDK9 起默认）；延迟优先 `UseShenandoahGC`（JDK12+，**Red Hat 发行版有、Oracle 构建时被禁用**）/`UseZGC`（JDK17+）。还有摆烂型 `UseEpsilonGC`（JDK11）：只分配不回收，OOM 就死——适合 FaaS 场景让调度器拉起新实例。⚠️ 这个"vendor 决定你能用什么 GC"是本场最有信息量的冷知识。
4. **三个"白拿"的内存改进**（画面代码框）：① Elastic Metaspace（JDK16）：Metaspace 改用类似 Linux 内核的分配管理方案，病态场景下大幅改善；② AOT class loading（JDK24）：三步走 `AOTMode=record`→`AOTMode=create`→`AOTCache=...`，把类加载/初始化提前编译进缓存，显著缩短启动时间（问答确认：缓存可以在容器外生成、打进镜像）；③ Compact Object Headers（JDK24，`-XX:+UseCompactObjectHeaders`）：Java 负载充满小对象，压缩对象头可**省 10-20% live heap**，目前需手动开启，讲者预计未来会成默认。
5. **容器内 profiling**：JFR（Java Flight Recorder，运行时指标录制）+ JMC（图形化分析，画面截图显示某应用最大保留 916 MiB）在容器里不好用；推荐 **Cryostat**（Red Hat 系工具）——把 JFR 采集容器化，贴在 K8s 部署旁边，带权限管理和 dashboard（画面截图：CPU/堆/线程三张 30s 采样曲线）。
6. **Take-aways**（画面逐条）：跟进新版 OpenJDK；JVM 自动调优在变好但只能到这一步；应用级 profiling 依然重要。

## 🛠 值得学的点（写给转 AI Infra 的 Java 工程师）

1. **给 K8s 里的 JVM 设内存就三条**：用新 LTS（21/25）、`-XX:MaxRAMPercentage` 显式设定（别信各家默认值）、给探针和 exec 留 headroom。AI Infra 里 Java 组件（Kafka、ES、Flink、各种 operator）全适用。
2. **Compact Object Headers 是当下性价比最高的一个开关**：一行参数省 10-20% 堆内存 = 同规格机器多塞 1/8 到 1/5 的实例，对推理网关这类堆敏感的 Java 服务直接省钱。升级 JDK24+ 后先压测再全量。
3. **Cryostat 的模式值得 AI Infra 借鉴**：JVM 世界早就把"运行时可观测性采集"做成了 sidecar 化的独立产品；你给 vLLM/推理服务做监控时，"采集、存储、权限、看板"分离的架构可以直接照抄。

## ⚠️ 局限

- 本场**没有任何 live demo**（讲者自己调侃"这里本该有个 live demo，可惜只有截图"），所有工具画面均为静态截图。
- 音频靠官方 VTT 字幕转写（错别字较多，如 Shenandoah 转成 "Shen and Doer"），已对照 slides PDF 逐页校正；JMC/Cryostat 截图里的小字数字部分模糊，vision 结果中已标注"部分小字因分辨率模糊"。
- 讲者提到 Epsilon GC 的适用场景时说"明天 19 点有专场 talk"，本场未展开。

## 🖼 关键截帧（ffmpeg 从 HTTPS 直链远程抽取，1920x1080，逐帧 vision 核对与内容匹配）

![容器里的"更多内存消耗者"](assets/2026-12-14/javamem_540.jpg)
*"More Memory" 页：Heap/Metaspace/stacks/native 之外，探针、kubectl exec、Process exec() 都算进 cgroup 限额*

![堆大小调优](assets/2026-12-14/javamem_575.jpg)
*默认 25% vs Red Hat 80%：`-XX:MaxRAMPercentage=80.0`*

![GC 三栏选型表](assets/2026-12-14/javamem_655.jpg)
*吞吐/均衡/延迟三类 GC 与对应 `-XX:+Use*GC` 参数*

![AOT 三步走](assets/2026-12-14/javamem_870.jpg)
*AOT class loading（JDK24）：record → create → use*

![Compact Object Headers](assets/2026-12-14/javamem_935.jpg)
*`-XX:+UseCompactObjectHeaders`：省 10-20% live heap*

![Cryostat 看板](assets/2026-12-14/javamem_1030.jpg)
*Cryostat Web UI：K8s 内 JVM 的 CPU/堆/线程监控*
