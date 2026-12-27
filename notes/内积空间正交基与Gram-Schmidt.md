---
created_at: "2026-12-27"
updated_at: "2026-12-27"
tags:
    - 数理基础
    - 矩阵理论
archived: false
---

[矩阵理论](./矩阵理论.md) / 2. 向量与矩阵的范数和内积 / 2.2 内积空间, 正交基与 Gram-Schmidt

# 内积空间, 正交基与 Gram-Schmidt

## 内积的定义

设 $V$ 是实数域或复数域上的线性空间, 映射 $\langle\cdot,\cdot\rangle:V\times V\to F$ 满足:

- I1 共轭对称: $\langle x,y\rangle=\overline{\langle y,x\rangle}$ (实情形为对称).
- I2 对第二变元线性: $\langle x,\alpha y+\beta z\rangle=\alpha\langle x,y\rangle+\beta\langle x,z\rangle$; 由 I1 可知对第一变元共轭线性: $\langle \alpha x+\beta y,z\rangle=\bar\alpha\langle x,z\rangle+\bar\beta\langle y,z\rangle$.
- I3 正定性: $\langle x,x\rangle\ge 0$, 且 $\langle x,x\rangle=0$ 当且仅当 $x=0$.

则称为内积, 定义了内积的线性空间称为内积空间. 本笔记采用对第一变元共轭线性, 对第二变元线性的约定 ($\langle x,y\rangle=x^H y$); 也可采用相反约定, 但同一推导中需保持一致.

- 实向量典范内积: $\langle x,y\rangle=x^Ty=\sum x_i y_i$.
- 复向量典范内积: $\langle x,y\rangle=x^H y=\sum \overline{x_i}y_i$ (与上述约定一致).
- 加权内积: $\langle x,y\rangle_W=x^H W y$, 其中 $W$ 为 Hermitian 正定矩阵 (实情形对称正定).
- 函数内积: $\langle f,g\rangle=\int_a^b \overline{f(x)}g(x)\,dx$ (平方可积函数空间).

## 由内积诱导的范数与不等式

- 范数 $\|x\|=\sqrt{\langle x,x\rangle}$; 该范数满足平行四边形法则:

$$\|x+y\|^2+\|x-y\|^2=2\|x\|^2+2\|y\|^2.$$

- 极化恒等式可由范数恢复内积; 并非所有范数都由内积诱导, 例如 $l_1$ 不满足平行四边形法则.
- 柯西-施瓦茨不等式: $|\langle x,y\rangle|\le\|x\|\|y\|$.
- 空间关系: 内积空间由 $\|x\|=\sqrt{\langle x,x\rangle}$ 成为赋范线性空间, 但并非每个赋范空间都是内积空间; 完备的内积空间称为 Hilbert 空间 (完备的赋范空间称为 Banach 空间).

## 正交集, 正交基与 Gram-Schmidt

- 若 $\langle x,y\rangle=0$, 称 $x$ 与 $y$ 正交; 不含零向量的两两正交向量组线性无关.
- 若一组基两两正交且每个向量模为 1, 称为标准正交基 (orthonormal basis).
- 在标准正交基 $q_1,\dots,q_n$ 下, 向量的坐标为投影系数: $x=\sum_{i=1}^n\langle q_i,x\rangle q_i$, $\|x\|^2=\sum_i|\langle q_i,x\rangle|^2$ (Parseval 等式).
- Gram-Schmidt 正交化: 对线性无关组 $a_1,\dots,a_n$, 令

$$v_1=a_1,\quad v_k=a_k-\sum_{j=1}^{k-1}\frac{\langle v_j,a_k\rangle}{\langle v_j,v_j\rangle}v_j,$$

再令 $q_k=v_k/\|v_k\|$, 得到标准正交基.

## 例子

- 在 $\mathbb{R}^2$ 中, $(1,0)$ 与 $(0,1)$ 是标准正交基; 向量 $(x,y)$ 的坐标为 $(x,y)$.
- 在 $\mathbb{R}^3$ 中, 标准基 $e_1,e_2,e_3$ 是标准正交基; 任意向量 $x$ 的坐标就是其分量.
- Gram-Schmidt 例: 对 $a_1=(1,1)^T$, $a_2=(1,0)^T$: $q_1=\frac{1}{\sqrt2}(1,1)^T$; $\langle q_1,a_2\rangle=\frac{1}{\sqrt2}$; $v_2=a_2-\frac{1}{\sqrt2}q_1=(1/2,-1/2)^T$; $q_2=\frac{1}{\sqrt2}(1,-1)^T$.

## 例题

**例 1**: 验证 $x=(1,i)^T$, $y=(1,-i)^T$ 在 $\mathbb{C}^2$ 中是否正交 (用 $\langle x,y\rangle=x^H y$).

答: $\langle x,y\rangle=x^H y=\overline{1}\cdot1+\overline{i}\cdot(-i)=1+(-i)(-i)=1-1=0$, 故正交. 若改用对第二变元取共轭的约定, 内积为 $\overline{\langle y,x\rangle}=0$, 结论相同.

**例 2**: 证明 $\|x+y\|^2+\|x-y\|^2=2\|x\|^2+2\|y\|^2$.

答: 展开 $\|x\pm y\|^2=\|x\|^2+\|y\|^2\pm(\langle x,y\rangle+\langle y,x\rangle)$; 复情形下 $\langle x,y\rangle+\langle y,x\rangle=2\operatorname{Re}\langle x,y\rangle$ 仍成立, 两式相加即得 $2\|x\|^2+2\|y\|^2$.

**例 3**: 证明 $l_1$ 范数不能由内积诱导.

答: 取 $x=(1,1)$, $y=(1,-1)$, 则 $\|x\|_1=\|y\|_1=2$, $\|x+y\|_1=\|x-y\|_1=2$, 左边 $=4+4=8$, 右边 $=2(4+4)=16$, 不满足平行四边形法则.

## 常见考点

- 内积三条公理, 复内积与实内积的差别.
- 柯西-施瓦茨不等式, 平行四边形法则和极化恒等式.
- Gram-Schmidt 正交化步骤.
- 正交基/标准正交基下的坐标和 Parseval 等式.

## 相关笔记

- QR 分解: [QR 分解与 Gram-Schmidt](./QR分解与Gram-Schmidt.md)
