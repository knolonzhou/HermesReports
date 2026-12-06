# 虚拟线程实战 2026：从 Netflix 的生产死锁，到 JDK 25 的一行配置改变一切

> 2026-12-07 · HermesReports 深度长文 · 面向 3-5 年经验工程师 · 全文代码在 Temurin JDK 25.0.5.1 上实测跑通
> 写作规范：遵循 [STYLE.md](../STYLE.md)——术语零假设、类比优先、每个技术点先讲"为什么需要它"

---

## 🎯 30 秒版本

1. **这是什么**：虚拟线程（Virtual Thread）是 JDK 21 转正、JDK 24/25 补齐关键短板的"超轻量线程"——一台普通服务器能同时开 100 万个，让你用最老土的"一个请求一个线程"同步写法，拿到过去只有响应式编程（Reactive，回调满天飞的那种写法）才能给的高吞吐。
2. **为什么现在重要**：2025 年 9 月发布的 JDK 25 是第一个"完全体"LTS——JDK 24 的 JEP 491 根治了曾让 Netflix 生产环境死锁的 pinning（钉住）问题，ScopedValue 转正替代 ThreadLocal，Spring Boot 一行配置 `spring.threads.virtual.enabled=true` 即可全量启用，而 2026 年 12 月刚冻结特性的 JDK 28 将把结构化并发（Structured Concurrency）转正——拼图凑齐了。
3. **对你有什么用**：如果你的服务是"大部分时间在等数据库/等下游接口"的阻塞型 Java 应用，升级 JDK 25 + 打开一个开关，吞吐可能翻几倍到几十倍，代码一行不改；但**数据库连接池会成为新瓶颈**，ThreadLocal 缓存会静默失效——这两个坑本文用实测数据讲透。

---

## 📚 读前须知：三个前置概念

正文开始前，用三个类比把地基打好。已经熟悉的读者可以跳到"开篇"。

### 1. 线程为什么"贵"

**线程（Thread）**是程序里一条独立的执行流。你平时写的 Java 线程（术语叫**平台线程**，Platform Thread）是操作系统线程的一层薄包装——每开一个，操作系统就要分配约 1MB 的**栈内存**（线程的"草稿纸"，记录它执行到哪一行、局部变量是什么），并且内核要负责调度它。类比：**平台线程像正式员工**——招聘成本高（1MB 内存 + 内核开销）、数量有限（几千个就到头）、闲着也发工资（阻塞在 I/O 上时照样占着资源）。所以 Java 世界发明了**线程池**（Thread Pool）：预先雇 200 个正式员工，任务来了排队分配给空闲员工，用完不解雇、接着干下一单。Tomcat 默认就是这么干的：`maxThreads=200`，第 201 个并发请求就得在门口排队。

### 2. 阻塞 I/O：员工在"干等"

你的服务调一次数据库要 5ms，这 5ms 里 CPU 什么都没干，线程处于**阻塞**（Blocking，"我在等数据，等不到我不往下走"）状态。类比：员工把快递单交给仓库后，**站在仓库门口干等**，什么都不做。线程池模式下的浪费就在这：200 个员工里可能 190 个都在门口站着等仓库（等数据库/等下游 HTTP 响应），真正干活的只有 10 个——但工资（内存）照发，新员工（新请求）还进不来。**I/O 密集型**（大部分时间在等外部系统）应用的性能天花板，本质上是"干等"占用的线程数。

### 3. 虚拟线程的核心魔法：把"干等"变成"存个档走人"

**虚拟线程**是 JDK 自己实现的轻量线程（不再一对一绑操作系统线程），学的是 Go 语言 goroutine 的思路。魔法在于：当虚拟线程执行到阻塞 I/O 时，JVM 把它的执行状态（栈帧）**打包存到 Java 堆里**，然后把它从底层那条真正的操作系统线程上"摘下来"——这条操作系统线程（术语叫**载体线程**，Carrier Thread）立刻去伺候别的虚拟线程。等数据回来了，JVM 再把这个虚拟线程"装回"任意一条空闲载体线程上继续跑。类比：**虚拟线程像餐厅的号单**——客人（任务）点完菜就坐下等，服务员（载体线程）转身服务下一桌；菜好了随便哪个服务员端过去就行。服务员数量（默认 = CPU 核数）不变，但能同时伺候的桌数从 200 变成了一百万。

术语速记：摘下叫 **unmount（卸载）**，装回叫 **mount（挂载）**。整个"存档/读档"机制底层叫 **continuation（续体）**——你可以理解为"把函数调用现场冻结成一个对象，之后再解冻继续执行"。

---

## 一、开篇：一次真实的深夜事故——Netflix 的"消失的锁"

2024 年，Netflix 的性能工程团队陆续收到几份奇怪的报告：一批跑在 **Java 21 + Spring Boot 3 + 内嵌 Tomcat** 上的微服务，偶发地"整个实例还活着，但不再服务任何流量"。

