# 源码夜读：Netty 的 NioEventLoop——一个线程如何同时伺候上万个连接

> 项目：Netty（github.com/netty/netty，4.2.x 主干 `4.2.23.Final-SNAPSHOT`，commit `31c6f39`，2026-12-22 快照）
> 模块：EventLoop 主循环全链路——`SingleThreadIoEventLoop.run()` → `NioIoHandler` 的 select 循环 → `SelectedSelectionKeySet` 数组化偷梁换柱 → 空轮询 bug 自愈 → 读路径自适应缓冲区 → 写路径 `ChannelOutboundBuffer` 三段链表与水位背压。
> 本文所有代码片段均来自上述 commit 的真实源码，文件路径在文末参考区精确到类。

## 🎯 30 秒版本

Netty 高性能的核心是一个叫 EventLoop（事件循环）的东西：**一个线程 + 一个操作系统的"多路复用器"（Selector）+ 一个任务队列**，循环干三件事——问内核"哪些连接有数据了？"、处理这些连接的读写、执行塞进队列的异步任务。所有 IO 逻辑和业务 Handler 都跑在这同一个线程上，所以**永远不需要加锁**；Netty 为了把这个循环榨到极致，用 Unsafe 反射把 JDK Selector 内部的 HashSet 偷换成数组、用三态 CAS 状态机省掉多余的 wakeup 系统调用、内置了 JDK epoll 空轮询 bug 的自动重建 Selector 疗法。读懂它，你就懂了 Redis、RocketMQ、Dubbo、gRPC-Java 底下那层网络引擎的运转方式。

## 📚 读前须知

开始之前，三个前置概念，全部用类比讲：

**1. IO 多路复用（Selector）**。传统 BIO 服务器是"一个连接配一个保安"：连接没数据，保安（线程）也傻站着。Selector 是"一个监控室"：把 1 万个连接（Channel）的"文件描述符"（fd，操作系统给每个打开的 socket 发的编号，可以理解为连接的身份证号）登记到监控室，保安只需要盯一面墙——`selector.select()` 阻塞等待，内核（Linux 上是 epoll）一旦发现有连接可读/可写，就把这些连接的"登记卡片"（SelectionKey）放进"就绪篮子"（selectedKeys 集合）并返回。Netty 的 EventLoop 就是这个保安。

**2. Reactor 模式**。"事件驱动 + 分发"：监控室发现事件（连接可读），把事件分发给对应的处理器（Handler 链）。Netty 是主从 Reactor：boss EventLoop 只负责 accept 新连接，worker EventLoop 负责已建立连接的读写。

**3. 无锁串行化设计**。这是 Netty 最反直觉的一点：一个 Channel 从注册到关闭，**所有操作都被扔到同一个 EventLoop 线程上执行**。别的线程调 `channel.write()` 时，实际是把一个 Runnable 塞进这个 EventLoop 的任务队列（MPSC 队列，多生产者单消费者无锁队列），由 EventLoop 线程稍后代跑。好处：Channel 内部状态（readPending、flushedEntry 指针等）全是普通字段，不需要 volatile 之外的任何同步，`if (eventLoop.inEventLoop())` 是贯穿全代码库的口头禅。代价：一个 Handler 里写了阻塞调用，整个线程上的几千个连接全被拖住——这是 Netty 第一大坑，后面细讲。

## 为什么读这个：不读源码你会在哪里踩坑

日常用 Netty（或者用基于 Netty 的框架）时，有几类经典事故，根源全在主循环的实现细节里：

- **"我的 Handler 里调了个 RPC，整个服务卡死"**——因为你阻塞了 EventLoop，同线程几千个连接集体失联。读了源码你才知道 `runAllTasks` 的时间片、`select` 的阻塞时机，明白这个线程有多"金贵"。
- **"客户端偶发 CPU 100%，重启就好"**——JDK epoll 空轮询 bug，Netty 有自动疗法（重建 Selector），但阈值参数你得知道（`io.netty.selectorAutoRebuildThreshold`，默认 512 次）。
- **"内存涨到 OOM，堆里全是 ByteBuf"**——对端读得慢，你写得快，写缓冲堆积。不理解 `ChannelOutboundBuffer` 的高低水位和 `isWritable()`，你就不会做背压。
- **"小消息吞吐低、大消息延迟高"**——读路径的 `AdaptiveRecvByteBufAllocator` 在动态调缓冲区大小，"涨 4 格、缩 1 格、缩之前还要犹豫一次"，不懂这个策略就调不对参数。

这些坑的解药都在同一份源码里。下面开始拆。

## 整体架构：一个线程的一天

```mermaid
flowchart TD
    A["SingleThreadIoEventLoop.run()<br/>【一个线程的死循环，直到优雅关闭】"] --> B["runIo() → NioIoHandler.run()<br/>第一步：处理 IO 事件"]
    B --> B1["selectStrategy 判断：<br/>任务队列有活吗？"]
    B1 -->|"有任务"| B2["selectNow() 非阻塞扫一眼<br/>有 IO 事件就顺手收，没有立刻回去干任务"]
    B1 -->|"没任务"| B3["select(超时时间) 阻塞等待<br/>超时 = 下一个定时任务的到期时间"]
    B2 --> C["processSelectedKeys()<br/>遍历'就绪篮子'（被偷换成数组的那个）"]
    B3 --> C
    C --> D["每个就绪 key → registration.handle(readyOps)<br/>→ AbstractNioUnsafe.handle()"]
    D --> D1["OP_ACCEPT/OP_READ → read()<br/>循环读 socket 直到'自适应分配器'喊停"]
    D --> D2["OP_WRITE → forceFlush()<br/>把写缓冲里的欠账刷进内核"]
    D --> D3["OP_CONNECT → finishConnect()<br/>非阻塞连接的收尾"]
    D1 --> E["fireChannelRead(byteBuf)<br/>数据沿 Handler 链（pipeline）向后传"]
    A --> F["runAllTasks(时间片)<br/>第二步：执行任务队列，默认最多 100ms~1s"]
    F --> F1["MPSC 无锁队列里的 Runnable：<br/>别的线程提交的 write/close/schedule"]
    F --> F2["到期定时任务先从优先队列搬进来"]
    E --> A
    F1 --> A
```

