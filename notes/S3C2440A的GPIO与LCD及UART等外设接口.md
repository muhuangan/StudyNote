---
created_at: "2026-12-25"
updated_at: "2026-12-27"
tags:
    - 嵌入式
    - 微嵌
archived: false
---

[微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md) / 10. 基于ARM微处理器的嵌入式系统设计 / 10.3 S3C2440A的GPIO, LED, 键盘, LCD, 触摸屏与UART, I2C, SPI, USB, CAN接口

# S3C2440A的GPIO, LED, 键盘, LCD, 触摸屏与UART, I2C, SPI, USB, CAN接口

## GPIO 与基本人机交互 **重点**

- S3C2440A 提供 130 个多功能 GPIO[^gpio] 引脚, 大多数引脚可复用为普通输入/输出, 外部中断或专用接口信号.
- 主要寄存器:
    - 端口配置寄存器 (如 GPBCON, GPGCON 等): 选择引脚功能 (输入, 输出, 复用). 端口 A 较特殊, GPACON 主要配置输出或地址线功能, 无输入模式.
    - 端口数据寄存器 (如 GPBDAT, GPGDAT 等): 读写引脚电平.
    - 端口上拉寄存器 (如 GPBUP, GPGUP 等): 控制内部上拉电阻, 对应位为 0 时使能上拉, 为 1 时禁止上拉.
- LED 显示: 每个 LED 通过限流电阻接 GPIO; 若 LED 低电平点亮, 则配置 GPIO 为输出, 写 0 点亮, 写 1 熄灭. 端口 G 的 G4~G7 可用于控制 4 个 LED.
- 按键输入: 配置 GPIO 为输入, 读取电平判断按键; 需要软件消抖 (延时再采样) 或硬件消抖 (RC 滤波/施密特触发器).
- 矩阵键盘: 行线输出, 列线输入, 逐行扫描或行反转法识别按键, 可节省 I/O[^io] 引脚.
- 数码管/LED 动态显示: 轮流点亮各位并保持短暂时间, 利用人眼视觉暂留实现多位显示, 节省引脚.

## LCD 与触摸屏接口

- S3C2440A 集成 LCD[^lcd] 控制器, 支持 STN/TFT[^tft] 液晶屏, 可配置分辨率, 色深, 时序, 帧缓冲地址.
- 帧缓冲 (Frame Buffer) 存放在 SDRAM[^sdram] 中, LCD 控制器通过 DMA[^dma] 不断读取并刷新屏幕.
- 触摸屏通常通过 ADC[^adc] 采集触点电压, 配合触摸屏控制逻辑和中断判断按下位置; 需要校准.

## UART 接口 **重点**

- S3C2440A 内置 3 个独立 UART[^uart] 模块: UART0, UART1, UART2; 每个 UART 可工作于中断方式或 DMA 方式.
- UART0 主要寄存器:

S3C2440A 的 UART 控制器通过寄存器组供软件配置和收发数据, 这些寄存器属于具体芯片的外设实现接口, UART 协议本身不规定寄存器模型.

| 寄存器        | 作用                                         |
| ------------- | -------------------------------------------- |
| ULCON0        | 行控制: 数据位 (5~8), 停止位, 校验方式       |
| UCON0         | 控制: 时钟源选择, 发送/接收模式, 中断方式    |
| UFCON0        | FIFO[^fifo] 控制: 使能, 触发阈值, 清空       |
| UMCON0        | Modem 控制: AFC, RTS/CTS                     |
| UTRSTAT0      | 状态: 接收缓冲有效, 发送缓冲空, 发送移位完成 |
| UERSTAT0      | 错误状态: 溢出, 校验错误, 帧错误, 断线       |
| UFSTAT0       | FIFO 状态: 接收/发送计数, 满标志             |
| UTXH0 / URXH0 | 发送/接收数据寄存器                          |
| UBRDIV0       | 波特率除数寄存器                             |

- 波特率计算 (S3C2440A): 设外设时钟为 PCLK, 波特率为 bps:

$$\text{UBRDIV0} = \left\lfloor \frac{PCLK}{\text{bps} \times 16} \right\rfloor - 1$$

