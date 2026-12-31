# Skupper vs Submariner vs Istio：Red Hat 用裸金属实测三大 K8s 多集群网络方案的性能代价

- **视频直链**：https://mirrors.dotsrc.org/fosdem/2026/h1301/FGMRSG-a_performance_comparison_of_kubernetes_multi-cluster_networking.av1.webm（~105MB，av1.webm）
- **来源页面**：https://archive.fosdem.org/2026/schedule/event/FGMRSG-a_performance_comparison_of_kubernetes_multi-cluster_networking/
- **演讲人**：José Castillo Lema + Raúl Sevilla（Red Hat OpenShift/K8s 性能工程团队，另有 NVIDIA 的 Sai Sindhur Malleni 与 IIT 教授 André Bauer 参与研究）
- **时长**：约 32 分钟（FOSDEM 2026，H.1301 软件性能 devroom）
- **配套论文**：Bridging Clusters: A Comparative Look at Multi-Cluster Networking Performance in Kubernetes（ICPE 2025）https://dl.acm.org/doi/10.1145/3676151.3719352 · 代码 https://github.com/RedHatResearch/icpe25-multi-cluster-networking · Red Hat Research 博客 https://research.redhat.com/blog/article/bridging-clusters-a-comparative-look-at-multicluster-networking-performance-in-kubernetes

## 📺 视频讲了什么

企业常因高可用、灾备、混合云等原因把应用拆到**多个 Kubernetes 集群**（K8s，容器编排平台），但跨集群的微服务通信没有行业标准方案。这场演讲是 ICPE 2025 论文的现场版：在两套裸金属集群上用相同测试台，量化三个开源方案的数据面代价——**Submariner**（集群级 L3 加密隧道，管理员视角）、**Skupper**（L7 应用路由器连接命名空间，开发者视角）、**Istio**（服务网格多集群模式，连服务）。结论一句话：**没有赢家，只有取舍**——Submariner 延迟最低最省 CPU 但吞吐被单核 IPsec 卡死；Istio 吞吐最高但尾延迟最差；Skupper 最均衡但最费 CPU 和电。

## 🔑 关键内容

**画面里看到的（VTT 字幕 + vision 逐页转录交叉核对）：**

1. **三方案架构对比（幻灯片图）**：
   - Submariner：hub-spoke 中心化，一个集群标记为 gateway 节点，东西向流量经内核网络 + **IPsec**（一种加密隧道协议）打到对端集群；唯一 L3 方案、唯一依赖 CNI（容器网络插件）的方案，面向集群管理员。
   - Skupper：在两个集群各起一个 **router pod**，用 **mTLS**（双向 TLS 加密）连成 L7 虚拟应用网络；连接的是命名空间，普通租户开发者就能部署，可水平扩展，CNI 无关；唯一非 CNCF 项目。
   - Istio：经典 sidecar 模式（每个 pod 塞一个 envoy 代理），多集群走东西向网关；新的 ambient 模式（每节点一个网关、无 sidecar）当时还不支持多集群（现场 Q&A 有人纠正：其实已支持，讲者欣然记下要补测）。
