---
created_at: "2026-12-25"
updated_at: "2026-12-27"
tags:
    - 嵌入式
    - 微嵌
archived: false
---

[微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md) / 2. 计算机系统的结构组成与工作原理 / 2.2 CISC与RISC, 存储层次与并行技术

# CISC与RISC, 存储层次与并行技术

## 冯·诺依曼结构的瓶颈 **重点**

冯·诺依曼型计算机的两个本质特点是: 指令执行具有串行性, 存储器读取具有串行性. 程序和数据混合存放在单一存储器中, 由单一处理部件按取指, 分析, 执行的顺序依次处理, 这是性能瓶颈的主要原因.

改进分为两个层次: 改进冯·诺依曼体系结构本身, 以及发展各种并行技术.

## 指令系统改进: CISC 与 RISC **重点**

- ISA[^isa] (Instruction Set Architecture, 指令集体系结构) 的功能设计实质是确定软硬件的功能分配.
- CISC[^cisc] (Complex Instruction Set Computer, 复杂指令集计算机): 早期为减少访存, 降低软件难度而增加复杂指令, 复杂指令由微程序实现并固化到硬件中. 缺点是指令集庞杂, 译码复杂, 执行周期长, 不规整, 不利于流水线和 VLSI[^vlsi] 实现.
- 伯克利的研究表明: 程序中约 20% 的简单指令占运行时间的 80%, 而另外 80% 的复杂指令只占约 20% 的运行时间.
- RISC[^risc] (Reduced Instruction Set Computer, 精简指令集计算机) 的设计原则:
    1. 指令条数少, 格式简单, 易于译码.
    2. 设置足够的寄存器, 仅加载/存储指令可以访问存储器.
    3. 指令尽量由硬件直接执行, 通常在单周期内完成.
    4. 充分利用流水线.
    5. 强调优化编译器的作用.
- RISC 的复杂性主要在软件 (编译器), CISC 的复杂性主要在硬件 (控制器); CISC 程序代码较短, RISC 指令规整且便于流水线. 现代处理器出现融合趋势, 例如 Intel 处理器内部采用 RISC 内核执行常用简单指令, 复杂指令由微码实现.

## 存储器分层与总线改进 **重点**

- 利用程序访问的局部性原理, 将存储器分为寄存器组, cache, 主存储器和辅助存储器四级.
- 越靠近 CPU[^cpu] 的层次速度越快, 每位价格越高, 容量越小; cache-主存层次使速度接近 cache 而容量和价格接近主存, 主存-辅存层次使速度接近主存而容量和价格接近辅存.
- 哈佛体系结构把程序存储器和数据存储器分开, 使用独立的两套地址和数据总线, 可提供更大的存储器带宽.
- 互连结构: 总线是模块之间传送信息的公共通路; 模块分为能启动总线活动的主设备和被动响应的从设备; 现代标准总线包含数据传送线, 仲裁线, 中断同步线和公用线.
- 高速串行总线 (USB, SATA, PCI[^pci]-E[^pcie] 等) 采用差分信号, 包传送和点对点通信, 缓解并行总线的串扰和时钟偏斜问题.
- I/O[^io] 管理逐渐从 CPU 分离给硬件, 传输方式由程序查询发展到中断, DMA[^dma] (Direct Memory Access, 直接存储器访问) 和通道; 主机与外设的连接模式有辐射型, 总线型和通道型.

## 并行技术 **重点**

- 并行性 (Parallelism) 是指同一时刻或同一时间间隔内进行多种运算或操作, 包含同时性 (Simultaneity) 和并发性 (Concurrency).
- 三种基本思想: 时间重叠 (Time Interleaving), 资源重复 (Resource Replication) 和资源共享 (Resource Sharing).
- 并行层次:
    - 系统级并行 SLP[^slp]: 多处理器, 多磁盘等.
    - 指令级并行 ILP[^ilp]: 流水线, 超标量等.
    - 线程级并行 TLP[^tlp]: 同时多线程 SMT[^smt], 多核线程.
    - 电路级并行 CLP[^clp]: 组相联 cache, 先行进位加法器等.
