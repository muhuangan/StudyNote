---
created_at: 2026-06-22
updated_at: 2026-09-18
tags:
    - 嵌入式
    - STM32
archived: false
---

[STM32](./STM32.md) / 2. GPIO / 2.3 GPIO 的四种输出模式

# GPIO 的四种输出模式

GPIO(General Purpose Input Output) 通用目的的输入输出

四种输出模式:
![4种输出模式](../resources/4种输出模式.png)

1. 推挽 vs 开漏  
   推挽和开漏本质上是在控制mos管的关断上的逻辑区别  
   下图为连接引脚的两个mos管的连接方式
   ![连接引脚的两个mos管](../resources/连接引脚的两个mos管.png)

    推挽的本质是mosfet交替导通, 开漏的本质是上管恒断
    ![推挽vs开漏](../resources/推挽vs开漏.png)

2. 通用 vs 复用  
   通用: 通过直接在引脚上写一或写零控制引脚上的高低电平  
   复用: 由其他模块托管

## 相关笔记

- 上一篇: [IO复用和重映射](./IO复用和重映射.md)
- 下一篇: [GPIO 的最大输出速度](./GPIO的最大输出速度.md)
- 返回索引: [STM32](./STM32.md)
