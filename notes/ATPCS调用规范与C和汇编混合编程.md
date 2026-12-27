---
created_at: "2026-12-25"
updated_at: "2026-12-27"
tags:
    - 嵌入式
    - 微嵌
archived: false
---

[微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md) / 9. ARM程序设计 / 9.2 ATPCS调用规范与C和汇编混合编程

# ATPCS调用规范与C和汇编混合编程

## ATPCS 概述 **重点**

- ATPCS (ARM[^arm]-Thumb Procedure Call Standard, ARM-Thumb 过程调用标准) 规定 ARM 程序和 Thumb 程序调用子程序时的基本规则, 保证不同语言和不同模块之间能够正确调用.
- ATPCS 的派生类型包括: 支持数据栈限制检查, 只读段位置无关, 可读写段位置无关, ARM/Thumb 混合编程, 支持浮点运算以及支持 DSP 指令等.
- 存在调用关系的所有子程序必须遵守同一 ATPCS; 编译器和汇编器在 ELF[^elf] 目标文件中设置 ATPCS 属性, 链接器按属性选择相应 C 库; 汇编程序需手工遵守规则.
- 基本 ATPCS 通常比带位置无关或栈检查的派生类型执行更快, 占用内存更少.

## ATPCS 的寄存器使用规则 **重点**

| 寄存器 | 用途                                            | 调用约定                                                                          |
| ------ | ----------------------------------------------- | --------------------------------------------------------------------------------- |
| R0~R3  | 第一至第四个参数; 返回值 (R0)                   | 调用者保存                                                                        |
| R4~R11 | 局部变量寄存器                                  | 被调用者保存, 使用前保存, 返回前恢复                                              |
| R12    | IP[^ip] (Intra-Procedure-call scratch register) | 临时寄存器, 调用前后不保证保持不变, 被调用者可自由使用, 也用于链接器插入的 veneer |
| R13    | SP[^sp] (Stack Pointer)                         | 堆栈指针, 必须有效                                                                |
| R14    | LR[^lr] (Link Register)                         | 保存返回地址                                                                      |
| R15    | PC[^pc] (Program Counter)                       | 程序计数器                                                                        |

- 前 4 个参数依次放入 R0~R3; 多于 4 个的参数通过堆栈传递.
- 32 位整数或指针返回值放在 R0; 64 位返回值使用 R0 和 R1.
- 被调用函数若使用 R4~R11, 必须在入口保存这些寄存器, 在返回前恢复.
- R12 可用于过程调用中的临时存放, 也可用于链接器插入的 veneer 代码.

## 堆栈规则 **重点**

- ATPCS 规定数据栈为 FD (Full Descending, 满递减) 类型: 栈顶指向最后一个有效数据, 栈向低地址方向增长.
- 栈指针 SP 必须保持 4 字节对齐; 若遵循 AAPCS, 在公共接口处还要求 8 字节对齐, 以支持 64 位数据访问和多寄存器保存.
- 函数调用时若需要保存 LR 或被调用者保存寄存器, 通常使用:

```text
STMFD SP!, {R4-R6, LR}; 保存寄存器, 保持栈对齐...
LDMFD SP!, {R4-R6, PC}; 恢复寄存器并返回
```

- 叶子函数 (不再调用其他函数) 可以不保存 LR, 直接使用 `BX LR` 返回.

## ARM 与 Thumb 混合编程 **重点**

- 函数调用时使用 `BX` 或 `BLX` 在 ARM 和 Thumb 状态之间切换; 地址最低位表示目标状态.
- C 编译器生成的目标文件通过符号和属性记录函数类型, 链接器自动插入状态切换代码; 汇编程序手工编写时应注意:
    - 调用 Thumb 函数前将目标地址最低位置 1.
    - 使用 `BX LR` 返回时 LR 的最低位决定返回后的状态.
    - 在 ATPCS 边界处不能假设对方处于同一状态.

## C 语言调用汇编函数 **重点**

汇编文件导出函数名, 遵守 ATPCS, 例如:

