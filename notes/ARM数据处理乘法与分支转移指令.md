---
created_at: "2026-12-25"
updated_at: "2026-12-27"
tags:
    - 嵌入式
    - 微嵌
archived: false
---

[微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md) / 8. ARM汇编指令 / 8.3 ARM数据处理, 乘法与分支转移指令

# ARM数据处理, 乘法与分支转移指令

## 数据处理指令 **重点**

ARM[^arm] 数据处理指令的通用格式为:

```text
op{cond}{S} Rd, Rn, Operand2
```

其中 `op` 为操作码, `{cond}` 为条件后缀, `{S}` 表示更新条件标志, `Rd` 为目的寄存器, `Rn` 为第一源操作数寄存器, `Operand2` 为第二源操作数.

主要数据处理指令:

| 指令      | 功能                                       |
| --------- | ------------------------------------------ |
| MOV       | 数据传送: Rd = Operand2                    |
| MVN       | 按位取反传送: Rd = NOT Operand2            |
| ADD       | 加法: Rd = Rn + Operand2                   |
| SUB       | 减法: Rd = Rn - Operand2                   |
| RSB       | 反向减法: Rd = Operand2 - Rn               |
| ADC[^adc] | 带进位加法: Rd = Rn + Operand2 + C         |
| SBC       | 带借位减法: Rd = Rn - Operand2 - (1-C)     |
| RSC       | 带借位反向减法: Rd = Operand2 - Rn - (1-C) |
| AND       | 逻辑与                                     |
| ORR       | 逻辑或                                     |
| EOR       | 逻辑异或                                   |
| BIC       | 位清除: Rd = Rn AND NOT Operand2           |
| CMP       | 比较: 计算 Rn - Operand2, 只更新标志       |
| CMN       | 比较: 计算 Rn + Operand2, 只更新标志       |
| TST       | 测试: 计算 Rn AND Operand2, 只更新标志     |
| TEQ       | 测试相等: 计算 Rn XOR Operand2, 只更新标志 |

- 不带 S 的数据处理指令不更新 CPSR[^cpsr] 条件标志; 带 S 时, 算术运算更新 N, Z, C, V, 逻辑运算更新 N, Z 并按移位器进位更新 C (无移位时 C 不变), V 不变 (MOV/MVN 无 Rn).
- `CMP`, `CMN`, `TST`, `TEQ` 总是更新标志, 不需要写 S.
- `MOV R0, R1` 把 R1 复制到 R0; `MVN R0, R1` 将 R1 按位取反后送 R0.

### 数据处理指令例子

```text
MOV R0, #10; R0 = 10
MOV R1, #3; R1 = 3
ADD R2, R0, R1; R2 = 13
SUB R3, R0, R1; R3 = 7
RSB R4, R1, R0; R4 = R0 - R1 = 7
CMP R0, R1; 计算 R0 - R1, 更新标志
SUBGT R5, R0, R1; 若 R0 > R1 (有符号), R5 = 7
```

## 乘法指令 **重点**

- `MUL Rd, Rm, Rs`: 32 位乘法, 结果低 32 位存入 Rd; 操作数不能是 PC[^pc], 且 Rd 不能与 Rm 相同.
- `MLA Rd, Rm, Rs, Rn`: 乘累加, Rd = Rm \* Rs + Rn; Rd 不能与 Rm 或 Rn 相同.
- 长乘法:
    - `UMULL RdLo, RdHi, Rm, Rs`: 无符号 32×32 得 64 位.
    - `UMLAL`: 无符号长乘累加.
    - `SMULL`: 有符号长乘法.
    - `SMLAL`: 有符号长乘累加.
- 乘法指令在置 S 位时更新 N, Z 标志; C, V 不受影响 (不同内核版本可能略有差异, 具体以所用内核手册为准).

## 转移指令 **重点**

### B 和 BL

