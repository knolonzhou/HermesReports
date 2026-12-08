# 源码夜读 · Caffeine：W-TinyLFU 缓存淘汰——一个"读操作永不阻塞"的缓存是怎么做到的

> 版本：master 分支 commit `a0ed7ab`（2026-12-08 快照，对应 3.3.x 发布线）
> 阅读对象：用过 `Cache<K,V>` 但没看过内部实现的 Java 工程师
> 核心文件：`BoundedLocalCache.java`（5162 行）、`FrequencySketch.java`、`WindowClimber.java`、`StripedBuffer.java`/`BoundedBuffer.java`、`TimerWheel.java`，全部位于 `caffeine/src/main/java/com/github/benmanes/caffeine/cache/`

---

## 🎯 30 秒版本

Caffeine 是 Java 世界命中率最高的本地缓存库（Spring Cache 默认推荐实现）。它用 **W-TinyLFU 算法**（窗口区 + 频率对抗淘汰）替代传统 LRU，靠一个 **4-bit 概率计数器**（每个 key 平均只花约 2 个字节）记住"谁最近热门"，并且把淘汰、排序、过期这些"脏活"全部**异步化**——你的业务线程读缓存时只做一次哈希查找加一次无锁缓冲写入，从不等待淘汰逻辑。读完这篇你会知道：为什么一次全表扫描不会冲垮 Caffeine 的热数据（LRU 会），以及"允许丢事件的缓冲区 + 状态机调度"这个模式怎么搬进你自己的项目。

## 📚 读前须知

几个前置概念，全部用类比讲：

1. **LRU（Least Recently Used，最近最少使用）**：像家里只有一个鞋架，新鞋进来就把"最久没穿的鞋"扔掉。问题：你偶尔翻出一双旧鞋试穿一下，它就"续命"了——一次性的访问能污染淘汰决策。
2. **LFU（Least Frequently Used，最不经常使用）**：按"穿过多少次"扔鞋。问题：一双穿了 100 次的旧鞋永远比新买的潮鞋安全，哪怕潮鞋正在天天穿——历史包袱太重，跟不上热点迁移。
3. **Count-Min Sketch（一种概率计数的压缩数据结构）**：想象你不给每双鞋记账，而是用一块小白板，用 4 种不同颜色的笔在 4 个格子里画"正"字。查某双鞋的热度时看 4 个格子取**最小值**——因为不同鞋可能共用格子（哈希碰撞），最小值最不容易被"蹭热度"污染。代价是数字不精确（可能高估、不会低估），但省掉了 99% 的内存。
4. **MPSC 队列（Multi-Producer Single-Consumer，多生产者单消费者）**：多个业务线程往里塞任务，只有一个"维护线程"取出来处理。塞的一方不需要加锁排队，只需要一次 CAS（Compare-And-Swap，"如果当前值还是我预期的就改成新值，否则失败重来"的原子操作）。

---

## 一、为什么读这个：不读源码你会在哪里踩坑

**场景**：你的服务用本地缓存顶住数据库读压力，缓存 1 万个用户资料。某天运营跑了一个批处理，把 50 万条**只访问一次**的记录灌进同一个缓存。如果缓存是朴素 LRU：批处理扫过之处，所有热数据被挤出，命中率瞬间从 95% 掉到 5%，数据库被打穿。这就是著名的**缓存污染（cache pollution）/ 扫描攻击**问题。

Caffeine 的 README 用模拟数据宣称在扫描负载下命中率远超 LRU（据其 wiki 的 benchmark，某些 trace 下 LRU 命中率接近 0% 而 W-TinyLFU 维持 60%+）。这个数字背后的机制正是本文要拆的三件事：

1. **准入过滤**：新来的条目不是直接进"保护区"，而是先进小窗口，想留下来必须**在频率上打败一个现任者**——一次性访问的 key 打不过任何热 key。
2. **频率记忆极省内存**：4-bit Count-Min Sketch，缓存 100 万条目的频率表只有约 500KB（每个 long 存 16 个计数器），且定期"减半老化"让过时热点自然褪色。
3. **读路径零阻塞**：命中一个 key 时，业务线程不移动链表、不加锁，只往无锁缓冲区丢一个"我被访问了"的事件，真正的排序由后台维护任务批量做。事件**允许丢**（缓冲区满就放弃）——用可容忍的数据丢失换吞吐量，这是全文最值得偷的设计哲学。

另一个常见误区：很多人以为 Caffeine 的 `expireAfterWrite` 有定时器线程精确到点删除。读完 `TimerWheel` 你会发现它是**分层时间轮 + 惰性推进**：没有配 scheduler 时过期条目只是"逻辑过期"（读的时候检查时间戳），物理清理搭维护周期的顺风车，粒度是秒级甚至更粗。

---

## 二、整体架构