**怎么读这张图**：整个 EventLoop 就是 `run()` 里的一个大 `do-while`：先 `runIo()`（问内核+处理就绪事件），再 `runAllTasks(时间片)`（清任务队列），然后回到开头。上半环是 IO，下半环是任务，一个线程轮流伺候两边，谁也不能无限霸占——这就是"公平性"的全部来源。注意图上没有任何"锁"字样的节点，因为这条线程上的所有状态天然单线程访问。

对应源码，主循环本体在 `SingleThreadIoEventLoop.run()`：

```java
@Override
protected void run() {
    assert inEventLoop();
    ioHandler.initialize();
    boolean preparedToDestroy = false;
    do {
        final int ioRatio = this.ioRatio;
        final long taskQuantumNs;
        activeIoTimeNanos = -1;
        runIo();                                    // ① 处理 IO
        if (ioRatio == 100 || activeIoTimeNanos == -1) {
            taskQuantumNs = maxTaskProcessingQuantumNs;  // 默认任务时间片
        } else {
            long quantum = Math.min(maxTaskProcessingQuantumNs,
                activeIoTimeNanos * (100 - ioRatio) / ioRatio);
            ...
        }
        ...
        runAllTasks(taskQuantumNs);                 // ② 执行任务（限时）
    } while (!confirmShutdown() && !canSuspend());
}
```

4.2 里这段比老版本多了个细节：`ioRatio`（IO 与任务的时间配比，默认 100）现在会**根据上一轮 IO 实际耗时**动态算任务时间片——IO 花了 1ms、ioRatio 设 50，那任务最多跑 1ms 就得回去看 IO。默认 100 表示不做配比，只受 `maxTaskProcessingQuantumNs` 上限约束（默认 `max(100ms, min(1000ms, 系统属性))`）。

## 核心链路逐步拆解

### 第 0 步：Channel 如何"入驻"监控室（注册链路）

一切从 `bootstrap.bind()` / `connect()` 开始。`AbstractChannel.AbstractUnsafe.register()`：

```java
AbstractChannel.this.eventLoop = eventLoop;   // 绑定终身归属：这条 Channel 从此属于这个 EventLoop
if (eventLoop.inEventLoop()) {
    register0(promise);                       // 已经在自己线程上：直接干
} else {
    eventLoop.execute(new Runnable() {        // 别人的线程：打包成任务扔进队列
        public void run() { register0(promise); }
    });
}
```

**此刻内存里发生了什么**：如果调用方是 main 线程，这里只是把一个匿名 Runnable 压进目标 EventLoop 的 MPSC 队列（一次 CAS 入队，无锁），main 线程立刻返回。真正的注册稍后由 EventLoop 线程执行——**这就是"无锁串行化"的第一现场**：不是不允许你从外部调，而是外部调用一律变成"代办事项"。

`register0` 走到 `AbstractNioChannel.doRegister()`，最终到 `NioIoHandler.register()`：

```java
public IoRegistration register(IoHandle handle) throws Exception {
    NioIoHandle nioHandle = nioHandle(handle);
    NioIoOps ops = NioIoOps.NONE;                 // 注意：初始关注事件是 0（什么都不关注）
    for (;;) {
        try {
            IoRegistration registration =
                new DefaultNioRegistration(executor, nioHandle, ops, unwrappedSelector());
            handle.registered();
            return registration;
        } catch (CancelledKeyException e) {
            if (!selected) {
                selectNow();                       // JDK 会缓存已 cancel 的 key，强制 select 一次清缓存
                selected = true;
            } else { throw e; }
        }
    }
}
```

`DefaultNioRegistration` 构造器里干的就是那句教科书式的 `javaChannel().register(selector, 0, this)`——把 socket fd 登记进 Selector，**把自己（registration）挂在 SelectionKey 的 attachment（附件）上**。以后事件就绪时，从 key 上取回 attachment 就能直达 Channel，不用查任何 Map。

**为什么初始 interestOps 是 0（NONE）？** 注册和"开始关心读事件"是两件事：先落户（register），等 `channelActive` 或用户调 `read()` 时再 `doBeginRead()` → `addAndSubmit(readOps)` → `key.interestOps(OP_READ)`。分两步是为了让 pipeline 初始化完成前不会收到读事件。

顺带说线程分配：`MultithreadEventExecutorGroup.next()` 用轮询选择器挑 EventLoop，`DefaultEventExecutorChooserFactory` 里若线程数是 2 的幂就用 `idx.getAndIncrement() & length - 1`（位运算取模，比 `%` 快），否则用 AtomicLong 计数器——连"轮询"这种小地方都做了 2 的幂特化。

### 第 1 步：偷梁换柱——用 Unsafe 把 JDK 的 selectedKeys 换成数组

这是 Netty 最"黑客"的一段代码，在 `NioIoHandler.openSelector()`：

```java
final SelectedSelectionKeySet selectedKeySet = new SelectedSelectionKeySet();
// JDK 9+：用 sun.misc.Unsafe 直接按字段偏移量写内存
long selectedKeysFieldOffset = PlatformDependent.objectFieldOffset(selectedKeysField);
long publicSelectedKeysFieldOffset = PlatformDependent.objectFieldOffset(publicSelectedKeysField);
if (selectedKeysFieldOffset != -1 && publicSelectedKeysFieldOffset != -1) {
    PlatformDependent.putObject(unwrappedSelector, selectedKeysFieldOffset, selectedKeySet);
    PlatformDependent.putObject(unwrappedSelector, publicSelectedKeysFieldOffset, selectedKeySet);
    return null;
}
// 兜底：普通反射 setAccessible + Field.set
```

