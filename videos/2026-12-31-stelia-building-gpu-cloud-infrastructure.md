# 从零搭一个 GPU 云：Stelia 的开源全栈配方（Building Cloud Infrastructure for AI）

- **视频直链**：https://mirrors.dotsrc.org/fosdem/2026/h2213/AEVDAU-building_cloud_infrastructure_for_ai.av1.webm
- **来源页面**：https://fosdem.org/2026/schedule/event/AEVDAU-building_cloud_infrastructure_for_ai/ ｜ [官方幻灯片 PDF](https://fosdem.org/2026/events/attachments/AEVDAU-building_cloud_infrastructure_for_ai/slides/266874/cloud_inf_0cluewl.pdf)
- **讲者**：Dave Hughes（CTO）+ Lukas Stockner（Principal Engineer）@ Stelia（GPU 云创业公司）
- **时长**：约 25 分钟（FOSDEM 2026，H.2213，Virtualization and Cloud Infrastructure track）
- **理解方式**：官方 VTT 字幕全文 + 官方幻灯片 PDF 文字层 + bl vision 逐页转录（三方交叉核对）✅

## 📺 视频讲了什么

市面上大多数"GPU 云"其实是裸机出租或 HPC 集群套个门户，不算真正的云。Stelia 的 CTO 和首席工程师把自家生产环境的完整技术栈摊开讲了一遍：从硬件选型、固件（coreboot/OpenBMC）、编排（Kubernetes 只做内部控制面）、无盘网络启动（mkosi + UEFI HTTP netboot）、网络（underlay/overlay 分离 + 自研 SDN）、存储（SPDK + Ceph），一直到 QEMU GPU 虚拟化的 PCIe 拓扑陷阱。核心哲学一句话：**最小化状态、全开源组件、隔离靠虚拟机而非容器**。

## 🔑 关键内容

（以下均可在幻灯片/画面中看到，架构图细节来自 vision 逐帧转录）

- **什么才算"云"**：资源抽象、自助服务、按需、弹性、API 驱动、多租户——六条缺一不可。GPU 云额外要求 RDMA 互连（约 3.6 TBit/s 每节点）、快存储（"够用就行，不必最快"）、高密度服务器（单机柜 12-20 kW）。消费粒度分三档：一块 GPU（PCIe 直通）→ 一个 GPU 节点（需要 P2P/NVLink）→ 一个 GPU 集群（跨节点互连）。
- **对现有方案的吐槽**（讲者有 5 年以上 OpenStack 生产经验）：裸机出租是"伪装成云"；OpenStack 组件耦合太紧、控制面难做高可用；Kubernetes 直接对外则租户隔离不够（共享内核和驱动）。他们的选择：K8s 只做内部管理面，客户工作负载全部跑在容器化的 QEMU 虚拟机后面。
- **无状态节点**：服务器完全短命（ephemeral）——网络启动、OS 整个打进 initramfs 从内存跑、重启即拉最新镜像。传统 PXE→iPXE→rootfs 一长串被砍成 UEFI HTTP boot 一步。内部状态（overlay 网络、实例、IP 分配）全部建模为 Kubernetes CRD，自动获得 API/校验/watch 能力；控制器大多用 Rust 写。
- **网络分层**：underlay 只负责服务器互连（routing-to-the-host，每台主机跑 BGP speaker + loopback IP，交换机用开源 SONiC）；overlay 用 VXLAN/EVPN，分三类——K8s 集群网、租户私网、公网 overlay。公网 overlay 是自研 SDN：端点通过 CRD 公告自己的 IP/MAC/路由，节点上的 daemon 据此预填邻居表和路由表，避免 VXLAN 内邻居发现泛洪；对外再翻译成 BGP 交给硬件边缘路由器。公网走 IPv6，IPv4 稀缺所以用"端口切片 NAT"（一个公网 IPv4 按端口段分给多个实例）。
- **存储**："又快又可靠"不可兼得，所以拆两半——本地 NVMe 只做缓存（用 SPDK 绕过内核，RAID0+加密+LVM 后仍拿到裸盘 98% 吞吐，约 26 GB/s，画面转录为 20-26GB/s 区间，以幻灯片 PDF 的 26GB/s 为准）；网络存储用 Ceph 保可靠（文件走 virtio-fs、块走 SPDK、对象走 RadosGW、K8s 走 Rook）。
- **GPU 虚拟化的坑**（全片最硬核的一页）：GPU-GPU 和 GPU-NIC 流量本该走 PCIe P2P，但 **IOMMU 会强制 P2P 流量绕经 CPU root complex**——带宽直接从 3.6 TB/s 级掉到 180 GB/s。解法：网卡开 ATS（Address Translation Services）+ PLX 交换机开 ACS Direct Translation。NUMA 上按局部性选 GPU/CPU 核、vCPU 绑核、把拓扑信息透传给 guest；QEMU 里虚拟出 PCIe switch 让 guest 看得见真实拓扑。
- **趣闻**：NVIDIA GPU 托盘每块自带一个 OpenBMC 控制器；讲者们的机房在旧矿场，电力经常闪断，逼出了"一切无状态"的设计。

## 🛠 值得学的点（写给转 AI Infra 的 Java 工程师）

1. **CRD + Controller 模式是 K8s 之上构建平台的通用范式**——Stelia 把整个云的内部状态（网络、实例、IP）都建模为 CRD，控制器用 Rust 写。这和 Java 里的 Operator SDK / Quarkus Operator 思路完全一致，你已有的 Spring 经验（声明式配置、watch 事件循环）可以直接迁移。
2. **性能问题常常出在"看不见的拓扑"上**：IOMMU 强制 P2P 绕行导致 20 倍带宽损失，这种问题在应用层监控里完全不可见。做 AI Infra 要习惯往下多看两层（PCIe/NUMA/网卡固件）。
3. **"最小化状态"是分布式系统的第一生存法则**：无盘启动、重启即重建、控制面之外全部无状态——这比任何高可用技巧都管用，值得在自建服务里效仿。

## ⚠️ 局限

- vision 转录中个别数字与幻灯片 PDF 有出入（如 SPDK 吞吐 20 vs 26 GB/s、"a GPU"被误读为"½ GPU"），已按官方 PDF 校正；音频听不清处（如 Q&A 环节）依赖 VTT 字幕，转写有明显口音误差（"Stelia"被转成各种变体、"VXLAN"→"Vxline"）。
- 演讲自称"quick tour"，每页只讲 1-2 分钟，很多组件（自研 SDN daemon、L4 负载均衡）没有展开实现细节。

## 🖼 关键帧

![网络架构](assets/2026-12-31/aevdau-04-network.jpg)
*Networking 页：underlay（SONiC + routing-to-the-host）与 overlay（VXLAN/EVPN，三类 overlay）分离架构*

![网络启动](assets/2026-12-31/aevdau-03-netboot.jpg)
*OS deployment 页：Netbox → config service → netbootd → UEFI HTTP boot 的无盘启动流程*

![存储](assets/2026-12-31/aevdau-05-storage.jpg)
*Storage 页：本地 SPDK（4×Gen4 NVMe，98% 裸吞吐）+ 网络 Ceph 的分体设计*

![GPU虚拟化](assets/2026-12-31/aevdau-06-gpu-virt.jpg)
*Virtualization: GPUs 页：2 CPU / 4 PLX / 16 GPU / NVSwitch 的 PCIe 拓扑图*
