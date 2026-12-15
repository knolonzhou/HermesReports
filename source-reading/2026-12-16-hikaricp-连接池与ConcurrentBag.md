# 源码夜读：HikariCP 连接池 —— 一个"袋子"如何打败所有对手

> 项目：HikariCP（dev 分支 `a4d93f4`，版本 7.1.1-SNAPSHOT，2026-12-16 快照）
> 模块：ConcurrentBag 无锁借还、getConnection 全链路、HouseKeeper 后台维护、ProxyConnection 字节码代理、连接泄漏检测
> 核心文件：`util/ConcurrentBag.java`（445 行）、`pool/HikariPool.java`（911 行）、`pool/PoolEntry.java`（209 行）、`pool/ProxyConnection.java`（565 行）、`pool/PoolBase.java`、`util/JavassistProxyFactory.java`

---

## 🎯 30 秒版本

HikariCP 是 Java 世界用得最多的数据库连接池（Spring Boot 默认自带），它快的秘密不是"用了什么黑科技算法"，而是**把锁几乎全部拆掉了**：核心数据结构 `ConcurrentBag`（并发袋子）让"还连接"这个最高频操作走线程本地缓存 + CAS（Compare-And-Set，一种不用锁的原子比较交换指令）完成，只有真正没连接可拿时才排队阻塞。对你有什么用：① 理解"ThreadLocal 优先、共享列表兜底、交接队列救急"这个三级获取模式，几乎所有对象池都能抄；② 看懂 `connectionTimeout` 超时报错里那串 `total/active/idle/waiting` 数字到底在说什么，排障不再抓瞎；③ 知道 maxLifetime、idleTimeout、keepaliveTime 三个定时器各自防的是什么事故。

---

## 📚 读前须知（3 个前置概念）

**1. 连接池是干嘛的？** 和数据库建一条 TCP 连接要做 DNS 解析、TCP 三次握手、TLS 协商、数据库认证，通常要 20-100 毫秒——比执行一条简单 SQL（1 毫秒级）贵几十倍。连接池就是提前建好 N 条连接放在"池子"里，业务线程来了借一条、用完还回去，省掉每次重建的开销。类比：出租车调度站，车（连接）跑一趟活儿（SQL）就回站，下一个乘客直接上车，不用现造一辆。

**2. CAS 是什么？** 一条 CPU 硬件指令："如果这个内存位置的值还是我预期的 A，就把它改成 B；否则什么都不做"——整个"比较+修改"是原子的，不需要加锁。失败就重试。HikariCP 里连接的状态字段（空闲/使用中）就是靠 CAS 抢的：100 个线程同时看上同一条空闲连接，只有 1 个 CAS 成功，其余 99 个失败后去看下一条。

**3. 为什么 JDK 自带的阻塞队列不够好？** `LinkedBlockingQueue`（JDK 的线程安全队列）取/放元素都要抢同一把锁，高并发下所有线程在锁上排队。连接池的特点是：**借和还极度高频、池子极小（默认 10 条）**，为这么小的数据集付锁竞争的代价不划算。HikariCP 作者实测自建结构比 `LinkedTransferQueue` 快，这就是 ConcurrentBag 的由来。

---

## 为什么读这个：不读源码你会踩的坑

HikariCP 的配置项看着人畜无害，但每个背后都有一段血泪：

- **坑 1**：`Connection is not available, request timed out after 30000ms (total=10, active=10, idle=0, waiting=25)`——这个报错 90% 的人第一反应是"把 maximumPoolSize 调大"。读完源码你会知道：active=10 说明连接都被借走了，调大池子多半没用，真正该查的是**谁借了不还**（连接泄漏）或**SQL 太慢**。
- **坑 2**：MySQL 的 `wait_timeout` 默认 8 小时，很多人把 HikariCP 的 maxLifetime 也设成很长，结果半夜低峰期连接被 MySQL 单方面掐断，早高峰第一批请求全部报 `CommunicationsException`。源码里 maxLifetime 默认 30 分钟且**每条连接带随机抖动**，就是为了防这个。
- **坑 3**：虚拟线程（Java 21 的轻量线程）一上，几十万线程同时 `getConnection()`，传统池直接雪崩。HikariCP 新版在源码里专门给虚拟线程加了处理路径（下文会指给你看）。