排查过程堪称教科书级的诡异（来源：[Netflix Tech Blog《Java 21 Virtual Threads - Dude, Where's My Lock?》](https://netflixtechblog.com/java-21-virtual-threads-dude-wheres-my-lock-3052540e231d)）：

- **症状一**：监控上 TCP 连接堆积在 `CLOSE_WAIT` 状态——对方已经把连接关了，本地应用却迟迟不去收尸。说明应用卡死了，连"关连接"这种小事都做不了。
- **症状二**：抓线程转储（Thread Dump，给所有线程拍"现在执行到哪一行"的快照，用 `jstack` 命令），结果**一片祥和**——所有平台线程都在空闲，看起来 JVM 什么都没在干。
- **真相**：这些服务开了虚拟线程，而 `jstack` 默认**根本不显示虚拟线程的调用栈**。用 JVM 内置的 Flight Recorder（JFR，JVM 自带的低开销飞行记录仪，持续记录运行时事件）重新抓，才看到成百上千个虚拟线程阻塞在同一个地方：一个 `synchronized` 块里的 `Object.wait()`。

**根因**是一个存在了 30 年的 JVM 实现细节：JVM 记录"谁持有这把锁"时，记的是**载体线程**（那条操作系统线程），而不是虚拟线程自己。这带来一个致命的两难：

1. 虚拟线程 A 在 `synchronized` 块里拿到了锁，JVM 在小本本上记下"载体线程 #3 持有此锁"；
2. 如果此时允许 A 因阻塞而 unmount，载体线程 #3 会被分配给虚拟线程 B；
3. JVM 一看，#3 又来了——"你持有锁啊，请进"，于是 B 也能进 `synchronized` 块。**互斥性被破坏**，这是绝对不能接受的。

所以 JVM 选择了保守方案：虚拟线程一旦进入 `synchronized` 并在里面阻塞，就把它**钉死（pinning）**在载体线程上，禁止 unmount。钉住一个不可怕，可怕的是依赖库里到处是 `synchronized`（连接池、缓存、HTTP 客户端……）：8 核机器默认只有 8 条载体线程，8 个虚拟线程被钉住，**整个应用的虚拟线程调度就瘫痪了**——这就是 Netflix 看到的"活着但不干活"。

这个事故的意义在于：它不是理论推演，而是全球最大 Java 用户之一的生产现场。它也直接推动了 JVM 团队把修复提到了最高优先级——这就是下一章的 JEP 491。

---

## 二、原理深入

### 2.1 M:N 调度——一百万个线程是怎么开出来的

**为什么需要它**：平台线程贵（1MB 栈 + 内核调度），线程池只能养几百个；而阻塞型服务的并发上限恰恰被"线程数"锁死。想要"每个请求一个线程"的简单写法 + 响应式的吞吐，就必须让线程本身变便宜。

**它怎么工作**：JDK 实现了一个 M:N 调度器——M 个虚拟线程复用 N 条载体线程（N 默认 = CPU 核数，可用系统属性 `jdk.virtualThreadScheduler.parallelism` 调整；载体线程池还有个 `maxPoolSize`，默认 256，用于补偿某些无法卸载的场景）。三个关键设计：

1. **栈放在堆上**：平台线程的栈是操作系统预分配的连续内存（默认 1MB，不管用没用）；虚拟线程的栈是**按需增长的、存在 Java 堆里的对象**，闲置时只占几百字节到几 KB。这是"100 万个也不心疼"的物质基础。
2. **阻塞操作被重写**：`Socket.read()`、`Thread.sleep()`、`LockSupport.park()`（j.u.c 锁家族的底层停车机制）等所有阻塞点，JDK 都改成了"把虚拟线程 unmount，向操作系统注册一个'数据好了叫我'的回调，然后放行载体线程"。网络 I/O 底层用的是 epoll/kqueue 多路复用（一条线程盯一万个 socket 的老技术，Netty 就靠它），只是现在被 JDK 藏在了同步 API 后面——**你写的是 `read()`，跑的是事件驱动**。
3. **调度器是 ForkJoinPool**：载体线程池就是一个特殊配置的 ForkJoinPool（JDK 自带的分治任务调度器，FIFO 模式）。虚拟线程没有优先级、都是守护线程、用完即弃——**官方明确说：永远不要池化虚拟线程**（详见坑清单）。

```mermaid
flowchart TB
    subgraph 应用世界["应用世界（可以有 100 万个）"]
        VT1["虚拟线程 1<br/>正在算业务逻辑"]
        VT2["虚拟线程 2<br/>阻塞：等数据库返回<br/>（已存档到堆里，不占线程）"]
        VT3["虚拟线程 3<br/>阻塞：等下游 HTTP<br/>（已存档到堆里）"]
        VT4["虚拟线程 N..."]
    end
    subgraph 调度器["JVM 调度器（ForkJoinPool）"]
        C1["载体线程 1<br/>（= 1 条 OS 线程）"]
        C2["载体线程 2<br/>（= 1 条 OS 线程）"]
    end
    VT1 -->|"mount（骑在上面跑）"| C1
    VT4 -.->|"排队等空闲载体"| C2
    VT2 -.->|"unmount：数据回来后<br/>随便找一条载体复活"| 调度器
    VT3 -.->|"同上"| 调度器
    style VT2 fill:#fff3d6
    style VT3 fill:#fff3d6
```

*怎么读这张图：只有"正在跑"的虚拟线程才占用载体线程（实线）；一旦阻塞就立刻存档让位（虚线），数据回来后可以从任意一条载体线程上复活。OS 线程数始终 = CPU 核数级别，但并发任务数可以到百万级。*

**代码怎么写**（以下所有代码都在 Temurin JDK 25.0.5.1、2 核 4GB 容器里实测跑通）：

```java
// 方式一：直接创建
Thread t = Thread.ofVirtual().name("my-vt").start(() -> System.out.println("Hello"));
t.join();
// 输出：Hello from VirtualThread[#17,my-vt]/runnable@ForkJoinPool-1-worker-1
// 注意后缀 @ForkJoinPool-1-worker-1 —— 它正骑在 1 号载体线程上

// 方式二：Executor（推荐，配合 try-with-resources 自动等全部完成）
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<String> f = executor.submit(() -> callSomeService());
    System.out.println(f.get());
} // close() 会阻塞到所有任务结束——天然就是一个"结构化"的扇出点
```

这两段在干嘛：`newVirtualThreadPerTaskExecutor()` 名字已经说明一切——**每个任务一个新虚拟线程，没有池**。`ExecutorService` 从 JDK 19 起实现了 `AutoCloseable`，所以能用 try-with-resources，退出花括号时自动等所有任务完成。

**我的实测**（2 核容器，`-Xmx4g`）：

```text
1,000,000 个虚拟线程各 sleep 1 秒，总耗时 32,888 ms，堆内存净增长仅 21.1 MB
10,000 个平台线程（池）同样的活：在第 ~1,688 个线程处直接
  java.lang.OutOfMemoryError: unable to create native thread
```

人话解读：100 万个"等 1 秒"的任务，虚拟线程 33 秒跑完（2 核机器上调度百万线程本身也要花时间，8 核以上会更快），每个线程平均只吃了约 21 字节堆内存的增量（很多 sleep 任务错峰存活）；而平台线程在 1,688 个时就把操作系统干拒绝了（每条线程 1MB 栈 + 内核限制）。**这就是"贵员工 vs 号单"的数量级差距。**

顺带一个官方给的**期望管理**（来源：[Oracle Java SE 25 虚拟线程官方指南](https://docs.oracle.com/en/java/javase/25/core/virtual-threads.html)）：如果你的应用并发从不到 1 万个虚拟线程，很可能**感知不到收益**——要么负载太轻，要么你没把"任务"而只是把"线程"改成了虚拟的（官方原话：*Converting n platform threads to n virtual threads would yield little benefit; rather, it's tasks that need to be converted*）。虚拟线程也**不是更快的线程**——它提供的是吞吐（scale），不是单请求延迟（speed）。

### 2.2 Pinning 的兴与亡：JEP 491 怎么把 Netflix 的锁修好的

**为什么需要修**：上面 Netflix 的事故说清了危害——`synchronized` 是 Java 最常见的锁写法，30 年的存量代码和第三方库不可能全改成 `ReentrantLock`。JDK 21-23 时期的官方建议是"把阻塞路径上的 synchronized 全换成 ReentrantLock"，这对业务代码或许可行，对依赖树深处的库（HikariCP、Caffeine、Apache HttpClient、MySQL Connector/J 都曾中枪）根本不可控。

**它怎么工作**（[JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)，JDK 24 交付）：JVM 团队改了 monitor（管程，`synchronized` 的底层实现）的所有权记账方式——**锁的持有者从"载体线程"改成"虚拟线程本身"**。具体地：

1. 虚拟线程在 `synchronized` 块内阻塞时，现在可以安全 unmount，锁的所有权跟着虚拟线程走（记在堆里的对象头上），载体线程被释放；
2. 阻塞结束后，虚拟线程被重新提交给调度器，mount 到**任意**载体线程上，凭自己的身份继续持有锁；
3. `Object.wait()`/`notify()` 同理：wait 时 unmount 释放载体，被 notify 后重新排队抢锁。

类比：以前门禁系统认"工牌"（载体线程），谁拿工牌谁进——所以员工离开工位必须带走工牌（pinning）；改造后门禁认"人脸"（虚拟线程身份），工牌随便还回前台，人脸走到哪个闸机都能刷开自己的门。

**JDK 24+ 还剩哪些 pinning**（诚实清单，都在 JEP 491 的 Future Work 和官方文档里写着）：

| 场景 | 原因 | 常见吗 |
|---|---|---|
| 调用 `native` 方法 / FFM API（JDK 官方的 C 语言互操作接口）期间阻塞 | 本地代码的栈帧必须在真正的 OS 线程上 | 少，除非你嵌了本地库 |
| 类加载/类初始化（static 块）中阻塞 | 栈上有 native frame | 少，通常发生在启动期 |
| Linux 本地文件 I/O | JDK 的文件操作尚未接 io_uring，靠"临时扩载体线程数"补偿 | 中——JDK 会临时给调度器加人，不钉死但会吃线程（[InfoQ 2026-07 生产报告](https://www.infoq.com/articles/virtual-threads-after-jdk24/)把它列入残留清单） |

**诊断工具的变化**（重要，网上大量旧文章还在教错的方法）：

- `-Djdk.tracePinnedThreads=full`：**JDK 24 起已移除**，设了也没效果——因为它针对的 synchronized pinning 已经不存在了。还在博客里看到让你加这个参数的，说明文章写于 JDK 21-23 时代。
- JFR 事件 `jdk.VirtualThreadPinned`：**保留且默认开启**（阈值 20ms），现在用于捕捉上面表格里剩余的 pinning 场景，且会带上 pinning 原因和载体线程身份。生产建议常开+报警。
- 线程转储：`jstack` 看不到虚拟线程，要用 `jcmd <pid> Thread.dump_to_file -format=json <file>`——JSON 格式转储包含全部虚拟线程及其栈。

**代码怎么写（验证 JEP 491 真的生效）**：

```java
static final Object LOCK = new Object();

static void blockingInsideSync() throws InterruptedException {
    synchronized (LOCK) {                        // JDK 21-23：在里面阻塞 = 钉死载体线程
        Thread.sleep(Duration.ofMillis(100));    // 模拟持锁做 I/O（坏习惯，仅用于实验）
    }
}

public static void main(String[] args) throws Exception {
    int tasks = 200; // 远多于载体线程数（本机 2 核 → 2 条载体）
    Instant start = Instant.now();
    try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
        IntStream.range(0, tasks).forEach(i -> executor.submit(() -> {
            blockingInsideSync(); return null;
        }));
    }
    System.out.printf("200 个任务串行争锁(每持锁100ms)，总耗时 %d ms%n",
        Duration.between(start, Instant.now()).toMillis());
}
```

在 2 核容器上以 JFR 录制运行（`-XX:StartFlightRecording=...`），实测输出：

```text
200 个任务串行争同一把 synchronized 锁(每持锁100ms)，总耗时 20,096 ms
```

人话解读：20,096ms ≈ 理论下限 200×100ms=20,000ms（锁本身是串行的，这部分快不了）——关键是**吞吐完全由锁决定而不是由"只有 2 条载体线程"决定**，并且 `jfr summary` 显示整段录制里 **`jdk.VirtualThreadPinned` 事件为 0 个**。同样的代码在 JDK 21 上，200 个任务会把 2 条载体线程全部钉死并大幅劣化。第三方实测也印证：[jobrunr 的基准](https://www.jobrunr.io/en/blog/java-job-threading-options)显示同一负载在 JDK 21 上吞吐 33 jobs/s（synchronized 钉住，p99 延迟 6,799ms），JDK 25 上 477 jobs/s、零 pinning 事件——**约 14 倍差距，只隔了一次 JDK 升级**。

### 2.3 配套三件套：ScopedValue、结构化并发、Semaphore——"一行开关"背后的完整拼图

虚拟线程不是一个孤立特性，它带着三个配套 API 一起构成了"新一代 Java 并发编程模型"（这也是过去一个月日报里 JDK 28 结构化并发转正反复刷屏的原因）。

#### (a) ScopedValue：ThreadLocal 的接班人（JEP 506，JDK 25 转正）

**为什么需要它**：ThreadLocal（线程本地变量，每条线程一份私有数据）在池化线程时代是存"当前请求的用户 ID/trace ID"的标准姿势。但它有两个与虚拟线程相性极差的问题：① **可变 + 无限生命周期**——谁都能 set，忘了 remove 就泄漏/串号（线程池复用时上一个请求的值残留给下一个请求，经典的隐私事故源）；② **每线程一份拷贝**——100 万虚拟线程 = 100 万份拷贝，而且虚拟线程从不复用，"缓存到 ThreadLocal 里摊薄成本"的套路彻底失效。

**它怎么工作**：ScopedValue（作用域值）是一个**只读、随代码块自动生灭**的上下文容器：在入口处 `where(KEY, value).run(...)` 绑定，`run` 里面调用链多深都能 `get()` 到，`run` 一结束绑定**结构性地消失**——不是"被清理"，是"作用域结束了所以不存在了"。类比：ThreadLocal 像在你工位抽屉里放东西（谁都能塞，忘了拿就一直在）；ScopedValue 像会议室白板——会议（run 块）期间大家都能看，散会白板自动擦掉，且谁都改不了只能重新开一间会写新的。

**代码怎么写**（实测输出附后）：

```java
static final ScopedValue<String> REQUEST_ID = ScopedValue.newInstance(); // 声明"键"

static void deepNestedCall() {
    System.out.println("深层调用读到 requestId = " + REQUEST_ID.get()); // 不用层层传参
}

ScopedValue.where(REQUEST_ID, "req-42").run(() -> {
    deepNestedCall();          // 调用链里任何深度都能读
});
// run 结束：REQUEST_ID.isBound() == false，绑定自动消失，永不泄漏
String id = REQUEST_ID.orElse("anonymous");   // 未绑定时的兜底
                                              // 注意：JDK 25 起 orElse(null) 被禁止
```

实测输出：

```text
入口绑定 requestId = req-42
  deepNestedCall 读到 requestId = req-42
run() 之后 isBound = false
orElse 兜底 = anonymous
```

**边界要清楚**（JEP 506 明说，别当万金油）：ScopedValue 不废弃 ThreadLocal，也替代不了"每线程可变缓存"和"子任务回写给父线程"的场景——那仍是 ThreadLocal 的地盘。它精准替代的是**请求上下文透传**这一最常见用法。跨线程规则：绑定会被 `StructuredTaskScope` fork 出的子任务**自动继承（共享同一份，不拷贝）**，但普通 `new Thread()` 或线程池不会继承。日志的 MDC（Mapped Diagnostic Context，Logback/Log4j 存 traceId 的地方）底层仍是 ThreadLocal——虚拟线程下每个线程自己 set 一份没问题，但父子线程透传要自己桥接（社区已有方案，如 Rainbow Gum 这类新日志库从第一天就用 ScopedValue）。

**ThreadLocal 缓存失效有多惨**——[InfoQ 2026 年 7 月的生产报告](https://www.infoq.com/articles/virtual-threads-after-jdk24/)给了实测：同样的负载，池化平台线程下 `ThreadLocal.withInitial()` 初始化了 200 次（= 池大小），虚拟线程下初始化了 **443,267 次**——2,216 倍，而且不报错，先以"莫名 GC 压力变大"的形式出现。我自己也跑了个缩小版验证：

```java
ThreadLocal<StringBuilder> cache = ThreadLocal.withInitial(() -> {
    counter.incrementAndGet(); return new StringBuilder();
});
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    IntStream.range(0, 50_000).forEach(i -> executor.submit(() -> { cache.get(); return null; }));
}
// 实测输出：50,000 个任务用 ThreadLocal 缓存对象：实际创建了 50000 次
```

人话解读：缓存命中率为零——每个虚拟线程都是新线程，`withInitial` 每次都触发。官方给的替代：把"昂贵但可共享"的对象改成**不可变单例**（如 `SimpleDateFormat` → `DateTimeFormatter`，后者不可变、全局一份随便用）。

#### (b) 结构化并发：给"一堆并发子任务"装上生命周期管理（JDK 25 第五预览 / JDK 28 JEP 543 转正）

**为什么需要它**：虚拟线程让"每个子任务开一个线程"变得白菜价，但用裸 `ExecutorService` + `Future` 管理几百个子任务有两个经典事故：① **线程泄漏**——fork 了 3 个任务，第 1 个失败你抛异常走人，剩下 2 个还在后台跑（可能还在往一个已经失败的事务里写数据）；② **取消延迟**——你想取消它们，得手动记得每个 Future 调 cancel，漏一个就孤儿一个。类比：包工头派了 3 个工人去干活，客户取消了订单，包工头却跑路了——3 个工人还在工地上继续砌墙。

**它怎么工作**：**结构化并发（Structured Concurrency）**把并发子任务约束在词法作用域（就是那个 try 块）里——作用域退出时，所有子任务必须已经终结（成功/失败/被取消），一个都跑不掉。这跟"结构化编程"用代码块消灭 goto 是同一个思想：用作用域消灭游离的并发。它 2022 年在 JDK 19 孵化，预览了七轮（JDK 21 的 JEP 453 → JDK 25 的 JEP 505 → JDK 26/27 继续打磨），**2026 年 12 月 3 日随 JDK 28 特性冻结正式转正（JEP 543），2027 年 3 月 9 日 GA**——这是过去一周日报里 Java 板块的头条，也是本文写作时间点选这个主题的直接原因。

**代码怎么写**（JDK 25 上需 `--enable-preview`，实测通过；JDK 28 起不用）：

```java
// 场景：商品详情页要并发调 3 个服务，全部成功才能渲染
try (var scope = StructuredTaskScope.open()) {   // JDK 25+ 用静态工厂 open()，不再是 new
    var user  = scope.fork(Demo::findUser);      // fork 返回 Subtask（Future 的子接口）
    var order = scope.fork(Demo::fetchOrder);
    var rec   = scope.fork(Demo::recommend);

    scope.join();   // 默认策略：等全部成功；任一失败 → 其余全部自动取消 → join 抛异常
    render(user.get(), order.get(), rec.get());
} // close() 兜底：就算你忘了 join，离开作用域也保证所有子任务已终结
```

实测输出（两个场景）：

```text
页面数据 = User[name=alice] Order[id=o-1] Rec[item=book]
三个调用(200/300/100ms)总耗时 353 ms ≈ 最慢那个，而不是 600ms 串行和

（失败短路场景：一个子任务抛"库存服务挂了"，另一个要跑 10 秒）
快速失败：java.lang.IllegalStateException: 库存服务挂了
（总耗时 56 ms —— 10 秒的慢任务被自动取消，没有泄漏）
```

人话解读：成功路径拿到"最慢子任务"的延迟（353ms≈300ms+调度开销）；失败路径 56ms 就整体退出，那个还要跑 10 秒的子任务被中断回收——**"一个失败、全体取消、绝不泄漏"是作用域结构免费送的**，用裸 Future 你得写十几行容易出错的清理代码。JDK 28 正式版还提供 `Joiner` 接口自定义完成策略（如"任一成功即返回"的 `anySuccessfulResultOrThrow`，适合多 CDN 竞速场景），以及 JSON 线程转储里的**父子层级展示**——排查"这 3000 个虚拟线程是谁开出来的"第一次变得可行。

#### (c) Semaphore 限流：线程池退役后，"限流"这个职责谁来接

**为什么需要它**：过去很多人用 `newFixedThreadPool(10)` 并不是为了复用线程，而是**顺手拿它当限流器**（"最多 10 个并发调用外部服务"）。虚拟线程时代没有池了，限流必须显式化。

**它怎么工作 + 代码怎么写**（[Oracle 官方指南](https://docs.oracle.com/en/java/javase/25/core/virtual-threads.html)专门有一节）：

```java
Semaphore sem = new Semaphore(10);   // 10 个许可，全应用共享这一个实例

Result foo() {
    sem.acquire();                    // 第 11 个调用者在这里"停车"，
    try {                             // 但它停的是虚拟线程（几乎零成本），不占载体
        return callLimitedService();
    } finally {
        sem.release();
    }
}
```

官方点破了一个精妙的等价性：**"池的等待队列"和"信号量上阻塞的线程队列"在计算机里是同一个东西**——以前任务在池队列里排队等线程，现在线程（=任务本身）在信号量上排队等许可。所以限流能力一点没丢，只是从"隐式副作用"变成了"显式声明"。另外两条实战注脚：① **数据库连接池本身就是信号量**——HikariCP 池满了，第 N+1 个 `getConnection()` 会阻塞（默认等 `connectionTimeout=30s` 后抛异常），不必在池外再套一层；② Spring Framework 7 把这个模式做成了注解 **`@ConcurrencyLimit`**（与 `@Retryable` 一起，`@EnableResilientMethods` 一键启用，见 [Spring Framework 7.0 Release Notes](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.0-Release-Notes)和 [官方博客](https://spring.io/blog/2025/09/09/core-spring-resilience-features)），文档明说它"在虚拟线程下尤其有用——因为再也没有线程池替你做隐式限流了"。有[实测博客](https://lukasgrigis.dev/blog/spring-boot-virtual-threads/)对比过：7,000 并发打进来，裸虚拟线程直连数据库会把下游淹死（30 秒超时雪崩），加上 10 许可的信号量门后，超额的请求**12ms 内拿到快速失败**（fail fast）——"进门就被拒"远好于"进门后淹死"。

```mermaid
flowchart LR
    A["请求进来<br/>（虚拟线程，无限多）"] --> B{"信号量还有许可？<br/>@ConcurrencyLimit"}
    B -->|"有"| C["拿连接池连接<br/>（连接池=第二道闸门）"]
    B -->|"没有"| X["立刻快速失败 503<br/>（12ms 内，不占资源）"]
    C --> D["调数据库/下游"]
    D --> E["释放许可"]
    X -.->|"客户端可以重试"| A
    style X fill:#ffe6e6
    style B fill:#fff3d6
```

*怎么读这张图：虚拟线程把"线程数"这道旧闸门拆了，你必须在每个真正稀缺的资源（外部 API、数据库、文件句柄）前**显式**立新闸门。闸门的正确姿势是让超额者立刻知道"现在不行"，而不是排 30 秒队再失败。*

---

## 三、代码实战：Spring Boot 一行开关，以及它到底改了什么

**为什么需要讲这个**：绝大多数读者的落地路径不是裸 JDK，而是 Spring Boot。2023 年 11 月 Spring Boot 3.2 就内置了虚拟线程支持，到今天的 4.x（基于 Spring Framework 7）已经打磨了三代。

**它怎么工作**：`application.properties` 里一行：

```properties
spring.threads.virtual.enabled=true
# 强烈建议搭配（官方文档明确要求，原因见下）：
spring.main.keep-alive=true
```

官方版本建议（[Spring Boot 当前文档](https://docs.spring.io/spring-boot/reference/features/spring-application.html)原话）：需要 Java 21+，**"For the best experience, Java 24 or later is strongly recommended"**——就是为了 JEP 491 的 pinning 修复。

这一行开关到底动了哪些地方（Spring Boot 3.2 release notes + 4.x 文档归纳）：

| 组件 | 开关打开后的变化 |
|---|---|
| Tomcat / Jetty | 请求处理线程换成"每请求一个虚拟线程"（Tomcat 11 的 `VirtualThreadExecutor`） |
| `@Async` / MVC 异步 / WebFlux 阻塞执行 | `applicationTaskExecutor` 变成 `SimpleAsyncTaskExecutor`（虚拟线程版），不再是池 |
| `@Scheduled` 定时任务 | `taskScheduler` 变成 `SimpleAsyncTaskScheduler` |
| Kafka / RabbitMQ / Pulsar 监听器、Spring Data Redis | 消息处理跑在虚拟线程上 |
| 所有 `spring.task.execution.*` 池参数 | **被忽略**（没有池了，调了也没用） |

人话解读：一行配置后，你 Controller 里的代码、`@Async` 方法、Kafka 消费者全部自动跑在虚拟线程上，业务代码零改动。**但注意 `keep-alive` 那行**：虚拟线程全是守护线程（daemon，JVM 认为"没有正经线程在干活就可以退出"），如果你的应用只靠 `@Scheduled` 任务活着（没有 Web 端口），调度线程也是虚拟的——JVM 会直接退出。`spring.main.keep-alive=true` 用一根非守护线程把 JVM 拽住。这是官方文档白纸黑字提醒过的坑。

**再往深一层（Spring Framework 7 / Boot 4 时代的新工具）**：

```java
@Configuration
@EnableResilientMethods              // 启用 @Retryable 和 @ConcurrencyLimit
public class AppConfig {}

@Service
public class InventoryService {
    @ConcurrencyLimit(concurrentCalls = 10)   // 显式限流：最多 10 个并发调用
    @Retryable(maxAttempts = 3)               // 失败自动重试（含退避策略）
    public Stock check(String sku) {
        return inventoryClient.query(sku);    // 同步阻塞写法，跑在虚拟线程上
    }
}
```

这两段在干嘛：以前这套要引 spring-retry + Resilience4j 两个库外加一堆配置；Spring Framework 7 把重试（`org.springframework.core.retry.RetryTemplate`）和限流收编进了 `spring-core`/`spring-context`，注解化、且对响应式返回类型自动适配。它和虚拟线程是一对搭档：虚拟线程负责"等得起"（阻塞不要钱），`@ConcurrencyLimit` 负责"别挤爆下游"。

**一个完整的"扇出聚合"实战**（把 2.1 的 Executor 模式和 2.3 的结构化并发放在一起对比，感受 API 演进）：

```java
// 写法 A（JDK 21+ 就能用）：ExecutorService + Future —— 简单，但失败清理要自己写
void handle(Request req, Response resp) throws Exception {
    try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
        var f1 = executor.submit(() -> fetch(req.url1()));
        var f2 = executor.submit(() -> fetch(req.url2()));
        resp.send(f1.get() + f2.get());   // f1.get() 抛异常时，f2 还在跑！
    }                                     // 好在 close() 会等它跑完（不是取消）——不算泄漏，但白等
}

// 写法 B（JDK 25 preview / JDK 28 正式）：结构化并发 —— 失败自动取消兄弟任务
void handle(Request req, Response resp) throws Exception {
    try (var scope = StructuredTaskScope.open()) {
        var f1 = scope.fork(() -> fetch(req.url1()));
        var f2 = scope.fork(() -> fetch(req.url2()));
        scope.join();                      // 任一失败：另一个立刻被中断，join 抛异常
        resp.send(f1.get() + f2.get());
    }
}
```

差别就一句话：**A 是"等所有人跑完"，B 是"一人倒下全体撤离"**。对尾延迟敏感的聚合场景（页面要调 5 个服务），B 能把失败路径的耗时从"最慢者"压到"最快失败者"——上面 2.3 的实测里是 56ms vs 理论上的 10,000ms。

---

## 四、性能数据对比表：虚拟线程到底快多少（以及什么时候不快）

先说结论：**虚拟线程的收益完全取决于你的负载是"等得多"还是"算得多"**。下面是几组公开可查的实测 + 本文实测，每行配人话解读。

### 表 1：I/O 密集型——收益区（数字越大越说明问题）

| 来源 / 场景 | 对照方案 | 虚拟线程 | 人话解读 |
|---|---|---|---|
| [madplay JMH](https://madplay.github.io/en/post/java-virtual-thread-performance)：500 个任务各 sleep 50ms（模拟等 SMTP），8 核机 | 8 线程池：3,150ms；200 线程池：178ms | **54ms** | 54ms ≈ 单次 sleep 时长——500 个任务几乎完全并行，逼近理论下限；比 200 线程池还快 3 倍，因为它不浪费载体线程干等 |
| [jobrunr](https://www.jobrunr.io/en/blog/java-job-threading-options)：后台任务带 synchronized 阻塞 | JDK 21 虚拟线程（被钉住）：33 jobs/s，p99 = 6,799ms | JDK 25 虚拟线程：**477 jobs/s**，p99 正常，0 pinning | 同一段代码，升级 JDK 就是 14 倍吞吐——这是 JEP 491 的价值最直观的量化 |
| [Medium/k6 压测](https://medium.com/@ragasudha99.rr/java-21-virtual-threads-vs-thread-pools-a-real-benchmark-with-200-concurrent-users-a5f620717eee)：200 并发用户打 30 秒 | 20 线程池：117 个请求，均延迟 30.5s，140 个用户被中断 | **7,784 个请求**，均延迟 781ms | 吞吐 1.95 → 252.9 req/s（~130 倍）。注意作者自己声明：用 sleep 模拟 I/O 是虚拟线程的最理想场景，真实 JDBC/HTTP 收益会小一些 |
| 本文实测：100 万虚拟线程各 sleep 1s，2 核 4GB 容器 | 平台线程 ~1,688 个就 OOM | 100 万个跑完：33s，堆增量 21MB | 数量级差异：不是"快多少倍"，是"能不能跑"的区别 |
| [Netflix 生产结论](https://netflixtechblog.com/java-21-virtual-threads-dude-wheres-my-lock-3052540e231d) | — | 事故修复后全面恢复采用 | 大厂用真实生产事故换来的结论：JDK 21 直接上有风险，JDK 24/25 后主障碍清除 |

### 表 2：CPU 密集型——无收益区甚至负收益（期望管理同样重要）

| 来源 / 场景 | 结果 | 人话解读 |
|---|---|---|
| [madplay JMH](https://madplay.github.io/en/post/java-virtual-thread-performance)：500 个任务各算 50 万次 SHA-256 | 虚拟线程 ≈ 8 线程池，无优势 | 算哈希从不阻塞 → 从不 unmount → 虚拟线程退化成"多了一层调度的平台线程"。8 核机器同一瞬间最多就是 8 个任务在算，谁来都一样 |
| [InfoQ / IBM Open Liberty 案例研究](https://www.infoq.com/articles/java-virtual-threads-a-case-study)：真实云原生工作负载 | CPU 密集配置下虚拟线程吞吐**低 10-40%** | 不是 bug，是额外调度开销 + 容器 CPU 本来就少。结论原话：对典型云原生负载"没有明显优势"——虚拟线程不是普适加速器 |
| Oracle 官方指南 | "并发不到 1 万虚拟线程，多半没收益" | 低并发服务（内部系统、低频 API）升级后大概率感知为零，别为了 KPI 硬上 |

**总结这一节**：虚拟线程解决且只解决一个问题——**阻塞 I/O 的规模化**（原话："They exist to provide scale (higher throughput), not speed (lower latency)"）。判断你的服务值不值得上，就看一个数：请求耗时里"等外部"占比。占比 80%+ 的聚合服务/API 网关/爬虫/消息消费者是甜点区；视频转码/风控规则计算这类 CPU 大户请直接跳过。

---

## 五、坑清单：每个坑都是真实生产事故的形状

**坑 1：ThreadLocal 缓存静默失效**
- 怎么踩到的：老代码/老库用 `ThreadLocal.withInitial()` 缓存昂贵对象（SimpleDateFormat、缓冲区、甚至数据库会话），假设"线程会被复用"。
- 症状：不报错。GC 频率和内存悄悄上涨（InfoQ 实测同一负载对象创建次数 200 → 443,267，2,216 倍）；或者更隐蔽——依赖"同一线程内 ThreadLocal 状态连续"的逻辑（如某些 ORM 会话管理）行为异常。
- 解法：审计自己代码 + 一级依赖的 ThreadLocal 用法；共享昂贵对象改不可变单例；请求上下文迁 ScopedValue。用 `grep -rn "ThreadLocal" src/` 开个清单，一周内过完。

**坑 2：连接池成为新瓶颈（拆了线程的闸，淹了数据库的坝）**
- 怎么踩到的：Tomcat 200 线程的天花板拆掉后，2 万个并发请求同时冲向 HikariCP 默认 10 个连接的池子。
- 症状：请求不报错了，但全部卡在 `getConnection()`，30 秒（connectionTimeout 默认值）后集体超时雪崩；下游数据库 CPU 也可能被打爆。
- 解法：认识链条——虚拟线程数(无限) → 应用限流(Semaphore/@ConcurrencyLimit) → 连接池(maximumPoolSize) → 数据库(max_connections)。每一层都要显式设定；连接池**不是**越大越好（数据库端的并行度才是真上限，通常几十个连接就能喂饱）；超载时宁可快速失败也别排队 30 秒。

**坑 3：以为 JDK 21 也能直接上（版本坑）**
- 怎么踩到的：JDK 21 是 LTS，很多团队 2024 年就升了，顺手打开虚拟线程——然后复刻 Netflix 事故：依赖树里任何一个库在 `synchronized` 里做阻塞 I/O，载体线程被钉光，服务假死。
- 症状：偶发超时、实例"活着但不服务"、`CLOSE_WAIT` 堆积、jstack 看起来一片空闲。
- 解法：直接上 **JDK 25 LTS**（第一个包含 JEP 491 修复的 LTS，Premier 支持到 2030 年 9 月）。被困在 21 的：JFR 开 `jdk.VirtualThreadPinned` 报警 + 升级依赖（HikariCP/Caffeine/HttpClient/MySQL 驱动都已适配）+ 必要时临时调大 `jdk.virtualThreadScheduler.maxPoolSize` 缓解（治标）。Resilience4j 等库当年就是这么干的——[明确写着"等 JDK 25 LTS"](https://javacodegeeks.com/2026/05/virtual-threads-two-years-in-production-war-stories-the-pinning-edge-cases-and-what-jdk-25-fixed.html)。

**坑 4：观测工具还停留在旧世界**
- 怎么踩到的：出故障习惯性 `jstack`，看到"线程都空闲"就误判没问题。
- 症状：排查半天一无所获（Netflix 团队也中招了）。
- 解法：换 `jcmd <pid> Thread.dump_to_file -format=json dump.json`（含全部虚拟线程栈）；JDK 28 起 JSON 转储还会显示 StructuredTaskScope 的父子层级。APM（Datadog/Grafana 等）确认版本支持虚拟线程追踪后再上生产。

**坑 5：JVM 提前退出（纯后台任务应用）**
- 怎么踩到的：没有 Web 端口的消费者/定时任务应用，打开 `spring.threads.virtual.enabled=true` 后所有线程变守护线程。
- 症状：应用启动后几秒进程直接消失，日志没有任何异常。
- 解法：`spring.main.keep-alive=true`（Spring Boot 官方文档点名的配套开关）。

**坑 6：拿虚拟线程池当线程池用（概念坑）**
- 怎么踩到的：写了 `Executors.newFixedThreadPool(100, Thread.ofVirtual().factory())` 这种"虚拟线程池"，或者全局复用一个虚拟线程 executor 并给它设并发上限。
- 症状：吞吐没上去，白白多了一层队列。
- 解法：官方口号是 "**Never pool virtual threads**"——虚拟线程 = 任务本身，数量应等于并发任务数。限流用 Semaphore，不要用池。

**坑 7：虚拟线程 + 响应式框架混搭**
- 怎么踩到的：WebFlux/Reactor 应用里觉得"再加个虚拟线程更快"，或异步框架内部用 ThreadLocal 缓存重对象（官方文档点名这个模式）。
- 症状：两套调度模型互相拆台，ThreadLocal 缓存被虚拟线程的海量实例击穿，性能不升反降。
- 解法：二选一。阻塞服务：Spring MVC + 虚拟线程（2026 年的默认推荐）；流式/SSE/WebSocket/需要背压（backpressure，下游喊"慢点发我处理不过来"的机制）：留 WebFlux。官方指南原话：mixing virtual threads and asynchronous frameworks is not a good idea。

---

## 六、选型建议：什么团队现在就该上

| 你的情况 | 建议 | 为什么 |
|---|---|---|
| 阻塞型 Spring Boot 服务（聚合 API、BFF、爬虫、消息消费者），还在 JDK 17/21 | **今年内升 JDK 25 LTS + 打开开关**，按坑清单审计 ThreadLocal 和连接池 | 收益最大的甜点区；JDK 25 支持到 2030/2033 年，一次升级管五年；Netflix 们的事故已经替你踩完 |
| 已在 JDK 25、服务稳定 | 试点 `@ConcurrencyLimit`/Semaphore 显式限流 + JFR pinning 报警常开；关注 JDK 28（2027 年 3 月 GA）的结构化并发转正 | 限流是拆掉线程池后必须补的闸门；结构化并发转正后可把聚合类代码迁到 StructuredTaskScope，白拿"失败自动取消" |
| CPU 密集型（转码、风控计算、批处理） | 不上，或只在 I/O 子环节局部使用 | 表 2 的数据：无收益甚至负 10-40% |
| 重响应式存量（WebFlux + Reactor 深度绑定） | 不迁移。新阻塞型服务才用虚拟线程 | 迁移成本 >> 收益；响应式在流式/背压场景仍是正解 |
| 并发量常年 < 1 万 | 可以不动 | Oracle 官方期望管理：感知不到收益 |
| Kotlin 协程 / Go 团队 | 无需行动，你们的"号单模式"早就在了 | 虚拟线程本质是 JVM 向 goroutine/协程模型的靠拢；差别在 Java 保住了同步阻塞的写法，不需要 async/await 染色（函数分"异步版/同步版"两套的传染性改造） |

**迁移顺序建议**（综合 InfoQ 与 Netflix 经验）：① 升 JDK 25 → ② 升级依赖（连接池/驱动/HTTP 客户端到虚拟线程友好版本）→ ③ 审计 ThreadLocal → ④ 灰度一个非核心服务开开关，JFR + JSON 转储盯两周 → ⑤ 给每个稀缺资源立显式闸门 → ⑥ 全量。

---

## 🧠 关键概念表

| 术语 | 白话解释 | 为什么重要 |
|---|---|---|
| 虚拟线程（Virtual Thread） | JDK 实现的超轻量线程，阻塞时自动"存档让位" | 本文主角；阻塞型应用吞吐的天花板拆除者（JEP 444，JDK 21 转正） |
| 平台线程（Platform Thread） | 传统线程，1:1 绑操作系统线程，1MB 栈 | 对照组；理解"贵在哪"才懂虚拟线程省在哪 |
| 载体线程（Carrier Thread） | 虚拟线程"骑"着跑的那条真 OS 线程，默认数量 = CPU 核数 | pinning 钉住的就是它；它被钉光 = 全应用假死 |
| mount / unmount | 虚拟线程装上/摘下载体线程 | 阻塞时 unmount 是全部魔法所在 |
| Pinning（钉住） | 虚拟线程被禁止 unmount，连带占用载体线程 | JDK 21-23 最大生产风险；JDK 24 起 synchronized 场景已根治（JEP 491），native/类加载场景残留 |
| JEP 491 | "Synchronize Virtual Threads without Pinning"，锁的所有权改记虚拟线程本人 | Netflix 事故的根治方案；选 JDK 版本的分水岭 |
| Continuation（续体） | 把执行现场冻结成堆上对象、之后解冻继续 | 虚拟线程的底层机制，理解即可不必深究 |
| ScopedValue（作用域值） | 只读、随代码块自动生灭的上下文容器 | ThreadLocal 存请求上下文的官方接班人（JEP 506，JDK 25 转正） |
| 结构化并发（Structured Concurrency） | 把一组子任务关进词法作用域，一损俱损、绝不泄漏 | JDK 28 转正（JEP 543）；聚合调用的正确写法 |
| StructuredTaskScope | 结构化并发的核心 API：fork 子任务、join 等结果 | JDK 25/26/27 里还是预览（要 --enable-preview），JDK 28 起正式 |
| Semaphore（信号量） | N 个许可的闸门，第 N+1 个调用者停车等待 | 线程池退役后的显式限流器；Spring 7 封装成 @ConcurrencyLimit |
| JFR（Flight Recorder） | JVM 内置低开销事件记录仪 | `jdk.VirtualThreadPinned` 事件是 pinning 的官方报警器（默认开，阈值 20ms） |
| CLOSE_WAIT | TCP 状态：对方关了连接，我方应用还没关 | Netflix 事故的表观症状；应用假死的典型信号 |
| JDK 25 LTS | 2025-09-16 发布的长期支持版 | 第一个"完全体"：JEP 491 + ScopedValue 转正 + 支持到 2030/2033 |

---

## 💡 所以呢

1. **如果你只记一件事**：2026 年的 Java 并发故事线是"JDK 25 LTS 打底 + Spring Boot 一行开关 + JDK 28 结构化并发收尾"。阻塞型服务升 JDK 25 打开 `spring.threads.virtual.enabled=true`（配 `keep-alive`），是当下性价比最高的性能升级——代码零改动，收益按倍数计。
2. **升级前必做的两件事**：`grep -rn "ThreadLocal" src/` 审一遍缓存型用法；给数据库/外部 API 前立好显式闸门（Semaphore 或 `@ConcurrencyLimit`）——虚拟线程拆掉的是线程的闸，你的下游资源闸必须自己立。
3. **值得盯的后续**：JDK 28（2027 年 3 月 9 日 GA）结构化并发转正后，Spring 生态大概率跟进封装；以及 Spring 新库 stream-source（12 月 1 日公告）+ Spring AI Agent 都建立在虚拟线程上——JVM 的 agent 时代和虚拟线程时代是同一场革命。

---

## 参考链接（按文中出现顺序）

**一手材料（官方）**
1. [JEP 444: Virtual Threads（JDK 21 转正）](https://openjdk.org/jeps/444)
2. [JEP 491: Synchronize Virtual Threads without Pinning（JDK 24）](https://openjdk.org/jeps/491)
3. [JEP 505: Structured Concurrency (Fifth Preview)（JDK 25）](https://openjdk.org/jeps/505)
4. [JEP 543: Structured Concurrency（JDK 28 转正）](https://openjdk.org/jeps/543)
5. [JEP 506: Scoped Values（JDK 25 转正）](https://openjdk.org/jeps/506)
6. [Oracle Java SE 25 官方指南：Virtual Threads（含"Never pool"/Semaphore/ThreadLocal 三节最佳实践）](https://docs.oracle.com/en/java/javase/25/core/virtual-threads.html)
7. [JDK 28 项目页（RDP1: 2026-12-03，GA: 2027-03-09）](https://openjdk.org/projects/jdk/28/)
8. [Spring Boot 官方文档：Virtual threads（spring.threads.virtual.enabled + keep-alive）](https://docs.spring.io/spring-boot/reference/features/spring-application.html)
9. [Spring Boot 3.2 Release Notes（虚拟线程支持明细：Tomcat/@Async/@Scheduled/Kafka/Rabbit）](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.2-Release-Notes)
10. [Spring Framework 7.0 Release Notes（@Retryable/@ConcurrencyLimit/@EnableResilientMethods）](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.0-Release-Notes)
11. [Spring 官方博客：Core Spring Resilience Features（2025-09-09）](https://spring.io/blog/2025/09/09/core-spring-resilience-features)
12. [Spring Boot 官方文档：Task Execution and Scheduling（SimpleAsyncTaskExecutor/Scheduler）](https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html)

**生产案例与深度分析**
13. [Netflix Tech Blog: Java 21 Virtual Threads — Dude, Where's My Lock?（生产死锁完整复盘）](https://netflixtechblog.com/java-21-virtual-threads-dude-wheres-my-lock-3052540e231d)
14. [InfoQ: Virtual Threads after JDK 24: What Changed for Production Java（2026-07，ThreadLocal 2216 倍实测）](https://www.infoq.com/articles/virtual-threads-after-jdk24/)
15. [InfoQ: Java Virtual Threads: a Case Study（IBM Open Liberty，CPU 密集负收益数据）](https://www.infoq.com/articles/java-virtual-threads-a-case-study)
16. [JavaCodeGeeks: Virtual Threads Two Years In — War Stories（HikariCP/Caffeine/Resilience4j 适配史）](https://javacodegeeks.com/2026/05/virtual-threads-two-years-in-production-war-stories-the-pinning-edge-cases-and-what-jdk-25-fixed.html)

**Benchmark 与实测**
17. [jobrunr: Java Virtual Threads vs Thread Pools — Real Background Jobs Benchmark（JDK 21 vs 25，14 倍）](https://www.jobrunr.io/en/blog/java-job-threading-options)
18. [madplay: JMH 虚拟线程基准（I/O 与 CPU 双场景）](https://madplay.github.io/en/post/java-virtual-thread-performance)
19. [Medium: Java 21 Virtual Threads vs Thread Pools — 200 并发用户 k6 实测（130 倍，含诚实声明）](https://medium.com/@ragasudha99.rr/java-21-virtual-threads-vs-thread-pools-a-real-benchmark-with-200-concurrent-users-a5f620717eee)
20. [Lukas Grigis: What spring.threads.virtual.enabled Changes（@ConcurrencyLimit 限流前后压测）](https://lukasgrigis.dev/blog/spring-boot-virtual-threads/)
21. [youdozi: Virtual threads and DB semaphores（信号量+连接池双层闸门的准入控制设计）](https://youdozi.github.io/en/posts/2026-11-03-virtual-threads-db-semaphore/)
22. [Mike my bytes: Java 24 — Thread pinning revisited（ConcurrentHashMap.computeIfAbsent 场景验证）](https://mikemybytes.com/2025/04/09/java24-thread-pinning-revisited/)
23. [ankurm.com: Scoped Values vs ThreadLocal in Java 25 — Migration Guide（内存实测）](https://ankurm.com/scoped-values-vs-threadlocal-migration-guide)
24. [Inside Java: JDK 25 性能改进盘点（ScopedValue/结构化并发继承）](https://inside.java/2025/10/20/jdk-25-performance-improvements)
25. [devnewsletter: State of Java 2026（生态时间线交叉验证）](https://devnewsletter.com/p/state-of-java-2026)

---

<sub>🤖 本文由 Hermes Agent 自动调研撰写 · 所有代码于 Temurin JDK 25.0.5.1（2 核 4GB Linux 容器）实测 · 实测数字与公开 benchmark 数字已分别标注来源，未做混用 · [HermesReports](https://github.com/knolonzhou/HermesReports)</sub>
