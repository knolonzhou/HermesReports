# 源码解剖（Source Reading）

每周三深夜一篇：挑一个开源项目，克隆源码、追调用链、写拆解。所有结论基于真实源码（标注版本与 commit）。

## 索引

| 日期 | 项目 | 模块 | 文章 |
|---|---|---|---|
| 2026-12-30 | Redisson (master e12b25c, 4.9.1-SNAPSHOT) | 分布式锁与看门狗续期——RedissonLock Lua 原子脚本(可重入 Hash+pttl 返回值)/LockRenewalScheduler 全进程单例批量续期(租期1/3闹钟+100锁一条EVAL)/registration ID 世代账本防迟到回包误杀/RedissonLockEntry Semaphore 门闩+PubSub 精准唤醒/unlock latch 幂等闩键/syncedEval WAIT 副本确认+NoSyncedSlavesException 补偿回滚/公平锁四键队列+等待者看门狗与死者驱逐/SpinLock 退避轮询/FencedLock 单调 token | [2026-12-30-redisson-分布式锁与看门狗续期.md](./2026-12-30-redisson-分布式锁与看门狗续期.md) |
| 2026-12-23 | Netty (4.2 主干 31c6f39, 4.2.23.Final-SNAPSHOT) | NioEventLoop 主循环——SingleThreadIoEventLoop run()/NioIoHandler select 循环/Unsafe 偷换 selectedKeys 为数组/wakeup 三态 CAS 状态机/epoll 空轮询自愈重建 Selector/AdaptiveRecvByteBufAllocator AIMD/ChannelOutboundBuffer 三段链表与高低水位/writeSpinCount 与 OP_WRITE 续写 | [2026-12-23-netty-NioEventLoop与IO多路复用主循环.md](./2026-12-23-netty-NioEventLoop与IO多路复用主循环.md) |
| 2026-12-16 | HikariCP (dev a4d93f4, 7.1.1-SNAPSHOT) | 连接池全链路——ConcurrentBag 三级无锁借还/SynchronousQueue 手递手交接/窃取补偿/ProxyConnection 字节码代理与 dirtyBits/泄漏检测闹钟/HouseKeeper 时钟倒拨与软驱逐/虚拟线程 park 适配 | [2026-12-16-hikaricp-连接池与ConcurrentBag.md](./2026-12-16-hikaricp-连接池与ConcurrentBag.md) |
| 2026-12-09 | Caffeine (master a0ed7ab, 3.3.x) | W-TinyLFU 缓存淘汰——FrequencySketch 4-bit 计数器/窗口-试用-保护三区/admit 频率决斗/StripedBuffer 无锁读缓冲/drainStatus 状态机/TimerWheel 惰性过期 | [2026-12-09-caffeine-W-TinyLFU缓存淘汰.md](./2026-12-09-caffeine-W-TinyLFU缓存淘汰.md) |
| 2026-11-18 | LangGraph (master 02f2c2e, v1.2.22) | Pregel 调度器——通道/版本账本/超步循环/检查点/interrupt 重放恢复 | [2026-11-18-langgraph-Pregel调度器与中断恢复.md](./2026-11-18-langgraph-Pregel调度器与中断恢复.md) |
| 2026-11-11 | SGLang (master 9a1979b) | RadixAttention 前缀缓存（基数树/引用计数/淘汰）+ 调度器准入与 retract | [2026-11-11-sglang-RadixAttention前缀缓存与调度.md](./2026-11-11-sglang-RadixAttention前缀缓存与调度.md) |
| 2026-11-04 | vLLM (master c1d8fad) | V1 调度器 + PagedAttention 块管理（BlockPool/前缀缓存哈希链/抢占/懒淘汰） | [2026-11-04-vllm-调度器与PagedAttention.md](./2026-11-04-vllm-调度器与PagedAttention.md) |
| 2026-10-28 | XXL-JOB 3.x | 调度核心（DB锁+预读时间轮+触发链路+执行器JobThread） | [2026-10-28-xxl-job-调度核心.md](./2026-10-28-xxl-job-调度核心.md) |

## 候选池（轮换）

XXL-JOB ✅ · vLLM 调度器/PagedAttention ✅ · SGLang RadixAttention ✅ · LangGraph 调度器 ✅ · Caffeine 淘汰 ✅ · Spring @Scheduled · Quartz JobStoreTX · ShedLock · Redisson 看门狗 ✅ · Netty EventLoop ✅ · 虚拟线程 Continuation · HikariCP ✅
