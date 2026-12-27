---
created_at: "2026-12-25"
updated_at: "2026-12-26"
tags:
    - 嵌入式
    - 微嵌
archived: false
---

[微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md) / 4. 总线技术与总线标准 / 4.3 AMBA, PCI, PCI-E与UART总线标准

# AMBA, PCI, PCI-E与UART总线标准

## 总线标准的基本特性 **重点**

总线标准是对总线信号含义, 数据格式, 时序关系, 信号电平, 控制逻辑和物理连接器等的统一规定. 一般从四个方面描述:

- 物理特性: 连接线数量, 插头插座形状, 引脚排列等.
- 功能特性: 每条信号线的功能和逻辑含义.
- 电气特性: 信号传递方向, 有效电平, 驱动能力等.
- 时间特性: 信号有效持续时间及相互之间的时序关系.

## 片上 AMBA 总线 **重点**

AMBA[^amba] (Advanced Microcontroller Bus Architecture, 高级微控制器总线架构) 是 ARM[^arm] 公司提出的片上总线标准, 独立于处理器和制造工艺, 便于 IP[^ip] 核重用和多处理器系统设计.

- AHB[^ahb] (Advanced High-performance Bus, 高级高性能总线): 高性能多主设备总线, 支持突发传输, 流水线传输和多主仲裁, 用于连接处理器, 存储器控制器和高速外设.
- ASB[^asb] (Advanced System Bus, 高级系统总线): 与 AHB 类似, 但数据总线为双向复用, 性能较低, 已较少使用.
- APB[^apb] (Advanced Peripheral Bus, 高级外设总线): 低复杂度, 低功耗, 非流水线总线, 用于连接 UART[^uart], 定时器, GPIO[^gpio] 等低速外设, 通过桥接器与 AHB 相连.
- AXI[^axi] (Advanced eXtensible Interface, 高级可扩展接口): AMBA 3.0 引入, 高性能, 高带宽, 分离地址和数据通道, 用于 Cortex-A/R 系列.
- ACE[^ace] (AXI Coherency Extensions, AXI 一致性扩展): 支持带 cache 的多主系统的一致性.
- CHI[^chi] (Coherent Hub Interface, 一致性集线器接口): 面向服务器和网络的高扩展性一致性互连.
- ATB[^atb] (Advanced Trace Bus, 高级跟踪总线): 用于调试跟踪信息传输.

### AHB 总线结构

AHB 系统由以下部分组成:

1. AHB 主设备 (Master): 提供地址和控制信号, 发起读写传输.
2. AHB 从设备 (Slave): 在地址范围内响应读写, 返回传输状态.
3. AHB 仲裁器 (Arbiter): 保证任一时刻只有一个主设备获得总线.
4. AHB 地址译码器 (Decoder): 对地址译码, 产生从设备选择信号 HSELx.
5. AHB 多路选择器 (Multiplexer): 选择参与本次传输的主设备和从设备.

AHB 主要信号:

| 信号         | 方向   | 作用                                          |
| ------------ | ------ | --------------------------------------------- |
| HCLK         | 时钟   | 总线时钟, 所有信号相对其上升沿                |
| HRESETn      | 输入   | 总线复位, 低电平有效                          |
| HADDR[31:0]  | 主设备 | 32 位地址总线                                 |
| HTRANS[1:0]  | 主设备 | 传输类型: IDLE, BUSY, NONSEQ, SEQ             |
| HWRITE       | 主设备 | 1 写, 0 读                                    |
| HSIZE[2:0]   | 主设备 | 传输大小: 字节, 半字, 字等                    |
| HBURST[2:0]  | 主设备 | 突发类型: 单次, 4/8/16 拍增量或回环           |
| HPROT[3:0]   | 主设备 | 保护控制: 取指/数据, 特权/用户, 可缓存/可缓冲 |
| HWDATA[31:0] | 主设备 | 写数据总线                                    |
| HRDATA[31:0] | 从设备 | 读数据总线                                    |
| HREADY       | 从设备 | 高表示传输完成, 可拉低扩展传输                |
| HRESP[1:0]   | 从设备 | 响应状态: OKAY, ERROR, RETRY, SPLIT           |
| HSELx        | 译码器 | 从设备选择信号                                |
| HBUSREQx     | 主设备 | 主设备 x 的总线请求                           |
| HLOCKx       | 主设备 | 请求锁定总线                                  |
| HGRANTx      | 仲裁器 | 主设备 x 获得总线授权                         |

APB 总线比 AHB 简单, 主要用于低带宽外设, 典型信号包括 PCLK, PRESETn, PSEL, PENABLE, PWRITE, PADDR, PWDATA, PRDATA, PREADY 等. AHB 到 APB 的桥接器把 AHB 传输转换为 APB 时序.

## PCI 总线