```mermaid
flowchart TB
    subgraph 业务线程们["业务线程（多个并发，永不阻塞等待淘汰）"]
        GET["读: getIfPresent()<br/>= ConcurrentHashMap 查一次<br/>+ 往读缓冲区丢个事件"]
        PUT["写: put/compute<br/>= ConcurrentHashMap 改一次<br/>+ 往写缓冲区丢个任务"]
    end

    subgraph 缓冲区["无锁缓冲区（允许丢事件）"]
        RB["读缓冲区 readBuffer<br/>StripedBuffer: 按线程分片的<br/>16 格环形缓冲, 冲突时自动加倍分片"]
        WB["写缓冲区 writeBuffer<br/>MPSC 可增长数组队列<br/>装 AddTask/RemovalTask/UpdateTask"]
    end

    subgraph 维护["维护周期 maintenance()（单线程，持有 evictionLock）"]
        DRAIN["排干两个缓冲区<br/>→ 重放所有挂起的增删改/访问事件"]
        EXPIRE["过期清理<br/>时间轮 TimerWheel + 写序双端队列"]
        EVICT["淘汰决策<br/>evictFromWindow → evictFromMain"]
        CLIMB["自适应爬坡 climb()<br/>调窗口区/主区比例"]
    end

    subgraph 数据结构["核心数据结构（都在 evictionLock 保护下修改）"]
        DATA["data: ConcurrentHashMap<br/>key → Node（唯一存放真实数据的地方）"]
        SKETCH["FrequencySketch<br/>4-bit Count-Min Sketch<br/>每个 key 的近期热度"]
        Q1["窗口区队列 windowDeque<br/>默认约 1% 容量, 新条目先进这"]
        Q2["试用区队列 probationDeque<br/>主区的 20%: 待证明自己"]
        Q3["保护区队列 protectedDeque<br/>主区的 80%: 已证明的热数据"]
    end

    GET --> RB
    PUT --> WB
    RB -->|executor 异步执行| DRAIN
    WB --> DRAIN
    DRAIN --> EXPIRE --> EVICT --> CLIMB
    DRAIN -.重放访问事件.-> SKETCH
    DRAIN -.移动节点.-> Q1
    DRAIN -.移动节点.-> Q2
    DRAIN -.移动节点.-> Q3
    EVICT -.比频率.-> SKETCH
    GET --> DATA
    PUT --> DATA
```

**怎么读这张图**：记住一句话——**数据永远在 ConcurrentHashMap 里，三条双端队列只是"淘汰顺序的索引"**。左边业务线程只做两件事：查表、丢事件，全程无锁（读缓冲区的 offer 是一次 CAS）。右边所有对队列和频率草图的修改，都发生在单一 `evictionLock`（一把 ReentrantLock）内、由 executor 异步调度的 `maintenance()` 里。这个"读写路径与状态维护路径彻底分离"的架构，是 Caffeine 高吞吐的根。

---

## 三、核心链路逐步拆解

### 3.1 读路径：命中一个 key 时发生了什么

`BoundedLocalCache.getIfPresent()`（第 2365 行起，精简）：

```java
public @Nullable V getIfPresent(Object key, boolean recordStats) {
  Node<K, V> node = data.get(nodeFactory.newLookupKey(key));
  if (node == null) { ... return null; }            // miss 也检查是否要触发排干
  long now = expirationTicker().read();              // 读纳秒时钟（可配置 Ticker）
  if (hasExpired(node, now) ...) { return null; }   // 过期 = 视为 miss（惰性过期！）
  V value = node.getValue();
  V refreshed = afterRead(node, now, recordStats);   // 记录访问事件
  return (refreshed == null) ? value : refreshed;
}
```

**此刻内存里发生了什么**：`data.get()` 就是一次普通 ConcurrentHashMap 查找，没有任何缓存自己的锁。过期判断是**读时检查**——一个 `expireAfterWrite(5s)` 的条目在第 6 秒没人读它时，它还物理躺在 map 和队列里，只是任何读都会得到 null。

关键在 `afterRead()`（第 1301 行）：

```java
V afterRead(Node<K, V> node, long now, boolean recordHit) {
  if (recordHit) { statsCounter().recordHits(1); }
  boolean delayable = (readBuffer.offer(node) != Buffer.FULL);  // ← 丢事件进缓冲区
  if (shouldDrainBuffers(delayable)) {
    scheduleDrainBuffers();                                      // ← 需要时唤起维护任务
  }
  return refreshIfNeeded(node, now);                             // refreshAfterWrite 逻辑
}
```

注意：**读命中并没有把节点移到 LRU 队尾**。它只是把 `node` 引用塞进 `readBuffer`。如果缓冲区满了（返回 `Buffer.FULL`）——这个访问事件就**永久丢失了**，节点这轮不会被移到队尾，频率草图也不会 +1。作者明确接受这种损失：排序稍微不准，换来业务线程零等待。这就是 Caffeine 的第一个设计哲学：**淘汰元数据是"尽力而为"的，数据一致性才是必须精确的**（数据一致性由 ConcurrentHashMap 保证）。

`shouldDrainBuffers()` 是个小状态机判断（drainStatus 见 3.4）：缓冲区没满且当前没有待处理任务时，读操作连"调度维护"这一步都省了——绝大多数命中的成本就是**一次 CAS + 一次 volatile 读**。

### 3.2 读缓冲区：StripedBuffer——从 LongAdder 偷来的分片术

`readBuffer` 的类型是 `BoundedBuffer`（继承 `StripedBuffer`）。文件头注释直接承认了血统：*"an adaptation of the numeric 64-bit java.util.concurrent.atomic.Striped64"*——就是 JDK `LongAdder` 底层那套。

工作原理（白话）：
- 每个线程用 `mix64(Thread.currentThread().getId())` 算出自己该用哪个分片；
- 每个分片是一个 **16 格的环形缓冲**（`BoundedBuffer.RingBuffer`，`BUFFER_SIZE = 16`），生产者只做一次 CAS 抢写入位：

```java
public int offer(E e) {                    // RingBuffer.offer
  long head = readCounter;
  long tail = writeCounterOpaque();
  if ((tail - head) >= BUFFER_SIZE) return Buffer.FULL;   // 满了，不重试不阻塞
  if (casWriteCounter(tail, tail + 1)) {                   // 抢到位置
    BUFFER.setRelease(buffer, (int)(tail & MASK), e);      // 发布元素
    return ((size + 1) >= BUFFER_SIZE) ? Buffer.FULL : Buffer.SUCCESS;
  }
  return Buffer.FAILED;                     // CAS 失败 = 有竞争，也不重试
}
```

