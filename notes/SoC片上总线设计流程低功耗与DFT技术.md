---
created_at: "2026-12-25"
updated_at: "2026-12-26"
tags:
    - 嵌入式
    - 微嵌
archived: false
---

[微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md) / 11. 基于ARM内核的SoC设计 / 11.2 SoC片上总线, 设计流程, 低功耗与DFT技术

# SoC片上总线, 设计流程, 低功耗与DFT技术

## SoC 片上总线 **重点**

- 片上总线 (On-Chip Bus) 是 SoC[^soc] 内部处理器, 存储器, DMA[^dma] 和 IP[^ip] 核之间的公共通信通路.
- 特点: 传输距离短, 时钟频率高, 带宽要求高, 延迟低, 功耗敏感, 接口标准化, 支持多主多从和仲裁.
- 常见片上总线标准:
    - AMBA[^amba] (Advanced Microcontroller Bus Architecture, 高级微控制器总线架构): ARM[^arm] 提出, 包含 AHB[^ahb], ASB[^asb], APB[^apb], AXI[^axi], ACE[^ace], CHI[^chi] 等.
    - Wishbone: 开源, 简单, 灵活的总线标准, 常用于 FPGA[^fpga] 和开源 SoC.
    - CoreConnect: IBM 提出, 含 PLB, OPB, DCR 等.
    - OCP (Open Core Protocol, 开放核协议): 面向 IP 核的标准化接口.
- AMBA 的 AHB 用于高性能模块, APB 用于低速外设, AXI 采用分离的读地址, 读数据, 写地址, 写数据和写响应通道, 支持乱序和突发传输; 桥接器实现 AHB/AXI 与 APB 之间的转换.

## SoC 设计技术 **重点**

1. 系统级设计和软硬件协同设计:
    - 从系统需求出发, 先进行系统建模, 性能分析和软硬件划分.
    - 权衡硬件实现 (速度快, 功耗低, 面积大) 与软件实现 (灵活, 开发快, 性能较低).
    - 使用 SystemC, ESL[^esl] (Electronic System Level) 等工具进行早期建模和验证.
2. IP 核设计与复用:
    - 采用标准化接口和 IP 库; 对 IP 进行功能验证, 时序验证和兼容性检查.
3. 低功耗设计:
    - 时钟门控 (Clock Gating), 电源门控 (Power Gating), 多电压域, 动态电压频率调整 (DVFS[^dvfs]), 总线编码降低翻转率等.
4. 可测试性设计 (DFT[^dft], Design for Test):
    - 扫描链, 内建自测试 (BIST[^bist]), 边界扫描 (JTAG[^jtag]) 等, 便于芯片测试和故障诊断.
5. 验证技术:
    - 功能仿真, 形式验证, FPGA 原型验证, 硬件仿真器 (Emulator) 等; 验证工作量通常占设计的大部分.
6. 物理实现:
    - 逻辑综合, 布局布线, 时序收敛, 信号完整性, 功耗分析和签核.

## SoC 设计流程 **重点**

一个典型的 SoC 设计流程:

1. 需求分析和系统规格制定.
2. 系统架构设计, 软硬件划分和总线选型.
3. IP 核选择, 配置和接口设计.
4. RTL[^rtl] 设计或集成, 建立验证环境.
5. 功能仿真和验证, 必要时进行 FPGA 原型验证.
6. 逻辑综合, 生成门级网表.
7. 布局布线 (Place and Route), 进行时序, 功耗和信号完整性分析.
8. 流片 (Tape-out) 和芯片测试.
9. 软件开发, 系统集成和产品验证.

## 片上总线举例 **重点**

典型 AMBA 系统: 处理器核和 DMA 作为 AHB 主设备, SDRAM[^sdram] 控制器, Flash 控制器作为 AHB 从设备, 低速 UART[^uart], GPIO[^gpio], 定时器挂在 APB 上; AHB 与 APB 通过桥接器连接; 仲裁器管理多个主设备访问, 译码器产生从设备选择信号. 这种分层总线结构可以兼顾高速数据传输和低速外设控制, 降低系统功耗和设计复杂度.

## 例题

**例 1**: 为什么 SoC 通常采用分层总线而不是把所有模块挂在一根总线上?

答: 高速模块 (CPU[^cpu], DMA, 存储器控制器) 需要高带宽和低延迟, 低速外设 (UART, GPIO) 对带宽要求低; 分层总线把高速和低速模块隔离, 通过桥接器连接, 可降低总线负载, 减少功耗, 简化低速外设设计, 避免慢速设备限制高速模块.

**例 2**: 软硬件协同设计的主要步骤是什么?

答: 建立系统模型, 进行性能分析和软硬件功能划分, 设计软硬件接口, 并行开发硬件和软件, 协同仿真和验证, 最后集成. 其核心是在早期权衡硬件和软件实现方案.

**例 3**: DFT 在 SoC 设计中的作用是什么?

答: DFT (Design for Test) 在芯片设计阶段加入扫描链, BIST, 边界扫描等测试结构, 使制造后的芯片能够检测制造缺陷, 提高故障覆盖率和测试效率.

## 常见考点

- 片上总线的特点和 AMBA, Wishbone 等标准.
- 软硬件协同设计的意义和基本流程.
- SoC 的低功耗设计, DFT 和验证技术.
- SoC 设计的完整流程.

## 相关笔记

- 上一篇: [SoC定义, 组成结构与IP核复用](./SoC定义组成结构与IP核复用.md)
- 下一篇: [ARM Cortex系列与基于ARM内核的SoC系统设计](./ARM-Cortex系列与基于ARM内核的SoC系统设计.md)
- 返回索引: [微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md)

[^soc]: System on Chip, 系统级芯片

[^dma]: Direct Memory Access, 直接存储器访问

[^ip]: Intellectual Property, 知识产权

[^amba]: Advanced Microcontroller Bus Architecture, 高级微控制器总线架构

[^ahb]: Advanced High-performance Bus, 高级高性能总线

[^asb]: Advanced System Bus, 高级系统总线

[^apb]: Advanced Peripheral Bus, 高级外设总线

[^axi]: Advanced eXtensible Interface, 高级可扩展接口

[^ace]: AXI Coherency Extensions, AXI 一致性扩展

[^chi]: Coherent Hub Interface, 一致性集线器接口

[^arm]: Advanced RISC Machine, 高级精简指令集机器

[^fpga]: Field-Programmable Gate Array, 现场可编程门阵列

[^esl]: Electronic System Level, 电子系统级

[^dvfs]: Dynamic Voltage and Frequency Scaling, 动态电压频率调整

[^dft]: Design for Test, 可测试性设计

[^jtag]: Joint Test Action Group, 联合测试行动组 (边界扫描测试接口)

[^bist]: Built-In Self-Test, 内建自测试

[^rtl]: Register Transfer Level, 寄存器传输级

[^sdram]: Synchronous Dynamic Random Access Memory, 同步动态随机存取存储器

[^uart]: Universal Asynchronous Receiver/Transmitter, 通用异步收发器

[^gpio]: General-Purpose Input/Output, 通用输入/输出

[^cpu]: Central Processing Unit, 中央处理器
