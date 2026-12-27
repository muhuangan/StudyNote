---
created_at: "2026-12-25"
updated_at: "2026-12-27"
tags:
    - 嵌入式
    - 微嵌
archived: false
---

[微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md) / 10. 基于ARM微处理器的嵌入式系统设计 / 10.2 S3C2440A存储器接口与NOR和NAND启动方式

# S3C2440A存储器接口与NOR和NAND启动方式

## S3C2440A 存储器系统

- S3C2440A 具有外部存储控制器, 支持 SDRAM[^sdram], NOR Flash, NAND Flash, SRAM[^sram] 等存储器.
- 地址空间划分为 8 个存储体 (Bank0~Bank7), 每个 Bank 有片选信号 nGCS0~nGCS7.
- Bank0 用于连接启动存储器: NOR 启动时连接 NOR Flash; NAND 启动时由片内 Steppingstone 映射到 Bank0, 以保证复位后可以从固定地址取指.
- SDRAM 需要刷新和模式寄存器配置; 通过 SDRAM 控制器设置列地址位数, 行地址位数, CAS[^cas] 延迟, 刷新周期等.

## NOR Flash 与 NAND Flash 启动

### NOR Flash 启动

- NOR Flash 具有独立地址线和数据线, 支持随机访问和执行代码 (XIP[^xip], eXecute In Place).
- 启动时处理器可以直接在 NOR Flash 中取指执行, 然后配置 SDRAM 并把程序复制到 SDRAM 中加速运行.
- NOR 容量较小, 写入慢, 适合存放 Bootloader.

### NAND Flash 启动

- NAND Flash 采用 I/O[^io] 复用命令, 地址和数据, 没有独立地址总线, 不能直接执行代码.
- S3C2440A 内部集成 4KB Steppingstone SRAM, 上电复位时硬件自动把 NAND Flash 的前 4KB 内容复制到 Steppingstone, 并映射到地址 0x00000000.
- 处理器从 Steppingstone 开始执行第一阶段启动代码; 该代码必须不超过 4KB, 用于初始化时钟, 存储器控制器, UART[^uart] 等, 把剩余 Bootloader 复制到 SDRAM, 然后跳转到 SDRAM 执行第二阶段.
- 这样可以解决 NAND Flash 不能 XIP 的问题.

## SDRAM

- SDRAM (Synchronous DRAM[^dram], 同步动态随机存储器) 与系统时钟同步, 支持突发传输; 具有行地址, 列地址分时复用和容量大的特点.
- SDRAM 芯片需要周期性刷新, 由 SDRAM 控制器自动产生刷新命令.
- 16 位数据宽度的 SDRAM 芯片通常两片并联组成 32 位数据总线, 以匹配 32 位处理器的数据总线.
- 例: 用两片 4M×16 位 SDRAM (每片 8MB, 共 16MB), 或用 4M×16 位 SDRAM 8 片组成 64MB 存储系统 (4 体×2 片); 容量计算时注意位宽, 体数和片数.
- 行地址和列地址复用, 可用 RAS[^ras], CAS, WE 等信号控制读写; SDRAM 需要在初始化阶段写模式寄存器设置突发长度和 CAS 延迟.

## 存储器地址映射与启动流程

- 启动时 Bank0 映射到启动设备: NOR Flash 直接映射到 0x00000000; NAND Flash 模式则由 Steppingstone 映射到 0x00000000.
- 系统运行时 SDRAM 映射到较高地址的 Bank (S3C2440A 的 Bank6 起始于 0x30000000, Bank7 起始于 0x38000000), 实际使用的 SDRAM 容量由存储器控制器配置决定.
- 典型启动流程:
    1. 上电复位, PC[^pc]=0x00000000.
    2. 执行 Steppingstone (NAND) 或 NOR Flash 中的第一阶段启动代码.
    3. 初始化时钟, 看门狗, 存储器控制器, SDRAM 和栈指针.
    4. 复制 Bootloader 剩余部分到 SDRAM, 跳转到 SDRAM.
    5. 第二阶段初始化串口, Flash, 环境变量, 加载内核并跳转.

## 例题

**例 1**: 为什么 NAND Flash 需要一个 4KB 的 Steppingstone 才能启动?

答: NAND Flash 的地址和数据线复用, 不能像 NOR Flash 那样通过地址总线直接取指; S3C2440A 用片内 4KB SRAM 在复位时自动复制 NAND 前 4KB, 让 CPU[^cpu] 从 0 地址执行初始化代码, 由该代码再加载剩余程序到 SDRAM.

**例 2**: NOR Flash 与 NAND Flash 各有什么特点?

答: NOR Flash 支持随机访问和 XIP, 读取速度快, 可靠性高, 但密度低, 价格高, 写入慢, 适合存放 Bootloader 和少量代码; NAND Flash 按页读写, 按块擦除, 密度高, 成本低, 写入快, 但需要复杂驱动和 ECC[^ecc] 校验, 不能直接 XIP, 适合存放文件系统和大容量数据.

**例 3**: 某 SDRAM 芯片规格为 4M×16 位, 两片并联组成系统内存, 求总容量和数据总线宽度.

答: 每片容量 $4M \times 16\text{bit} = 8\text{MB}$; 两片共 16MB; 两片的数据线并接组成 32 位数据总线.

## 常见考点

- NOR Flash 与 NAND Flash 的区别和 XIP 概念.
- Steppingstone 4KB SRAM 的作用和 NAND 启动流程.
- SDRAM 的同步, 刷新, 地址复用和位扩展.
- S3C2440A 存储体映射与启动步骤.

## 相关笔记

- 上一篇: [S3C2440A处理器与最小硬件系统](./S3C2440A处理器与最小硬件系统.md)
- 下一篇: [S3C2440A的GPIO, LED, 键盘, LCD, 触摸屏与UART, I2C, SPI, USB, CAN接口](./S3C2440A的GPIO与LCD及UART等外设接口.md)
- 返回索引: [微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md)

[^sdram]: Synchronous Dynamic Random Access Memory, 同步动态随机存取存储器

[^sram]: Static Random Access Memory, 静态随机存取存储器

[^cas]: Column Address Strobe, 列地址选通

[^xip]: eXecute In Place, 就地执行

[^io]: Input/Output, 输入/输出

[^uart]: Universal Asynchronous Receiver/Transmitter, 通用异步收发器

[^dram]: Dynamic Random Access Memory, 动态随机存取存储器

[^ras]: Row Address Strobe, 行地址选通

[^pc]: Program Counter, 程序计数器

[^cpu]: Central Processing Unit, 中央处理器

[^ecc]: Error-Correcting Code, 纠错码