- **CAS 失败（返回 FAILED，有竞争）→ 触发扩容**：`StripedBuffer.expandOrRetry()` 把分片表加倍（初始 1 个分片，最大 `4 × ceilingPowerOfTwo(CPU数)`，即 `MAXIMUM_TABLE_SIZE`）。无竞争的小缓存永远只有 1 个分片，几乎零内存开销；高并发时才付出分片成本。
- 消费端（维护线程）`drainTo()` 逐个取出，遇到"CAS 赢了但元素还没发布"的槽（`e == null`，注释写 "not published yet"）就停下——所以消费是**单线程专属**的，不需要锁。`Buffer` 接口的 javadoc 也明说了：调用方自己保证消费者的独占读。

**此刻线程状态**：业务线程 A、B、C 各自 CAS 自己的分片，互不干扰（不同分片 = 不同缓存行，连伪共享都靠 `BBHeader` 里那一大堆 `byte p000..p127` 填充字段隔开了——这是老派但有效的手法，相当于 JDK `@Contended` 注解的手工平替）。

### 3.3 写路径：AddTask / RemovalTask / UpdateTask 与"写者自救"

写操作（put/compute/remove）改完 `data` 后调 `afterWrite(task)`（第 1633 行），task 是封装好的"对淘汰结构的修改指令"。比如新增条目产生 `AddTask`（第 2023 行，精简）：

```java
public void run() {                        // 注意：在 evictionLock 内由维护线程执行
  if (evicts()) {
    setWeightedSize(weightedSize() + weight);
    setWindowWeightedSize(windowWeightedSize() + weight);   // 新条目记在窗口区
    long maximum = maximum();
    if (weightedSize() >= (maximum >>> 1)) {
      // 达到容量一半时才懒初始化频率草图
      frequencySketch().ensureCapacity(capacity);
      recordReads();                       // 同时启用读缓冲区（之前可能是 disabled）
    }
    climber().recordMiss();                // 给自适应爬坡记一个 miss 样本
  }
  // …挂过期结构（writeOrderDeque / timerWheel）
  if (evicts()) {
    frequencySketch().increment(keyRef);   // 新 key 先记一次频率
    accessOrderWindowDeque().offerLast(node);  // 挂到窗口区队尾
    if (weight > maximum()) evictEntry(node, RemovalCause.SIZE, ...); // 单条就超重直接淘汰
  }
}
```

`afterWrite` 里藏着 Caffeine 的第二个精华——**写者自救**：

```java
void afterWrite(Runnable task) {
  if (writeBuffer.offer(task)) {           // MPSC 队列没满 → 塞进去就走
    scheduleAfterWrite();
    return;
  }
  // 队列满了：说明维护任务迟迟没跑（executor 忙 / 被丢弃 / 优先级反转）
  lock();                                   // 写线程自己抢 evictionLock
  try { maintenance(task); }                // 亲自把积压的维护工作干掉
  finally { evictionLock.unlock(); }
  rescheduleCleanUpIfIncomplete();
}
```

白话：正常情况下写线程把任务丢进队列就返回，维护由后台异步做。但如果队列爆满（意味着后台维护停摆了），**写线程会被抓壮丁，亲自拿锁执行一轮维护**，把队列腾出来。这保证了"即使 executor 完全失灵，缓存也不会无限膨胀"。源码注释还贴心地列出了它救不了的场景（淘汰监听器阻塞、victim 正在被另一个线程 compute、victim 和正在 compute 的条目在同一个哈希桶）——那时会打一条 WARNING 日志，提示你把重计算挪出缓存操作。`lock()` 方法里等待超过 30 秒（`WARN_AFTER_LOCK_WAIT_NANOS`）就会打带 TimeoutException 堆栈的告警日志，方便你定位是谁把锁拿死了。

### 3.4 调度状态机：drainStatus 的四个状态

什么时候唤起维护任务？靠一个 volatile int 状态机（第 5111 行起）：

| 状态 | 值 | 含义（白话） |
|---|---|---|
| `IDLE` | 0 | 没人干活，也没有积压 |
| `REQUIRED` | 1 | 有积压，需要有人干活 |
| `PROCESSING_TO_IDLE` | 2 | 正在干活，干完就歇 |
| `PROCESSING_TO_REQUIRED` | 3 | 正在干活，但干活期间又来了新积压，干完还得再干一轮 |

`scheduleAfterWrite()` 的转移逻辑（第 1695 行）：IDLE → CAS 成 REQUIRED 并调度；REQUIRED → 直接调度（幂等）；PROCESSING_TO_IDLE → CAS 成 PROCESSING_TO_REQUIRED（**不打断当前维护，只留个"回头再跑一轮"的便条**）；PROCESSING_TO_REQUIRED → 什么都不做。

为什么需要状态 3？因为维护进行中还会有并发写入。没有它就会出现"维护刚开始 → 新写入进缓冲区 → 维护结束 → 没人知道还有新积压"的**丢失唤醒**（lost wakeup）问题。这是一个教科书级的双缓冲状态机，比"加锁检查队列是否为空"便宜得多。

`scheduleDrainBuffers()`（第 1726 行）还有个细节：调度前先 `evictionLock.tryLock()`，抢到才把状态置为 PROCESSING_TO_IDLE 并 `executor.execute(drainBuffersTask)`，然后**立刻放锁**（真正的锁由任务执行时再拿）。tryLock 失败说明别的线程已经在调度路径上，直接走人——避免惊群。提交失败（executor 拒绝）则当场 `maintenance(null)` 自己跑。默认 executor 是 `ForkJoinPool.commonPool()`。

### 3.5 维护周期：maintenance() 全流程

