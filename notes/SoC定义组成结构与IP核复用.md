---
created_at: "2026-12-25"
updated_at: "2026-12-26"
tags:
    - 嵌入式
    - 微嵌
archived: false
---

[微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md) / 11. 基于ARM内核的SoC设计 / 11.1 SoC定义, 组成结构与IP核复用

# SoC定义, 组成结构与IP核复用

## SoC 的定义与发展 **重点**

- SoC[^soc] (System on Chip, 系统级芯片) 又称 SLI[^sli] (System Level Integrated Circuit, 系统级集成电路), 是将一个完整电子系统集成到单一芯片上的技术.
- 20 世纪 90 年代初出现 SoC 概念, 是 ASIC[^asic] 和 ASSP[^assp] 的发展延伸; 深亚微米集成电路技术使在单芯片上集成处理器核, 存储器, 专用功能模块和 I/O[^io] 接口成为可能.
- SoC 通常集成:
    - 嵌入式处理器核 (MPU, MCU, DSP 或专用处理器).
    - 存储器 (SRAM[^sram], SDRAM[^sdram], Flash ROM[^rom] 等).
    - 专用功能模块 (ADC[^adc], DAC[^dac], PLL[^pll], 图形运算单元, 音视频编解码器等).
    - I/O 接口 (USB, UART[^uart], Ethernet, GPIO[^gpio], SPI[^spi], I2C[^i2c] 等).
    - 甚至嵌入式软件 (RTOS, 网络协议栈, 应用软件).
- SoC 是专用器件, 单个芯片本身就是一个系统, 减少板级二次集成, 具有体积小, 功耗低, 性能高, 可靠性高, 成本低等优点.

## SoC 的组成结构 **重点**

一个典型 SoC 通常包含以下部分:

1. 处理器核: 运行操作系统和应用程序, 可包含 MMU[^mmu], cache, 协处理器和中断控制器.
2. 片上存储器: SRAM, ROM, Flash 及存储器控制器, 用于存放程序和数据.
3. 片上总线: 连接处理器, 存储器和外设的互连网络, 如 AMBA[^amba], Wishbone.
4. 外设 IP[^ip] 核: UART, GPIO, 定时器, PWM[^pwm], ADC, LCD[^lcd] 控制器, USB, 以太网, DMA[^dma] 控制器等.
5. 模拟和数模混合模块: PLL, 电源管理, ADC/DAC, 高速接口等.
6. 时钟和复位管理: 时钟产生, 分频, 门控, 复位控制.
7. 调试和测试接口: JTAG[^jtag], 片上调试, 可测试性设计 (DFT[^dft]) 电路.

## IP 核与 IP 复用 **重点**

- IP 核 (IP Core) 是经过验证, 可重复使用的功能模块; SoC 设计大量重用第三方 IP, 降低设计复杂度和周期.
- 软核: 可综合的 RTL[^rtl] 描述, 灵活性高, 不依赖工艺, 需要综合和布局布线.
- 硬核: 预先布局布线的版图, 性能可靠但不可修改, 与工艺绑定.
- 固核: 提供门级网表或部分实现的核, 介于软核和硬核之间.
- IP 复用带来的问题: 接口标准不统一, 验证复杂, 质量评估和知识产权保护.

## SoC 与 MCU, ASIC 的比较 **重点**

- MCU: 芯片内集成 CPU[^cpu], 小容量存储器和少量外设, 面向控制, 资源有限, 软件简单.
- SoC: 集成多个处理器核和丰富 IP, 可运行复杂操作系统, 面向应用处理器和复杂嵌入式系统.
- ASIC: 为特定应用定制的集成电路, 全定制设计性能高, 成本高; SoC 常基于 IP 复用和可编程处理器, 更灵活.
- SoC 的优点: 集成度高, 系统体积小, 功耗低, 性能高, 可靠性高, 成本低; 挑战: 设计复杂度高, 验证工作量大, 测试困难, IP 质量和兼容性问题, 软硬件协同设计.

## 例题

**例 1**: 一个智能手表 SoC 可能包含哪些模块?

答: 低功耗处理器核 (如 Cortex-M 系列), SRAM/Flash, 蓝牙/WiFi 基带, 传感器接口 (I2C/SPI), ADC, GPIO, 显示驱动, 电源管理单元, 时钟和复位模块, 触摸控制器等.

**例 2**: 为什么 SoC 大量使用 IP 核复用?

答: SoC 集成度越来越高, 从零设计所有模块成本高, 周期长; 复用经过验证的 IP 核可缩短开发周期, 降低风险, 使设计团队专注于系统架构和差异化功能.

**例 3**: SoC 设计为什么需要软硬件协同设计?

答: SoC 中部分功能可以用硬件加速实现, 部分由软件运行; 硬件性能, 功耗, 面积与软件灵活性和开发时间之间存在权衡; 软硬件协同设计能早期评估划分方案, 避免后期返工.

## 常见考点

- SoC 的定义, 组成和优点.
- IP 核的三种类型和 IP 复用.
- SoC 与 MCU, ASIC 的区别.
- SoC 设计面临的挑战.

## 相关笔记

- 上一篇: [嵌入式软件层次, U-Boot引导与嵌入式Linux启动](./嵌入式软件层次U-Boot引导与嵌入式Linux启动.md)
- 下一篇: [SoC片上总线, 设计流程, 低功耗与DFT技术](./SoC片上总线设计流程低功耗与DFT技术.md)
- 返回索引: [微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md)

[^soc]: System on Chip, 系统级芯片

[^sli]: System Level Integrated Circuit, 系统级集成电路

[^asic]: Application-Specific Integrated Circuit, 专用集成电路

[^assp]: Application-Specific Standard Product, 专用标准产品

[^io]: Input/Output, 输入/输出

[^sdram]: Synchronous Dynamic Random Access Memory, 同步动态随机存取存储器

[^sram]: Static Random Access Memory, 静态随机存取存储器

[^rom]: Read-Only Memory, 只读存储器

[^pll]: Phase-Locked Loop, 锁相环

[^adc]: Analog-to-Digital Converter, 模数转换器

[^dac]: Digital-to-Analog Converter, 数模转换器

[^uart]: Universal Asynchronous Receiver/Transmitter, 通用异步收发器

[^gpio]: General-Purpose Input/Output, 通用输入/输出

[^i2c]: Inter-Integrated Circuit, 集成电路互连总线

[^spi]: Serial Peripheral Interface, 串行外设接口

[^mmu]: Memory Management Unit, 存储器管理单元

[^amba]: Advanced Microcontroller Bus Architecture, 高级微控制器总线架构

[^dma]: Direct Memory Access, 直接存储器访问

[^pwm]: Pulse Width Modulation, 脉冲宽度调制

[^lcd]: Liquid Crystal Display, 液晶显示器

[^ip]: Intellectual Property, 知识产权

[^jtag]: Joint Test Action Group, 联合测试行动组 (边界扫描测试接口)

[^dft]: Design for Test, 可测试性设计

[^rtl]: Register Transfer Level, 寄存器传输级

[^cpu]: Central Processing Unit, 中央处理器