2. **测试台（vision 读出配置页）**：两套裸金属集群，每套 3 master + gateway 节点 + data-plane 节点（论文：Dell R640，40×Xeon Gold 6230，25Gb 网卡，OpenShift 4.16/K8s 1.29，OVN-K CNI）；Performance Profile 隔离 CPU（`cpu.isolated: 4-39,44-79` 共 72 核，`single-numa-node` 拓扑），pod 加 `irq-load-balancing.crio.io: disable` 注解，保证测量不受操作系统中断干扰。工具：L4 用 **uperf**，L7 用 **wrk2**（能按恒定速率发 HTTP 请求，测延迟才准），能耗用 **Kepler**（K8s 功耗导出器）——vision 读出他们特意选 **Redfish/BMC** 而非 RAPL 采集，为了把网卡、风扇、电源开销都算进去，并与 iDRAC 面板交叉验证。
3. **核心数字（vision 读图 + ICPE 论文/博客校正）**：
   | 指标 | 基线（集群内 Service） | Skupper | Submariner | Istio |
   |---|---|---|---|---|
   | L4 吞吐峰值 | ~22.7 Gbps | 8.07 Gbps | 2.59 Gbps | 14.87 Gbps |
   | L7 TPS | ~88k | ~14k | ~15.5k | ~23.5k |
   | CPU 峰值 | — | 11 核（最费） | ~4 核（最省） | 中等但波动大 |
   | 归一化雷达图 | — | 面积最小（均衡但全面平庸） | Latency≈0.95/CPU≈0.85 领先 | Throughput≈0.6 领先，峰值功耗开销最低（122W） |

   Submariner 吞吐差的根因被点名：**内核 IPsec 实现只跑单核**，社区已有改进 RFC 但尚无实质进展。Istio 尾延迟最差：L7 延迟最高到 Submariner 的 **14.5 倍**，且波动大（99 分位以后尤其明显）。
4. **雷达图总结页**（vision 转录 + 论文 Fig.15 一致）：六维归一化（吞吐/延迟/TPS/CPU/能耗/…），越靠边越好——"选延迟敏感就 Submariner，选吞吐就 Istio，Skupper 胜在开发者自助部署的易用性"。
5. **诚实的实验设计声明（Q&A）**：全部用**上游默认配置、不做任何调优**——理由是"只调其中一个不公平，全调组合爆炸"；未来工作：真实微服务/数据库负载、控制面指标（服务发现时间、故障切换时间）、扩展到多于 2 个集群、补测 Istio ambient 模式。

![官方对比表（Red Hat Research）](assets/2027-01-01/k8s-comparison-table.png)

![归一化总览雷达图](assets/2027-01-01/k8s-normalized-radar.png)

![现场关键帧](assets/2027-01-01/v2-frame-900.jpg)

## 🛠 值得学的点（给想转 AI Infra 的 Java 工程师）

1. **AI 训练集群的"多集群"现实**：大规模 GPU 训练偏好单一巨型集群（讲者开头就点了这一点），但推理服务、数据管道、跨云灾备越来越依赖多集群拓扑——选型时记住这张取舍表：东西向流量大选 Istio，延迟敏感的小流量选 Submariner，让开发者自助连环境选 Skupper。
2. **可复制的性能测试方法论**：CPU 隔离 + NUMA 绑定 + 关中断均衡 + 恒定速率压测（wrk2 而非 wrk）+ 整机功耗采集（BMC 而非只算 CPU）——这套"控制变量"姿势对任何基准测试都适用，比裸跑 iperf 的数字可信一个量级。测试资产全开源（github.com/RedHatResearch/icpe25-multi-cluster-networking），可以直接抄来测自己的方案。
3. **"默认配置对比"是一种立场**：不调优不是偷懒而是公平性声明。写技术对比报告时明确说清"测的是什么配置"，和明确说清局限同样重要——这场演讲的 Q&A 环节就是范例。

## ⚠️ 局限

- 音轨不可直接听取，内容以官方 VTT 字幕 + vision 逐页读幻灯片为准。VTT 自动转写专名错误极多（"scaper/scalper/SCAPER"= Skupper、"some mariners/Samariner"= Submariner、"STU/esteem"= Istio、"vermetal"= bare metal、"Kypler/capillary"= Kepler、"work tool"= wrk2），已按论文与官方博客校正。
- 幻灯片图表具体像素级数字（如每条柱状图的精确高度）vision 只能读个大概，关键数字以 ICPE 论文和 Red Hat Research 博客为准（两处交叉一致）。
- 测试只覆盖 2 集群、只测数据面、无调优——外推到生产环境时需注意这些边界条件（讲者自己也列为 future work）。