---

## 整体架构

```mermaid
flowchart TB
    subgraph 业务线程们["业务线程（Tomcat worker / 虚拟线程）"]
        A["调用 dataSource.getConnection()"]
        B["拿到的是代理连接 HikariProxyConnection<br/>（不是真连接！）"]
        C["执行 SQL..."]
        D["调用 connection.close()<br/>实际是'还给池子'"]
    end

    subgraph 池子核心["HikariPool（池子大脑）"]
        E["ConcurrentBag 并发袋子<br/>三级取货：线程本地列表 → 共享列表 → 交接队列"]
        F["PoolEntry 名单卡<br/>包着真连接 + 状态 + 时间戳"]
        G["ProxyLeakTask 泄漏闹钟<br/>借出后 N 秒不还就报警"]
    end

    subgraph 后台线程["后台维护线程"]
        H["HouseKeeper 管家<br/>每 30 秒：清超时闲置 + 补足最小空闲"]
        I["MaxLifetimeTask 退休办<br/>每条连接 30 分钟±抖动 强制退休"]
        J["KeepaliveTask 心跳员<br/>每 2 分钟±抖动 探活一次"]
        K["connection-adder 线程<br/>异步建新连接"]
        L["connection-closer 线程<br/>异步关旧连接"]
    end

    A --> E
    E --> F
    F --> B
    B --> C --> D
    D --> E
    A -.借出时上闹钟.-> G
    H --> E
    I -.到点标记驱逐.-> F
    J -.发现死了就换.-> F
    E -.没货了喊补货.-> K
    H -.关连接不堵业务.-> L
```

**怎么读这张图**：中间一列是主角——业务线程借还连接只和 ConcurrentBag 打交道，全程无锁；左右两边是"伺候的人"：代理层负责把真连接包起来（这样 `close()` 才能被偷换成"归还"），后台线程负责生老病死（建、探活、退休、清理），这些脏活全在独立线程里异步干，业务线程永远不等它们。

---

## 核心链路一：borrow() —— 三级取货，前两级不碰锁

`ConcurrentBag.borrow()` 是借连接的入口，源码结构极其清晰，就三步：

### 第一级：翻自己的口袋（ThreadLocal 列表）

```java
public T borrow(long timeout, final TimeUnit timeUnit) throws InterruptedException
{
   // Try the thread-local list first
   final var list = threadLocalList.get();
   for (var i = list.size() - 1; i >= 0; i--) {
      final var entry = list.remove(i);
      final T bagEntry = useWeakThreadLocals ? ((WeakReference<T>) entry).get() : (T) entry;
      if (bagEntry != null && bagEntry.compareAndSet(STATE_NOT_IN_USE, STATE_IN_USE)) {
         return bagEntry;
      }
   }
```

**这几行在干嘛**：每个线程有自己的私有小列表（`threadLocalList`），存着"我上次用过的连接"。借连接先翻自己口袋——**此刻内存里**：当前线程的 ThreadLocalMap 中有一个 `FastList`（HikariCP 自制数组列表，无越界检查，比 ArrayList 少几次判断），里面躺着 0~16 个 `PoolEntry` 引用。注意是**倒着遍历**（`i = size-1` 往前）：最近还回来的排在尾部，倒序取就是"最热"的那条——它的 TCP 缓冲区、数据库端会话缓存都还热着，命中率高。**线程状态**：全程没碰任何锁，ThreadLocal 读取就是当前线程访问自己的字段。

`compareAndSet(STATE_NOT_IN_USE, STATE_IN_USE)` 是唯一的同步点：CAS 把这条连接的状态从"空闲(0)"抢到"使用中(1)"。**为什么口袋里还有别人的连接？** 因为还连接时（requite）会把连接塞回当前线程口袋，而线程池里线程是复用的，你口袋里可能有别的请求还回来的连接；另外连接可能已被后台线程标记删除，所以 CAS 可能失败——失败就继续翻下一个，翻完没有就进第二级。

### 第二级：扫公共货架（CopyOnWriteArrayList）

