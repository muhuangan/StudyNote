---
created_at: "2026-12-25"
updated_at: "2026-12-27"
tags:
    - 嵌入式
    - 微嵌
archived: false
---

[微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md) / 11. 基于ARM内核的SoC设计 / 11.3 ARM Cortex系列与基于ARM内核的SoC系统设计

# ARM Cortex系列与基于ARM内核的SoC系统设计

## ARM 处理器系列 **重点**

- 经典系列: ARM7 (ARM7TDMI, ARM720T 等, 3 级流水线), ARM9 (ARM920T, ARM940T 等, 5 级流水线; ARM920T 带 MMU[^mmu], ARM940T 带 MPU, 均带指令和数据 cache), ARM11.
- ARM11 之后, ARM[^arm] 将产品线更名为 Cortex 系列:
    - Cortex-A (Application, 应用处理器): 面向需要虚拟内存管理, 运行复杂操作系统 (Linux, Android) 的应用, 如 Cortex-A7, A8, A9, A15.
    - Cortex-R (Real-time, 实时处理器): 面向对可靠性, 实时响应要求高的控制场景, 如汽车制动, 存储控制.
    - Cortex-M (Microcontroller, 微控制器): 面向低成本, 低功耗的嵌入式控制, 如 Cortex-M0, M3, M4.
- 基于 ARM 内核的典型芯片: S3C2440A (ARM920T), 以及手机, 平板中使用的高集成度应用处理器 SoC[^soc].

## 典型 ARM SoC 系统结构 **重点**

典型 ARM SoC 以 ARM 内核为中心, 通过片上总线连接存储器和外设 IP[^ip]:

1. ARM 处理器核: 含 MMU, 指令和数据 cache, 流水线.
2. 片上总线: AMBA[^amba] AHB[^ahb]/AXI[^axi], 连接 CPU[^cpu], DMA[^dma], 存储器控制器, 中断控制器等.
3. 存储器控制器: 支持 SDRAM[^sdram], NOR/NAND Flash, 提供外部存储器接口.
4. DMA 控制器: 在存储器和外设之间直接传输数据.
5. 中断控制器: 管理多个中断源, 向 CPU 发出 IRQ[^irq]/FIQ[^fiq].
6. 网络与通信接口: 以太网 MAC, USB, UART[^uart], I2C[^i2c], SPI[^spi], CAN 等.
7. 人机接口: LCD[^lcd] 控制器, 触摸屏控制器, 键盘接口, PWM[^pwm] 背光.
8. 系统控制: 时钟和电源管理, 定时器, 看门狗, GPIO[^gpio], RTC[^rtc].
9. 调试测试: JTAG[^jtag], 片上调试, 边界扫描.

## 以 S3C2440A 为例 **重点**

- S3C2440A 是以 ARM920T 为内核的应用处理器 SoC, 用 AHB 总线连接 CPU, DMA, 存储器控制器, LCD 控制器, USB 主机和中断控制器等, 用 APB[^apb] 连接 UART, I2C, SPI, GPIO, 定时器等低速外设.
- 片内集成 4KB SRAM[^sram] (Steppingstone), NAND 控制器, LCD 控制器和多个通信接口, 可构成便携式终端, 工业控制人机界面等系统.
- 硬件系统: ARM920T 核心 + SDRAM/NAND Flash + LCD + 触摸屏 + 按键 + 电源/时钟/复位 + 调试接口.
- 软件系统: Bootloader + 嵌入式 Linux 内核 + 根文件系统 + 驱动程序 + 图形界面和应用.

## SoC 系统设计考虑 **重点**

- 性能与带宽: 计算处理器, DMA 和 LCD 等主设备对总线带宽的需求, 选择合适的 AHB/AXI 位宽和仲裁策略.
- 存储容量与接口: 根据应用选择 SDRAM 容量, NAND/NOR Flash 和启动方式.
- 功耗: 选择低功耗内核, 采用时钟门控, 电源门控和动态调频.
- 驱动与 BSP[^bsp]: 为外设编写驱动程序, 提供板级支持包, 屏蔽硬件差异.
- 可靠性: 看门狗, ECC[^ecc], 电源监测和异常处理.
- 可扩展性: 采用标准总线和接口, 便于更换 IP 核和存储器.

