---
created_at: "2026-12-25"
updated_at: "2026-12-27"
tags:
    - 嵌入式
    - 微嵌
archived: false
---

[微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md) / 10. 基于ARM微处理器的嵌入式系统设计 / 10.4 嵌入式软件层次, U-Boot引导与嵌入式Linux启动

# 嵌入式软件层次, U-Boot引导与嵌入式Linux启动

## 嵌入式软件系统的层次结构 **重点**

嵌入式软件通常由以下几层组成:

1. 引导加载程序 (Bootloader): 系统上电后首先运行, 初始化硬件, 加载操作系统内核.
2. 板级支持包 (BSP[^bsp]): 包含启动代码, 驱动程序和板级配置, 为操作系统提供硬件抽象.
3. 操作系统 (OS): 如嵌入式 Linux, VxWorks, RTOS, 负责进程调度, 内存管理, 文件系统和设备管理.
4. 中间件和协议栈: 网络协议, 图形界面, 文件系统等.
5. 应用程序: 实现具体业务功能.

- 软件系统结构通常分为硬件层, 驱动层, 操作系统层, 中间件层和应用层.
- 启动流程: 复位 -> Bootloader -> 内核初始化 -> 挂载根文件系统 -> 执行 init 进程 -> 启动应用程序.

## Bootloader 的作用

- 初始化 CPU[^cpu], 时钟, 存储器控制器, 串口等最小硬件环境.
- 设置堆栈和 C 运行环境, 为执行 C 代码做准备.
- 加载操作系统内核到 SDRAM[^sdram], 设置启动参数, 跳转到内核入口.
- 提供下载, 烧写, 调试, 启动参数配置等交互功能.
- 常见 Bootloader: U-Boot, blob, RedBoot, vivi 等; U-Boot 功能丰富, 支持多种架构和文件系统, 应用最广.

## U-Boot 启动过程

U-Boot 通常分为两个阶段:

### 第一阶段 (Stage 1, 汇编代码)

- 设置异常向量表, 进入 Supervisor 模式, 禁止中断和看门狗.
- 初始化 CPU 时钟, 存储器控制器和 SDRAM.
- 设置堆栈指针 SP[^sp], 为 C 代码准备栈.
- 清空 BSS[^bss] 段, 复制第二阶段代码到 SDRAM.
- 跳转到第二阶段入口.

### 第二阶段 (Stage 2, C 代码)

- 初始化串口, Flash, 网卡等外设.
- 初始化环境变量, 读取启动参数和启动命令.
- 从 Flash, 网络或 SD 卡加载内核镜像和根文件系统到 SDRAM.
- 设置内核启动参数 (如 `bootargs`), 通过 `bootcmd` 等环境变量控制启动流程, 并跳转到内核入口.

## 嵌入式 Linux 系统 **重点**

- 嵌入式 Linux 由 Bootloader, Linux 内核, 根文件系统和用户应用程序组成.
- 内核镜像格式:
    - `vmlinux`: 编译生成的 ELF[^elf] 格式内核, 含符号信息, 体积大, 通常不直接用于启动.
    - `Image`: 未压缩的原始二进制内核镜像.
    - `zImage`: 压缩的内核镜像, 自解压后运行.
    - `uImage`: 在 zImage 前加 U-Boot 镜像头 (传统 uImage 头为 64 字节), 供 U-Boot 的 `bootm` 命令加载.
    - `dtb`: 设备树二进制文件, 描述硬件资源.
- 根文件系统目录:
    - `/bin`, `/sbin`: 基本命令和管理程序.
    - `/etc`: 配置文件.
    - `/dev`: 设备文件.
    - `/proc`, `/sys`: 内核和系统信息.
    - `/lib`: 动态库和内核模块.
    - `/usr`, `/var`, `/tmp`: 用户程序, 可变数据和临时文件.
- 常用 BusyBox 提供精简版的 shell 和常用命令; 启动后由 `/sbin/init` 初始化系统并启动应用.
- 典型启动流程: Bootloader 加载内核 -> 内核解压并初始化 -> 挂载 rootfs -> 执行 init -> 加载内核模块和启动应用.

## 例题

**例 1**: 说明 U-Boot 第一阶段和第二阶段的主要任务, 以及二者如何衔接.

答: 第一阶段用汇编完成 CPU 模式, 异常向量, 时钟, SDRAM, 堆栈和 BSS 初始化, 把第二阶段复制到 SDRAM 并跳转到第二阶段入口; 第二阶段用 C 初始化串口, Flash, 网卡和环境变量, 加载内核和根文件系统, 设置启动参数后跳转内核. 两者通过约定的入口地址和寄存器/内存参数衔接.

**例 2**: 为什么嵌入式 Linux 需要 Bootloader, 不能直接运行内核?

答: 内核启动前需要初始化时钟, SDRAM, 存储控制器等硬件, 并从 Flash 或存储介质加载到内存, 还需要设置启动参数和根文件系统位置; Bootloader 完成这些底层工作, 同时提供下载和调试功能.

**例 3**: 比较 `vmlinux`, `zImage`, `uImage` 三种内核镜像.

答: `vmlinux` 是 ELF 格式的未压缩内核, 含符号信息, 通常需转换为 `Image` 或压缩为 `zImage` 后启动; `zImage` 是压缩的自解压内核镜像, 体积小; `uImage` 是在 zImage 前加 U-Boot 镜像头的镜像, 可由 U-Boot 的 `bootm` 命令识别和加载.

## 常见考点

- 嵌入式软件的分层结构和启动流程.
- Bootloader 的作用和 U-Boot 两个阶段的任务.
- 嵌入式 Linux 的组成, 根文件系统结构和内核镜像格式.
- Bootloader, 内核, 根文件系统之间的关系.

## 相关笔记

- 上一篇: [S3C2440A的GPIO, LED, 键盘, LCD, 触摸屏与UART, I2C, SPI, USB, CAN接口](./S3C2440A的GPIO与LCD及UART等外设接口.md)
- 下一篇: [SoC定义, 组成结构与IP核复用](./SoC定义组成结构与IP核复用.md)
- 返回索引: [微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md)

[^bsp]: Board Support Package, 板级支持包

[^cpu]: Central Processing Unit, 中央处理器

[^sdram]: Synchronous Dynamic Random Access Memory, 同步动态随机存取存储器

[^sp]: Stack Pointer, 堆栈指针

[^bss]: Block Started by Symbol, 未初始化数据段

[^elf]: Executable and Linkable Format, 可执行与可链接格式