**这几行在干嘛**：JDK 的 `SelectorImpl` 内部有两个私有字段 `selectedKeys` 和 `publicSelectedKeys`，类型是 `HashSet<SelectionKey>`。epoll 每次发现就绪 fd，就往这个 HashSet 里 `add()`。Netty 构造了一个自己的 `SelectedSelectionKeySet extends AbstractSet`，用 Unsafe **按内存偏移量直接覆写**这两个字段的引用——因为 HashSet 是 `Set` 接口的实现，JDK 内部代码只面向 `Set` 编程，被换了实现也浑然不觉。

被换上去的实现有多简单？一个裸数组：

```java
final class SelectedSelectionKeySet extends AbstractSet<SelectionKey> {
    SelectionKey[] keys;   // 初始 1024，满了翻倍
    int size;
    @Override
    public boolean add(SelectionKey o) {
        if (o == null) return false;
        if (size == keys.length) increaseCapacity();
        keys[size++] = o;  // 就这一行：数组尾部追加
        return true;
    }
    @Override
    public boolean remove(Object o) { return false; }  // 不支持删除（根本不需要）
}
```

**收益账**：HashSet 的 `add` 要算 hashCode、定位桶、可能扩容 rehash，还产生 `HashMap.Node` 垃圾对象；数组追加是一次边界检查 + 一次赋值。select 是每轮循环必经之路，就绪 key 可能成千上万，这里省下的 CPU 和 GC 压力非常可观。同时遍历时也从 `Iterator.next()` 的哈希桶游走变成了纯数组顺序扫描（缓存友好，CPU 预取能生效）。

处理侧配合 `processSelectedKeysOptimized()`：

```java
for (int i = 0; i < selectedKeys.size; ++i) {
    final SelectionKey k = selectedKeys.keys[i];
    selectedKeys.keys[i] = null;   // 置空，让已关闭 Channel 的 key 能被 GC（issue #2363）
    processSelectedKey(k);
    ++handled;
    if (needsToSelectAgain) { selectedKeys.reset(i + 1); selectAgain(); i = -1; }
}
```

注意 `keys[i] = null` 这行：数组是复用的，不清空的话已关闭 Channel 的 SelectionKey 会被数组一直引用着无法回收——Netty 的 issue 追踪编号都写在注释里（#2363），这类细节是十年生产打磨的痕迹。

### 第 2 步：select 循环——什么时候敢睡、睡多久

`NioIoHandler.run()` 每轮先问策略：

```java
switch (selectStrategy.calculateStrategy(selectNowSupplier, !context.canBlock())) {
    case SelectStrategy.CONTINUE: ... return 0;
    case SelectStrategy.SELECT:
        select(context);   // 真正可能阻塞的地方
}
```

`DefaultSelectStrategy` 只有一行逻辑：`hasTasks ? selectSupplier.get() : SelectStrategy.SELECT`——**任务队列里有活，就只做一次非阻塞的 `selectNow()`（顺手收割已就绪的 IO，但绝不睡觉）；没活才允许进入阻塞 select**。`canBlock()` 的判断在 `SingleThreadIoEventLoop` 里：`!hasTasks() && !hasScheduledTasks() && !canSuspend()`。

阻塞多久？看 `select(IoHandlerContext runner)`：

```java
long delayNanos = runner.delayNanos(currentTimeNanos);  // 下一个定时任务还有多久到期
// 没有定时任务 → 无限期阻塞等 IO；有 → 睡到它到期为止
```

**这是定时任务和 IO 事件共用一个线程还能互相不误事的关键**：`eventLoop.schedule(task, 30, SECONDS)` 放进一个按到期时间排序的优先队列（`scheduledTaskQueue`），select 的超时时间永远取"最近一个定时任务的剩余延迟"。内核要么给你 IO 事件把你叫醒，要么到点把你叫醒——一个线程同时伺候 IO 和定时器，零额外线程。

超时换算还有个抠细节的函数 `millisBeforeDeadline()`，注释写得明明白白：向上取整时加 995,000 纳秒的偏置，保证只有 deadline 距现在小于 5 微秒才会算出 0——如果按四舍五入，"还有 0.4ms 到期"会算出 timeout=0，事件循环就会陷入 `selectNow()` 空转烧 CPU 直到 deadline 到达。

### 第 3 步：wakeup 三态状态机——省掉一次系统调用都是赚

外部线程往队列塞了任务，怎么叫醒正在 `select()` 里睡觉的 EventLoop？老版 Netty 直接 `selector.wakeup()`（本质是往 JDK 内部的 wakeup 管道/eventfd 写一个字节，是实打实的系统调用）。4.2 的 `NioIoHandler` 用一个 AtomicInteger 三态机把它省了大半：

```java
private static final int AWAKE = 0;            // 循环醒着
private static final int SELECTING = 1;        // 已宣布"我要睡了"
private static final int WAKEUP_REQUESTED = 2; // 有人喊过它，欠一次唤醒

@Override
public void wakeup() {
    if (!executor.isExecutorThread(Thread.currentThread())
            && wakeupState.get() != WAKEUP_REQUESTED
            && wakeupState.getAndSet(WAKEUP_REQUESTED) == SELECTING) {
        selector.wakeup();   // 只有"它真的在睡 且 没人喊过"才付系统调用的钱
    }
}
```

三个条件缺一不可：① 调用者不是 EventLoop 自己（自己醒着不需要叫醒自己）；② 状态不是已经 `WAKEUP_REQUESTED`（一百个线程同时提交任务，只有第一个真正 `wakeup()`，其余 99 个只是白捡一次 CAS 失败/短路——**惊群去重**）；③ CAS 前一刻状态是 `SELECTING`（如果它本来就醒着在跑任务，压根不用叫，它自然会看到队列里的新任务）。

