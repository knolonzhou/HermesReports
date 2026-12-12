# 从零自建 GPU 云：全套开源技术栈实录（FOSDEM 2026 虚拟化与云基础设施 track）

- **视频直链**：https://video.fosdem.org/2026/h2213/AEVDAU-building_cloud_infrastructure_for_ai.mp4
- **来源页面**：https://archive.fosdem.org/2026/schedule/event/AEVDAU-building_cloud_infrastructure_for_ai/
- **幻灯片 PDF**：https://fosdem.org/2026/events/attachments/AEVDAU-building_cloud_infrastructure_for_ai/slides/266874/cloud_inf_0cluewl.pdf
- **讲者**：Dave Hughes（CTO）+ Lukas Stockner（Principal Engineer），来自 GPU 云公司 Stelia；Stockner 是 Blender 贡献 11 年的老兵（分布式渲染出身）
- **时长**：24 分 49 秒（FOSDEM 2026-01-31，H.2213）

## 📺 视频讲了什么

市面上多数"GPU 云"要么是裸金属租赁（买机器、装镜像、把 BMC 钥匙一交了事），要么在 OpenStack/Kubernetes 上硬凑，都不是真正的多租户云。这场演讲是 Stelia 团队用**纯开源技术栈自建生产级 GPU 云**的全景实录：硬件选型→固件（coreboot/OpenBMC）→无状态 OS 部署（mkosi + UEFI HTTP netboot）→网络（SONiC + BGP + 自研 VXLAN SDN）→存储（SPDK + Ceph）→虚拟化（裸 QEMU，弃用 KubeVirt），每层都给出"我们为什么这么选、踩过什么坑"。信息密度极高的 25 分钟，全程官方 VTT 字幕。

## 🔑 关键内容（VTT 字幕 + bl vision 逐页读幻灯片 + 官方 slides PDF 三方交叉核对）

1. **GPU 云的三档消费尺度**（画面页 5）：一块 GPU（PCIe passthrough 直通即可）→ 一个 GPU 节点（需要 P2P 和 NVLink 类互联）→ 一个 GPU 集群（跨节点 RDMA 互联）。多租户云必须三档都能卖，这决定了下面每一层的设计。
2. **现有方案为何不行**（画面页 6）：OpenStack 组件耦合太紧（控制平面做不到高可用，重启 DHCP 会牵动网络组件），是为自家私有云设计的，硬做公有云多租户很痛苦——讲者有 5 年+ 生产运维经验背书；Kubernetes 容器共享内核和驱动，租户隔离不足（客户想用不同版本 GPU 驱动就没辙）；结论是**客户负载一律跑在 VM 里，K8s 只做内部管理平面**。
3. **设计五原则**（画面页 7）：处处冗余（上千租户没法约维护窗口）、消灭手工步骤、隔离同时为 QoS 和安全、标准化、**最小化状态**。最后一条是血泪教训：早期 MVP 到处有状态，而他们的机房是旧矿场改造、电力经常闪断，有状态基础设施断电重启就是灾难——最终形态是**服务器完全无状态可抛弃**：网络启动、OS 整个塞进 initramfs 从内存跑，重启即拉最新镜像（K8s/Ceph 控制面和 Ceph 存储除外）。
4. **OS 部署流水线**（画面页 11 流程图）：UEFI HTTP boot 跳过传统 PXE/iPXE 链，固件直接 DHCP→下载打包了"Linux 内核+整个 Debian 发行版+主机配置"的 UEFI 二进制；配置来自 Netbox（数据中心资产/IP 管理系统），启动后 PID 1 先用模板渲染配置再交接 systemd。镜像用 mkosi（systemd 项目的构建工具）产出。
5. **网络分层**（画面页 12-15）：underlay 只管服务器互通——每台主机跑 BGP 守护进程、宣告 loopback，"routing to the host"拓扑随便搭（双网卡接两台交换机都不用玩 MLAG）；交换机用 SONiC（开源网络操作系统）。overlay 用 VXLAN/EVPN，分 K8s 集群、公网、租户三类。公网 overlay 是自研 SDN：每个端点（实例/负载均衡/边缘路由）以 K8s CRD 宣告自己的 IP/MAC/路由，守护进程 watch 后写 Linux 路由和邻居表，最终翻译成 BGP 交给硬件边缘路由器；公网 IPv6 为主、IPv4 按**端口段切片**共享（每实例分一段端口做 NAT，解决 IPv4 稀缺）。RDMA 网络必须硬件加速（**3.6 Tbit/s** 每节点，8×400G 网卡配置），InfiniBand 用 PKey 分区、RoCE 用交换机 VLAN 隔离。
6. **存储双轨制**（画面页 16，SPDK 分层图）："又快又可靠"不可兼得，于是拆开：本地 NVMe 快但易失（只做缓存），网络存储用 Ceph 保可靠（文件走 virtio-fs、块走 SPDK、对象走 RadosGW、K8s 走 Rook）。本地盘的坑：传统 RAID0+LVM+dm-crypt+virtio-blk 软件栈会把 4 块 Gen4 NVMe 卡在软件瓶颈上，换 **SPDK**（用户态存储框架，绕过内核直接驱动硬件，类比网络界的 DPDK）后即使叠加加密+LVM+限速仍拿到裸吞吐的 98%（slides PDF 印 26GB/s；视频画面被 bl 读作 20GB/s，以 PDF 为准）。
7. **虚拟化的 PCIe 拓扑大坑**（画面页 17-18，本场最干货）：弃 KubeVirt（为"把遗留应用塞进 K8s"设计，他们要的恰恰是彻底隔离），直接在容器里跑裸 QEMU + 小 wrapper。GPU 服务器要点：按 NUMA 亲和选 GPU 和 CPU 核、vCPU 钉核（性能+防侧信道）、把拓扑透传给 guest 让它自己调度。**致命陷阱**：IOMMU 开着时 GPU↔网卡 P2P 流量全被强制绕经 CPU root complex，2.6TB/s 的链路瞬间掉到 180GB/s——解法是网卡开 ATS（Address Translation Services）+ PCIe 交换机开 ACS Direct Translation，让流量直连；代价是必须信任网卡固件不作恶。GPU 混切（部分直通部分共享）最难，各厂商私有配置，讲者期待未来标准化。

