---
created_at: "2026-06-22"
updated_at: "2026-12-27"
tags:
    - 嵌入式
    - STM32
archived: false
---

[STM32](./STM32.md) / 6. SPI / 6.1 SPI 总线结构与主从连接

# SPI 总线结构与主从连接

SPI(Serial Peripheral Interface) 是一种同步串行通信接口, 采用主从结构, 通常由四根信号线组成, 支持全双工数据传输.

- MOSI: master output slave input, 主机输出, 从机输入, 用于主机向从机发送数据
- MISO: master input slave output, 主机输入, 从机输出, 用于从机向主机发送数据
- SCK: serial clock, 串行时钟, 由主机产生并输出到从机, 用于同步数据移位和采样
- NSS: negative slave select, 低电平有效的从机选择线, 也常写作 CS 或 SS, 主机拉低对应从机的 NSS 引脚以选中该从机, 拉高则取消选中

通信时主机控制 SCK 输出时钟脉冲, MOSI 和 MISO 上的数据在时钟驱动下按位同步移位. 由于发送和接收各有一条独立数据线, 主机发送的同时也能接收从机移出的数据, 因此 SPI 是全双工同步通信. 主机与从机内部通常各有一个移位寄存器, 每个时钟周期双方交换一位数据, 经过若干时钟周期完成一个字节或一个数据帧的传输.

连接时主机与从机的 MOSI 接 MOSI, MISO 接 MISO, SCK 接 SCK, NSS 接 NSS, 并共地. 一主多从时, 主机需要为每个从机提供独立的 NSS 片选信号, 未被选中的从机不参与总线通信. MOSI 和 MISO 的命名是以主机为视角定义的, 从机侧的数据手册中也常把对应引脚称为 SDI(串行数据输入)和 SDO(串行数据输出).

## 相关笔记

- 上一篇: [时钟树配置实验!](./时钟树配置实验!.md)
- 下一篇: [SPI 通信的五个参数](./SPI通信的五个参数.md)
- 返回索引: [STM32](./STM32.md)
- 参见: [串行接口概述, SPI, I2C, UART与CRC差错控制](./串行接口概述SPI与I2C和UART及CRC差错控制.md)