`select()` 那头也有镜像的严谨：进睡前先 `wakeupState.compareAndSet(AWAKE, SELECTING)`"发布公告"，然后**再检查一次队列**（`canBlockUntilNextDeadline()`），睡醒后 `finally` 里 `wakeupState.lazySet(AWAKE)`。这套"先发布意图、再复查队列"的顺序是经典的双重检查模式，堵死"任务在宣布 SELECTING 和真正阻塞之间被塞进来却没人叫醒"的竞态窗口。任务队列那头还有 `WAKEUP_TASK` 哨兵对象配合：`wakeup(inEventLoop)` 时往 MPSC 队列 offer 一个哑任务，让阻塞在队列上的实现也能醒。

### 第 4 步：空轮询 bug 自愈——JDK 病了，Netty 自己开药

Linux JDK 有个著名 bug（源码注释直接甩了 JDK-6427854、JDK-6527572 和 netty#203 三个链接）：epoll 在特定条件下 `select()` 会立刻返回 0 个就绪 key，既不阻塞也不给事件——EventLoop 变成死循环空转，CPU 直接 100%。JDK 至今没有根治。Netty 的疗法是**计数 + 换器官**：

```java
long time = System.nanoTime();
if (time - TimeUnit.MILLISECONDS.toNanos(timeoutMillis) >= currentTimeNanos) {
    selectCnt = 1;                       // 老实睡满了超时时间：正常，计数清零
} else if (SELECTOR_AUTO_REBUILD_THRESHOLD > 0
        && selectCnt >= SELECTOR_AUTO_REBUILD_THRESHOLD) {  // 默认 512
    selector = selectRebuildSelector(selectCnt);   // 连续 512 次秒回：有病，重建 Selector
    selectCnt = 1;
    break;
}
```

判断标准很朴素：你说要睡 timeoutMillis，结果几乎没睡就醒了，还没有任何就绪 key——记一次"过早返回"。连续 512 次（`io.netty.selectorAutoRebuildThreshold` 可调）就触发 `rebuildSelector0()`：new 一个新 Selector，把旧 Selector 上所有 SelectionKey 逐个 `handle.register(newSelector)` 迁移过去（保留 interestOps），关掉旧的。**此刻内存里**：几千个 fd 重新登记到新 epoll 实例，Channel 对象、pipeline、用户状态完全不动——只换了"监控室的墙"。日志会打一行 `Migrated N channel(s) to the new Selector`，生产上看到这行就知道撞上空轮询 bug 了，但服务已经自愈。

`selectRebuildSelector` 被拆成独立小方法，注释说明是为了控制主方法体积、别把不该内联的分支拖累 JIT 内联决策——性能敏感代码连方法拆分都在为 JIT 着想。

### 第 5 步：读路径——一次 OP_READ 到底读多少

就绪 key 的分发很短，`processSelectedKey` 从 attachment 拿回 registration，调 `AbstractNioUnsafe.handle(readyOps)`：

```java
if (nioReadyOps.contains(NioIoOps.CONNECT)) {
    removeAndSubmit(NioIoOps.CONNECT);   // 先摘掉 CONNECT 关注，否则 select 永远立刻返回（#924）
    unsafe().finishConnect();
}
if (nioReadyOps.contains(NioIoOps.WRITE)) {
    forceFlush();                        // 先写后读：把欠账刷出去能释放内存
}
if (nioReadyOps.contains(NioIoOps.READ_AND_ACCEPT) || nioReadyOps.equals(NioIoOps.NONE)) {
    read();                              // NONE 也调 read()：绕开另一个 JDK bug 导致的自旋
}
```

字节流的 `NioByteUnsafe.read()`（`AbstractNioByteChannel`）是个 do-while：

```java
do {
    byteBuf = allocHandle.allocate(allocator);          // 按"预测大小"申请 ByteBuf
    allocHandle.lastBytesRead(doReadBytes(byteBuf));     // 真的去 socket 读一次
    if (allocHandle.lastBytesRead() <= 0) {              // 读到 0 或 -1：没货了/对端关了
        byteBuf.release();
        close = allocHandle.lastBytesRead() < 0;         // -1 = EOF
        break;
    }
    allocHandle.incMessagesRead(1);
    readPending = false;
    pipeline.fireChannelRead(byteBuf);                   // 数据交给 Handler 链，所有权移交
    byteBuf = null;
} while (allocHandle.continueReading());                 // 要不要再读一轮？
allocHandle.readComplete();
pipeline.fireChannelReadComplete();
```

**每次 read() 时内存里的状态**：EventLoop 线程持有全部局部变量；`allocHandle` 是每 Channel 一个的预测器句柄；每读满一个 ByteBuf 就立刻 `fireChannelRead` 交出去（不等全读完），所以下游 Handler 处理第一包时第二包可能还在内核缓冲区——流水线化。`fireChannelRead` 内部沿 pipeline 找下一个关心 `MASK_CHANNEL_READ` 的 context（`ChannelHandlerMask` 是位掩码，跳过不相关 Handler，也是性能细节），如果目标 context 绑了别的 executor 且不在其线程上，会再包一层任务扔过去——线程模型在传播事件时依然守恒。

**什么时候停**？`continueReading()`：`config.isAutoRead() && maybeMoreDataSupplier.get() && totalMessages < maxMessagePerRead`。默认 `maxMessagesPerRead=16`，即一次 OP_READ 最多读 16 轮就交还控制权给主循环——**防止一个大流量连接饿死同线程的其他连接**。读完若 `!readPending && !autoRead` 则 `removeReadOp()` 摘掉 OP_READ 关注（手动读模式的背压入口）。