![什么是 GPU 云：三档消费尺度](assets/2026-12-13/gc_whatgpucloud.jpg)
![设计云 101：五原则](assets/2026-12-13/gc_design101.jpg)
![OS 部署：无状态节点 + UEFI HTTP netboot](assets/2026-12-13/gc_osdeploy.jpg)
![网络分层：underlay 命名空间 + 三类 overlay](assets/2026-12-13/gc_overlay.jpg)
![SPDK 存储栈：vfio 直通 NVMe + vhost-user 到 VM](assets/2026-12-13/gc_spdk.jpg)
![QEMU 虚拟化：NUMA/PLX/PCIe 拓扑](assets/2026-12-13/gc_virt.jpg)

## 🛠 值得学的点（写给想转 AI Infra 的 Java 工程师）

1. **"K8s 只做控制平面、客户负载进 VM"是当前 GPU 云的主流答案**：K8s 的 CRD+controller 模式（声明资源→控制器调谐）被他们当"免费的 API 平台"用——IP 分配、overlay、实例全是 CRD，白得校验/patch/watch 一整套。这就是 Operator 模式的基础设施版，Java 工程师玩过 Spring Cloud Kubernetes 的话概念完全同构。
2. **无状态化是运维的终极杠杆**：整台服务器"重启即重生"（镜像全在 initramfs），配置全外置到 Netbox——等价于把 cattle-not-pets（牲口不是宠物）哲学推到极致。任何有状态的自管系统（比如你团队的 Jenkins/Artifactory）都值得按这个思路审一遍。
3. **性能问题常出在"看不见的强制路径"上**：IOMMU 把 P2P 流量拽回 CPU 那个坑（2.6TB/s→180GB/s）提醒我们：AI Infra 的性能悬崖往往不在计算而在数据路径，排查时先画清楚"数据实际走的物理路径"再看数字。

## ⚠️ 局限

- 25 分钟讲完整栈，讲者自己承认"很多细节没法展开"（如 InfiniBand PKey 细节一句带过）；全场无 demo、无实机画面，均为幻灯片+架构图。
- SPDK 吞吐数字幻灯片 PDF 印 26GB/s、视频画面 OCR 读出 20GB/s，取 PDF 值；全片未出现任何价格/成本数据，"是否真需要买六位数机箱"这个议题只在摘要里提了、正文未展开。
- VTT 机器转写错漏多（KubeVirt→"QBurt"、Ceph→"SAF"、SPDK→"respdka"、FRR→"beach pdman"、Stelia→"Stella"），已按官方 slides PDF 逐项纠正；公司名以 PDF 邮箱域 stelia.ai 为准。