```java
   final var waiting = waiters.incrementAndGet();
   try {
      for (T bagEntry : sharedList) {
         if (bagEntry.compareAndSet(STATE_NOT_IN_USE, STATE_IN_USE)) {
            // If we may have stolen another waiter's connection, request another bag add.
            if (waiting > 1) {
               listener.addBagItem(waiting - 1);
            }
            return bagEntry;
         }
      }
```

**这几行在干嘛**：自己口袋空了，就扫全池共享的 `sharedList`。**此刻内存里**：`waiters` 这个 AtomicInteger 先 +1，登记"我是第几个排队的人"——这个数字后面有大用。`sharedList` 是 `CopyOnWriteArrayList`（写时复制列表：读不加锁直接读底层数组，写的时候整个数组复制一份再替换）。为什么选它？因为池子里连接的**增删极少**（只在扩容/退休时），**读极多**（每次 borrow 都扫一遍），正好是 COW 的最佳场景——扫描全程无锁，10 条连接的数组扫一遍就是 10 次 CAS 尝试，纳秒级。

最有意思的是那句 `if (waiting > 1) listener.addBagItem(waiting - 1)`：**"我可能抢了别的排队者的货，替他们催一下补货"**。场景：3 个线程都在等连接，我扫货架抢到一条——但这条本来可能是留给排我前面那位的。所以我回调池子（HikariPool 实现了 `IBagStateListener`），让它异步再建 `waiting-1` 条。这是分布式系统里"窃取后补偿"思想的微缩版。

### 第三级：站在柜台等交接（SynchronousQueue）

```java
      listener.addBagItem(waiting);

      timeout = timeUnit.toNanos(timeout);
      do {
         final var start = currentTime();
         final T bagEntry = handoffQueue.poll(timeout, NANOSECONDS);
         if (bagEntry == null || bagEntry.compareAndSet(STATE_NOT_IN_USE, STATE_IN_USE)) {
            return bagEntry;
         }
         timeout -= elapsedNanos(start);
      } while (timeout > 10_000);
      return null;
```

**这几行在干嘛**：货架也空了（所有连接都被借走），只能等别人还。`handoffQueue` 是一个**公平模式的 `SynchronousQueue`**——它不存元素，是"手递手"交接：还连接的人把连接直接塞给排队最久的那个等待者。**此刻线程状态**：当前线程在 `poll(timeout)` 里被挂起（park），让出 CPU，不空转。**锁的状态**：等待队列内部有自己的锁，但这是 JDK 调优过的 AQS，且只有"真没连接"的线程才会走到这里。

拿到交接的连接后还要再 CAS 一次（`STATE_NOT_IN_USE → STATE_IN_USE`）——因为交接过来的连接可能已被后台标记退休，抢不到就扣掉已耗时间继续等，直到超时预算花完（剩余不足 10 微秒就放弃，返回 null，上层抛那个著名的超时异常）。

**进第三级之前还喊了一嗓子 `listener.addBagItem(waiting)`**：通知池子"有人排队了，赶紧建新连接"。HikariPool 的实现只有一行防抖：

```java
@Override
public void addBagItem(final int waiting)
{
   if (waiting > addConnectionExecutor.getQueue().size())
      addConnectionExecutor.submit(poolEntryCreator);
}
```

排队的 waiter 数 > 已提交的建连任务数才补一个任务——避免 100 个等待者触发 100 个建连任务把数据库打爆。建连在专用线程 `connection-adder` 里异步做，业务线程绝不会被"建连接"这种秒级慢操作堵住。

---

## 核心链路二：requite() —— 还连接的"先塞给等的人，没人等就揣自己兜里"

```java
public void requite(final T bagEntry)
{
   bagEntry.setState(STATE_NOT_IN_USE);

   final var isVirtualThread = isCurrentThreadVirtual();
   for (int i = 1, waiting = waiters.get(); waiting > 0; i++, waiting = waiters.get()) {
      if (bagEntry.getState() != STATE_NOT_IN_USE || handoffQueue.offer(bagEntry)) {
         return;
      }
      else if (isVirtualThread || (i & 0xff) == 0xff || (waiting > 1 && i % waiting == 0)) {
         parkNanos(MICROSECONDS.toNanos(10));
      }
      else {
         Thread.yield();
      }
   }

   final var threadLocalEntries = this.threadLocalList.get();
   if (threadLocalEntries.size() < 16) {
      threadLocalEntries.add(useWeakThreadLocals ? new WeakReference<>(bagEntry) : bagEntry);
   }
}
```