**预测多大**？`AdaptiveRecvByteBufAllocator` 委托给 `AdaptiveCalculator`（4.2 抽出来的公共类）：

```java
public void record(int size) {
    if (size >= nextSize) {                       // 上次把缓冲区读满了：可能还有货
        index = min(index + INDEX_INCREMENT, maxIndex);   // 一步涨 4 格（激进）
        nextSize = ...; decreaseNow = false;
        return;
    }
    int smallerIndex = max(index - INDEX_DECREMENT, minIndex);  // 一格 = 小 16 字节或减半档
    ...
    if (size > shrinkThreshold) { decreaseNow = false; }        // 用了 smaller 档的 75% 以上：别缩
    else if (decreaseNow) { index = smallerIndex; ... }         // 连续两次都很空：才真缩 1 格
    else { decreaseNow = true; }                                // 第一次空：先记一笔，按兵不动
}
```

尺寸档位表 `SIZE_TABLE`：512 字节以下每 16 字节一档，之后 512→1024→2048…翻倍。默认区间 [64B, 64KB]，初始 1KB。**涨 4 格、缩 1 格、缩前还要连续两次确认**——典型的 AIMD 变体（加性增乘性减思想），对"流量突然变大"反应快（几个来回就涨到 64KB），对"偶尔一次小包"不敏感（不会抖动缩容）。这个策略你可以直接偷去任何需要动态调 buffer 的场景。

### 第 6 步：写路径——ChannelOutboundBuffer 三段链表与水位背压

写方向是另一个世界：`channel.write(msg)` **并不写 socket**，只是入队；`flush()` 才真正下发。队列就是 `ChannelOutboundBuffer`，一个用三个指针切分的手写单链表：

```java
// Entry(flushedEntry) --> ... Entry(unflushedEntry) --> ... Entry(tailEntry)
private Entry flushedEntry;    // 已 flush、等着写进内核的段头
private Entry unflushedEntry;  // 已 write、还没 flush 的段头
private Entry tailEntry;       // 链表尾
private int flushed;           // 待写出条数
private volatile long totalPendingSize;  // 待写字节总数（CAS 更新）
```

`write()` 尾部追加 Entry（对象池 `Recycler` 复用，减少 GC）；`addFlush()` 不移动任何节点，只把 `flushedEntry` 指针指到 `unflushedEntry` 处——**O(1) 划分"该写的"和"还没让写的"**。`totalPendingSize` 每次增删都过高低水位检查：

```java
private void setUnwritable(boolean invokeLater) {
    for (;;) {
        final int oldValue = unwritable;
        final int newValue = oldValue | 1;
        if (UNWRITABLE_UPDATER.compareAndSet(this, oldValue, newValue)) {
            if (oldValue == 0) fireChannelWritabilityChanged(invokeLater);  // 只有跨越边界才通知
            break;
        }
    }
}
```

超过高水位（默认 64KB，`WRITE_BUFFER_WATER_MARK`）→ `unwritable` 置位 → `channel.isWritable()` 变 false → 触发 `channelWritabilityChanged` 事件回调你的 Handler。**这是 Netty 给应用层的背压信号**：正确姿势是在这个回调里停止 `write()`（或干脆 `setAutoRead(false)` 反压对端），而不是无脑写等 OOM。`unwritable` 是个 int 位掩码，多个原因（用户主动、水位、close 中）各占一位，全部清零才算恢复可写。

真正刷进内核在 `AbstractNioByteChannel.doWrite()`：

```java
int writeSpinCount = config().getWriteSpinCount();   // 默认 16
do {
    Object msg = in.current();
    if (msg == null) { clearOpWrite(); return; }     // 全写完：摘掉 OP_WRITE 关注
    writeSpinCount -= doWriteInternal(in, msg);      // 返回值 0/1/SNDBUF_FULL 扣减配额
} while (writeSpinCount > 0);
incompleteWrite(writeSpinCount < 0);
```

**为什么不能一次写完**：socket 是非阻塞的，内核发送缓冲区满了 `write()` 会返回 0 字节（`WRITE_STATUS_SNDBUF_FULL`）。16 次自旋配额用完还没写完，`incompleteWrite(true)` 调 `setOpWrite()` 把 OP_WRITE 加进 interestOps——**从此 epoll 会盯着"发送缓冲区有空位"这件事**，空位一出现，下一轮 select 就绪，`handle()` 里的 `forceFlush()` 接着写。写操作就这样被切成跨多轮事件循环的异步状态机，全程不阻塞线程。配额没用完但被时间片打断的分支则更滑头：清掉 OP_WRITE，直接 `eventLoop().execute(flushTask)` 给自己排个队下轮继续——不依赖内核事件，省一次 epoll 注册变更。

服务端 accept 也走同一套读路径，只是 `NioMessageUnsafe.read()` 里 `doReadMessages(readBuf)` 调 `SocketUtils.accept()`，每个新 socket 包成一个 `NioSocketChannel` 塞进**复用的 ArrayList**（readBuf 是实例字段，不每轮新建），然后 `fireChannelRead(child)`——`ServerBootstrapAcceptor` 这个内置 Handler 接住它，`child.pipeline().addLast(childHandler)`、设 childOptions，最后 `childGroup.next().register(child)` 把新连接轮询分给某个 worker EventLoop，从此新连接的生死荣辱都归那条线程。

### 第 7 步：任务执行——runAllTasks 的 64 次一查表

IO 处理完，主循环来到 `runAllTasks(taskQuantumNs)`（`SingleThreadEventExecutor`）：