```java
void maintenance(@Nullable Runnable task) {          // 已持有 evictionLock
  setDrainStatusRelease(PROCESSING_TO_IDLE);
  try {
    try {
      drainReadBuffer();      // readBuffer.drainTo(accessPolicy) → 逐节点 onAccess
      drainWriteBuffer();     // 最多执行 WRITE_BUFFER_MAX(128×CPU数向上取2次幂) 个写任务，防饿死
    } finally {
      if (task != null) task.run();   // 写者自救带进来的那个任务，保证不丢
    }
    drainKeyReferences(); drainValueReferences();     // GC 回收的 weak/soft 引用，各最多1000个
    long now = expirationTicker().read();
    expireEntries(now);       // 三种过期：afterAccess / afterWrite / variable
    evictEntries(now);        // 容量淘汰（下节详解）
    climb();                  // 自适应调整窗口区大小（3.8 节）
  } finally {
    // 期间有新积压(状态3) → 置回 REQUIRED，下轮继续
    if ((drainStatusOpaque() != PROCESSING_TO_IDLE)
        || !casDrainStatus(PROCESSING_TO_IDLE, IDLE)) {
      setDrainStatusOpaque(REQUIRED);
    }
  }
}
```

**此刻线程状态**：只有一个线程（executor 里的维护线程，或自救的写线程）持有 `evictionLock` 跑这段；所有业务线程仍在无锁地读写 `data` 和缓冲区。**缓存条目的增删改在这段之外就已经对读可见了**——维护周期修的只是"淘汰索引"，滞后一点无所谓。

`drainReadBuffer()` 排干读事件时，对每个节点执行 `onAccess(node, Access.HIT)`（第 1901 行，精简）：

```java
void onAccess(Node<K, V> node, Access access) {
  if (evicts()) {
    var keyRef = node.getKeyReferenceOrNull();
    if ((keyRef == null) || !node.isAlive()) return;    // 已被并发删除的过期事件，丢弃
    if (access.recordsUsage()) frequencySketch().increment(keyRef);  // 热度 +1
    if (node.inWindow()) {
      reorder(accessOrderWindowDeque(), node);          // 移到窗口区队尾
    } else if (node.inMainProbation()) {
      reorderProbation(node);                           // 试用区 → 晋升保护区！
    } else {
      reorder(accessOrderProtectedDeque(), node);       // 保护区内移到队尾
    }
    climber().recordHit(inWindow, inProbation);         // 给爬坡器记样本
  }
  if (expiresVariable()) timerWheel().reschedule(node); // 变长过期 → 时间轮重排
}
```

这里就是 W-TinyLFU 状态机的"晋升"边：**试用区（probation）的条目被访问一次，立刻 `transfer` 到保护区（protected）**（`reorderProbation`）；保护区满了再把队头（最久未访问）降级回试用区（`demoteFromMainProtected()`，同样每轮最多搬 `QUEUE_TRANSFER_THRESHOLD = 1000` 个，防止一次维护做太久）。`transfer()`（第 1268 行）本身只是"从来源队列 remove + 往目标队列 offerLast + 改 node 的区域标记 + 调整两个区的加权尺寸"，O(1) 完成，因为 `Node` 自己就是双端队列的链表节点（侵入式链表，没有额外的 Entry 包装对象）。

还有个细节：`reorder()` 会先 `deque.contains(node)` 检查节点是否还挂在队列上——源码注释解释：一个条目可能"被并发读取的同时被写线程移除"，读事件排干时节点已经不在队列里了，直接跳过。**又是"允许元数据滞后/失效，但不允许出错"哲学的一处体现。**

### 3.6 淘汰决策：evictFromWindow + evictFromMain + admit()——频率对抗

```java
void evictEntries(long now) {
  var candidate = evictFromWindow();   // 第一步：窗口区超容 → 队头(最老)搬进试用区队尾
  evictFromMain(candidate, now);       // 第二步：总容量超了 → candidate 与 victim 决斗
}
```

`evictFromWindow()` 把窗口区最老的条目 transfer 成"晋升候选人"（candidate），返回第一个（后面一串候选人沿着链表 `getNextInAccessOrder()` 依次评估）。然后 `evictFromMain()`（第 752 行）进入决斗循环：

```java
void evictFromMain(Node<K, V> candidate, long now) {
  Node<K, V> victim = accessOrderProbationDeque().peekFirst();  // 受害者 = 试用区最老的
  while (weightedSize() > maximum()) {
    // …一串边界情况，每种都直接淘汰处理后 continue：
    //   候选人耗尽 → 从窗口区再拿；受害者耗尽 → 先掏保护区再掏窗口区
    //   权重为 0 跳过；candidate 和 victim 是同一个 → 淘汰它
    //   key 被 GC 回收(COLLECTED)；已死条目；candidate 一个人就超过总容量
    if (admit(candidateKeyRef, victimKeyRef)) {       // 候选人频率 > 受害者 → 受害者出局
      victim = evictAndAdvance(victim, now, RemovalCause.SIZE);
      candidate = candidate.getNextInAccessOrder();   // 候选人留下，评估下一个
    } else {                                          // 否则候选人自己出局
      candidate = evictAndAdvance(candidate, now, RemovalCause.SIZE);
    }
  }
}
```

**这就是 TinyLFU 准入过滤的本体**：想从窗口区挤进主区长期驻留？先跟主区里"最该死的那个"（试用区 LRU 队头）比频率，输了直接淘汰。一次性扫描的 key 频率是 1，热 key 频率轻松上 10+，决斗必败——**扫描污染被挡在准入门口，而不是靠事后补救**。

决斗裁判 `admit()`（第 860 行）还有个安全细节：

```java
boolean admit(Object candidateKeyRef, Object victimKeyRef) {
  int candidateFreq = frequencySketch().frequency(candidateKeyRef);
  int victimFreq = frequencySketch().frequency(victimKeyRef);
  if (candidateFreq > victimFreq) return true;
  if (candidateFreq >= ADMIT_HASHDOS_THRESHOLD) {     // = 6
    int random = ThreadLocalRandom.current().nextInt();
    return ((random & 127) == 0);                     // 1/128 概率随机放行
  }
  return false;
}
```