**逐段解释**：

1. 先把状态设回"空闲"。
2. **只要有人排队（waiters > 0），就努力把手递手队列塞进去**。`offer` 是非阻塞的，塞不进（等待者还没走到 poll、或刚好被别人塞满）就自旋重试。自旋策略很讲究：普通线程先 `Thread.yield()`（让出 CPU 但保持可运行），每 256 次（`i & 0xff == 0xff`）或多等待者时改为 `parkNanos(10微秒)` 短暂睡眠——**纯 yield 自旋在等待者多的时候会把 CPU 烧满，纯 sleep 又增加延迟，这是折中**。
3. **虚拟线程特殊照顾**：`isVirtualThread` 为真时直接 parkNanos 而不 yield。为什么？虚拟线程跑在少量载体线程（carrier thread）上，`yield` 会让载体线程忙转，坑了同一载体上其他几万个虚拟线程；park 则会让虚拟线程正常让出载体。**这是新版 HikariCP 适配 Loom 的关键一行**（`isVirtual()` 通过 MethodHandle 反射调用，兼容 Java 8-20 没有该方法的运行时）。
4. 塞队列途中还检查 `bagEntry.getState() != STATE_NOT_IN_USE`——如果后台线程趁我塞队列时把这条连接标记成 RESERVED/REMOVED（要退休了），我就别塞了，直接走人。
5. **没人排队**：把连接放进自己的 ThreadLocal 口袋（上限 16 个），下次自己借的时候第一级就命中，连接"热着用"。

**此刻内存里发生了什么**：`PoolEntry.state` 字段（用 `AtomicIntegerFieldUpdater` 操作，比 AtomicInteger 对象省一层指针）从 1 变回 0；连接的引用从"业务代码持有"变回"袋子持有"，但对象本身从没被移动过——ConcurrentBag 的类注释明确说：**借出的对象从未真正离开集合，只是改了状态位**。这避免了链表节点的分配/回收，也是它比 LinkedBlockingQueue 快的原因之一（后者每次 take/put 都要摘节点、挂节点，产生 GC 垃圾）。

---

## 核心链路三：getConnection() —— 借到之后还要"验货"

业务代码调用的 `HikariPool.getConnection(hardTimeout)`：

```java
public Connection getConnection(final long hardTimeout) throws SQLException
{
   suspendResumeLock.acquire();
   final var startTime = currentTime();
   try {
      var timeout = hardTimeout;
      do {
         var poolEntry = connectionBag.borrow(timeout, MILLISECONDS);
         if (poolEntry == null) {
            break; // We timed out... break and throw exception
         }

         final var now = currentTime();
         if (poolEntry.isMarkedEvicted() || (elapsedMillis(poolEntry.lastAccessed, now) > aliveBypassWindowMs && isConnectionDead(poolEntry.connection))) {
            closeConnection(poolEntry, poolEntry.isMarkedEvicted() ? EVICTED_CONNECTION_MESSAGE : DEAD_CONNECTION_MESSAGE);
            timeout = hardTimeout - elapsedMillis(startTime);
         }
         else {
            metricsTracker.recordBorrowStats(poolEntry, startTime);
            return poolEntry.createProxyConnection(leakTaskFactory.schedule(poolEntry));
         }
      } while (timeout > 0L);
      metricsTracker.recordBorrowTimeoutStats(startTime);
      throw createTimeoutException(startTime);
   }
   ...
}
```

三个精妙细节：

**① 500 毫秒免检窗口**：`elapsedMillis(poolEntry.lastAccessed, now) > aliveBypassWindowMs && isConnectionDead(...)`——连接若是 500ms 内刚被用过/还回来的，**跳过存活检测**直接给。`isConnectionDead` 要走网络（`connection.isValid()` 发一个 ping 包），每次借都 ping 一下，延迟直接翻倍还浪费数据库资源。刚用过的连接几乎不可能死，这个赌注极其划算。反之，闲置超过 500ms 的连接（比如夜里没人用），借出前必须验货。