```text
        AREA add4_code, CODE, READONLY
        EXPORT add4
add4
        ADD R0, R0, R1
        ADD R0, R0, R2
        ADD R0, R0, R3
        BX  LR
        END
```

C 程序中声明并调用:

```c
extern int add4(int a, int b, int c, int d);
int main(void) {
    return add4(1, 2, 3, 4);
}
```

- 参数 a, b, c, d 依次在 R0~R3 中, 返回值放在 R0.
- 汇编函数不需要保存 R0~R3; 若使用了 R4~R11, 必须保存并恢复.

## 汇编调用 C 函数 **重点**

在汇编文件中用 `IMPORT` 声明 C 函数, 然后按 ATPCS 把参数放入 R0~R3 并 `BL` 调用:

```text
        IMPORT c_func
        MOV R0, #1
        MOV R1, #2
        MOV R2, #3
        MOV R3, #4
        BL  c_func
```

## C 语言内嵌汇编 **重点**

- ARM 工具链 (如 RealView/ADS) 提供 `__asm` 关键字嵌入汇编代码:

```c
int add(int a, int b) {
    int sum;
    __asm {
        ADD sum, a, b
    }
    return sum;
}
```

- 另一种常见格式:

```c
__asm int add(int a, int b) {
    ADD R0, R0, R1
    BX  LR
}
```

- 内嵌汇编适合访问特殊寄存器和硬件指令, 如开启/关闭中断, 读写协处理器, 执行 SWI[^swi] 等; 使用时要遵守 ATPCS, 并且不要破坏编译器假设的寄存器.
- GNU 工具链使用 `__asm__ volatile` 语法; 不同编译器的内嵌汇编语法和约束不同, 移植时需注意.

## 例题

**例 1**: 用 ARM 汇编实现 C 函数 `int max(int a, int b)`, 并说明参数和返回值使用的寄存器.

```text
        AREA max_code, CODE, READONLY
        EXPORT max
max
        CMP R0, R1
        MOVLT R0, R1
        BX  LR
        END
```

答: 参数 a 在 R0, b 在 R1; `CMP R0, R1` 比较 a 和 b; 若 a < b (LT), 把 R1 复制到 R0; 返回值在 R0; `BX LR` 返回.

**例 2**: 为什么被调用函数必须保存 R4~R11?

答: ATPCS 规定 R4~R11 由被调用者保存; 调用者可能在这些寄存器中存放跨调用期间仍需使用的局部变量. 若被调用函数修改了 R4~R11 而不恢复, 会破坏调用者的数据.

**例 3**: 从 C 调用汇编函数时, 若汇编函数使用了 R4 和 R5, 应如何编写入口和出口?

答: 入口用 `STMFD SP!, {R4, R5, LR}` 保存 R4, R5 和返回地址; 出口用 `LDMFD SP!, {R4, R5, PC}` 恢复 R4, R5 并返回; 若函数不调用其他函数, 也可以不保存 LR, 但必须保存 R4, R5.

## 常见考点

- ATPCS 寄存器分工和堆栈规则.
- C 调用汇编, 汇编调用 C 的参数传递和返回值.
- ARM/Thumb 状态切换和 BX/BLX 的使用.
- C 语言内嵌汇编的用途和注意事项.

## 相关笔记

- 上一篇: [ARM汇编程序结构, 汇编伪指令与简单程序设计](./ARM汇编程序结构汇编伪指令与简单程序设计.md)
- 下一篇: [S3C2440A处理器与最小硬件系统](./S3C2440A处理器与最小硬件系统.md)
- 返回索引: [微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md)

[^arm]: Advanced RISC Machine, 高级精简指令集机器

[^elf]: Executable and Linkable Format, 可执行与可链接格式

[^ip]: Intra-Procedure-call scratch register, 过程调用内部临时寄存器

[^sp]: Stack Pointer, 堆栈指针

[^lr]: Link Register, 链接寄存器

[^pc]: Program Counter, 程序计数器

[^swi]: Software Interrupt, 软件中断