例: PCLK=50MHz, bps=115200, 则 $50\times10^6/(115200\times16) \approx 27.13$, 减 1 后取 $UBRDIV0=26$; 实际波特率为 $50\times10^6/((26+1)\times16) \approx 115740$ Baud, 误差约 0.47%, 可以接受.

- 初始化 UART: 设置 ULCON0 帧格式, 设置 UCON0 时钟和收发模式, 设置 UFCON0, 计算并写入 UBRDIV0; 发送时查询 UTRSTAT0 发送缓冲空或使用中断, 把数据写入 UTXH0; 接收时查询或中断读取 URXH0.

## 其他通信接口

- I2C[^i2c]: 两线同步串行总线, 用于连接 EEPROM[^eeprom], 传感器, 电源管理芯片等.
- SPI[^spi]: 四线全双工同步串行总线, 用于 Flash, ADC, 显示屏等.
- USB: 支持主机和设备模式, 可用于连接 U 盘, 鼠标, 键盘或与 PC[^pc] 通信.
- CAN: 差分总线, 抗干扰能力强, 用于工业控制和汽车电子.
- 以太网: 通过外部以太网控制器或 MAC+PHY 实现网络通信.
- 定时器/PWM[^pwm]: 用于产生定时中断, 蜂鸣器音调, 电机 PWM 等.

## 例题

**例 1**: 若 LED 接在 GPG4~GPG7 且低电平点亮, 写出点亮 GPG4 的步骤.

答: 在 GPGCON 中把 GPG4 配置为输出; 在 GPGUP 中把 GPG4 对应位置 1 关闭内部上拉 (该位为 0 时使能上拉); 在 GPGDAT 中把 GPG4 对应的位清 0, 即可点亮; 写 1 则熄灭.

**例 2**: PCLK=50MHz, 要求 UART 波特率 115200, 求 UBRDIV0 和实际波特率.

答: $UBRDIV0 = \lfloor 50\times10^6/(115200\times16) \rfloor - 1 = \lfloor 27.126 \rfloor - 1 = 26$; 实际波特率 $= 50\times10^6/((26+1)\times16) \approx 115740$ Baud, 误差 $(115740-115200)/115200 \approx 0.47\%$.

**例 3**: 矩阵键盘为什么比独立按键节省引脚?

答: 独立按键每个需要一根输入线; 矩阵键盘把按键排列成行和列, 用行线输出扫描, 列线输入检测, 例如 4×4 键盘只需 8 根线即可识别 16 个按键.

## 常见考点

- GPIO 寄存器配置和 LED, 按键控制.
- 矩阵键盘扫描和消抖.
- UART 寄存器, 初始化流程和波特率计算.
- I2C, SPI, USB, CAN 等通信接口的特点.

## 相关笔记

- 上一篇: [S3C2440A存储器接口与NOR和NAND启动方式](./S3C2440A存储器接口与NOR和NAND启动方式.md)
- 下一篇: [嵌入式软件层次, U-Boot引导与嵌入式Linux启动](./嵌入式软件层次U-Boot引导与嵌入式Linux启动.md)
- 返回索引: [微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md)

[^gpio]: General-Purpose Input/Output, 通用输入/输出

[^io]: Input/Output, 输入/输出

[^lcd]: Liquid Crystal Display, 液晶显示器

[^tft]: Thin Film Transistor, 薄膜晶体管

[^sdram]: Synchronous Dynamic Random Access Memory, 同步动态随机存取存储器

[^dma]: Direct Memory Access, 直接存储器访问

[^adc]: Analog-to-Digital Converter, 模数转换器

[^uart]: Universal Asynchronous Receiver/Transmitter, 通用异步收发器

[^fifo]: First In First Out, 先进先出

[^eeprom]: Electrically Erasable Programmable Read-Only Memory, 电可擦除可编程只读存储器

[^i2c]: Inter-Integrated Circuit, 集成电路互连总线

[^spi]: Serial Peripheral Interface, 串行外设接口

[^pc]: Personal Computer, 个人计算机

[^pwm]: Pulse Width Modulation, 脉冲宽度调制