**② 死连接就地销毁、扣预算重借**：验货失败不是抛异常，而是关掉这条（异步关，走 `connection-closer` 线程）、用剩余超时预算再借一次。用户体验：池子里有 3 条死连接时，你的请求多花几十毫秒但**不会失败**。

**③ 泄漏闹钟在此上弦**：`leakTaskFactory.schedule(poolEntry)` 返回一个 `ProxyLeakTask`——如果配置了 `leakDetectionThreshold`（默认 0=关闭），就往管家线程的调度器里挂一个延时任务，同时**立刻 new 一个 Exception 把当前调用栈存下来**：

```java
ProxyLeakTask(final PoolEntry poolEntry)
{
   this.exception = new Exception("Apparent connection leak detected");
   this.threadName = Thread.currentThread().getName();
   ...
}
```

注意：这个 Exception 只是当"栈快照容器"用，从不抛出。到点没还连接，管家线程执行 `run()`，打印 WARN 日志附上**借连接那一刻的完整调用栈**——直接告诉你是哪行代码借了不还。按时还了则 `cancel()` 取消闹钟，零成本。排查连接泄漏就靠它，强烈建议生产开启（如 60 秒）。

**④ 拿到的是代理**：`createProxyConnection` 返回的不是真 `Connection`，而是 `HikariProxyConnection`——这个类**在源码里不存在**，是构建时用 Javassist（字节码操作库）生成的。`JavassistProxyFactory` 给 `java.sql.Connection` 接口的每个方法生成一行转发代码：`{ try { return delegate.method($$); } catch (SQLException e) { throw checkException(e); } }`。为什么不用 JDK 动态代理？JDK 代理每次调用走反射 `Method.invoke()`，HikariCP 实测字节码生成的直接字段调用快得多。`close()` 被 `ProxyConnection` 标为 `final` 手工实现（生成器会跳过 final 方法），所以业务代码调 `close()` 时执行的其实是"还池"逻辑——**这是整个连接池模式能成立的根基**。

`close()` 里还有两个彩蛋：如果业务开了手动事务忘了 commit/rollback 就 close，代理会**自动 rollback**（`isCommitStateDirty`）；如果业务改过 autoCommit/readOnly/隔离级别等（用 6 个 dirty bit 位掩码记录），归还前**只重置被改过的那几项**（`resetConnectionState`），没动过的一项网络往返都不发。

---

## 核心链路四：后台三兄弟 —— 生老病死全异步

### HouseKeeper（管家，每 30 秒）

```java
// Detect retrograde time, allowing +128ms as per NTP spec.
if (plusMillis(now, 128) < plusMillis(previous, housekeepingPeriodMs)) {
   logger.warn("{} - Retrograde clock change detected ...", ...);
   previous = now;
   softEvictConnections();
   return;
}
```

管家干三件事：**(a) 时钟倒拨检测**——如果发现系统时间往回跳了（NTP 校时、虚拟机迁移都会），把所有连接"软驱逐"（soft evict：空闲的立刻关，使用中的打个标记等归还时关）。为什么这么激进？因为时间倒拨会让所有基于时间戳的判断（超时、寿命）错乱，宁可全换一遍。**(b) 清理超龄闲置连接**——`idleTimeout`（默认 10 分钟）没用过的空闲连接，reserve（CAS 预约，防止和业务线程抢）成功后关闭，但保底留 `minimumIdle` 条。**(c) 补货**——`fillPool` 检查空闲数不足 minimumIdle 就提交建连任务。

### MaxLifetimeTask（退休办，每连接一个闹钟）

```java
final var variance = maxLifetime > 10_000L ? ThreadLocalRandom.current().nextLong(maxLifetime / lifeTimeVarianceFactor) : 0L;
final var lifetime = maxLifetime - variance;
poolEntry.setFutureEol(houseKeepingExecutorService.schedule(new MaxLifetimeTask(poolEntry), lifetime, MILLISECONDS));
```