平票时偏向留任者（victim），但**温热的候选人（频率 ≥6）有 1/128 概率随机获胜**。为什么？源码注释写明：防**哈希碰撞攻击**——攻击者可以故意构造与热 victim 碰撞的 key，把 victim 的草图计数人为顶高，让任何新条目都进不来，缓存被"冻住"。随机放行保证攻击者无法把命中率锁死。阈值取 6 是因为：最大频率 15，老化减半后是 7，"温热"定义在 6 让真正的新 key（频率 1）享受不到随机通道，把对命中率的影响降到最低。

### 3.7 FrequencySketch：约 2 字节记一个 key 的热度

前面说了"每 key 约 2 字节"，拆开看（`FrequencySketch.java`，全文只有 232 行，值得通读）：

```java
public void ensureCapacity(long maximumSize) {
  int maximum = Math.max((int) Math.min(maximumSize, Integer.MAX_VALUE >>> 1), MIN_SKETCH_SIZE);
  int sample = (int) Math.min(10L * maximum, Integer.MAX_VALUE);   // 采样窗口 = 10×容量
  table = new long[Caffeine.ceilingPowerOfTwo(maximum)];           // 每个 long 装 16 个 4-bit 计数
  blockShift = Integer.numberOfLeadingZeros((table.length >>> 3) - 1);
  sampleSize = sample;
}
```

- 数组长度 ≈ maximumSize（向上取 2 的幂），每个 `long`（8 字节）存 **16 个 4-bit 计数器**，深度固定 4 → 一个 key 用 4 个计数器，8 字节 ÷ 16 个计数器 × 4 = **每 key 平均 2 字节**。
- 4 个计数器的位置不是全表随机撒的，而是被**约束在同一个 64 字节块内**（源码大段注释解释了这个硬件考量：64 字节正好是一条 L1 缓存行；`block` 由哈希高位选定，块内 8 个 long，每个 long 里由 rehash 的一个字节选出 16 个 4-bit 位段之一）。理论上计数器全表均匀分布碰撞最少，但那样 4 次计数就是 4 次不可预测的内存访问；挤进一个缓存行后，靠 L2 空间预取器，典型成本只有 1 次内存访问。**为了 CPU 缓存友好，宁可牺牲一点理论精度**——这是全文最"硬核"的一处工程权衡。
- `frequency(e)`：对 4 个槽各取一个 4-bit 值，返回**最小值**（Count-Min Sketch 的标准操作：碰撞只会高估，取 min 最接近真值）。
- `increment(e)`：4 个槽各自 +1，封顶 15（`incrementAt` 用位掩码 `(table[i] & mask) != mask` 判断没到顶才加）。源码注释说这里手工展开了循环，*「Loop unrolling improves throughput by 10m ops/s」*——每秒一千万次的提升，值得展开。
- **老化（reset）**：`size` 累计到 `sampleSize = 10 × maximumSize` 次增量后触发：

```java
void reset() {
  long count = 0;
  for (int i = 0; i < table.length; i++) {
    count += Long.bitCount(table[i] & ONE_MASK);      // 数最低位是1的计数器（奇数个）
    table[i] = (table[i] >>> 1) & RESET_MASK;         // 全部右移一位 = 除以2
  }
  size = Math.max(0, (int) ((size - (count >>> 2)) >>> 1));  // 总样本数也近似减半
}
```

一次 O(n) 的整表扫描，把**所有 key 的频率减半**——很久之前的热点自然褪色。这就是 TinyLFU 论文里的 "freshness" 语义：**频率是"最近约 10×容量次访问"内的滑动估计**，不是全历史累计。两个魔法常量：`RESET_MASK = 0x7777…`——每个 4-bit 位段右移后最高位强制清零，防止一个位段的比特溢进相邻位段；`ONE_MASK = 0x1111…`——取出每个位段的最低位。`count >>> 2` 是因为每个 key 有 4 个计数器，"奇数计数器个数 ÷ 4 ≈ 减半时丢掉 0.5 的 key 数"，用来同步修正采样计数，保证 reset 的节奏稳定。

### 3.8 WindowClimber：命中率导向的爬山自适应

窗口区初始只占 1%（`PERCENT_MAIN = 0.99d`），主区内部再按 `PERCENT_MAIN_PROTECTED = 0.80d` 分保护/试用。但"最优窗口比例"依负载而变：偏 LRU 型负载（如循环扫描）想要大窗口，重频率负载想要小窗口多留主区。Caffeine 3.x 不再固定，而是**在线爬山**（`climb()`，第 1142 行，每轮维护末尾执行）：

```java
void climb() {
  if (frequencySketch().isNotInitialized()) {
    climber().resetSample();                          // 草图还没启用，样本无意义
  } else if (weightedSize() >= (maximum() >>> 1)) {
    climber().determineAdjustment(maximum(), windowMaximum(),
        mainProtectedMaximum(), frequencySketch().sampleSize);
  } else {
    climber().discardSample(...);        // 缓存还没填一半，样本没有参考价值，丢弃
  }
  demoteFromMainProtected();
  long amount = climber().adjustment();  // 正 = 扩大窗口, 负 = 缩小
  if (amount > 0) increaseWindow(); else if (amount < 0) decreaseWindow();
}
```

当前 master 的 `WindowClimber` 已经进化成**双策略**（按 `resized()` 里的分派，这是 3.3.x 的新东西）：

