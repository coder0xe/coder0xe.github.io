+++
title = 'SOSP26'
date = 2026-11-26T10:55:09+08:00
description = "SOSP26论文阅读笔记"
draft = false
tags = ["SOSP"]
categories = ["论文笔记"]
keywords = ["SOSP26"]
+++

配图为对应论文原图的裁切，原作者见各篇署名，许可为 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。

## Scheduling Linux Threads under I/O Chiplet Wall Using cSwitch

Seunghyun An、Joontaek Oh、Ming Liu。[论文（SOSP ’26）](https://doi.org/10.1145/3830418.3843889)

### Problem

* 以 AMD EPYC 为例，计算 chiplet（compute chiplet，CC）中的核访问片外内存和设备时，需要经过 CC–I/O chiplet 链路、片间互连以及 I/O chiplet 内部结构，再到内存控制器或设备。多个核的请求会汇聚到这些共享路径上。论文将这条路径的带宽上限与竞争统称为 **I/O Chiplet Wall**，而不只是指 DRAM 带宽不足。

论文用 EPYC 9634 对这个问题进行了拆解：

* **吞吐到达上限后，继续增加并发主要增加排队。** 图 3 在 12 个 compute chiplet 上增加活跃核数。四类数据密集型负载的聚合内存带宽最终在约 330 GB/s 附近进入平台期，应用延迟继续上升。
* **下游拥塞会反向阻塞核。** NoC/NoI 的 credit-based flow control 会把内存侧的背压向上传播，最终体现为处理器 stall；单看 CPU 是否空闲，无法判断它的访存路径是否还可用。
* **同一 chiplet 上增加线程，会争抢固定容量的 CC–I/O 链路。** 图 5(a) 将单个 chiplet 的并发扩到 14 个 SMT 逻辑 CPU。与低并发的每核 DRAM 带宽相比，LLaMA、FT、CG、MG 分别最低降到约 1/2.1、1/1.7、1/2.4、1/1.7。图 5(b) 的 CXL.mem 带宽也表现出同样的趋势。
* **竞争不局限于共享数据或共享核的线程。** 请求可能在更远的共享链路汇合，导致没有直接协作关系的线程互相干扰。

* 这使 Linux EEVDF 的几个常用判断失效：空闲核不一定有可用带宽；放在同一 chiplet 上的“近”位置不一定更快；CPU 利用率均衡不代表访存路径均衡。图 7 用四个示意图概括了这些情况，图 8 则用实验验证。例如，图 8(c) 中，当 I/O chiplet 负载超过 80% 时，core-affinity 和 chiplet-affinity 策略分别出现最高 4.3×、4.5× 的性能退化，而使用其他路径的放置仍能保持较稳定的性能。

### Insight

* **线程调度可以被看作流量调度。** 线程是否运行、运行多久以及在哪个核运行，决定了请求从哪个入口注入、以多大速率穿过 I/O chiplet。因而可以借鉴网络交换机的流量管理：把 CC 到 I/O chiplet 的路径作为 ingress channel，把到内存和设备的路径作为 egress channel，将线程产生的通信表示为 cFlow。

  图 2 的纵轴是每个请求的 CPU 停顿周期。左图改变 RocksDB 的工作集大小，右图改变背景流量，在单个核上观察 OrientDB（ODB）和 Elasticsearch（ES）。EPYC 上的 ODB 随竞争增加出现约两倍的停顿周期。AMD 与 Intel 是整机平台对照，图 2 并未单独控制所有微架构差异。

  ![cSwitch Fig. 2：工作集和 I/O chiplet 负载对每请求停顿周期的影响](https://raw.githubusercontent.com/coder0xe/Picture-Bed/main/img/sosp26-cswitch-fig02.png)

* 这里的“switch”是软件抽象。cSwitch 没有在硬件中增加真实队列，也不直接调度每一个内存请求；它通过 CPU 时间片、运行队列优先级和线程迁移，间接控制请求注入。论文采用 bufferless、phantom queue 的思路，以低于硬件极限的虚拟容量及服务延迟、stall 等信号提前识别拥塞。

* 这个视角还区分了两类动作：如果出口资源已经过载，就减少注入；如果问题来自入口上的放置偏斜，而其他路径还有容量，就迁移线程。只做 CPU 负载均衡，或者只保留静态局部性，都无法同时处理这两种情况。

### Design

* 图 9 左侧给出系统路径。右侧用同一个 epoch 中的两个动作说明调度：入口拥塞时将 Th1 从 Core 1 迁至 Core 3，出口拥塞时限制 Th2 的运行。

  ![cSwitch Fig. 9：系统架构和连续 epoch 中的限流与迁移](https://raw.githubusercontent.com/coder0xe/Picture-Bed/main/img/sosp26-cswitch-fig09.png)

* **I/O Chiplet Loading Map：估计路径上的负载。** 每个 epoch 采样 architectural performance counters，记录入口、出口的请求/响应数量以及服务延迟。硬件并不直接暴露“哪个线程的请求经过哪个出口”，因此 cSwitch 对相邻快照作差，根据入口与出口请求增量推断映射；遇到多个入口汇向同一出口时，再以入口延迟增长作为权重，估计各自的贡献。这是一种推断，不是读取硬件内部队列的精确状态。

* **Chiplet Traffic Label：描述每条 cFlow。** 一条 cFlow 对应某个核上的线程到目标 DIMM 或设备的通信，一个线程可以产生多条 cFlow。标签包括三类信息：通信路径、请求量与服务延迟等性能属性，以及 stall 和访问延迟反映的竞争程度。标签随线程运行更新，并用 EWMA 与 hysteresis 抑制短时波动，避免调度动作频繁来回切换。

**cFlow scheduler：先限流，再按需要迁移。** 算法 1 的调度过程可以分成四步：

1. **初始放置保留局部性。** 新线程优先使用父线程所在调度域中的空闲核；容量不足时再扩大搜索范围。cSwitch 并没有放弃 cache affinity，而是在发生竞争后修正放置。
2. **从出口开始做 rate control。** 根据出口容量、延迟和各流需求计算 weighted max-min fair bandwidth share。对超过份额的流缩短 CPU 时间片，必要时暂时降低其运行队列优先级；未拥塞的通道交回默认调度策略处理。
3. **检查入口是否仍然拥塞。** 将暂定限流后的带宽估计更新到 Loading Map。如果入口仍被判为拥塞，再把高带宽需求线程列为迁移候选。
4. **按剩余带宽进行贪心匹配。** 将候选 cFlow 按需求、优先级和拥塞贡献排序，将入口按剩余容量排序，优先把高需求流放到有足够容量、与现有高流量重叠较少的路径。候选路径容量相近时仍优先考虑局部性，最后统一应用时间片与迁移计划。

* **MegaCFlow：保留协作线程的关系。** 应用可以提供分组提示，系统也可以利用同步行为等信号识别相关线程，将它们聚合成类似 coflow 的 MegaCFlow。若组的总需求不超过主要入口与出口的剩余容量，就作为一个单位调度，尽量放在共享入口的核上，并施加共享速率上限。只有当组需求超过路径容量时，才拆成子 cFlow，分散到其他路径，避免为维持局部性而把整组压在热点上。

* 实现上，cSwitch 基于 `sched_ext` 与 eBPF，允许用户态策略读取监测结果并生成限流、迁移和优先级调整计划，再由内核执行。它遵守 CPU affinity、cpuset 和 cgroup 约束，当前主要针对 socket 内的 chiplet fabric；现有 NUMA 与内存放置策略保持不变。

### Evaluation

* 主要平台为单台 Supermicro 服务器，CPU 是 **AMD EPYC 9634：12 个 compute chiplet、每个 7 个物理核，共 84 核，1 个 I/O chiplet**；内存为 1 TB DDR5，另配 4 × 256 GB Micron CZ120 CXL 内存模块。主评测关闭 SMT 与 Turbo，软件为 Ubuntu 22.04.5 LTS、Linux 6.19.6。比较对象为 Linux **EEVDF、ARCAS、Caladan+**：ARCAS 利用 chiplet 拓扑进行任务放置与内存分配，Caladan+ 使用微秒级监测和负载感知放置；论文强调二者都未显式建模动态 I/O chiplet 竞争。

* **综合性能（图 10、§5.2）。** 12 组应用场景在 DDR5 上运行，每组都以同场景的 EEVDF 为基线。轻载时 cSwitch 与 ARCAS 接近，正文报告相对 EEVDF 和 Caladan+ 的平均性能分别为 1.2× 和 1.9×。有背景流量时，正文报告相对 EEVDF 达到 **1.2–2.7×**，相对 ARCAS、Caladan+ 分别为 **1.4×、1.7×**。图 10(b) 的 ES 柱约为 **1.0×**，PR 约为 **2.65×**，因此 1.2–2.7× 不宜写成图中全部应用的实测范围。

  ![cSwitch Fig. 10：无背景负载与有背景负载时各调度器相对 EEVDF 的性能](https://raw.githubusercontent.com/coder0xe/Picture-Bed/main/img/sosp26-cswitch-fig10.png)

* **扩展性：图 13。** PageRank 的线程数增加时，无背景负载下 cSwitch 与 EEVDF 接近；存在竞争时，论文报告相对 ARCAS、EEVDF、Caladan+ 的性能分别为 1.4×、1.5×、3.9×。图的纵轴是相对单线程的性能，不能将纵轴数值直接解释为相对 EEVDF 的加速比。

* **机制是否分别有效：图 14。** (a) 在四个 compute chiplet 上加入 18 个异构背景线程，单独启用 ingress migration，最高获得 **1.5×** 性能提升，CG 收益最大。(b) 在内存控制器 0 制造竞争，单独启用 egress throttling，pointer chasing 与 RocksDB 的 **P99 延迟分别下降 57%、88%**。两张子图要分开读：(a) 是越高越好的性能，(b) 是越低越好的尾延迟；这比把限流和迁移混在一个总加速比中更能说明各自作用。

* **监测误差与系统开销。** 入口带宽估计在十个顺序读 worker 的实验中约有 10% 误差；出口实验中，在高负载 epoch 识别主要干扰线程的平均准确率为 95%。40 线程 PageRank 下，用户态调度器消耗 6.22 CPU-seconds，相当于应用 179.60 CPU-seconds 的 **3.46%**；其中 planner 计算为 1.75 CPU-seconds，即 **0.97%**。这些是 CPU 时间比例，不是应用 wall-clock 延迟增加比例。论文还报告，在 84 核、12 chiplet 配置下，相关数据结构约占系统内存的 0.01%。

### Appendix

* 这篇论文最值得保留的观点，是**调度器需要关注动态通信路径的容量，而不能用 CPU 利用率或物理距离代替性能判断**。对多租户工作负载而言，即使计算核互不重叠，只要请求共享 CC–I/O 链路、I/O chiplet 或内存出口，仍可能相互干扰。

阅读结果时有几个边界需要保留：

* **收益依赖可调整的空间。** §4.4 明确指出，cSwitch 最适合由不佳放置造成、尚可避开的拥塞。整个 I/O chiplet 接近全局饱和时，迁移收益会缩小，限流仍能控制过载与不均衡，但不能创造额外带宽。
* **映射和需求都依靠估计。** Loading Map 并不提供精确的请求归属，尤其多对一流量下依赖延迟权重。约 10% 误差与 95% 识别率来自特定实验，不能据此认为所有混合负载都有同样精度。
* **线程迁移不等于内存迁移。** 当前系统保持现有内存放置策略；不应将“选择更好的路径”理解为它会自动把热 DIMM 上的数据迁到其他 DIMM。
* **可移植性验证有限。** 作者还把系统移植到 Intel Xeon Gold 6530 Emerald Rapids，但因为共享 LLC 与片间路径可见性限制，只评测了 egress throttling；在 pointer-chasing 的 4,096 次访问窗口上，P99 延迟下降 33%。这支持限流机制可迁移，尚不能等价为完整 AMD 放置策略在 Intel 上得到同样验证。
* **SMT 配置。** 图 5 标明单个 chiplet 使用了 14 个 SMT 逻辑 CPU，§5.1 则将评测设置概括为关闭 SMT。原文没有解释两处的设置差异。

## Tierce: Observability-Driven Tiered Memory Management for Colocated Workloads

Hanchen Xu、Berkay Inceisci 等。[论文（SOSP ’26）](https://doi.org/10.1145/3830418.3843905)

### Problem

* DRAM + CXL 分层内存需要决定哪些页值得放进容量有限的快层。PACT 等系统用 **Page Access Criticality（PAC）** 估计页面迁移能节省多少未被并行请求掩盖的 CPU stall。
* 前台（FG）和后台（BG）合跑时，即使分别绑到不同的核，仍共享 LLC 和内存路径。BG 可以改变 FG 的 LLC miss 数和下游排队时延。硬件计数器若把两者的请求混在一起，页热度和 stall 估计就可能偏向流量更大的 BG。

### Insight

* **Space aliasing**（请求到达内存之前）：BG 把 FG 的 cache line 挤出 LLC，原本可以命中的访问变成内存请求。迁移页面可以降低 miss 的代价，LLC 隔离可以减少由合跑引入的 miss。
* **Time aliasing**（请求到达内存之后）：合跑改变访问延迟和请求重叠程度。如果高 MLP 后台和低 MLP 前台共用一个 tier-wide MLP，前台可隐藏的延迟会被高估，其页面的 PAC 会被压低。
* **Fig. 2：慢层放大合跑干扰。** 52 个 FG/BG 组合中有 17 个额外测试第二种 BG 核数配置。每种内存放置各运行 69 次，总计 138 次。以同一放置下的独跑时间为基线，slowdown 等于合跑时间除以独跑时间再减 1。全部页面放本地 DRAM 时，中位数 **8%**、最大 **34%**。全部放模拟 CXL 慢层时，中位数 **19%**、最大 **73%**。

  ![Tierce Fig. 2：本地 DRAM 与模拟 CXL 下的合跑减速 CDF](https://raw.githubusercontent.com/coder0xe/Picture-Bed/main/img/sosp26-tierce-fig02.png)

* **Table 3：同一 workload 的 L2 miss latency 增量**（合跑减独跑）同时反映 LLC 驱逐和下游延迟。在慢层上的跨 workload Pearson 相关系数为 **0.91**，排除客户端/服务端 workload 后为 **0.96**。这个信号依赖独跑基线，也无法定位到页，因此适合做离线解释，在线策略需要可归因的替代信号。

### Design

* **Fig. 4：从计数器到迁移都保留 workload 归属。**每个 execution domain 由不重叠的 CPU 集和独立 memory cgroup 组成。Tierce 在用户态扩展 PACT，并用内核实现每个域的快层容量限制。

  ![Tierce Fig. 4：按执行域归因的计数器和页面放置流水线](https://raw.githubusercontent.com/coder0xe/Picture-Bed/main/img/sosp26-tierce-fig04.png)

* **Domain-isolated placement**：每个域分别维护 PAC histogram、90th percentile 准入阈值和迁移队列。迁移 worker 轮询各域，通过 `move_pages()` 批量提升页面。若某域已达到快层上限，内核的 `kdemotiond` 从该域自己的 LRU 中先降级冷页，再接纳提升页。
* **wMLP**：启动时在单核上制造 LLC miss，校准 Linux CPU ID 对应的 Intel CHA/TOR Thread/Core-ID。按核、按内存 tier 过滤计数器，以「未完成请求累计数 ÷ 存在未完成请求的周期数」估计每核的 MLP，再在域内求平均。计数器有限，按 20 ms epoch 对 core–tier 组合做时间复用。用同一域的 LLC miss 数和 wMLP 折算 PAC，避免使用共享请求流的并行度稀释低 MLP workload 的 stall。
* **Latency-selective admission（LDLAT）**：PEBS 以 **350 cycles** 为硬件下限，再按 data source 保留慢层访问。入选样本按「实测延迟 ÷ 慢层样本延迟的 EWMA」加权。LDLAT-Dyn 用各域中最高的快层驱逐压力决定是否将软件门槛提高到 **700 cycles**，减少快层紧张时的低收益迁移。
* **Bounded LLC control**：用 Intel CAT 给 FG/BG 划分 LLC ways。Tierce 用独跑曲线和两个合跑校准点预测合跑曲线，找出预计性能比不分区基线下降不超过 1% 的最少 ways，作为动态控制的下限。上限由操作者设定，EMR 原型将范围固定为 **5–15 / 20 ways**。动态控制每 100 ms 检查 FG 的 LLC MPKI，低于 10 时逐次释放 1 way，高于 25 时一次恢复到上限。

### Evaluation

* **设置与基线（§5.1）**：双路 Intel Skylake（SKX）和 Emerald Rapids（EMR），修改后的 Linux 6.3。远端 NUMA 模拟慢层，SKX 本地/远端延迟为 **90/190 ns**，EMR 为 **110/199 ns**。主套件默认将每个 workload 的快层配额设为 RSS 的 **50%**，即快慢层 **1:1**。基线包括 NoTier（两层都有页、关闭迁移）、NBT、Colloid、Memtis、PACT 和同一组合的合跑 all-DRAM。主结果采用静态 CAT，SKX 是 **8/3 of 11 ways**，EMR 是 **15/5 of 20 ways**。动态 CAT 在 §5.8 单独测。
* **Fig. 8–9：按延迟挑选需要迁移的页。** 微基准中的 A、B 被访问的频率相同，但 B 的访问代价更高。每次交换布局后的 **20 秒**内，在 wMLP 上加 LDLAT，FG 提升页中落到 B 热区的比例由 **9% 升到 40%**。B 热区的绝对提升次数基本不变，FG 和全系统的提升次数分别降为原来的约 **1/4.3 和 1/5**。在 SKX 上，达到该阶段最终 chase rate 的 95% 所需时间从 **13 s 降到 1.2 s**。
* **Fig. 13：完整方案的合跑效果。** SKX 上 4 个 FG（bc-kron、bc-urand、Silo、sssp-kron）分别与 fotonik3d 和 pr-twitter 合跑，共 8 对。柱高是三次运行的前台性能均值，以同一组的合跑 all-DRAM 归一化。Tierce 相对 PACT 提升 **2.2%–12.6%**。例如 Silo + pr-twitter 的两根柱分别为 DRAM 参考值的 **95.6% 和 84.9%**，相差 10.7 个百分点，对应约 12.6% 的相对提升。

  ![Tierce Fig. 13：八组同机合跑的前台性能和 all-DRAM 参考](https://raw.githubusercontent.com/coder0xe/Picture-Bed/main/img/sosp26-tierce-fig13.png)

* **Fig. 11–12：服务型负载看尾延迟。** EMR 开环实验使用 **1:3** 的快慢层配比。ANN 在 **4,800 q/s** 时，Tierce、NoTier 和全 DRAM 的 p99 分别为 **2.7、6.8、1.5 ms**。Redis 在 **90k ops/s** 时，Tierce 和全 DRAM 的 p99 为 **422 µs 和 230 µs**。p99 从预定到达到完成计时，包含排队和服务。实心点表示能跟上请求到达率，空心点表示负载已超容量。
* **适用范围（§4.7、§5.6）**：远端 NUMA 模拟了慢层延迟，真实 CXL 设备、控制器和链路的影响仍需实测。论文只在最多两个并发域下评估 CHA/TOR 时间复用监测和动态 CAT 控制。独跑的 sssp-kron 上，各迁移方案均落后于 NoTier，作者将其归因于迁移开销高于放置收益。

### Appendix

* **MLP（Memory-Level Parallelism）**：有多少内存请求在途并相互重叠。相同的访问延迟在高 MLP 和低 MLP workload 上造成的 exposed stall 可以不同。
* **PEBS / LDLAT / CHA / TOR**：PEBS 是 Intel 精确事件采样机制。LDLAT 提供满足门槛的 load 样本及其延迟和来源。CHA 负责处理、路由 LLC miss，TOR 跟踪未完成请求。
* **CAT（Cache Allocation Technology）**：按 cache ways 限制 LLC 分配。本文用 Linux `resctrl` 更新掩码，用 LLC MPKI（每千指令的 miss 数）作为动态需求信号。

## You Can Always Get What You Want: CPU Virtualization Made Fast and Free

Yun Wang 等。[论文（SOSP ’26）](https://doi.org/10.1145/3830418.3843895)

### Problem

* Dedicated VM 用 **CPU pinning、posted interrupt 和 idle passthrough** 降低虚拟化开销。尤其是 idle passthrough，guest 执行 `HLT` 或 `MWAIT` 时可以留在 VM 内，省掉唤醒时的 VM exit / entry；这段时间物理核仍归它占用。
* 在作者的生产环境里，Dedicated VM 占售出实例的 78.71%，对应的 Exclusive hosts 占物理主机的 94.90%。但 74% 的 Dedicated VM 平均 CPU 利用率低于 10%，还有 23% 低于 1%（Fig. 1、3）。问题是**怎样回收这些空闲核，同时将延迟保持在专用 VM 的 SLO 容忍范围内**。

  ![DDVM Fig. 1：生产 Dedicated VM 的平均 CPU 利用率分布](https://raw.githubusercontent.com/coder0xe/Picture-Bed/main/img/sosp26-ddvm-fig01.png)

### Insight

* **低 CPU 用量不足以判断共享是否安全。**一方面，idle passthrough 会让宿主机把空闲 vCPU 也算成在用核。另一方面，Redis 等小包 I/O 服务可能 CPU 用得少，却频繁等中断。Fig. 6 用 VM 的 IOPS/CPU 区分这类负载。Fig. 11 在第 40 秒关闭 idle passthrough，前半段宿主机读数几乎一直是 100%，而 signature profiling 在切换前后都接近 guest 内部测量。
* **共享核会改变 idle passthrough 的收益。**独占时跳过 idle exit 可以缩短唤醒路径。两颗 vCPU 分时使用一颗物理核时，正在空等的 vCPU 可能耗完时间片，导致另一颗 vCPU 收到中断后仍要等；即便提前抢占，也要等前者先 VM exit。
* **Fig. 4（§3.3）**：横轴是超卖率超出 1× 的比例，48 vCPU / 44 pCPU 约为 1.1×。此时直接共享的 SLO 分数约为 **60**，低于受控实验采用的 **83.3**。在约 1.2× 的点上，图 4 给出直接共享约 53、DDVM 约 76，而 Table 3 给出 35.9 和 83.5。原文未解释这两处数值差异，以下结果各自按图表口径引用。

### Design

* **Dynamic-Dedicated VM（DDVM）**基于 KVM/QEMU，无需修改 guest。vCPU 保持 pinning，由 DDVM 显式重绑并在独占、共享两种模式间切换。共享核最多承载两个分时 vCPU，同一时刻整颗核（含 SMT 线程）归一个 VM（Fig. 5）。

  ![DDVM Fig. 5：共享准入、中断唤醒与空闲核回收机制](https://raw.githubusercontent.com/coder0xe/Picture-Bed/main/img/sosp26-ddvm-fig05.png)

* **Workload Signature Profiling**（§4.2）
  * 初始化时让 `HLT` / `MWAIT` 暂时触发 VM exit，从 VMCS 记录 guest 栈指针 `RSP`。连续 5 次空闲退出观察到同一签名后开启 idle passthrough，再用毫秒定时器采样识别空闲，修正宿主机 CPU 用量。
  * VM 共享资格看三个条件：CPU 用量低（通常每核 <10%）、IOPS/CPU <100、反复匹配空闲签名。其中 IOPS/CPU 用 VM 内所有 vCPU 的总量计算，I/O 活动由 virtio ring 的描述符估算。生产以 400 ms 为 epoch，在同一 NUMA 节点给符合条件的 VM 选低负载搭档。共享 vCPU 变忙或对时延敏感时，拆对并将该 vCPU 重绑到本节点合适的低负载核。找不到合适的核才考虑将整个 VM 跨主机实时迁移。
* **Mediated Posted Interrupt（Mediated PI）**（§4.3、Fig. 8）：目标 vCPU 已运行时沿用硬件 posted interrupt 路径。目标被阻塞或抢占时，host 收到中断通知后提升其优先级并尽快重新调度。系统也会提升同一 VM 的其他 vCPU 的优先级，覆盖硬中断和后续包处理分布在不同 vCPU 的情况。同核有多个唤醒请求时按队列处理。
* **Occupancy-aware Idle Reclamation**（§4.4、Fig. 9）：核被独占时保留 idle passthrough；两颗 vCPU 共用一核时，`HLT` 提前退出到 host。Fig. 9 的三条时间线对应原始 PI 等时间片、Mediated PI 把 VM exit + entry 留在响应路径、再加 idle reclamation 后只需等待目标 vCPU 的 VM entry（图示的共享空闲场景）。

### Evaluation

* **实验环境**（Table 2）：双路 Intel Xeon Platinum 8269CY，共 52 核 / 104 线程，192 GB DDR4，host Linux 4.9.168，guest Linux 5.10.134。受控实验将 guest 局限在单 NUMA 节点内。
* **组件对比**（§5.3，Fig. 12、Table 3）：无共享 Dedicated VM 是归一化基线。其余三个配置在 1.2× 下比较（48 vCPU / 40 pCPU），分别为直接超卖、仅加 Mediated PI，以及同时启用 Mediated PI 和 Idle Reclamation。
  * Fig. 12 的纵轴是相对 Dedicated VM 的 P99，对数刻度上 **100%** 为基线。按图中 10 组操作的柱值复算，直接超卖和完整 DDVM 的归一化 P99 几何均值约为基线的 **4.644× 和 1.527×**，因此完整 DDVM 相对直接超卖下降 **67.1%**，相对独占基线仍高 **52.7%**。直接超卖的 TCP 连接循环最高约 **22.1×**。图注虽写了八种 workload，复算采用实际画出的十组操作。
  * Table 3 的四种配置 SLO 分数依次为 **100、35.9、41.3、83.5**。这是受控实验的复合得分，综合平均、P99 和最大时延。Fig. 12 单独报告 P99，生产部署另有工单和 steal time 数据。
* **强制共享的代价**（§5.4，Table 4）：把 YCSB、Memcached、MySQL 等负载强制放到共享核上，忽略 profiler 的准入判定。完整 DDVM 的聚合 SLO 分数在 1.1× / 1.2× / 1.33× 分别为 **63.7 / 55.1 / 49.3**，都低于 83.3。即使是生产使用的 1.1×，共享哪些 VM 仍然直接影响结果。
* **生产部署**（§5.5，Fig. 13–14、Table 3）：37 个区域、约 9.2 万台服务器，采用约 1.1× 超卖。图 13 的主机平均物理 CPU 利用率从 **7.42% 提高到 8.20%**，即相对提高 **10.5%**。从仅部署 Mediated PI 的 7 个月到运行完整方案的 32 个月，平均每月性能工单率由 **0.0095% 降到 0.00035%**。论文只计归因于 CPU 超卖或调度的工单，未给出该比例的分母。图 14 的约 **66.7%** 降幅是一个区域的 steal-time 事件数。

  ![DDVM Fig. 13：部署前后生产主机平均和各分位点的 CPU 利用率](https://raw.githubusercontent.com/coder0xe/Picture-Bed/main/img/sosp26-ddvm-fig13.png)

* **生产边界（Table 5、§7）**：相比无共享的 Dedicated VM，DDVM 中 steal time 超过 5% 的采样比例从万分之 0.86 增至万分之 6.1。作者用工单率衡量用户可见影响，并将 steal time 用作辅助信号。更高超卖比例还涉及 profiler 的识别能力和未建模的 cache、内存带宽干扰。

### Appendix

* **CPU 超卖率**：配置的 vCPU 数 ÷ 可承载它们的 pCPU 数。48 / 44 ≈ 1.1×，48 / 40 = 1.2×。
* **SLO score**（§3.2）：分别计算每轮的平均、P99、最大时延相对独占基线的比值，再对每项跨运行取算术均值，记为 $\bar{S}_{avg}$、$\bar{S}_{99}$、$\bar{S}_{max}$。复合放大倍数为 $(\bar{S}_{avg} + 1.2\bar{S}_{99} + 0.5\bar{S}_{max})/2.7$，得分是 100 除以该倍数。**83.3** 对应复合放大倍数约为 **1.2**，单项 P99 的涨幅可以不同。
* **Steal time**：vCPU 已经可运行但拿不到物理核的时间。论文用 KVM 在宿主机侧的计数采样。