每条连接出生时就挂好退休闹钟：默认 30 分钟，**减去最多 25% 的随机抖动**（lifeTimeVarianceFactor=4 → 抖动 0~7.5 分钟）。抖动的意义：10 条连接如果同一秒建、同一秒退休，池子会瞬间清空、10 个请求集体超时——随机错开就平滑了。为什么必须退休？防火墙/负载均衡器/数据库都会悄悄掐空闲 TCP 连接（MySQL `wait_timeout`），客户端毫不知情，下次用就是 `CommunicationsException`。**主动定期换血，永远比被动发现尸体强**。maxLifetime 应设为比数据库 wait_timeout 小几分钟。

### KeepaliveTask（心跳员，可选）

配置 `keepaliveTime`（默认关闭，建议值 2 分钟）后，每条连接定期被 reserve → ping 一下 → 活的 unreserve 放回，死的驱逐补新。适合"连接必须时刻可用"的场景（如故障切换后立刻要用）。

**软驱逐（softEvictConnection）的三种命运**值得单独说：

```java
private boolean softEvictConnection(final PoolEntry poolEntry, final String reason, final boolean owner)
{
   poolEntry.markEvicted();
   if (owner || connectionBag.reserve(poolEntry)) {
      closeConnection(poolEntry, reason);
      return true;
   }
   return false;
}
```

先打 `evict` 标记，然后：空闲的 → reserve 成功，立即关；被业务借走的 → reserve 失败，**只留标记不硬抢**——等业务用完归还时，`recycle()` 看到标记走关闭路径；或者下次有人借到它时，`getConnection` 的 `isMarkedEvicted()` 检查发现标记，就地销毁重借。**正在执行 SQL 的连接永远不会被后台拦腰打断**，这是"优雅"二字的源码级定义。

---

## 一次借还的完整时序

```mermaid
sequenceDiagram
    participant App as 业务线程
    participant Proxy as HikariProxyConnection<br/>(代理)
    participant Pool as HikariPool
    participant Bag as ConcurrentBag
    participant Adder as connection-adder<br/>(后台建连线程)
    participant HK as housekeeper<br/>(后台管家线程)

    App->>Pool: getConnection()
    Pool->>Bag: borrow(30秒)
    Bag->>Bag: ①翻自己ThreadLocal口袋<br/>CAS抢状态 0→1
    alt 口袋里有空闲连接
        Bag-->>Pool: 直接返回（全程无锁，微秒级）
    else 口袋空
        Bag->>Bag: ②waiters+1，扫共享货架<br/>逐个CAS尝试
        alt 货架扫到空闲的
            Bag->>Pool: 抢到！且waiters>1时<br/>回调addBagItem替别人催补货
        else 全被借走
            Bag->>Pool: addBagItem(waiting) 催补货
            Pool->>Adder: 提交建连任务（异步）
            Bag->>Bag: ③SynchronousQueue.poll挂起等待
            Adder-->>Bag: 新连接add()进袋子，手递手塞给等待者
            Note over Bag: 拿到后还要再CAS验一次<br/>（可能已被标记退休）
        end
    end
    Pool->>Pool: 500ms内用过的免检；<br/>否则isValid()网络验货
    Pool->>HK: 挂泄漏检测闹钟（若开启）
    Pool-->>App: 返回代理连接（不是真连接！）
    App->>Proxy: 执行SQL... 然后close()
    Proxy->>Proxy: 关掉未关的Statement<br/>脏事务自动rollback<br/>按dirtyBits重置改过的状态
    Proxy->>Pool: poolEntry.recycle()
    Pool->>Bag: requite(entry) 状态1→0
    alt 有人在排队(waiters>0)
        Bag->>Bag: 塞进SynchronousQueue<br/>手递手交给最久的等待者
    else 没人等
        Bag->>Bag: 揣进自己ThreadLocal口袋(≤16个)<br/>下次自己借，第一级命中
    end
```

**怎么读**：竖线左边全是业务线程同步经历的（目标：微秒级），右边两个后台参与者都是异步的——建连接、验货之外的所有维护动作都不占业务线程的时间。

---

## 设计亮点与可借鉴模式

**1. 三级获取：私有 → 共享 → 阻塞**。ThreadLocal 命中时零同步、共享扫描时无锁 CAS、只有资源真耗尽才进阻塞队列。任何"小而热"的对象池（ByteBuffer 池、HTTP/2 stream 池、甚至线程池本身）都适用这个梯度。代价是数据可能"滞留"在某个线程口袋里——所以配合了"waiters>0 时优先手递手"来纠正。