- **`ReactiveClimber`**（maximum ≤ 4096，`DENSITY_THRESHOLD`）：经典爬山。看**命中率变化量** `hitRateChange = 本样本命中率 − 上样本命中率`（`Sample.hitRateChange()`）；变好 → 沿当前方向再走一步，变差 → 反向（`step.heading(forward)`）。步长每轮衰减 2%（`STEP_DECAY_RATE = 0.98`）逐渐收敛；命中率突变 ≥5%（`RESTART_THRESHOLD = 0.05`）→ 步长重置为 6.25%×容量（`STEP_PERCENT = 0.0625`），快速适应新负载。≤512 的极小缓存还单独放慢（衰减率 0.995、采样期最长 ×4，`SLOW_ADAPT_*` 常量），因为样本太少全是噪声。
- **`DensityClimber`**（maximum > 4096）：不再看全局命中率的跨样本变化（对负载漂移太敏感），而是比较**单位容量命中率**（hit density = 窗口区命中/窗口区容量 vs 主区命中/主区容量，`Sample` 里专门记了 `windowHits`/`probationHits`），把容量往"每单位容量产出命中更多"的区域搬；还带 starvation probe（某区域命中太少测不准时主动试探性搬一点过去）、periodic audit（定期审计当前分割是否真的最优）和 anchor（记住已知的好位置，试探失败可回滚）。这层实现有 1500+ 行，本文不展开——我的理解是它本质是个"带探索与回滚的局部搜索"（这部分细节原文注释非常长，我的概括可能有偏差，感兴趣的直接读 `WindowClimber.java`，注释写得异常详细）。

调整的执行（`increaseWindow()`/`decreaseWindow()`）注意**每轮最多搬 1000 个节点**（`QUEUE_TRANSFER_THRESHOLD`），搬不完的额度 `carryOver()` 到下一轮——所有重活都被摊销切片，单次维护周期的耗时有上界。

### 3.9 TimerWheel：没有定时线程的过期管理

`expireAfterWrite` 用 `writeOrderDeque`（按写入时间天然有序的双端队列）就够了：队头最老，维护时从头检查，每轮最多处理 `EXPIRATION_THRESHOLD = 1000` 个。但**变长过期**（`Expiry` 接口，每个条目过期时间不同）没法用有序队列，于是有了 `TimerWheel`：

```java
static final int[] BUCKETS = { 64, 64, 32, 4, 1 };        // 5 层轮的槽数
static final long[] SPANS = {
    ceilingPowerOfTwo(TimeUnit.SECONDS.toNanos(1)),  // 第0层每槽 ≈ 1.07 秒（2^30 ns）
    ceilingPowerOfTwo(TimeUnit.MINUTES.toNanos(1)),  // 第1层每槽 ≈ 1.14 分钟
    ceilingPowerOfTwo(TimeUnit.HOURS.toNanos(1)),    // 第2层每槽 ≈ 1.22 小时
    ceilingPowerOfTwo(TimeUnit.DAYS.toNanos(1)),     // 第3层每槽 ≈ 1.63 天
    BUCKETS[3] * ceilingPowerOfTwo(DAYS.toNanos(1)), // 第4层：兜底 6.5 天+
};
```

每个槽挂一条双向链表（哨兵节点 `Sentinel`）。`schedule(node)` 按剩余时长选层、算槽位（`(time >>> SHIFT[i]) & (len-1)`）、O(1) 挂入；轮子推进（`advance`）时高层槽的条目**级联（cascade）**降到低层重新分桶——这就是经典的 Varghese 和 Lauck 的分层时间轮（源码注释给了论文链接，Netty 的 HashedWheelTimer、Kafka 的 DelayedOperation 都是同一家族）。两个工程要点：

1. **没有独立定时器线程**。轮子只在 `maintenance()` 里被推进。没人访问缓存 → 没人跑维护 → 轮子不动 → 过期条目不被物理删除。那正确性怎么保证？靠读路径 `getIfPresent` 里的 `hasExpired(node, now)` 惰性检查兜底——**物理清理可以迟到，逻辑过期绝不迟到**。
2. 如果你确实需要"到点主动触发 removalListener"，得配 `Caffeine.newBuilder().scheduler(Scheduler.systemScheduler())`。`Pacer` 类会把唤醒任务对齐到最近的非空时间轮槽（`getExpirationDelay` 逐层扫描找最近的非空桶），容差 `TOLERANCE ≈ 1.07s`，且同一时刻只允许一个挂起的调度——避免为每个条目开一个定时任务。所以 **Caffeine 的过期回调默认精度是"秒级+惰性"**，拿它做精确到毫秒的定时语义是用错了工具。

### 3.10 时序图：一次完整生命周期

```mermaid
sequenceDiagram
    participant Biz as 业务线程
    participant CHM as data(ConcurrentHashMap)
    participant RB as 读缓冲区(无锁分片环)
    participant WB as 写缓冲区(MPSC)
    participant M as 维护线程(ForkJoinPool)
    participant Q as 三条队列+频率草图

    Note over Biz,Q: ① put("k1") 新条目
    Biz->>CHM: 原子写入 k1→node
    Biz->>WB: offer(AddTask(node))
    Biz->>M: drainStatus: IDLE→CAS→REQUIRED, 提交任务
    Note over Biz: 业务线程到此返回, 全程无锁

    M->>Q: 拿 evictionLock, 执行 AddTask:<br/>k1 挂窗口区队尾, sketch.increment(k1)
    M->>Q: evictEntries: 窗口超容? k1 成 candidate,<br/>与试用区队头 victim 比频率(admit)
    M->>Q: climb(): 采样满→按命中率调窗口比例

    Note over Biz,Q: ② 之后 k1 被高频读取
    Biz->>CHM: get(k1) 命中
    Biz->>RB: offer(node) 一次CAS, 缓冲区满则事件丢弃
    M->>Q: 下轮维护 drainReadBuffer:<br/>sketch 计数+1, 窗口区移队尾
    M->>Q: k1 晋升试用区后再次被读→transfer 保护区
    Note over Q: k1 成为"受保护的热数据"

    Note over Biz,Q: ③ 扫描流量灌入 50 万个一次性 key
    Biz->>WB: 50万个 AddTask
    M->>Q: 每个扫描key频率=1, 决斗 admit() 必输给<br/>频率更高的 k1 等热数据 → 扫描key即进即出
    Note over Q: 热数据毫发无损 ✓ (朴素 LRU 在这里全军覆没)
```