- `B label`: 无条件分支, 不保存返回地址.
- `BL label`: 带链接分支, 返回地址存入 R14 (LR[^lr]), 用于子程序调用.
- 分支指令编码中的 24 位偏移为有符号数, 表示以字为单位的偏移量; ARM 状态下目标地址计算:

$$\text{target} = (PC) + 8 + \operatorname{sign\_ext}(\text{offset24}) \times 4$$

- `BX Rm`: 跳转到寄存器 Rm 指定地址, 并根据 Rm 最低位切换 ARM/Thumb 状态.
- `BLX Rm`: 带链接并切换状态, 用于 ARM 与 Thumb 子程序互调.

例: 子程序调用:

```text
    BL  delay      ; 调用 delay, LR 保存返回地址
    ...
delay
    ...
    BX  LR         ; 返回, 并可根据 LR 最低位切换状态
```

## 程序状态寄存器访问指令 **重点**

- `MRS Rd, CPSR`: 把 CPSR 读入 Rd.
- `MRS Rd, SPSR`: 把 SPSR[^spsr] 读入 Rd.
- `MSR CPSR_fields, Rm/#imm`: 把 Rm 或立即数写入 CPSR 指定字段.
- `MSR SPSR_fields, Rm/#imm`: 写 SPSR.
- 字段后缀: `_c` 控制字段 (bits[7:0]), `_x` 扩展字段 (bits[15:8]), `_s` 状态字段 (bits[23:16]), `_f` 标志字段 (bits[31:24], 含 N, Z, C, V); 只有特权模式才能修改控制字段.

例: 禁止 IRQ[^irq] 中断:

```text
MRS R0, CPSR; 读 CPSR
ORR R0, R0, #0x80; 置 I 位 (bit7)
MSR CPSR_c, R0; 写回控制位
```

## 例题

**例 1**: 执行下列指令后 R2 的值是多少?

```text
MOV R0, #5
MOV R1, #3
CMP R0, R1
SUBGT R2, R0, R1
MOVLE R2, R1, LSL #1
```

答: R0=5, R1=3, `CMP R0, R1` 得 R0>R1, 标志 Z=0, N=V; 因此 `SUBGT` 执行, R2=2; `MOVLE` 不执行; 最终 R2=2.

**例 2**: 在 ARM 状态下, `B` 指令位于地址 `0x1000`, 24 位偏移量为 `0x000010`, 求跳转目标地址.

答: 目标地址 $= 0x1000 + 8 + 0x10 \times 4 = 0x1048$.

**例 3**: `BX LR` 和 `MOV PC, LR` 都能返回, 有何区别?

答: `BX LR` 根据 LR 最低位切换状态: 0 表示 ARM 状态, 1 表示 Thumb 状态, 并把最低位清 0 后装入 PC; `MOV PC, LR` 直接写 PC, 不切换 ARM/Thumb 状态, 只适用于同一状态内的返回, 跨状态返回必须使用 `BX LR`.

## 常见考点

- 数据处理指令的功能, S 后缀和条件后缀.
- CMP, TST, TEQ 与 SUB, AND, EOR 的区别.
- MUL, MLA 和长乘法指令.
- B, BL, BX, BLX 的返回地址与状态切换.
- MRS/MSR 访问 CPSR/SPSR 的方法.

## 相关笔记

- 上一篇: [ARM数据处理与内存操作数寻址方式](./ARM数据处理与内存操作数寻址方式.md)
- 下一篇: [ARM加载存储, 软中断与伪指令](./ARM加载存储软中断与伪指令.md)
- 返回索引: [微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md)

[^arm]: Advanced RISC Machine, 高级精简指令集机器

[^adc]: Add with Carry, 带进位加法

[^cpsr]: Current Program Status Register, 当前程序状态寄存器

[^pc]: Program Counter, 程序计数器

[^lr]: Link Register, 链接寄存器

[^spsr]: Saved Program Status Register, 保存的程序状态寄存器

[^irq]: Interrupt Request, 中断请求