**2. 状态位代替集合移动**。借出不删除、归还不插入，只 CAS 一个 int 字段。集合结构完全稳定 → 无 GC 垃圾、无链表指针追逐、快照遍历（values()）天然安全。`AtomicIntegerFieldUpdater` 直接操作 PoolEntry 的字段，比包一个 AtomicInteger 对象又省一层间接寻址。

**3. "窃取补偿"回调**。扫货架抢到可能是别人排队的货时，主动 `addBagItem(waiting-1)` 替受害者催补货。系统整体吞吐优先于个体公平——但用补偿避免饿死。

**4. 字节码生成代理 + dirty bits**。构建期生成代理类（运行期零反射开销），`close()` 偷换成归还，状态重置精确到位掩码级别。你自己写"资源借还"类库时，"记录被改过的属性、归还时只还原增量"这个模式可以直接抄。

**5. 一切慢操作异步化 + 专用线程**。建连（慢，可能秒级）、关连（慢，要发 FIN、等数据库清理）各有专用单线程池，业务路径上只剩内存操作。`closeConnectionExecutor` 的拒绝策略是 CallerRunsPolicy（队列满了调用者自己跑）——宁可偶尔堵一下管家，不能让关连接任务丢失。

**6. 虚拟线程感知**。requite 里对虚拟线程改用 parkNanos 而非 yield，一行代码避免载体线程被自旋烧掉。你的基础库如果有任何自旋逻辑，都该检查这一条。

**7. 时钟不可信假设**。HouseKeeper 显式处理时钟倒拨（+128ms NTP 容差）和时钟跳跃/线程饥饿（超过 1.5 个周期没跑）。凡是拿 `System.currentTimeMillis()` 做业务判断的系统，都该想想 NTP 校时那一刻会发生什么。

---

## 踩坑与局限

- **ConcurrentBag 借出不归还 = 内存泄漏**。类注释原话：borrowed 对象从未离开 sharedList，不还就一直被强引用。这正是泄漏检测存在的理由，也是"连接池泄漏最终拖垮的是池子自己"的机理。
- **ThreadLocal 口袋的弱引用开关**：`useWeakThreadLocals`——当检测到 HikariCP 不是由系统类加载器加载时（典型：Tomcat 每个 webapp 一个类加载器），口袋改存 WeakReference，防止热部署时旧类加载器被 ThreadLocal 强引用链拖住无法卸载。代价是每次 borrow 多一次 `WeakReference.get()` 判空。如果你在自研容器里遇到 HikariCP 相关 ClassLoader 泄漏，查这个开关。
- **maximumPoolSize 不是越大越好**。源码层面池子大小只影响 sharedList 扫描长度和数据库端连接数；瓶颈永远在数据库（PostgreSQL 官方建议几十条封顶）。active 打满时该修的是慢 SQL 和泄漏，不是调参。
- **fair SynchronousQueue 的隐性成本**：交接队列用了公平模式（`new SynchronousQueue<>(true)`），保证等待最久的线程先拿到连接，防饿死，但公平队列吞吐低于非公平——HikariCP 认为连接池场景下"防饿死"比"极限吞吐"重要。
- **initializationFailTimeout 的 fail-fast**：默认配置下，池子构造时会同步建一条连接验通（`checkFailFast`），数据库不可达直接抛 `PoolInitializationException`——应用启动失败。这是故意的（早死早超生），但依赖数据库的启动顺序敏感系统（如 docker-compose 里 DB 还没起来）要设成负数跳过或用 `-1` 之外的重试策略。

---

## 🧠 关键概念表