```java
fetchFromScheduledTaskQueue(taskQueue);   // 先把到期的定时任务从优先队列搬进普通队列
Runnable task = pollTask();               // poll 时自动跳过 WAKEUP_TASK 哨兵
final long deadline = timeoutNanos > 0 ? getCurrentTimeNanos() + timeoutNanos : 0;
long runTasks = 0;
for (;;) {
    safeExecute(task);                    // 包 try-catch，一个任务炸了不连累循环
    runTasks++;
    if ((runTasks & 0x3F) == 0) {         // 每 64 个任务才看一次表
        lastExecutionTime = getCurrentTimeNanos();
        if (lastExecutionTime >= deadline) break;
    }
    task = pollTask();
    if (task == null) break;              // 队列空了
}
```

`System.nanoTime()` 一次要几十纳秒，任务本身可能只要几纳秒，每个任务都查表的话计时开销反超执行开销——`(runTasks & 0x3F) == 0` 位运算摊薄到 64 个任务查一次，注释还自嘲 "XXX: Hard-coded value"。定时任务的搬运（`fetchFromScheduledTaskQueue`）从优先队列逐个 `poll` 到期任务塞进 MPSC 队列，塞不下就放回原队列返回 false 下轮再试——两个队列分工明确：**优先队列只有 EventLoop 线程碰（免同步），MPSC 队列才是多线程入口**。

任务队列本体 `newTaskQueue0()`：`PlatformDependent.newMpscQueue()`——JCTools 的多生产者单消费者无锁环形队列，入队 CAS、出队纯读。老版基类默认还是 `LinkedBlockingQueue`（双端加锁），`SingleThreadIoEventLoop` 覆写成 MPSC 并注明"This event loop never calls takeTask()"——因为 IO 循环永远用 poll+select 配合，从不阻塞在队列上，所以不需要 BlockingQueue 语义，白捡无锁性能。

### 全链路时序图：一次外部线程 write 的旅程

```mermaid
sequenceDiagram
    participant Biz as 业务线程<br/>(非 EventLoop)
    participant Q as MPSC 任务队列
    participant Loop as EventLoop 线程<br/>(select 循环)
    participant K as 内核 (epoll+socket)
    participant P as pipeline (Handler 链)

    Biz->>Q: channel.writeAndFlush(msg)<br/>入队 write 任务 + wakeup 三态机判断
    Note over Biz,Q: 业务线程立即返回，拿着 ChannelFuture
    Loop->>Q: runAllTasks() poll 到 write 任务
    Loop->>Loop: msg 入 ChannelOutboundBuffer<br/>totalPendingSize CAS 增加，查水位
    Loop->>K: flush → doWrite() socket.write()<br/>最多自旋 16 次
    alt 内核发送缓冲区满
        Loop->>K: setOpWrite() 注册 OP_WRITE 关注
        K-->>Loop: 下轮 select：缓冲区有空位，OP_WRITE 就绪
        Loop->>K: forceFlush() 继续写剩余 Entry
    end
    Loop->>Loop: Entry.remove() 递减 pendingSize<br/>低于低水位 → 恢复 writable
    Loop->>P: promise.setSuccess() → 通知 writeAndFlush 的 Future
    K-->>Loop: 对端回数据，OP_READ 就绪
    Loop->>K: read() do-while 读 socket
    Loop->>P: fireChannelRead(byteBuf) 沿链传播
    P->>Q: (若 Handler 又提交任务) 回到队列
```

**怎么读这张图**：左半边是"外部世界"（业务线程只能往队列扔任务），右半边是"EventLoop 的自留地"（IO、pipeline、缓冲区全在这条线程上无锁运转）。队列是唯一的交汇点——记住这个图，你就永远不会写出"在 Handler 里同步等另一个 EventLoop 结果"的死锁代码。

### 第 8 步：循环的免疫系统——异常怎么才不会杀死 EventLoop

一个跑着几千连接的线程，最怕的是"炸一次全完蛋"。Netty 在每一层都埋了缓冲垫：

- **单个 Handler 抛异常**：事件沿 pipeline 传播时每个 invoke 都包在 try-catch 里，异常被转成 `fireExceptionCaught` 继续沿链传播，由你的 `exceptionCaught()` 接住——循环毫发无损。
- **单个任务抛异常**：`runAllTasks` 里用的是 `safeExecute(task)` 而不是裸 `task.run()`，Throwable 被吃掉记日志，下一个任务照常跑。
- **select 本身抛 IOException**：`NioIoHandler.run()` 的处理是三连——`rebuildSelector0()`（Selector 可能坏了，换新的）、`handleLoopException(e)`、返回 0 继续下一轮。而 `handleLoopException` 的实现简单粗暴到令人安心：

```java
private static void handleLoopException(Throwable t) {
    logger.warn("Unexpected exception in the selector loop.", t);
    // Prevent possible consecutive immediate failures that lead to
    // excessive CPU consumption.
    try {
        Thread.sleep(1000);
    } catch (InterruptedException e) {
        // Ignore.
    }
}
```

睡 1 秒。如果异常是持续性的（比如 fd 耗尽），不睡的话循环会以每秒几万次的频率失败-重试，日志刷爆、CPU 打满；睡 1 秒把故障态的开销钉死在"每秒一次告警"。**兜底逻辑的第一原则：宁可慢，不可疯。**

- **线程级兜底**：`run()` 外层还有 `doStartThread` 时的 uncaughtExceptionHandler，真到了 Thread 死掉的地步，`SingleThreadEventExecutor` 的状态机会记录并让 `terminationFuture` 收敛，不会无声无息地留下"活着的 Channel 尸体"。

### 一条连接的一生（把前面所有步骤串起来）

最后用一次完整的生命周期把散落的细节串成线：