- 多处理器系统: 多个 CPU 共享内存和系统总线, 操作系统可在 CPU 间迁移程序.
- 多核处理器 CMP: 单芯片集成多个 CPU 核, 共享片上缓存和内部总线, 核间通信不经过慢速片外总线; 从 ILP 转向 TLP 和 DLP[^dlp], 其中 ILP 对程序员透明, TLP 和 DLP 通常需要显式并行编程.
- 多机系统: MPP[^mpp] (Massively Parallel Processors, 大规模并行处理机), Cluster 机群, Blade 刀片服务器和 Grid 网格.
- 多核系统与多线程:
    - 细粒度多线程: 每个时钟周期切换线程, 可隐藏长短停顿, 但单线程执行变慢.
    - 粗粒度多线程: 仅在大开销阻塞 (如 L2 cache miss) 时切换, 开销小, 对单线程影响小, 但难以克服短阻塞.

## 超标量与超长指令字 **重点**

- 超标量 (Superscalar): 设置多条输入/执行流水线, 每个周期可取多条指令译码后发射; 保留站暂存待执行指令; 可提高指令吞吐量, 但硬件复杂, 流水线冒险增加, 需要动态调度机构.
- 超长指令字 VLIW[^vliw] (Very Long Instruction Word): 编译器在编译时找出并行性并调度指令, 把可并行执行的多条操作组装成一条很长的指令, 由多个独立执行部件分别执行; 编译器的指令调度能力决定成败, 代码密度较低, 兼容性较差, 不适用于通用计算领域.

## 例题

**例 1**: 为什么 RISC 处理器需要更多的寄存器?

答: RISC 规定只有加载/存储指令能够访问存储器, 算术逻辑指令只操作寄存器. 因此需要足够多的寄存器来保存操作数, 中间结果和地址, 以减少访存次数, 充分发挥流水线效率.

**例 2**: 某处理器有 4 个核, 程序员把程序改成 4 线程后性能没有明显提高, 可能原因有哪些?

答: 程序中可能存在大量串行部分或线程间依赖; 共享数据竞争和同步开销可能抵消并行收益; 存储器带宽或 I/O 可能成为瓶颈; 任务分配不均衡也会导致部分核空闲.

## 常见考点

- CISC 与 RISC 的设计原则, 优缺点及代表产品.
- 存储器分层结构和哈佛结构的特点.
- 并行性的三个基本思想, 四个并行层次.
- 多核, 超线程, 超标量和 VLIW 的基本概念.

## 相关笔记

- 上一篇: [计算机系统层次模型与冯诺依曼架构](./计算机系统层次模型与冯诺依曼架构.md)
- 下一篇: [Flynn分类与CPI, MIPS性能评测](./Flynn分类与CPI和MIPS性能评测.md)
- 返回索引: [微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md)

[^isa]: Instruction Set Architecture, 指令集体系结构

[^vlsi]: Very Large Scale Integration, 超大规模集成电路

[^cisc]: Complex Instruction Set Computer, 复杂指令集计算机

[^risc]: Reduced Instruction Set Computer, 精简指令集计算机

[^cpu]: Central Processing Unit, 中央处理器

[^pcie]: PCI Express, PCI 快速总线

[^pci]: Peripheral Component Interconnect, 外围组件互连

[^io]: Input/Output, 输入/输出

[^dma]: Direct Memory Access, 直接存储器访问

[^slp]: System-Level Parallelism, 系统级并行

[^ilp]: Instruction-Level Parallelism, 指令级并行

[^tlp]: Thread-Level Parallelism, 线程级并行

[^smt]: Simultaneous Multithreading, 同时多线程

[^clp]: Circuit-Level Parallelism, 电路级并行

[^dlp]: Data-Level Parallelism, 数据级并行

[^mpp]: Massively Parallel Processors, 大规模并行处理机

[^vliw]: Very Long Instruction Word, 超长指令字
