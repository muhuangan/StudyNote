---
created_at: "2026-12-25"
updated_at: "2026-12-26"
tags:
    - 嵌入式
    - 微嵌
archived: false
---

[微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md) / 2. 计算机系统的结构组成与工作原理 / 2.3 Flynn分类与CPI, MIPS性能评测

# Flynn分类与CPI, MIPS性能评测

## Flynn 分类 **重点**

1972 年 Michael J. Flynn 按指令流和数据流的数量把计算机分为四类:

| 类型        | 指令流 | 数据流 | 典型系统                                           |
| ----------- | ------ | ------ | -------------------------------------------------- |
| SISD[^sisd] | 单     | 单     | 传统冯·诺依曼计算机, 单处理机, 流水线/超标量处理机 |
| SIMD[^simd] | 单     | 多     | 阵列处理机, 向量处理机, 多媒体 SIMD 扩展           |
| MISD[^misd] | 多     | 单     | 理论上存在, 目前无实际商用机型                     |
| MIMD[^mimd] | 多     | 多     | 多处理机, 多核系统, 机群                           |

- SIMD (Single Instruction stream and Multiple Data stream, 单指令多数据流): 单一控制部件和多个处理部件, 同一条指令对多个数据同时操作. 阵列处理机采用资源重复, 每个处理单元有独立加法器; 向量处理机采用时间重叠, 向量寄存器数据由高度流水化的加法器处理.
- MIMD (Multiple Instruction stream and Multiple Data stream, 多指令多数据流): 多对控制部件和处理部件对不同数据流操作; 按存储器结构分为集中式共享存储器结构 (紧耦合多处理机) 和分布式存储器结构 (松耦合多处理机).

Flynn 分类只适用于控制流计算机, 无法涵盖数据流计算机 (数据驱动), 归约机 (需求驱动) 和智能计算机 (模式匹配驱动). 其他分类包括: 冯泽云按数据并行度分为字串位串, 字串位并, 字并位串, 字并位并; 汉德勒按可并行处理单元数和可流水处理级数分类; 库克按指令流和执行流分为 SISE, SIME, MISE, MIME.

## 性能评测指标 **重点**

- 字长: CPU[^cpu] 一次能够处理, 运算, 存储或传送的最大数据宽度, 通常与通用寄存器, ALU[^alu] 和数据总线宽度匹配, 影响计算精度和速度.
- 存储容量: CPU 能直接访问的主存单元数量, 由地址总线宽度决定. 例如 16 位地址线可直接寻址 $2^{16}=64\text{KB}$, 32 位地址线可直接寻址 $2^{32}=4\text{GB}$.
- 运算速度: 时钟频率只是参考, 不等于指令执行速率; 单用户关心执行时间, 数据中心更关心吞吐量.
- 基准测试程序 (Benchmark): 最好使用真实应用或核心测试程序, 避免只使用理想化微基准.
- 执行时间包含主存访问, 磁盘访问, I/O[^io] 和操作系统开销; CPU 时间只包含用户程序及其间操作系统运行的时间, 不包含 I/O 等待和其他程序占用.

## CPI, MIPS 与执行时间 **重点**

设时钟频率为 $f$ (单位 Hz), 指令总数为 $IC$, 平均每条指令所需时钟周期数为 $CPI$ (Cycles Per Instruction):

$$T = \frac{IC \times CPI}{f}$$

$$\text{MIPS} = \frac{f_{\text{MHz}}}{CPI}$$

- MIPS[^mips] 表示每秒执行百万条指令.
- 对多条指令类型, 平均 CPI[^cpi] 按各类指令的比例加权:

$$CPI = \sum_i \frac{IC_i}{IC} \times CPI_i$$

教材例 2.1: 4 类指令的使用率和 CPI 分别为 $0.4 \times 2 + 0.3 \times 4 + 0.08 \times 2.5 + 0.22 \times 3 = 2.86$; 若 $f=100\text{MHz}$, 则 $\text{MIPS}=100/2.86 \approx 35$; 执行 $10^7$ 条指令需要 $T = 10^7 \times 2.86 / 10^8 = 0.286\text{s}$.

## 教材习题中的计算示例

某 40MHz 处理器的程序共 100000 条指令, 其中整数指令 45000 条 (CPI=1), 数据传送 32000 条 (CPI=2), 浮点 15000 条 (CPI=2), 控制 8000 条 (CPI=2):

$$IC = 100000$$

$$\text{总周期数} = 45000 \times 1 + 32000 \times 2 + 15000 \times 2 + 8000 \times 2 = 155000$$

$$CPI = 155000 / 100000 = 1.55$$

$$\text{MIPS} = 40 / 1.55 \approx 25.8$$

$$T = 155000 / (40 \times 10^6) = 3.875\text{ms}$$

## 例题

**例 1**: 某处理器主频 200MHz, 平均 CPI 为 2.5, 运行一个包含 $8 \times 10^6$ 条指令的程序, 求 MIPS 和执行时间.

答: $\text{MIPS} = 200 / 2.5 = 80$; $T = (8 \times 10^6 \times 2.5)/(200 \times 10^6) = 0.1\text{s}$.

**例 2**: 为什么不能只用 MIPS 比较不同处理器的性能?

答: 不同指令集的指令功能强弱不同, 同一程序编译后的指令条数和 CPI 都可能不同; MIPS 也不反映 I/O, 访存和并行效率, 因此应结合具体程序执行时间或基准测试结果比较.

## 常见考点

- Flynn 四类计算机的指令流, 数据流数量和代表系统.
- 字长, 访存空间, 地址线宽度之间的关系.
- CPI, MIPS 和执行时间的公式及加权 CPI 计算.
- 执行时间与 CPU 时间, 吞吐量的区别.

## 相关笔记

- 上一篇: [CISC与RISC, 存储层次与并行技术](./CISC与RISC和存储层次及并行技术.md)
- 下一篇: [定点数与IEEE 754单精度浮点数表示](./定点数与IEEE754单精度浮点数表示.md)
- 返回索引: [微处理器系统结构与嵌入式系统设计](./微处理器系统结构与嵌入式系统设计.md)

[^sisd]: Single Instruction, Single Data, 单指令单数据

[^simd]: Single Instruction, Multiple Data, 单指令多数据

[^misd]: Multiple Instruction, Single Data, 多指令单数据

[^mimd]: Multiple Instruction, Multiple Data, 多指令多数据

[^cpu]: Central Processing Unit, 中央处理器

[^alu]: Arithmetic Logic Unit, 算术逻辑单元

[^io]: Input/Output, 输入/输出

[^mips]: Million Instructions Per Second, 每秒百万条指令

[^cpi]: Cycles Per Instruction, 每条指令周期数