- PCI[^pci] (Peripheral Component Interconnect, 外围组件互连) 是并行共享总线标准, 支持 32 位或 64 位数据宽度, 常见工作频率为 33MHz 或 66MHz.
- 主要特点: 支持即插即用 (配置空间), 突发传输, 主设备 DMA[^dma], 多主设备仲裁, 独立于处理器的电气规范.
- 电气特性: 提供 5V 和 3.3V 两种信号环境, 同一总线不能混用; 采用反射波驱动方式, 驱动器只驱动信号幅度的一半, 信号到达目标后反射叠加达到所需电压, 以降低功耗和电磁干扰.
- 典型带宽: 32 位, 33MHz 时峰值约为 $33\times10^6 \times 32/8 = 132\text{MB/s}$; 64 位, 66MHz 时约为 528MB/s.
- PCI-X[^pcix]: 对 PCI 的扩展, 支持 64 位, 133MHz, 峰值带宽约 1GB/s, 但仍是并行共享总线, 频率进一步提升受时钟偏斜和负载限制.

## PCI-E 总线

- PCI-E[^pcie] (PCI Express) 采用高速串行, 点对点, 全双工互连, 取代并行共享的 PCI 总线.
- 链路可以由多个 Lane 组成, 常见 x1, x2, x4, x8, x16; 每个 Lane 有独立的发送和接收差分对, 支持同时双向传输.
- 采用包交换和分层协议: 事务层, 数据链路层和物理层; 支持热插拔, 电源管理和服务质量.
- PCI-E 1.0 每 Lane 单向原始波特率为 2.5G baud, 采用 8b/10b 编码: 有效数据率为 $2.5\text{G} \times 8/10 = 2\text{Gb/s} = 250\text{MB/s}$ (单向). x16 的理论单向带宽约为 $16 \times 250\text{MB/s} = 4\text{GB/s}$.
- PCI-E 2.0 将每 Lane 波特率提高到 5G baud, 有效数据率约 500MB/s (单向); PCI-E 3.0 起采用更高效的编码和更高波特率.
- 相比 PCI, PCI-E 的改进: 串行点对点减少引脚和串扰, 全双工提高带宽, 支持更多 Lane 扩展, 更易实现高速和低功耗.

## 通用异步串行总线标准 **重点**

异步串行通信的帧格式, 波特率和差错控制见 [UART 基础知识](./UART基础知识.md).

## 例题

**例 1**: 计算 PCI-E 1.0 x4 链路的单向有效带宽.

答: 每 Lane 有效数据率 $=2.5\text{G} \times 8/10 = 2\text{Gb/s}=250\text{MB/s}$; x4 单向带宽 $=4 \times 250\text{MB/s}=1000\text{MB/s}=1\text{GB/s}$ (以十进制计).

**例 2**: AHB 和 APB 各适合连接什么类型的设备?

答: AHB 适合 CPU[^cpu], 存储器控制器, DMA 控制器和高速外设等高带宽模块; APB 适合 UART, 定时器, GPIO 等低带宽外设, 通过桥接器避免慢速设备直接占用高性能总线.

**例 3**: PCI-E 与 PCI 相比有哪些主要改进?

答: PCI-E 采用串行点对点差分传输, 支持全双工和多 Lane 扩展, 不需要共享总线仲裁, 引脚少, 抗干扰能力强, 带宽高; PCI 是并行共享总线, 存在负载和时钟偏斜限制.

## 常见考点

- AMBA 的子标准及 AHB, APB 的特点和典型信号.
- PCI 总线的基本特点, 电气特性和带宽计算.
- PCI-E 的串行点对点, 全双工, Lane 结构和编码效率.
- 异步串行帧格式, 波特率和 CRC 的作用.

## 相关笔记

- 上一篇: [总线周期, 同步, 半同步, 异步与周期分裂时序](./总线周期与同步半同步异步及分裂时序.md)
- 下一篇: [半导体存储器概述](./半导体存储器概述.md)
- 返回索引: [微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md)
- 跨书参考: [CAN通信](./CAN通信.md)

[^amba]: Advanced Microcontroller Bus Architecture, 高级微控制器总线架构

[^arm]: Advanced RISC Machine, 高级精简指令集机器

[^ip]: Intellectual Property, 知识产权

[^ahb]: Advanced High-performance Bus, 高级高性能总线

[^asb]: Advanced System Bus, 高级系统总线

[^uart]: Universal Asynchronous Receiver/Transmitter, 通用异步收发器

[^gpio]: General-Purpose Input/Output, 通用输入/输出

[^apb]: Advanced Peripheral Bus, 高级外设总线

[^axi]: Advanced eXtensible Interface, 高级可扩展接口

[^ace]: AXI Coherency Extensions, AXI 一致性扩展

[^chi]: Coherent Hub Interface, 一致性集线器接口

[^atb]: Advanced Trace Bus, 高级跟踪总线

[^pci]: Peripheral Component Interconnect, 外围组件互连

[^dma]: Direct Memory Access, 直接存储器访问

[^pcix]: PCI eXtended, 扩展 PCI 总线

[^pcie]: PCI Express, PCI 快速总线

[^cpu]: Central Processing Unit, 中央处理器
