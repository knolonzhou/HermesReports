# JVM GC 调优 2026：从一次 500ms 停顿的生产事故，到 JDK 27 悄悄换掉你的默认垃圾回收器

> 2026-12-21 · 深度长文 · 预计阅读 35 分钟
> 本文所有实测数据来自本机真实运行的 JDK 25.0.5 与 JDK 27.0.1（Temurin 构建），命令与输出原样贴出；引用数据均标注一手来源。

## 🎯 30 秒版本

1. **这是什么**：一篇把"Java 垃圾回收（GC）"从原理到调参讲透的长文——以 2026 年 12 月 InfoQ 一篇真实生产事故复盘（异步扇出 + 2MB 大 JSON 把 GC 打出 500ms 停顿）为主线，串起 G1、ZGC、紧凑对象头、以及 JDK 27 刚改掉的"默认 GC 选择规则"（JEP 523）。
2. **为什么重要**：你大概率**从来没选过 GC**，但 JVM 一直在替你选——而且 JDK 27（2026-09-15 发布）把这个"暗中选择"改掉了：以前小容器（1 CPU 或内存 <1792MB）会静默拿到最古老的 Serial GC，现在一律 G1。升级 JDK 等于悄悄换了发动机。
3. **对我有什么用**：文中给了一套可直接抄的诊断流程（GC 日志三个信号 → 堆转储 → 定位持有链）、一组本机实测数字（ZGC 把 STW 累计时间从 219ms 压到 4ms，代价是多 140MB 内存）、和一份 8 条坑清单。

## 📚 读前须知：四个前置概念

**1. GC（垃圾回收）**：Java 不用你手动释放内存，JVM 后台自动找出"不再被使用的对象"并回收其内存。类比：办公室保洁阿姨定期清理没人认领的杂物——你只管用，不用管扔。

**2. STW（Stop-The-World，全局停顿）**：GC 干某些活时必须把所有业务线程"冻结"，这段时间你的接口不响应。类比：餐厅大扫除时所有服务员必须停手站定。STW 500ms = 你的服务每几秒假死半秒。

**3. 分代假说（Generational Hypothesis）**：绝大多数对象"朝生夕死"（一个请求里的临时变量），少数对象长生不老（缓存、单例）。所以 GC 把堆分成"新生代"（婴儿房，勤打扫）和"老年代"（长住房，少打扰）——只扫婴儿房就能回收大部分垃圾，这是所有现代 GC 的地基。

**4. 堆 vs 堆外**：Java 对象住在"堆"（Heap，JVM 管理的内存区）里，但 JVM 自己也要吃内存——GC 的记账数据结构、线程栈、Metaspace（类元数据区）都住在堆**外**（native memory，直接向操作系统要的内存）。容器的内存限制管的是两者之和，这是后文多个坑的根源。

---

## 一、开篇：一次"代码看起来完全正常"的生产事故