| 术语 | 白话解释 | 为什么重要 |
|---|---|---|
| ConcurrentBag | HikariCP 自制的并发对象袋，借还靠状态位 CAS 而非锁 | 整个池子性能的根基 |
| CAS (Compare-And-Set) | CPU 指令级的"值还是 A 就改成 B"，无需加锁 | 所有无锁结构的基本砖 |
| ThreadLocal 口袋 | 每个线程私有的"最近用过的连接"小列表（≤16 个） | 让最高频路径零同步 |
| CopyOnWriteArrayList | 读不加锁、写时复制整个数组的列表 | 池子读多写少，正合适 |
| SynchronousQueue（公平） | 不存元素的手递手交接队列，按排队顺序交付 | 资源耗尽时等待者的救济通道 |
| PoolEntry | 真连接 + 状态 + 时间戳的包装卡 | 袋子里流转的单元 |
| AtomicIntegerFieldUpdater | 直接 CAS 对象某个 int 字段的工具，省掉包装对象 | 比 AtomicInteger 少一层内存间接 |
| HikariProxyConnection | Javassist 构建期生成的 Connection 代理 | close() 被偷换成归还的关键 |
| dirty bits | 6 个二进制位记录"业务改过哪些连接属性" | 归还时只重置改过的，省网络往返 |
| aliveBypassWindow (500ms) | 刚用过的连接跳过 isValid() 网络验货 | 省一次 ping，借出延迟减半 |
| maxLifetime + 抖动 | 连接 30 分钟强制退休，随机提前 0~25% | 防数据库端掐线 & 防集体退休雪崩 |
| softEvict | 空闲的立即关，使用中的打标记等归还再关 | 永不打断进行中的 SQL |
| ProxyLeakTask | 借出时存调用栈、到点未还打 WARN 的闹钟 | 定位"谁借了不还"的神器 |
| HouseKeeper | 每 30 秒的管家：清闲置、补最小空闲、测时钟异常 | 池子自愈能力的来源 |
| 虚拟线程 park 适配 | requite 自旋时对虚拟线程用 parkNanos 不用 yield | 防止烧掉载体线程坑其他虚拟线程 |
| waiters | AtomicInteger 记录排队借连接的线程数 | 决定要不要催补货、补偿被窃取者 |

## 💡 所以呢

1. **生产必开泄漏检测**：`leakDetectionThreshold=60000`，日志里那句 "Apparent connection leak detected" 带完整借出栈，是排 connectionTimeout 的第一线索。
2. **看超时报错里的四个数**：total=池子总大小、active=借出中、idle=空闲、waiting=排队。active 满 → 查泄漏/慢 SQL；total < max 且 waiting 多 → 建连失败（查数据库连接上限/网络）；idle 够还超时 → 极罕见，查时钟。
3. **maxLifetime 比数据库 wait_timeout 小几分钟**，keepaliveTime 在网络设备会掐空闲连接的环境（云上很常见）设 2 分钟。
4. **池子大小公式起步值**：核数×2 + 磁盘数（PostgreSQL wiki 的经典建议），10 是合理默认，别迷信调大。
5. **写自己的对象池**？把"三级获取 + 状态位 CAS + 手递手交接 + 窃取补偿"这套组合拳抄走，ConcurrentBag 全文 445 行，是学无锁编程最好的真实生产教材之一。

## 参考（源码路径，基于 dev@a4d93f4）

- `src/main/java/com/zaxxer/hikari/util/ConcurrentBag.java` —— borrow/requite/add/reserve 全部逻辑
- `src/main/java/com/zaxxer/hikari/pool/HikariPool.java` —— getConnection、HouseKeeper、PoolEntryCreator、MaxLifetimeTask、KeepaliveTask、softEvictConnection、addBagItem
- `src/main/java/com/zaxxer/hikari/pool/PoolEntry.java` —— 状态字段与 AtomicIntegerFieldUpdater
- `src/main/java/com/zaxxer/hikari/pool/ProxyConnection.java` —— close() 归还逻辑、dirtyBits、closeStatements
- `src/main/java/com/zaxxer/hikari/pool/PoolBase.java` —— isConnectionDead、resetConnectionState
- `src/main/java/com/zaxxer/hikari/pool/ProxyLeakTask.java` / `ProxyLeakTaskFactory.java` —— 泄漏检测
- `src/main/java/com/zaxxer/hikari/util/JavassistProxyFactory.java` —— 构建期字节码代理生成
- `src/main/java/com/zaxxer/hikari/util/FastList.java`、`ClockSource.java`、`SuspendResumeLock.java` —— 辅助结构
- 官方 Wiki：https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing
