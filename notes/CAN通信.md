---
created_at: "2026-10-03"
updated_at: "2026-12-27"
tags:
    - 嵌入式
    - Robo_Master
    - 微嵌
archived: false
---

[Robo Master电控](./robomaster.md) / 2. CAN通信 / 2.1 CAN通信

[微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md) / 4. 总线技术与总线标准 / 4.4 CAN通信

# CAN通信

1. 定义: CAN 是 Controller Area Network (控制器局域网) 的缩写, ISO 11898 定义了其物理层与数据链路层
2. 分层
    1. [CAN 通信的物理信号层](./CAN通信的物理信号层.md): 对应物理层, 规定硬件设计规则, 接线方式, 差分电平与显隐性逻辑, 位时序, 波特率与收发模式等
    2. [CAN 通信的链路传输层](./CAN通信的链路传输层.md): 对应数据链路层, 规定 CAN ID, 冲突检测与仲裁, 误码校验, 滤波器与掩码以及帧格式
    3. 应用数据层: 报文数据的含义与解析规则, 由应用层协议约定

## 相关笔记

- 参见: [AMBA, PCI, PCI-E与UART总线标准](./AMBA与PCI及PCI-E和UART总线标准.md)
