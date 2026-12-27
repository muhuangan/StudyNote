---
created_at: "2026-06-22"
updated_at: "2026-12-27"
tags:
    - 嵌入式
    - STM32
archived: false
---

[STM32](./STM32.md) / 1. 开发环境配置 / 1.1 STM32 开发环境配置

# STM32 开发环境配置

1. 软件包下载

```bash
sudo pacman -S cmake # 提供构建工具
sudo pacman -S stlink # 提供下载和调试功能
paru -S visual-studio-code-bin # 下载 VS Code, 提供代码编写和调试
paru -S stm32cubemx # 图形化配置引脚和外设
paru -S archlinux-java-run # 为 STM32CubeMX 提供 Java 运行环境
```

> `stm32cubemx` 和 `archlinux-java-run` 位于 AUR, 需要使用 `paru` 等 AUR 助手安装; `cmake` 和 `stlink` 可从官方仓库安装.

使用任意方式下载串口调试助手(serial port assistant), 获得串口收发功能. 执行命令 `sudo usermod -a -G uucp $USER` 将当前用户加入 `uucp` 组以获得串口设备访问权限, 重新登录或重启后生效.

2. VS Code 插件下载  
   搜索 `STM32CubeIDE for Visual Studio Code`, 下载发布者为 STMicroelectronics 的插件包, 用于工程配置, 代码补全, 构建和调试.

## 相关笔记

- 下一篇: [STM32F103C8T6芯片引脚分布](STM32F103C8T6芯片引脚分布.md)
- 返回索引: [STM32](./STM32.md)