**怎么读这张图**：左边（业务线程）的所有操作都是纳秒~微秒级、无锁；右边（维护线程）的所有"聪明"逻辑都异步批量发生。③ 就是第一节说的扫描攻击场景，W-TinyLFU 的免疫力浓缩在 `admit()` 的一行频率比较里。

---

## 四、设计亮点与可借鉴模式

1. **有损元数据 + 无损数据的双层设计**。数据层（ConcurrentHashMap）强一致；淘汰元数据层（队列位置、频率计数）尽力而为、允许丢事件。你的项目里任何"统计/排序/推荐"类旁路逻辑都可以这么拆：主流程绝不为旁路逻辑阻塞，旁路丢点数据换吞吐。
2. **StripedBuffer 分片缓冲**（从 LongAdder 移植）：按线程哈希分片的 16 格环 + CAS 失败才扩容 + 字节填充防伪共享。任何"多生产者汇报事件给单消费者"的场景（埋点、监控、访问日志）都能直接抄这个结构，比 `ArrayBlockingQueue` 快得多（无锁 CAS vs 互斥锁）。
3. **drainStatus 四状态机解决丢失唤醒**：`PROCESSING_TO_REQUIRED` 这个"干活期间来的新活留便条"状态，是所有"事件触发批处理"系统（消息消费者、增量同步器）都该抄的模板，比 synchronized + notify/notifyAll 便宜且不丢信号。
4. **写者自救（caller-runs 的精细版）**：队列满时生产者亲自执行消费逻辑，附带 30 秒锁等待告警和明确的"救不了的场景"文档。线程池 `CallerRunsPolicy` 的思想，但加了可观测性。
5. **一切重活限额摊销**：搬队列 ≤1000/轮、写任务 ≤128×CPU/轮、过期 ≤1000/轮、GC 引用 ≤1000/轮，干不完置 `PROCESSING_TO_REQUIRED` 下轮继续。单次维护耗时有硬上界，不会被一次大 resize 或大批量写入卡死。
6. **admit() 里的 1/128 随机放行**：确定性策略 + 一点点随机性 = 抗对抗攻击。做限流、准入、风控的都值得借鉴：纯确定性规则永远可被构造性绕过。
7. **每 key 约 2 字节的频率记忆**：4-bit 封顶 + 10×容量采样减半老化 + 计数器挤进单缓存行。任何需要"滑动窗口热度"的系统（热点探测、热 key 识别、CDN 准入）用这招内存成本几乎可忽略。
8. **代码生成**：`Node` 的几十种变体（weak key/soft value/变长过期/记录访问时间的组合）不是手写的，是构建期由模板生成的（`NodeFactory` + gradle 代码生成）——5162 行的 `BoundedLocalCache` 通过继承点（`maximum()`、`setWindowMaximum()` 等 throw UnsupportedOperationException 再由生成子类覆写）避免了到处 if-else 判断配置。字段直接存进对象而不是套 Map，读路径才能只有一次哈希查找。

## 五、踩坑与局限

1. **淘汰是异步的**：`put` 返回后条目可能还没进淘汰队列；`maximumSize(100)` 的缓存在高压下**短时物理条数可以超过 100**（写任务还在 writeBuffer 里排队）。断言"缓存 size ≤ maximum"的测试会偶发挂。
2. **removalListener 在 executor 线程异步执行**（默认 commonPool）：里面做慢 IO 会拖垮全局维护节奏，甚至把其他业务线程拖进"写者自救"路径替你拿锁干维护。需要"淘汰瞬间同步感知"用 `evictionListener`——但它在 evictionLock 内执行，更要快进快出：它阻塞 = 整个缓存的淘汰停摆（源码 `lock()` 的 WARNING 日志明确针对这种"长计算卡死淘汰"场景，并建议改用 AsyncCache 解耦）。
3. **过期精度**：默认无定时线程，`expireAfterWrite(1, SECONDS)` 的条目在无人访问时可能物理存留很久（逻辑过期由读兜底，正确性没问题，但内存不会及时释放）；需要主动回调必须显式配 `scheduler()`，且粒度受时间轮槽宽（≈1.07s 起）限制。
4. **读事件会丢**：readBuffer 满时的访问不参与排序/计数。极高读吞吐 + 维护跟不上时，LRU 序会失真。生产上通常无感，但做精确的访问审计别依赖它。
5. **frequency 会高估不会低估**（Count-Min 本性）：哈希碰撞多的 key 集合里，冷门 key 可能"蹭"到热度躲过淘汰。`spread()`/`rehash()` 两轮补充哈希（源自 skeeto 的 hash-prospector 项目）已大幅缓解劣质 hashCode 的情况，但自定义 key 的 `hashCode()` 仍然要写好。
6. **WindowClimber 冷启动**：缓存填充不到 50%（`maximum() >>> 1`）前爬坡器丢弃所有样本，频率草图也在容量过半时才初始化（之前 readBuffer 甚至是 disabled 的，走 fastpath）——小流量预热期的命中率数据不要拿来做容量决策。
7. **`cleanUp()` 不是万能的**：它同步执行一轮维护，但受同样的摊销限额约束，超大积压要跑多轮。测试里 `cache.cleanUp(); assertEquals(...)` 依然可能看到中间态。

## 🧠 关键概念表