1. **出生**：boss EventLoop 的 select 返回 OP_ACCEPT → `NioMessageUnsafe.read()` accept 出 `SocketChannel` → 包成 `NioSocketChannel` → `ServerBootstrapAcceptor.channelRead` 给它装好 childHandler → 轮询选中一个 worker EventLoop → `register()` 任务入队。
2. **落户**：worker 线程执行 `register0` → fd 注册进 Selector（interestOps=0，attachment=registration）→ `fireChannelRegistered` → `channelActive` → `autoRead` 触发 `doBeginRead()` → interestOps 加上 OP_READ。**此刻起这条连接正式"入住监控室"。**
3. **日常**：对端来数据 → epoll 报告 OP_READ → `NioByteUnsafe.read()` do-while 读最多 16 轮、缓冲区按 AIMD 自适应 → `fireChannelRead` 沿 Handler 链解码、业务处理 → 业务 `writeAndFlush` → Entry 入 `ChannelOutboundBuffer` → `doWrite` 自旋写内核，写不完挂 OP_WRITE 等下轮。
4. **衰老**：对端 FIN → `doReadBytes` 返回 -1 → `readPending=false` → `closeOnRead` → `close()` 任务 → 摘 SelectionKey、关闭 fd、flush 剩余缓冲或 fail 掉未完成的 promise → `fireChannelInactive` → Entry 归还对象池。**它占用的内存回到池里，等下一条连接复用。**

全程只有第 1 步的 register 跨了一次线程（boss→worker 的任务队列），之后生老病死都在同一条 worker 线程上无锁完成——这就是"一个线程伺候上万连接"的完整答案：**不是线程多快，而是每个字节的工作都从不切换线程、从不加锁、从不新建可省的对象。**

## 设计亮点与可借鉴模式

1. **"偷换 JDK 内部数据结构"的极限优化**：用 Unsafe 字段偏移覆写把 HashSet 换成数组。启示：**热路径上的数据结构选型值得下狠手**，但 Netty 同时做了完整降级链（Unsafe 失败→反射→放弃优化用原版），优化永远不能以脆弱性为代价。你的系统里那些"每秒百万次的 HashMap.put"，是不是也可以换成数组/环形缓冲？

2. **三态 CAS 省系统调用**：`AWAKE/SELECTING/WAKEUP_REQUESTED` 状态机把"N 个线程同时唤醒"合并成一次 `selector.wakeup()`，且"先发布 SELECTING 再复查队列"堵死竞态。任何"生产者叫醒消费者"的场景（线程池、事件总线）都可以抄这套模式：**叫醒是贵的，先确认对方真在睡、且没人已经叫过**。

3. **带病运行的自愈设计**：空轮询 bug 的"计数→重建"疗法，不指望上游修复，不崩溃不告警轰炸，自动换器官继续跑。分布式系统里对"依赖方有已知 bug"的防御，这就是范本。

4. **AIMD 式自适应缓冲**：涨 4 格缩 1 格、缩前二次确认，对突发宽容、对抖动免疫。适用于一切"猜下一次要读多少/分配多大"的场景。

5. **时间片摊薄计时成本**：64 个任务查一次 nanoTime、超时预算 `max(100ms, 1s 内可配)` 防止任务队列饿死 IO。任何"单线程跑两类工作"的循环（IO+任务、批处理+心跳）都需要这种显式的公平性预算。

6. **O(1) 的 flush 语义**：write/flush 分离 + 三指针划分，flush 只是移一个指针。你的消息系统如果有"攒批发送"需求，这个"入队不动、指针划界"的结构比每批新建 List 优雅得多。

## 踩坑与局限

- **EventLoop 上禁止阻塞**：源码里没有魔法，`safeExecute` 只是 try-catch，你的 Handler 睡 1 秒 = 这条线程上所有连接睡 1 秒。阻塞操作必须 `addBusinessGroup`（独立的 `DefaultEventLoopGroup`）或扔业务线程池。判断法：任何可能超过微秒级的调用都不配出现在 Handler 里。
- **背压不是自动的**：高水位只是把 `isWritable()` 变 false、发个事件，**write 本身不会被拒绝**，无脑写照样 OOM。必须自己检查 `isWritable()` 或监听 `channelWritabilityChanged`。
- **maxMessagesPerRead 的双刃剑**：默认 16 轮防饿死，但单连接大流量场景会多绕几圈 select（每圈有微秒级开销），可调大；反之调小可降低单连接对其他连接的延迟干扰。
- **Selector 重建不是免费的**：几万个 fd 重新注册有毫秒级停顿，空轮询频繁触发的环境（某些旧内核+旧 JDK 组合）应升级环境而不是无限调大阈值。
- **4.2 的架构变动**：老的 `NioEventLoop` 类已标 `@Deprecated`，IO 能力被抽成 `IoHandler` 接口（`NioIoHandler`/`EpollIoHandler`/`IoUringIoHandler`），事件循环只认接口。读网上旧文章时注意 `NioEventLoop.run()` 里的 select 逻辑如今住在 `NioIoHandler` 里；`ioRatio` 语义也变了（默认 100 = 不做 IO/任务配比，与 4.1 的默认 50 不同）。

## 💡 所以呢：读完这篇你该带走什么

1. **检查你的 Netty Handler 有没有阻塞调用**。数据库查询、HTTP 调用、`future.get()`、大 JSON 同步解析——只要可能出现，就挪到独立业务线程池（`channelRead` 里 `bizExecutor.submit(...)`），处理完再 `ctx.writeAndFlush`。这是 Netty 应用第一性能军规，现在你从源码层面知道了为什么：那个线程同时背着上千条连接的 select 循环。
2. **写路径必查 `isWritable()`**。任何"生产者不停 write"的场景（推送、转发、日志上报），加一个 `channelWritabilityChanged` 监听做暂停/恢复；不做背压的 Netty 应用迟早 OOM，而且 OOM 前堆里全是你的 `ChannelOutboundBuffer$Entry`。
3. **调参速查**：CPU 空转怀疑空轮询 → 看日志有没有 "Migrated N channel(s) to the new Selector"，调 `io.netty.selectorAutoRebuildThreshold`；大流量单连接吞吐不够 → 调大 `maxMessagesPerRead` 和 `WRITE_BUFFER_HIGH_WATER_MARK`；任务被 IO 饿死 → 设 `ioRatio=50` 恢复按 IO 耗时配比。
4. **偷设计，不只偷 Netty**：三态 wakeup 状态机（省系统调用的惊群去重）、AIMD 缓冲预测、"入队不动+指针划界"的批处理链表、"64 个一查表"的摊薄计时、`handleLoopException` 睡 1 秒的防疯兜底——这五个模式全部可以原样搬进你自己的事件循环/任务框架，跟 Java 还是 Go 无关。
5. **下次面试被问"Netty 为什么快"**，别背八股。讲三件事：串行无锁（inEventLoop 检查+MPSC 队列）、select 细节抠到数组化（Unsafe 偷换 HashSet）、以及它对 JDK bug 的自愈（空轮询重建 Selector）。这三件事每一件都有源码行号可查。