## 应用设计举例: 便携式多媒体终端 **重点**

- 硬件: Cortex-A 系列或 ARM920T 应用处理器, 256MB SDRAM, NAND Flash, LCD 触摸屏, 音频编解码器, USB, WiFi/蓝牙.
- 软件: U-Boot 引导, 嵌入式 Linux 内核, 文件系统, LCD/触摸屏/音频/USB 驱动, Qt 或 Android 图形界面, 音视频应用程序.
- 设计重点: 满足音视频播放的带宽和实时性, 控制功耗和散热, 提供稳定的驱动.

## 例题

**例 1**: 为以下应用选择 ARM 内核系列: (1) 智能手机主处理器; (2) 电机伺服控制器; (3) 低成本温湿度节点.

答: (1) Cortex-A 系列, 需要运行 Android/Linux 和复杂应用; (2) Cortex-R 系列, 需要实时响应和高可靠性; (3) Cortex-M 系列, 强调低成本, 低功耗和简单控制.

**例 2**: 为什么应用处理器 SoC 需要 MMU?

答: 应用处理器通常运行复杂操作系统, 需要虚拟存储管理, 内存保护和多任务隔离; MMU 完成虚拟地址到物理地址的转换, 提供权限检查和 page fault 机制.

**例 3**: 描述一个典型 ARM SoC 的启动顺序.

答: 上电复位 -> Bootloader 第一阶段初始化时钟和 SDRAM -> 加载第二阶段到 SDRAM -> 初始化外设并加载内核和设备树 -> 跳转内核 -> 内核初始化驱动, 挂载根文件系统 -> 启动 init 和应用程序.

## 常见考点

- ARM7, ARM9, ARM11 与 Cortex-A/R/M 的定位.
- 典型 ARM SoC 的组成结构和 AMBA 总线的应用.
- S3C2440A 作为 ARM920T SoC 的主要资源.
- SoC 系统设计中性能, 功耗, 存储和软件方面的考虑.

## 相关笔记

- 上一篇: [SoC片上总线, 设计流程, 低功耗与DFT技术](./SoC片上总线设计流程低功耗与DFT技术.md)
- 返回索引: [微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md)

[^mmu]: Memory Management Unit, 存储器管理单元

[^arm]: Advanced RISC Machine, 高级精简指令集机器

[^soc]: System on Chip, 系统级芯片

[^ip]: Intellectual Property, 知识产权

[^amba]: Advanced Microcontroller Bus Architecture, 高级微控制器总线架构

[^cpu]: Central Processing Unit, 中央处理器

[^dma]: Direct Memory Access, 直接存储器访问

[^ahb]: Advanced High-performance Bus, 高级高性能总线

[^axi]: Advanced eXtensible Interface, 高级可扩展接口

[^sdram]: Synchronous Dynamic Random Access Memory, 同步动态随机存取存储器

[^irq]: Interrupt Request, 中断请求

[^fiq]: Fast Interrupt Request, 快速中断请求

[^uart]: Universal Asynchronous Receiver/Transmitter, 通用异步收发器

[^i2c]: Inter-Integrated Circuit, 集成电路互连总线

[^spi]: Serial Peripheral Interface, 串行外设接口

[^pwm]: Pulse Width Modulation, 脉冲宽度调制

[^lcd]: Liquid Crystal Display, 液晶显示器

[^gpio]: General-Purpose Input/Output, 通用输入/输出

[^rtc]: Real-Time Clock, 实时时钟

[^jtag]: Joint Test Action Group, 联合测试行动组 (边界扫描测试接口)

[^apb]: Advanced Peripheral Bus, 高级外设总线

[^sram]: Static Random Access Memory, 静态随机存取存储器

[^bsp]: Board Support Package, 板级支持包

[^ecc]: Error-Correcting Code, 纠错码
