---
created_at: "2026-06-22"
updated_at: "2026-12-27"
tags:
    - 嵌入式
    - STM32
archived: false
---

[STM32](./STM32.md) / 4. I2C / 4.2 I2C简单数据收发!

# I2C简单数据收发!

目标: 点亮 OLED 屏幕, 同时通过读取 OLED 返回的状态数据判断 OLED 屏幕是否处于显示开启状态, 如果已开启则点亮板载 LED

本次实验使用一块以 SSD1306 为驱动芯片的 0.96 英寸 I2C OLED 屏幕. 7 位从机地址通常为 0x3C, HAL 库要求传入左移一位后的 8 位地址 0x78.

1. 创建工程, 将 debug 模式调整为 serial wire
2. 将 PC13 引脚的模式调整为 GPIO output, 以开漏模式进行输出, 初始电平为高电平(板载 LED 熄灭)
3. 打开 I2C1, 将 I2C 模式调整为 Fast Mode (400kHz). F103 的 I2C1 默认引脚为 PB6(SCL) 和 PB7(SDA), 与 OLED 的 SCL, SDA 对应连接并共地
4. 写入代码

```C
uint8_t commands[] = {0x00, 0x8d, 0x14, 0xaf, 0xa5};

HAL_I2C_Master_Transmit(&hi2c1, 0x78, commands, sizeof(commands), HAL_MAX_DELAY);

uint8_t dataRcvd = 0;
HAL_StatusTypeDef status = HAL_I2C_Master_Receive(&hi2c1, 0x78, &dataRcvd, 1, HAL_MAX_DELAY);

if (status == HAL_OK && (dataRcvd & (0x01 << 6)) == 0) {
    HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);
} else {
    HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);
}
```

命令数组说明: 第一个字节 `0x00` 是 I2C 控制字节, 表示后续字节都是命令; `0x8d, 0x14` 打开 SSD1306 内部电荷泵; `0xaf` 打开显示; `0xa5` 强制整个屏幕点亮(忽略显存内容), 因此屏幕显示为白色.

SSD1306 的状态寄存器中 bit6 表示显示开关状态: 0 为 display ON, 1 为 display OFF. 代码读取 1 字节状态, 若 bit6 为 0 则点亮板载 LED. 需要注意, SSD1306 数据手册注明串行接口(I2C/SPI)不提供状态寄存器读取; 部分模块或兼容芯片可能对这种读操作无应答, 因此代码检查了 `HAL_I2C_Master_Receive` 的返回值, 读取失败时熄灭 LED. 若实测无法读取, 属于模块差异, 需以逻辑分析仪波形和具体模块手册为准.

5. 如果板载 LED 点亮, 且 OLED 屏幕显示为白色则实验成功

## 相关笔记

- 上一篇: [I2C 基础知识](./I2C基础知识.md)
- 下一篇: [时钟系统基础知识](./时钟系统基础知识.md)
- 返回索引: [STM32](./STM32.md)