## 🧠 关键概念表

| 术语 | 白话解释 | 为什么重要 |
|---|---|---|
| EventLoop | 一条死循环线程：select→处理IO→跑任务→循环 | Netty 的心脏，一切并发模型的原点 |
| Selector | 操作系统的"多路复用器"，一个线程盯一万个 fd | 高并发的物理基础（Linux 上是 epoll） |
| SelectionKey | fd 在 Selector 里的"登记卡片"，带 interestOps（关注啥）和 readyOps（就绪了啥） | attachment 挂 registration，事件直达 Channel 零查表 |
| SelectedSelectionKeySet | Netty 用 Unsafe 偷换进 JDK 的数组版"就绪篮子" | add O(1) 无哈希无垃圾，热路径优化的典范 |
| MPSC 队列 | 多生产者单消费者无锁队列，外部线程→EventLoop 的唯一入口 | 入队 CAS、出队无同步，任务提交的快车道 |
| WAKEUP_TASK | 队列里的哑任务哨兵，只为唤醒而存在 | poll 时跳过，配合三态机完成唤醒协议 |
| 空轮询 bug | JDK epoll 的 select 秒回且无事件 → CPU 100% | Netty 计数 512 次自动重建 Selector 自愈 |
| AdaptiveRecvByteBufAllocator | 读缓冲区大小预测器：涨4格缩1格、缩前二次确认 | 大流量快速涨到 64KB，小包不浪费内存 |
| ChannelOutboundBuffer | 写缓冲三段链表：flushed/unflushed/tail 三指针 | write 入队、flush 移指针、O(1) 批划分 |
| 高低水位 | pendingSize 超 64KB → isWritable()=false | 应用层背压信号，不处理就 OOM |
| writeSpinCount | 一次 flush 最多自旋写 16 次，没写完挂 OP_WRITE 等下轮 | 防止慢对端霸占 EventLoop |
| ioRatio / 任务时间片 | IO 与任务的耗时配比与 runAllTasks 上限（默认封顶 100ms~1s） | 两类工作的公平性预算，防互相饿死 |
| inEventLoop() | "当前代码是否跑在归属线程上"的灵魂拷问 | true 直接干，false 打包成任务——无锁串行化的开关 |

## 参考（源码路径精确到类）

- 主循环与任务时间片：`transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java`（`run()`、`IoHandlerContext.canBlock/canBlockUntilNextDeadline`、`newTaskQueue0`）
- select 循环/空轮询自愈/wakeup 三态机/Selector 重建：`transport/src/main/java/io/netty/channel/nio/NioIoHandler.java`（`run()`、`select()`、`wakeup()`、`rebuildSelector0()`、`openSelector()` Unsafe 偷换、`processSelectedKeysOptimized()`、`millisBeforeDeadline()`）
- 数组版就绪集合：`transport/src/main/java/io/netty/channel/nio/SelectedSelectionKeySet.java`、`SelectedSelectionKeySetSelector.java`
- 任务执行/定时任务搬运/execute 与 startThread：`common/src/main/java/io/netty/util/concurrent/SingleThreadEventExecutor.java`（`runAllTasks(long)`、`execute()`、`pollTaskFrom()`）、`AbstractScheduledEventExecutor.java`（`fetchFromScheduledTaskQueue()`）
- 注册链路：`transport/src/main/java/io/netty/channel/AbstractChannel.java`（`AbstractUnsafe.register/register0`）、`transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java`（`doRegister`、`doBeginRead`、`AbstractNioUnsafe.handle()`）
- 读路径：`transport/src/main/java/io/netty/channel/nio/AbstractNioByteChannel.java`（`NioByteUnsafe.read()`）、`AbstractNioMessageChannel.java`（`NioMessageUnsafe.read()` accept 循环）、`transport/src/main/java/io/netty/channel/socket/nio/NioServerSocketChannel.java`（`doReadMessages`）
- 自适应缓冲：`transport/src/main/java/io/netty/channel/AdaptiveRecvByteBufAllocator.java`、`DefaultMaxMessagesRecvByteBufAllocator.java`（`continueReading`）、`common/src/main/java/io/netty/util/internal/AdaptiveCalculator.java`（`record()`、`SIZE_TABLE`）
- 写路径：`transport/src/main/java/io/netty/channel/ChannelOutboundBuffer.java`（三指针、`addFlush`、`setUnwritable`）、`AbstractNioByteChannel.java`（`doWrite`、`incompleteWrite`）
- 线程选择/accept 分发：`common/src/main/java/io/netty/util/concurrent/DefaultEventExecutorChooserFactory.java`、`transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java`（`ServerBootstrapAcceptor`）
- JDK bug 参考：JDK-6427854、JDK-6527572、netty#203（空轮询）、netty#924（OP_CONNECT 不摘除）、netty#2363（key 泄漏）、netty#2254（readPending）、netty#1619（水位计数顺序）