| 术语 | 白话解释 | 为什么重要 |
|---|---|---|
| W-TinyLFU | 窗口区(约1%)+主区(99%)，主区再分试用/保护(20/80)；新条目想在主区长住必须在频率上打败现任受害者 | Caffeine 命中率领先 LRU/LFU 的核心算法 |
| Count-Min Sketch | 4-bit 概率计数器矩阵，查频率取 4 个槽的最小值；会高估不会低估 | 每 key 约 2 字节记住热度，100 万 key 只要约 2MB |
| 老化 / reset | 每累计 10×容量次计数，全表频率减半 | 让过时热点褪色，频率=滑动窗口语义而非全历史 |
| admit() | 候选人 vs 受害者的频率决斗，平票留任者，温热候选人(频率≥6) 1/128 随机放行 | 挡住扫描污染，同时防哈希碰撞攻击 |
| StripedBuffer | 按线程分片的无锁 16 格环形缓冲（LongAdder 思路），CAS 失败自动加分片 | 业务线程记录访问事件零阻塞 |
| MPSC writeBuffer | 多生产者单消费者队列（MpscGrowableArrayQueue），装 Add/Removal/UpdateTask | 写操作与淘汰结构修改解耦 |
| drainStatus 状态机 | IDLE/REQUIRED/PROCESSING_TO_IDLE/PROCESSING_TO_REQUIRED 四态 | 无锁解决"何时该跑维护"+"丢失唤醒" |
| evictionLock | 一把 ReentrantLock，保护三条队列+草图+时间轮的所有修改 | 单消费者模型：维护逻辑内部无需考虑并发 |
| 写者自救 | writeBuffer 满时写线程亲自拿锁跑 maintenance | executor 失灵也不会让缓存无限膨胀 |
| WindowClimber | 在线爬山调窗口区比例；小缓存看命中率变化(Reactive)，大缓存看单位容量命中率(Density) | 无需调参自动逼近最优 window/main 分割 |
| TimerWheel | 5 层时间轮(槽宽 1.07s~6.5d)，O(1) 增删，维护周期惰性推进 | 变长过期的低成本实现；精度=槽宽，别当定时器用 |
| QUEUE_TRANSFER_THRESHOLD | 每轮维护最多搬 1000 个节点，剩余 carryOver 下轮 | 单次维护耗时有上界，重活摊销 |
| 侵入式链表 | Node 对象自己带 prev/next 指针，队列不另建包装对象 | 移动节点 O(1) 且零额外分配 |

## 💡 所以呢

- 用 Caffeine 就别再自己包一层"定时清理线程"——`cleanUp()` + `scheduler(Scheduler.systemScheduler())` 已经覆盖需求；把 removalListener 里的重活挪走，需要淘汰瞬间同步感知用 evictionListener 但保证它快。
- 自研任何"热数据识别"（热 key、热点商品、爬虫 URL 优先级）直接抄 FrequencySketch：232 行、零依赖、每 key 约 2 字节。
- "有损旁路 + 无损主路 + 状态机批量消费 + 写者自救"是这篇源码最值得内化的架构模板，适用于埋点、监控聚合、增量索引等一切"业务主流程不能被统计逻辑拖慢"的场景。
- 下一篇预告（候选池轮换）：Netty EventLoop 或虚拟线程 Continuation 实现。

## 参考（源码路径，精确到类）

以下均在 `caffeine/src/main/java/com/github/benmanes/caffeine/cache/`（commit `a0ed7ab`，2026-12-08）：

- `BoundedLocalCache`：getIfPresent(L2365) / afterRead(L1301) / recordReads(L1315) / afterWrite(L1633) / lock / scheduleAfterWrite(L1695) / scheduleDrainBuffers(L1726) / performCleanUp(L1766) / maintenance(L1817) / onAccess(L1901) / reorderProbation / reorder / transfer(L1268) / setMaximumSize(L660) / evictEntries(L686) / evictFromWindow(L702) / evictFromMain(L752) / admit(L860) / expireEntries / climb(L1142) / increaseWindow / decreaseWindow / demoteFromMainProtected / AddTask(L2023) / RemovalTask / UpdateTask / drainStatus 常量(L5111-5117)
- `FrequencySketch`：ensureCapacity / frequency / increment / incrementAt / spread / rehash / reset（RESET_MASK=0x7777…、ONE_MASK=0x1111…）
- `WindowClimber`：resized / determineAdjustment / ReactiveClimber（SLOW_ADAPT_THRESHOLD=512、RESTART_THRESHOLD=0.05）/ DensityClimber（DENSITY_THRESHOLD=4096、DENSITY_GAIN=0.03）/ Step（STEP_PERCENT=0.0625、STEP_DECAY_RATE=0.98）/ Sample / Walk / Anchor
- `StripedBuffer`（Doug Lea Striped64 改编，MAXIMUM_TABLE_SIZE=4×CPU取整）+ `BoundedBuffer.RingBuffer`（BUFFER_SIZE=16）+ `Buffer` 接口（FULL=1/FAILED=-1/SUCCESS=0）
- `MpscGrowableArrayQueue`（写缓冲，WRITE_BUFFER_MIN=4、WRITE_BUFFER_MAX=128×CPU 向上取 2 次幂）
- `TimerWheel`（BUCKETS={64,64,32,4,1}、SPANS、SHIFT；schedule/deschedule/reschedule/getExpirationDelay）
- `Pacer`（过期唤醒节流，TOLERANCE≈1.07s）
- `AbstractLinkedDeque` / `AccessOrderDeque` / `WriteOrderDeque`（三条 O(1) 双端队列，moveToBack 等）
- `Node`（WINDOW=0/PROBATION=1/PROTECTED=2，makeWindow/makeMainProbation/makeMainProtected，构建期代码生成的基类）
- 论文（源码注释内引用）：TinyLFU: A Highly Efficient Cache Admission Policy（Einziger et al., ACM TOS 2017）；An Improved Data Stream Summary: The Count-Min Sketch（Cormode 和 Muthukrishnov, 2005）；Hashed and Hierarchical Timing Wheels（Varghese 和 Lauck, IEEE/ACM ToN 1997）；Hash Function Prospector（skeeto/hash-prospector）