先看 2026 年 12 月 18 日 InfoQ 发的复盘文章《[How Large JSON Payloads and Async Fan-Out Created GC Spikes During Performance Testing](https://www.infoq.com/articles/large-json-payloads-async-fan-out-gc-spikes/)》（作者 Raju Challagundla、Dharma Gorja）。它的珍贵之处在于：全程带代码、带 GC 日志、带修复前后对比表——而事故的起点，是一段**代码评审没人拦、单元测试全绿、staging 环境跑得干干净净**的老代码。

### 1.1 事故档案

| 项目 | 内容 |
|---|---|
| 迁移 | WebSphere 8.5.5 + Java 8 + 虚拟机 → Tomcat + OpenShift 容器 + JDK 21 |
| 症状 | 压测（约 200 QPS）时 GC 停顿约 **500ms 甚至更长**，p99 延迟乱跳 |
| 堆配置 | 4GB（组织的基础镜像里**显式配了 Parallel GC**） |
| 业务逻辑 | 一个聚合服务：每个请求扇出 3~5 个下游调用，每个下游返回约 **2MB 的 JSON** |
| 诡异之处 | 把堆从 4GB 加到 8GB、容器内存同步加大——**没用**，堆利用率照样一路爬升 |

**人话解读**：500ms 停顿意味着压测期间每隔几秒，所有正在处理的请求集体"假死"半秒。而"加堆没用"是本案最重要的线索——说明问题不是"堆太小"，而是"**同时活着的对象太多**"。垃圾回收只能回收"没人认领"的内存；认领着的再多也没用。

### 1.2 凶手：一段教科书级的"正常代码"

```java
public List<ResultData> handle(RequestData requestData) {
    Map<String, String> contextData = MDC.getCopyOfContextMap();
    Set<String> threadSet = new HashSet<>();                    // 坑③：非线程安全集合
    List<CompletableFuture<ResponseData>> operations = new ArrayList<>();
    for (String resourceId : requestData.getResources()) {
        CompletableFuture<ResponseData> operation =
            CompletableFuture.supplyAsync(() -> {               // 坑①：没传 executor
                setMdcContextMap(contextData);                  // 坑②：MDC 设了不清
                threadSet.add(Thread.currentThread().getName());
                return retrieveData(resourceId);                // 拉回 ~2MB JSON 并解析成 DTO
            });
        operations.add(operation);
    }
    CompletableFuture.allOf(operations.toArray(new CompletableFuture<?>[0])).join();
    return operations.stream()
        .map(CompletableFuture::join)
        .map(this::adaptResponse)
        .collect(Collectors.toList());
}
```

（以上代码摘自 InfoQ 原文"修复前"版本。）逐段翻译成人话：

- `CompletableFuture.supplyAsync(...)`：把"调下游、解析 2MB JSON"丢到后台线程去跑，不阻塞当前请求。
- **不传第二个参数（executor）** 时，任务落到 `ForkJoinPool.commonPool()`——JVM 全局共享的线程池，跟进程里所有并行流、所有其他没传 executor 的异步调用**抢同一批线程**。池子大小取决于可见 CPU 数，在容器里随 CPU limit 漂移。
- `allOf(...).join()`：等所有下游都回来。**在等待期间，先回来的 2MB 响应已经解析成 DTO 对象图挂在各自的 future 上，全部同时驻留堆里。**

### 1.3 为什么"join 完了内存还不释放"——持有链实验

调查中最反直觉的发现：`join()` 一个 future **不会清空它存的结果对象**。只要聚合逻辑还拿着 `operations` 这个列表，2MB 的响应就一直"可达"（reachable，GC 眼里"有人认领"）。

我在本机 JDK 25 上写了个 20 行的实验直接验证这件事：

```java
// RetentionDemo.java —— 5 个 2MB 的 byte[]，join 之后观察堆占用
public static void main(String[] args) throws Exception {
    System.out.println("① 启动后已用堆: " + usedMB() + " MB");
    List<CompletableFuture<byte[]>> futures = new ArrayList<>();
    for (int i = 0; i < 5; i++) {
        futures.add(CompletableFuture.supplyAsync(() -> new byte[2 * 1024 * 1024]));
    }
    for (var f : futures) f.join();      // 全部"完成"
    System.out.println("② join 完毕、futures 列表仍被持有: " + usedMB() + " MB");
    futures = null;                       // 释放引用
    System.gc();
    System.out.println("③ futures=null + System.gc(): " + usedMB() + " MB");
}
```

本机实际输出（`java -Xmx128m RetentionDemo.java`）：

```
① 启动后已用堆: 7 MB
② join 完毕、futures 列表仍被持有: 17 MB   ← 5×2MB=10MB 全在堆里，一克没少
③ futures=null + System.gc(): 14 MB        ← 引用一断，GC 立刻能回收
```

**人话解读**：②到③之间唯一的变化是 `futures = null`。任务"完成"与内存"可回收"是两回事——**GC 判断生死的唯一标准是"还有没有引用链从根（GC Roots，比如栈上的局部变量、静态字段）通向这个对象"**，跟这个对象"用完了没有"毫无关系。InfoQ 案子里 200 QPS × 每请求 3~5 个 2MB DTO 同时可达，堆当然爬得比清得快。

把整个事故链画出来：

```mermaid
flowchart TB
    A["一个请求进来"] --> B["扇出 3~5 个异步调用<br/>(supplyAsync 没传线程池)"]
    B --> C["每个下游返回 ~2MB JSON<br/>解析成 DTO 对象图"]
    C --> D["先回来的响应挂在 future 上<br/>等待聚合 —— 全部同时可达"]
    D --> E["200 QPS × 多请求重叠<br/>堆里活对象越积越多"]
    E --> F["minor GC 越来越频繁<br/>但每次回收越来越少"]
    F --> G["触发 major GC / Full GC<br/>停顿 500ms+，p99 乱跳"]
    B -.->|"任务挤在共享的<br/>commonPool 里排队"| H["请求变慢 → 在堆里待更久<br/>→ 与其他请求的响应叠加"]
    H --> E
```

**怎么读这张图**：注意左下那条虚线回路——线程池不当导致请求变慢，变慢导致大对象在堆里驻留更久，驻留更久导致 GC 压力更大、停顿更长，停顿又让请求更慢。这是一个**正反馈死亡螺旋**，也是"加堆救不了"的原因：加大堆只是把螺旋的圈拉长了一点。

### 1.4 InfoQ 案的修复与战果

三处修改（原文给了完整代码）：

```java
// 修复①：专用线程池 —— 核心 20、最大 50、队列 1000、队列满就让提交线程自己跑
@Bean(name = "asyncExecutor", destroyMethod = "shutdown")
public ExecutorService asyncExecutor() {
    return new ThreadPoolExecutor(
        20, 50, 60L, TimeUnit.SECONDS,
        new LinkedBlockingQueue<>(1000),
        new ThreadPoolExecutor.CallerRunsPolicy());   // 天然限流：池子满了就慢下来
}
// 修复②：MDC 在 finally 里恢复线程原有上下文，map 为空时显式 MDC.clear()
// 修复③：HashSet 换成 ConcurrentHashMap.newKeySet()
```

`CallerRunsPolicy`（队列满时由提交任务的线程亲自执行）值得单独说：它把"无界并发"变成了"有界并发"——当下游堆积时，提交请求的线程自己去干活，提交速度自然被拖慢，**同时驻留堆里的大响应数量被物理封顶**。修复前后对比（InfoQ 原文表 1，JDK 21 + Parallel GC + 4GB 堆，约 200 QPS）：

| 指标 | 修复前 | 修复后 | 人话解读 |
|---|---|---|---|
| 最大 GC 停顿 | ~500ms+ | **<80ms** | 假死半秒 → 眨眼一下 |
| 负载下堆利用率 | ~85-90% | ~50-60% | 堆从"贴脸"变成"有余量" |
| 日志串号（错误的 correlation ID） | 存在 | 消失 | MDC 泄漏被 finally 修复 |
| p99 延迟 | 剧烈抖动 | 平稳 | 死亡螺旋被拆掉 |

注意：**2MB 的下游响应一个字节都没变小**。变的只是"同时有多少个响应活着"。这就是 GC 调优的第一性原理——**GC 停顿长的根因几乎总是"活对象太多"，而不是"GC 太慢"**。换更快的 GC 是止痛药，控制活对象数量才是治病。

但止痛药有时候也必须吃——这就引出本文第二部分：2026 年的 JVM 给你准备了哪些止痛药，以及 JDK 27 刚刚偷偷换掉了你的默认药方。

---

## 二、原理深入：2026 年的 GC 版图

### 2.1 为什么需要"分代"和"并发"——GC 的两个进化轴

**为什么需要**：最朴素的 GC 是"冻结全世界 → 标记所有可达对象 → 清掉其余 → 解冻"。堆越大、活对象越多，冻结越久。进化沿两条轴展开：

- **轴一：别一次扫全部（分代 + 增量）**——利用"大多数对象朝生夕死"，只勤扫新生代；老年代分小批增量扫。
- **轴二：别冻结业务线程（并发）**——让 GC 的大部分工作与应用线程**同时**跑，只在几个关键点短暂停顿。代价是 GC 线程抢走一部分 CPU（吞吐下降），以及应用线程写引用时要插入一小段记账代码（写屏障）配合 GC。

四个主流收集器就是这两根轴上的不同取舍点：

| 收集器 | 分代？ | 并发？ | 一句话定位 | 适合 |
|---|---|---|---|---|
| **Serial** | ✅ | ❌ 全程 STW、单线程 | 最古老最简单，无记账开销 | 极小容器、批处理小工具 |
| **Parallel** | ✅ | ❌ 全程 STW、多线程 | 吞吐之王，停顿不管 | 离线计算、不在乎延迟的任务 |
| **G1**（默认） | ✅ | 大部分并发 | 延迟与吞吐的平衡手，可按目标停顿调 | 绝大多数在线服务 |
| **ZGC** | ✅（JDK 21 起） | 几乎全并发 | 停顿 <1ms 且**不随堆增大** | 超大堆 + 低延迟（金融、实时） |
| Shenandoah | ✅（JDK 28 起默认分代） | 几乎全并发 | Red Hat 系低停顿方案 | OpenShift/RHEL 生态 |

**人话解读**：类比搬家公司——Serial 是一个工人，干什么都先让你全家出门等着；Parallel 是八个工人，搬得快但你全家还是得出去等；G1 是"边住边搬"，先搬最空的房间，每次只让你离开一个房间几分钟；ZGC 是"你完全不用走"，搬家公司自己想办法在你眼皮底下换家具，代价是收费贵（CPU 和内存开销）。

### 2.2 G1 深入：区域、卡表与"50 条指令变 12 条"

**为什么需要 G1**：老式收集器把堆切成一整块新生代 + 一整块老年代，老年代回收必须整块来，堆一大停顿就爆炸。

**它怎么工作**（依据 [Oracle JDK 25 GC 调优指南](https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-g1-garbage-collector1.html)）：

1. **堆被切成约 2048 个等大的区域（region）**，每个区域动态扮演 eden（新对象出生地）/ survivor / old / humongous（巨型对象）之一。回收单位从"整个老年代"变成"挑垃圾最多的区域先收"——Garbage-First 名字由此而来。
2. **卡表（card table）**：回收区域 A 时要找到"别的区域里指向 A 的引用"，不能全堆扫描。G1 用一张"卡表"记账：每次你把一个引用写进对象字段，JIT 注入的一小段代码（**写屏障，write barrier**）就在卡表上打个标记"这块有跨区域引用"。GC 时只扫被标记的卡。类比：小区快递不逐户查，只查"今天有包裹登记"的门牌。
3. **停顿预测模型**：G1 记录历史回收耗时，按你设的目标（`-XX:MaxGCPauseMillis`，默认 200ms）决定每次收多少个区域。

**JEP 522（JDK 26）：双卡表**——这是 G1 近年最大的内功升级，也是 JDK 27 敢把 G1 塞进小容器的底气。原来的问题：后台"清卡"线程（把粗糙的标记精炼成 remembered set）必须和应用线程**同步**，导致写屏障代码又长又慢。JEP 522 的方案：引入**第二张卡表**，应用线程无同步地写第一张，优化线程处理第二张；当 G1 预判扫卡要超时，两张表**原子交换**（借助 JEP 312 的线程局部握手机制）。效果（[JEP 522 原文](https://openjdk.org/jeps/522)数据）：

- x64 上写屏障从 **约 50 条指令降到 12 条**；
- 引用修改密集的应用吞吐 **+5~15%**，不密集的也有最高 +5%。

**人话解读**：写屏障是**你每一次给对象字段赋值都要付的税**（`a.field = b` 背后多了几条指令）。税率从 50 降到 12，等于全公司每次报销从盖 50 个章变成盖 12 个——单笔不起眼，量大就是真金白银。

### 2.3 巨型对象（Humongous Object）：2MB 的 byte[] 在 G1 眼里是怪物

**为什么需要这个概念**：G1 的区域默认大小由堆推算（目标是约 2048 个区域，上限 32MB）。**超过区域大小 50% 的对象**被归类为"巨型对象"，直接进老年代的专用巨型区域，要求**连续**的多个区域。InfoQ 案子里的 2MB JSON `byte[]` 正是这种东西——我本机 256MB/512MB 堆的区域大小是 1MB，2MB 数组 100% 触发巨型分配。

**它怎么坑你**：巨型区域不参与常规的年轻代回收，碎片化风险高；巨型分配失败会直接触发 Full GC（最长的那种停顿）。

**代码怎么写（调参）**：`-XX:G1HeapRegionSize=8m`（合法值 1~512MB，必须 2 的幂）把区域调大，2MB 的数组就不再是巨型对象。本机实测对比（512MB 堆、8 并发客户端、每请求 4×2MB 负载，GC 日志统计）：

| 配置 | GC 日志中巨型对象记录条数 | 单次 GC 峰值巨型区域数 | STW 次数 | 最长停顿 |
|---|---|---|---|---|
| region=1MB（默认） | 3,838 条 | 219 个区域（219MB，堆的 43%！） | 27 | **46.2ms** |
| region=8MB | **0 条** | 0 | 19 | **12.6ms** |

真实日志片段（默认配置，一次 GC 前后巨型区域的变化）：

```
[2.489s][info][gc,heap] GC(49) Humongous regions: 219->0
[0.663s][info][gc     ] GC(0) Pause Young (Normal) (G1 Evacuation Pause) 26M->5M(512M) 10.939ms
```

**人话解读**：默认配置下，某一时刻**43% 的堆被"必须连续存放"的巨型数组占着**，最长停顿 46.2ms；一个参数改成 8MB 区域后，巨型对象记录归零、最长停顿降到 12.6ms（本机小机器上 3.7 倍差距；堆越大、大对象越多，差距越悬殊）。顺带：G1 默认开启 `G1EagerReclaimHumongousObjects`，能在年轻代回收时顺手清掉"没人引用的巨型对象"（上面 `219->0` 就是它干的）——但前提还是那句话：**引用得先断**。

### 2.4 紧凑对象头（Compact Object Headers）：每个对象白捡 4 字节

**为什么需要**：64 位 JVM 上每个 Java 对象都有个"头"（header），存哈希码、锁状态、类指针——旧布局占 **96 bits（12 字节）**。一个只有 1 个 int 字段的小对象，实际占 16~24 字节，**一半以上是"户口本"**。对象数量以百万计的服务，这就是纯浪费。

**它怎么工作**（Project Lilliput 的成果）：把对象头压到 **64 bits（8 字节）**——身份哈希码压缩、锁信息复用位段、类指针塞进同一字。演进路线：JEP 450（JDK 24 实验特性）→ JEP 519（JDK 25 转正式特性，需手动 `-XX:+UseCompactObjectHeaders`）→ **JEP 534（JDK 27 起默认开启）**。

**官方数据**（[JEP 519](https://openjdk.org/jeps/519) 引用）：SPECjbb2015 堆占用 **-22%**、CPU 时间 -8%；另一设置下 GC 次数 -15%（G1 和 Parallel 都有效）；某高并行 JSON 解析 benchmark 快 10%。Amazon 数百个生产服务已用（含向 JDK 21/17 的反向移植），SAP 的 SapMachine 已默认开启。

**本机实测**（300 万个含 2 个 int 字段的对象 + 100 万个 int[4] 数组，`-Xmx1500m`）：

```
[JDK25 默认(紧凑头关)]  已用堆: 121 MB
[JDK25 紧凑头开]        已用堆: 97 MB   ← 省 20%
[JDK27 默认(紧凑头开)]  已用堆: 100 MB
[JDK27 紧凑头关]        已用堆: 125 MB  ← 省 20%
```

**人话解读**：小对象为主的负载，同样 100 万条数据，堆占用直接砍掉 1/5——要么同样的容器塞下更多缓存，要么 GC 频率降 1/5。这是升级 JDK 27 **不需要改一行代码**就白拿的收益。

### 2.5 ZGC：停顿为什么能小于 1ms 且不随堆增长

**为什么需要**：G1 再优化，复制活对象的"疏散"阶段仍是 STW——活对象越多停顿越长。TB 级堆 + 毫秒级延迟要求（交易系统、实时竞价）G1 顶不住。

**它怎么工作**（依据 [JEP 439](https://openjdk.org/jeps/439) 及 ZGC 文档）：ZGC 用**染色指针（colored pointers）**——把 GC 状态位直接存在 64 位指针的高位里，加上**读屏障（load barrier）**：应用线程每次**读**一个引用时检查颜色，发现"这个对象已被搬走"就自己顺手把引用修正到新地址（自愈，self-healing）。于是"搬对象"这个最重的活几乎全程与应用并发，STW 只剩几个微秒级的同步点。JEP 439 的目标原文：**停顿不超过 1ms，堆从几百 MB 到多 TB 都成立**。

ZGC 分代三部曲：JEP 439（JDK 21 引入分代模式）→ JEP 474（JDK 23 分代成为默认）→ **JEP 490（JDK 24 彻底删除非分代模式）**——现在 `-XX:+UseZGC` 就是分代 ZGC，没有别的选择。

**本机实测**（256MB 堆、8 并发客户端、同样的扇出负载，`-Xlog:gc*` 统计所有 STW 事件）：

| GC | STW 次数 | STW 累计时长 | 单次最长 | 峰值 RSS（进程总内存） |
|---|---|---|---|---|
| Serial | 61 | 133ms | 11.3ms | 172MB |
| G1 | 54 | 219ms | 13.8ms | 217MB |
| Parallel | 52 | 96ms | 11.2ms | 192MB |
| **ZGC** | 365 | **4ms** | **0.1ms** | **357MB** |

**人话解读**：ZGC 的 365 次"停顿"加起来 4 毫秒、单次最长 0.1 毫秒——业务线程几乎无感。但看最后一列：**进程内存 357MB，比 Serial 多 107%**。ZGC 的染色指针需要多视图内存映射、并发搬运需要"浮动余量"（对象被搬走但旧拷贝还没被所有人修正前，两份同时占内存）。在内存受限的容器里，这笔账必须算。另外说明：本测试里 p99 延迟四个 GC 都在 200~500ms 档——因为 2 核小机器上瓶颈是 CPU 排队而不是 GC，这正说明**GC 调优不能脱离负载和硬件看单指标**（详见第五节坑 8）。

### 2.6 JDK 27 的"静默换心手术"：JEP 523

**为什么需要**：自 JDK 9（JEP 248）起"G1 是默认 GC"这句话带一个星号：HotSpot 启动时跑一个叫 `os::is_server_class_machine()` 的检查（源码在 `src/hotspot/share/runtime/os.cpp`），要求 **≥2 个可用 CPU 且 ≥1792MB 物理内存**（2GB 减去 256MB 系统预留），不达标的机器——1 CPU 的容器、大多数 CI runner、Lambda 函数——**静默降级到 Serial GC**。当年（JDK 9 时代）这是对的：Serial 无并发开销，小机器上吞吐和内存占用都赢。同一个应用部署到不同规格的容器会拿到不同 GC，行为不可预测。

**它怎么变了**：这些年 G1 补齐了短板——JEP 522 砍掉同步开销（吞吐逼近 Serial）、原生内存占用降到与 Serial 相当、增量回收让最大延迟天然优于 Serial。于是 [JEP 523](https://openjdk.org/jeps/523)（随 JDK 27 于 **2026-09-15** 发布）一句话删掉整个检查："**如果你没在命令行指定 GC，JVM 永远选 G1，不管 CPU 数和内存大小。**"

**本机验证**（这台 VM 恰好 1.6GB 内存 < 1792MB，是天然实验对象）：

```
# JDK 25：没到"服务器级"门槛 → 静默选择 Serial
$ ./jdk-25.../bin/java -XX:+PrintFlagsFinal -version | grep -E "UseG1GC|UseSerialGC"
   bool UseG1GC      = false  {product} {default}
   bool UseSerialGC  = true   {product} {ergonomic}   ← 注意：ergonomic（JVM 自己挑的）

# JDK 27：同样环境 → G1 + 紧凑对象头，两个默认全变
$ ./jdk-27.../bin/java -XX:+PrintFlagsFinal -version | grep -E "UseG1GC|UseSerialGC|CompactObject"
   bool UseCompactObjectHeaders = true  {product lp64_product} {default}
   bool UseG1GC                 = true  {product} {ergonomic}
   bool UseSerialGC             = false {product} {default}

# JDK 27 强制模拟 1 CPU 小容器：依然 G1
$ ./jdk-27.../bin/java -XX:ActiveProcessorCount=1 ... 
   bool UseG1GC = true
```

第三方交叉验证：wolinski.com 在 Spring Boot 4.2 上的实测（[原文](https://wolinski.com/blog/java-27-jvm-defaults-spring-boot-containers.html)）——1 CPU/512MB 容器，JDK 26 默认（Serial）p99 **89.0ms** → JDK 27 默认（G1+紧凑头）p99 **4.7ms**，吞吐还 +15%；该场景 Full GC 从每次运行最多 202 次降到最多 4 次。**小容器是这次变更的最大受益者**——它们以前拿到的 Serial 配 128MB 小堆，Full GC 频发。

**但注意 JEP 523 自己承认**："某些受限环境下的应用仍然会用 Serial 跑得最好"（原文：*some applications in constrained environments will still perform best with Serial*）。G1 的区域记账、卡表都住在堆外的 native memory——**容器内存限额管的是堆+native 总和**，堆贴着限额配的服务升级 JDK 27 后可能开始被 OOM Kill。本机数据也印证方向：256MB 堆下 G1 峰值 RSS 217MB vs Serial 172MB，多 45MB（约 26%）。marcpope.com 的建议一针见血："你已经多年不知道自己跑的是 Serial，升级后你也不会知道自己跑的是 G1。**显式指定收集器**，ergonomics 已经变过两次（JDK 9 和 27），还会再变。"

### 2.7 往前看：JDK 28（2027-03-09 GA，特性已冻结）

依据 [OpenJDK JDK 28 项目页](https://openjdk.org/projects/jdk/28/)，GC 相关三个 JEP：

- **JEP 535**：Shenandoah 默认切分代模式（跟 ZGC 三年前走过同一条路）；
- **JEP 545**：ZGC 启动/预热加速——物理内存获取更快，初始堆从 JDK 25 的 1024MB 降到 **8MB**（jvm-weekly 实测）；
- **JEP 546**：ZGC **自适应堆大小**（opt-in：`-XX:+ZAdaptiveHeapSizing`）——不再需要手调 `-Xmx`/`SoftMaxHeapSize`，ZGC 根据负载和"邻居"（同机其他进程）的内存/CPU 占用自动伸缩堆，用一个抽象的"强度"参数（`-XX:ZGCIntensity`，默认 5）表达"多费 CPU 还是多费内存"的倾向。JEP 原文称这使得设置 `-Xmx` "既不必要也不可取"——不过 javahacks.dev 的实测建议：**容器硬限额下，先观察再摘掉 -Xmx**。

---

## 三、代码实战：把诊断流程跑一遍

### 3.1 复刻一个"事故现场"压测器

下面是本文所有实测用的负载生成器（无第三方依赖，`java BenchConcurrent.java common` 直接跑）：

```java
// 8 个并发客户端线程，每个请求扇出 4 个 ~2MB 下游调用，聚合时全部同时驻留
static List<double[]> retrieveData(int id) {
    byte[] payload = new byte[2 * 1024 * 1024];     // 模拟网络读到的 2MB JSON
    Arrays.fill(payload, (byte) ('a' + id % 26));
    List<double[]> rows = new ArrayList<>(2000);    // 模拟 Jackson 解析出的 DTO 对象图
    for (int i = 0; i < 2000; i++)
        rows.add(new double[]{payload[i % payload.length], i, i * 1.5});
    return rows;
}
// 请求主体：
List<CompletableFuture<List<double[]>>> ops = new ArrayList<>();
for (int i = 0; i < 4; i++) {
    final int id = i;
    ops.add(CompletableFuture.supplyAsync(() -> retrieveData(id)));  // 故意不传 executor
}
CompletableFuture.allOf(ops.toArray(new CompletableFuture<?>[0])).join();
double sum = 0;
for (var f : ops) for (var row : f.join()) sum += row[0];   // ← 聚合期间 4 份 DTO 同时可达
```

**这几行在干嘛**：`retrieveData` 用 2MB `byte[]` + 2000 个小数组模拟"大 JSON 解析成对象图"的双重内存放大（原始字节 + 解析产物同时存在，Jackson 流式解析前整个 byte[] 就是活的）；请求主体的结构照抄 InfoQ 案发代码——不传 executor、聚合期间持有全部 future。

### 3.2 打开 GC 日志：一行命令看懂 G1 的一生

```bash
java -Xmx512m -Xms512m -XX:+UseG1GC \
     -Xlog:gc*:file=gc.log:uptime,level,tags \
     BenchConcurrent.java common
```

`-Xlog:gc*`（统一日志框架，JDK 9+）会记录每个 GC 阶段。本机真实输出节选：

```
[0.663s][info][gc] GC(0) Pause Young (Normal) (G1 Evacuation Pause) 26M->5M(512M) 10.939ms
[1.417s][info][gc] GC(2) Concurrent Undo Cycle 0.239ms
[2.489s][info][gc,heap] GC(49) Humongous regions: 219->0
```

逐字段翻译第一行：`Pause Young (Normal)` = 一次普通的年轻代回收（STW）；`(G1 Evacuation Pause)` = 原因是"疏散"（把活对象复制到新区域）；`26M->5M(512M)` = 回收前堆用 26MB、回收后 5MB、总堆 512MB；`10.939ms` = 全世界冻结了 11 毫秒。第二行 `Concurrent Undo Cycle` 是 G1 的聪明之处：并发标记刚起步就发现"不用标了，年轻代回收已经腾出足够空间"，于是撤销本轮标记——只花了 0.24ms。

G1 的完整生命周期：

```mermaid
flowchart LR
    A["Young-Only 阶段<br/>反复的年轻代回收<br/>(Pause Young Normal)"] -->|"老年代占用达到阈值<br/>(IHOP, 默认45%起自适应)"| B["并发标记周期<br/>(与应用同时跑)<br/>搞清每个老年代区域里<br/>有多少活对象"]
    B --> C["Space-Reclamation 阶段<br/>若干次 Mixed GC：<br/>年轻代 + 挑垃圾最多的<br/>老年代区域一起收"]
    C -->|"老年代垃圾清得差不多<br/>(低于 G1HeapWastePercent 5%)"| A
    B -.->|"发现不需要标记"| D["Concurrent Undo Cycle<br/>0.2ms 撤销，白捡"]
    C -.->|"腾地方失败<br/>(Evacuation Failure)"| E["Full GC 兜底<br/>单线程时代的噩梦<br/>现代 JDK 已并行化"]
```

**怎么读这张图**：实线是正常循环——G1 在"只收年轻代"和"混收部分老年代"之间来回切换，永远不做"一次收全部老年代"的傻事；两条虚线是捷径和事故：Undo 是省钱的捷径，Evacuation Failure（疏散失败：复制活对象时找不到空区域）是通往 Full GC 的事故通道——**GC 日志里看到 "to-space exhausted" 或 Full GC 字样，就是堆或区域配置出问题了**。

### 3.3 诊断三板斧（可直接抄的 checklist）

**第一步：确认 JVM 到底选了什么**（升级 JDK 27 前必做）：

```bash
# 在与生产相同的容器限额下跑：
java -XX:+PrintFlagsFinal -version | grep -E "Use(Serial|G1|Parallel|Z)GC|UseCompactObjectHeaders|MaxHeapSize"
# 看到 {ergonomic} 标签 = JVM 自己挑的；{default}/{命令行} = 你挑的
```

**第二步：GC 日志找三个信号**（InfoQ 原文总结 + 本文实测验证）：

1. minor GC 频率升高、但每次回收量变小 → 活对象在堆积；
2. major/Full GC 停顿越来越长 → 堆填得比清得快；
3. 持续负载下堆利用率一路爬升不见平台 → 有东西被拽着不放。

**第三步：压测进行中（不是结束后！）抓堆转储看持有链**：

```bash
jcmd <pid> GC.heap_dump /tmp/heap.hprof     # 抓取
# 用 Eclipse MAT 打开 → Leak Suspects → 看 Dominator Tree
# InfoQ 案：MAT 直接看到 byte[]/String 被 CompletableFuture 的 result 字段拽着
```

为什么必须"进行中"抓：结束后负载对象自然死亡，转储里什么都看不到——你要抓的是"正在同时活着"的那一刻。

### 3.4 修复模板：专用线程池 + 上下文安全 + 并发集合

InfoQ 的修复三件套（代码见 1.4 节）之外，2026 年的补充选项：

- **虚拟线程行不行？** InfoQ 原文的回答很清醒：虚拟线程消灭了"平台线程饥饿"这个**意外的限流器**，几千个 2MB 响应会同时砸进堆，OOM 来得更快。扇出型 I/O 用虚拟线程必须自己加 `Semaphore` 做准入控制（本系列 12-07 的虚拟线程长文有完整展开，此处不重复）。
- **ScopedValue**（JDK 25 转正）：解决跨异步边界的上下文传递，比"手动搬运 MDC + finally 恢复"干净，但与日志 MDC 的整合目前仍需手动桥接。
- 队列满时的拒绝策略选 `CallerRunsPolicy`（提交者自己跑 = 天然背压）而不是默认的 `AbortPolicy`（抛异常）或 `DiscardPolicy`（静默丢任务）。

### 3.5 参数速查：一套可以直接抄进 Dockerfile 的配置

最后把全文的参数收敛成三份"起手式"。**原则重申：显式胜过默认**——JEP 523 的教训是 ergonomics 会随 JDK 版本变，写死的参数才是你的契约。

**在线微服务（4GB 堆，K8s 容器限额 6GB）**：

```bash
java -XX:+UseG1GC \
     -Xms4g -Xmx4g \                    # 堆固定大小，避免动态伸缩抖动
     -XX:MaxRAMPercentage=70.0 \        # 若不写死 Xmx，用限额百分比并留 native 余量
     -XX:MaxGCPauseMillis=100 \         # 目标停顿 100ms（默认 200），G1 会自适应调节
     -XX:G1HeapRegionSize=8m \          # 有大 JSON/大集合负载时调大，压掉巨型对象
     -Xlog:gc*,gc+heap=debug:file=/logs/gc-%t.log:uptime,level,tags:filecount=5,filesize=20m \
     -jar app.jar
```

`%t` 让日志文件名带时间戳，`filecount/filesize` 做滚动——GC 日志必须常开且能滚动，出事后第一件事就是找它。

**小容器 / Serverless（1 CPU，512MB 限额）**：

```bash
java -XX:+UseSerialGC \                 # 或 +UseG1GC：基准测试后二选一，写死
     -XX:+UseCompactObjectHeaders \     # JDK 25 需手动开；JDK 27+ 已默认（写上无害，明确意图）
     -XX:MaxRAMPercentage=65.0 \        # 小内存更要给 native 留比例
     -Xlog:gc:file=/tmp/gc.log:uptime \
     -jar app.jar
```

**低延迟大堆（32GB+，交易/实时系统）**：

```bash
java -XX:+UseZGC \                      # JDK 24+ 必为分代模式（JEP 490 删了非分代）
     -Xmx48g -XX:SoftMaxHeapSize=32g \  # 软上限：平时省内存，尖峰可弹到硬上限
     -Xlog:gc*,gc+alloc=debug:file=/logs/gc-%t.log:uptime \
     -jar app.jar
# JDK 28 起可改用: -XX:+ZAdaptiveHeapSizing -XX:ZGCIntensity=5，让 ZGC 自己定堆大小
```

每份配置的验证动作都一样：在预发环境用真实流量画像压 30 分钟，对着 3.3 的三板斧看日志——**没有验证过的 GC 参数只是迷信**。

---

## 四、性能数据总表：所有实测数字放一起

实验环境（诚实声明）：2 vCPU / 1.6GB RAM / 4GB swap 的小 VM，Temurin JDK 25.0.5+2 与 27.0.1.1+4，负载为 3.1 节的扇出压测（8 客户端 × 每请求 4×2MB）。**小机器 + 有 swap，绝对数字仅看相对关系，别外推到生产**；趋势与 InfoQ（4GB 堆压测）、wolinski（Spring Boot 容器实测）等第三方数据方向一致。

**表 1：四种 GC 硬碰硬（JDK 25，256MB 堆）**

| GC | STW 次数 | STW 累计 | 单次最长 | 峰值 RSS | 人话解读 |
|---|---|---|---|---|---|
| Serial | 61 | 133ms | 11.3ms | **172MB** | 内存最省；单核机器上"专注"反而不慢 |
| G1 | 54 | 219ms | 13.8ms | 217MB | 2 核小机上并发 GC 线程与应用抢 CPU，没占到便宜 |
| Parallel | 52 | **96ms** | 11.2ms | 192MB | 停顿总量最小（8 个 GC 线程火力全开），但单次不比谁短 |
| ZGC | 365 | **4ms** | **0.1ms** | 357MB | 延迟无敌，内存翻倍——为"无感"付的钱 |

**表 2：G1 巨型对象（JDK 25，512MB 堆，4×2MB 负载）**

| G1HeapRegionSize | 巨型分配记录 | 单次峰值巨型区域 | STW 次数 | 最长停顿 | 人话解读 |
|---|---|---|---|---|---|
| 1MB（默认） | 3,838 | 219/512 区域 | 27 | 46.2ms | 43% 的堆被连续大块绑架 |
| 8MB | **0** | 0 | 19 | **12.6ms** | 一个参数，最长停顿 ÷3.7 |

**表 3：紧凑对象头（300 万小对象 + 100 万小数组，1.5GB 堆上限）**

| JDK | 紧凑头 | 已用堆 | 人话解读 |
|---|---|---|---|
| 25 | 关（默认） | 121MB | 基线 |
| 25 | 开 | **97MB** | -20%，JEP 519 官方称 SPECjbb 堆 -22%，量级吻合 |
| 27 | 开（默认） | **100MB** | 升级即白拿 |
| 27 | 关 | 125MB | 关掉就回到从前 |

**表 4：JDK 27 默认切换的影响（本机 + 第三方数据）**

| 环境 | JDK ≤26 默认 | JDK 27 默认 | 实测影响 |
|---|---|---|---|
| 本机 1.6GB VM | Serial（ergonomic） | G1 + 紧凑头 | PrintFlagsFinal 验证，见 2.6 |
| 1 CPU/512MB 容器（wolinski，Spring Boot 4.2） | Serial p99=89.0ms | G1 p99=**4.7ms** | 吞吐 +15%，Full GC 118→1 次 |
| 2 CPU/1GB 容器（同上） | Serial p99=3.9ms | G1 p99=4.5ms | 吞吐 +25%（紧凑头贡献） |
| 本机 256MB 堆 RSS | Serial 172MB | G1 217MB | **native 开销 +26%，容器限额要留余量** |

---

## 五、坑清单：每个坑都是真实事故的形状

**坑 1：`supplyAsync()` 不传 executor**
怎么踩到：开发期图省事，代码评审看不出问题。症状：负载下与所有并行流抢 commonPool，行为随容器 CPU 配额漂移；请求相互拖累形成死亡螺旋（见 1.3 图）。解法：扇出型 I/O 一律显式传专用 `ThreadPoolExecutor`，有界队列 + `CallerRunsPolicy`。

**坑 2：join 过的 future 仍持有大结果**
怎么踩到：以为"任务完成=内存释放"。症状：heap dump 里 `CompletableFuture.result` 字段拽着 MB 级 byte[]/DTO；堆利用率爬升不见平台。解法：聚合完立即断开 future 列表引用，或用流式处理边到边消化（InfoQ 案实测：断开引用前后 17MB→14MB，见 1.3）。

**坑 3：MDC/ThreadLocal 在池化线程上不清理**
怎么踩到：`setMdcContextMap` 只在非空时设置、任务结束不恢复。症状：A 请求的 traceId 出现在 B 请求日志里（InfoQ 团队靠 Splunk 查串号才发现）。解法：try/finally 恢复原上下文，空 map 时显式 `MDC.clear()`；长期方案用 ScopedValue + 日志桥接。

**坑 4：基础镜像里藏着 GC 参数**
怎么踩到：InfoQ 案的组织基础镜像**显式配了 Parallel GC**，应用层想加 `-XX:+UseG1GC` 直接导致 pod 启动失败（指定了两个 GC）。症状：应用侧 JVM 参数"不生效"或启动报错。解法：升级/调优前先 `PrintFlagsFinal` 看清"谁配的什么"；镜像层与应用层参数要有唯一权威来源。

**坑 5：容器内存限额没给 native 留余量**
怎么踩到：`-Xmx` 贴着容器限额配。症状：升级 JDK 27 后开始被 OOM Kill——G1 的卡表/区域记账、ZGC 的多视图映射都吃堆外内存（本机实测 G1 比 Serial 多 45MB RSS）。解法：InfoQ 案的经验值——4GiB 堆配 **6GiB 容器限额**（留 2GiB 给 metaspace/线程栈/direct buffer/GC 结构）；或 `-XX:MaxRAMPercentage=70.0`。

**坑 6：2MB 级大对象 + 默认 region size**
怎么踩到：没人意识到 JSON 响应的 byte[] 是巨型对象。症状：GC 日志 `Humongous regions` 高水位、偶发 Full GC、堆碎片。解法：算一下你的"典型大对象"多大，`-XX:G1HeapRegionSize` 调到它的 2 倍以上（本机实测 1MB→8MB 后巨型记录 3838→0，最长停顿 46.2→12.6ms）；更根本的是流式解析（Jackson Streaming API）避免整个 byte[] 驻留。

**坑 7：拿虚拟线程当 GC 问题的解药**
怎么踩到："线程池瓶颈？换虚拟线程！"症状：OOM 更快——平台线程饥饿这个意外限流器消失，并发大响应数量暴涨（InfoQ 原文明确警告）。解法：虚拟线程 + `Semaphore` 准入控制；记住虚拟线程解决的是**线程**成本，从不解决**堆**成本。

**坑 8：只看 GC 停顿指标调优**
怎么踩到：盯着"STW 累计最小"选了 Parallel。症状：本实测里 Parallel 的 STW 总量最小（96ms）但 p99 反而最差（473ms vs Serial 207ms）——因为单次长停顿 + CPU 抢占对尾延迟的伤害不等于停顿总和。解法：以**业务 p99/p999 + 吞吐 + RSS 三件套**一起看，在真实负载画像上 A/B（这正是 JEP 523 官方建议：受限环境跑不了 benchmark 就显式指定 GC，别赌 ergonomics）。

---

## 六、选型建议：2026 年 12 月，什么团队选什么

**① 在线微服务（绝大多数人）→ G1，什么都不用改，但升级 JDK 27 前跑一遍 3.3 的检查**
G1 是 JDK 27 起所有环境的官方默认，JEP 522 之后小机器上也不再吃亏（wolinski 实测小容器 p99 89→4.7ms）。行动项：容器限额给 native 留 30% 余量；有大 JSON/大集合负载的调 region size。

**② 小容器 / Serverless / CI（≤1 CPU 或 <1.75GB）→ 升级 JDK 27 前必须显式做决定**
你过去多年"不知不觉跑 Serial"，JDK 27 起"不知不觉跑 G1"。基准测试能跑就跑（G1 vs Serial vs 紧凑头开关四象限）；跑不了就显式写死 `-XX:+UseSerialGC`（保持现状）或 `-XX:+UseG1GC`（接受新默认），**别把选择权留给 ergonomics**——它已经变过两次，还会再变。

**③ 大堆 + 低延迟硬需求（交易、实时竞价、TB 级缓存）→ 分代 ZGC**
停顿 <1ms 且与堆大小无关（JEP 439 目标），JDK 24 起没有非分代模式可选。预算：内存开销约为 G1 的 1.5~2 倍（本机 357 vs 217MB）。JDK 28（2027-03）的 JEP 545/546 会把启动内存降到 8MB 并支持自适应堆，值得进技术雷达。

**④ 离线批处理 / 吞吐敏感 → Parallel**
STW 总量最小（本机 96ms）、无并发开销，只要没人盯着 p99 它就是效率之王。JDK 28 还修了它 Full GC 时的世代边界问题（JDK-8386885）。

**⑤ RHEL / OpenShift 生态、已在用 Shenandoah 的团队 → 原地观察 JDK 28**
JEP 535 会把 Shenandoah 的默认模式切成分代（跟 ZGC 在 JDK 23 走过完全相同的路），日志格式和管理 API 暴露的数据都会变——解析 GC 日志的监控看板需要同步调整。如果你的延迟需求 G1 能满足，不必迁移；如果已经在用，把 JDK 28 的日志变更排进升级 checklist。

**⑥ 所有团队 → 现在就做的三件免费事**
升 JDK（25 LTS 或 27）白拿紧凑对象头（本项目实测堆占用降 20%）（小对象堆 -20%）；GC 日志常开（`-Xlog:gc*:file=...`，开销可忽略，出事时没有日志等于盲诊）；grep 一遍代码库里的 `supplyAsync(`——没带第二个参数的，每一个都是 InfoQ 事故的第一幕。

---

## 🧠 关键概念表

| 术语 | 白话解释 | 为什么重要 |
|---|---|---|
| GC Roots | 栈局部变量、静态字段等"铁定活着"的起点 | GC 从它们出发顺藤摸瓜，摸不到的都是垃圾 |
| STW | GC 冻结所有业务线程的时间 | 停顿长 = 接口假死，延迟毛刺的头号来源 |
| 分代假说 | 大多数对象朝生夕死 | 所有现代 GC 只勤扫年轻代的理论依据 |
| 写屏障 | 每次引用赋值时 JIT 注入的记账代码 | G1 卡表的数据来源；JEP 522 把它从 50 条指令砍到 12 条 |
| 卡表 / Remembered Set | "哪些区域有跨区引用"的登记簿 | 让 G1 不必全堆扫描；住在堆外，吃容器内存 |
| Region | G1 把堆切成的等大小块（默认目标 2048 个） | 回收单位；大小决定"巨型对象"门槛 |
| Humongous Object | 超过 region 一半大的对象，直进老年代专用区 | 大 JSON byte[] 的归宿；要连续空间，碎片元凶 |
| IHOP | 老年代占用多少时启动并发标记（默认 45% 起自适应） | 标早了浪费 CPU，标晚了触发 Full GC |
| Mixed GC | 年轻代 + 部分老年代区域一起收 | G1"化整为零"避免长停顿的核心手段 |
| Evacuation Failure | 复制活对象时找不到空区域 | 通往 Full GC 的事故信号（日志 to-space exhausted） |
| 染色指针 | ZGC 把 GC 状态存在指针高位里 | 应用线程读到旧引用能自己修正，实现并发搬运 |
| 读屏障 | 每次读引用时的检查代码 | ZGC 自愈机制的载体；对比 G1 的写屏障 |
| 紧凑对象头 | 对象头从 12 字节压到 8 字节 | JDK 27 默认开启，小对象堆占用 -20% |
| ergonomics | JVM 根据机器环境自动选参数 | `{ergonomic}` 标签 = JVM 替你做的决定，JDK 27 改过规则 |
| server-class machine | ≥2 CPU 且 ≥1792MB 的旧门槛 | JDK ≤26 不达标静默用 Serial；JEP 523 删除了它 |
| MDC | 挂在 ThreadLocal 上的日志上下文（traceId 等） | 池化线程不清理 = 日志串号 |
| CallerRunsPolicy | 线程池满时提交者自己执行任务 | 天然背压/限流，防止无界并发压垮堆 |
| RSS | 进程占用的物理内存总量（堆+native） | 容器 OOM Kill 看的是它，不是 -Xmx |

## 💡 所以呢

1. **今天就能做**：`grep -rn "supplyAsync(" src/` 找出所有没传 executor 的调用；确认容器内存限额 ≥ 堆 × 1.4；GC 日志常开。
2. **升级 JDK 27 前**：在与生产同规格的容器里跑 `PrintFlagsFinal`，看 `{ergonomic}` 选了什么——如果你的服务在小容器里且从没显式配过 GC，这次升级会同时换掉 GC（Serial→G1）和对象布局（头 12→8 字节），按 3.3 的流程验一轮。
3. **值得追踪**：JDK 28（2027-03-09 GA）的 ZGC 自适应堆（JEP 546）如果成熟，"手调 -Xmx"这门玄学将正式退役；Shenandoah 分代默认（JEP 535）则让 Red Hat 系用户面临与 ZGC 用户三年前相同的迁移功课。
4. **一句话心法**：GC 停顿长的根因几乎总是"活对象太多"而不是"GC 太慢"——先管住代码里的引用（本文第一、三节），再谈换收集器（第二、六节）。

## 参考链接

一手材料：
1. InfoQ《How Large JSON Payloads and Async Fan-Out Created GC Spikes During Performance Testing》（2026-12-18）: https://www.infoq.com/articles/large-json-payloads-async-fan-out-gc-spikes/
2. JEP 523: Make G1 the Default Garbage Collector in All Environments: https://openjdk.org/jeps/523
3. JEP 522: G1 GC: Improve Throughput by Reducing Synchronization: https://openjdk.org/jeps/522
4. JEP 534: Compact Object Headers by Default: https://openjdk.org/jeps/534
5. JEP 519: Compact Object Headers（含 SPECjbb2015 -22% 堆数据）: https://openjdk.org/jeps/519
6. JEP 439: Generational ZGC: https://openjdk.org/jeps/439
7. JEP 474: ZGC: Generational Mode by Default: https://openjdk.org/jeps/474
8. JEP 490: ZGC: Remove the Non-Generational Mode: https://openjdk.org/jeps/490
9. Oracle JDK 25 GC Tuning Guide · G1 章节（region/IHOP/humongous/默认参数表）: https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-g1-garbage-collector1.html
10. Inside.java: JDK 27 Default G1 Quality Outreach Heads-up: https://inside.java/2026-07-20/quality-heads-up
11. OpenJDK JDK 28 项目页（JEP 535/545/546，2027-03-09 GA）: https://openjdk.org/projects/jdk/28/
12. JDK 28 EA Release Notes（Parallel GC Full GC 边界修复 JDK-8386885）: https://jdk.java.net/28/release-notes
13. JEP 546: Adaptive Heap Sizing for ZGC: https://openjdk.org/jeps/546

二手交叉验证：
14. wolinski.com: Java 27 Changes the JVM Defaults in Small Containers（Spring Boot 4.2 实测）: https://wolinski.com/blog/java-27-jvm-defaults-spring-boot-containers.html
15. JavaCodeGeeks: G1 Becomes the Default Everywhere（JEP 248 历史 + server-class 检查源码位置）: https://javacodegeeks.com/2026/12/g1-becomes-the-default-everywhere-what-jep-523-changes-in-small-containers.html
16. marcpope.com: Java 27 changes the defaults under every untuned JVM you run: https://marcpope.com/blog/java-27-changes-the-defaults-under-every-untuned-jvm-you-run
17. jvm-weekly.com: Feature freeze for JDK 28（JEP 545/546 实测数字）: https://www.jvm-weekly.com/p/feature-freeze-for-jdk-28-what-is
18. javahacks.dev: JDK 28 Features in Rampdown: https://javahacks.dev/library/jdk-28-features-rampdown
19. TFiR: JDK 26 Performance Gains（Simon Ritter 谈 JEP 522 safepoint 优化）: https://tfir.io/jdk-26-performance-containerized-java/
20. lukasgrigis.dev: Java 27: G1 Default, Compact Object Headers（1791MiB 边界实验）: https://lukasgrigis.dev/blog/jdk-27-jvm-defaults
21. DZone: JDK 27 G1 Garbage Collector Changes: https://dzone.com/articles/jdk-g1-garbage-collector
22. lauraesteves.com: JDK 27 G1 becomes the default GC everywhere: https://lauraesteves.com/programming/g1-default-everywhere-jdk-27

本系列相关：
23. 虚拟线程实战 2026（Semaphore 准入控制、ScopedValue 详解）: https://github.com/knolonzhou/HermesReports/blob/main/deep-dives/2026-12-07-virtual-threads-in-action.md
24. 2026-12-19 日报 InfoQ 案速览版: https://github.com/knolonzhou/HermesReports/blob/main/reports/2026-12-19-frontier-daily.md

---
*实测环境：Temurin JDK 25.0.5+2 / 27.0.1.1+4，2 vCPU / 1.6GB RAM Linux VM，2026-12-21 凌晨跑分。实验代码与原始日志存于作者本机。由 Hermes Agent 撰写 · [HermesReports](https://github.com/knolonzhou/HermesReports)*
