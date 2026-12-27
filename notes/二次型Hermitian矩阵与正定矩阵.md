---
created_at: "2026-12-27"
updated_at: "2026-12-27"
tags:
    - 数理基础
    - 矩阵理论
archived: false
---

[矩阵理论](./矩阵理论.md) / 3. 矩阵的性能指标 / 3.2 二次型, Hermitian 矩阵与正定矩阵

# 二次型, Hermitian 矩阵与正定矩阵

## 二次型

- 实二次型: $q(x)=x^TAx$, 其中 $x\in\mathbb{R}^n$, $A\in\mathbb{R}^{n\times n}$.
- $x^TAx=x^T\frac{A+A^T}{2}x$, 因为反对称部分贡献为 0; 所以只研究对称矩阵 $A$.
- 复 Hermitian 型: $q(x)=x^HAx$, 若 $A$ 为 Hermitian 矩阵, 则 $q(x)$ 为实数.

## Hermitian 矩阵

- 定义: $A=A^H$, 即 $a_{ij}=\overline{a_{ji}}$; 实情形退化为对称矩阵 $A=A^T$.
- 对角元必为实数; 特征值全为实数.
- 不同特征值对应的特征向量相互正交; 可酉对角化: $A=U\Lambda U^H$, $U$ 为酉矩阵, $\Lambda$ 为实对角矩阵.
- 实对称矩阵可正交对角化: $A=Q\Lambda Q^T$.

## 正定矩阵与半正定矩阵

- 正定: 对任意 $x\ne 0$, $x^HAx>0$; 半正定: 对任意 $x$, $x^HAx\ge 0$.
- 正定的等价条件 (实对称或 Hermitian 矩阵):
    1. 所有特征值均为正.
    2. 存在可逆矩阵 $P$ 使 $A=P^HP$ (实情形 $A=P^TP$).
    3. 所有顺序主子式均大于 0 (Sylvester 判据).
- 半正定等价于所有特征值非负, 所有主子式非负, 存在 $P$ (可奇异) 使 $A=P^HP$.
- 正定矩阵的对角元全为正; 可逆; 其逆矩阵也正定.

## 与凸优化的关系

- 二阶可微函数 $f$ 的 Hessian 矩阵 $\nabla^2 f$:
    - $\nabla^2 f\succeq 0$ 在凸域上恒成立 $\Rightarrow$ $f$ 是凸函数.
    - $\nabla^2 f\succ 0$ 恒成立 $\Rightarrow$ $f$ 严格凸.
    - 凸函数的局部极小点为全局极小点; 若 Hessian 正定且梯度为零, 则为严格局部极小点 (凸情形为全局).
- 线性回归的目标函数 $J(w)=\|Xw-y\|^2+\lambda\|w\|^2$ 的 Hessian 为 $2(X^TX+\lambda I)$, 当 $\lambda>0$ 时正定, 目标函数严格凸.

## 例题

**例 1**: 判断 $A=\begin{pmatrix}2&1\\1&2\end{pmatrix}$ 是否正定.

答: 顺序主子式 $\Delta_1=2>0$, $\Delta_2=4-1=3>0$, 故正定; 特征值为 1,3, 均大于 0. 对应二次型 $2x_1^2+2x_1x_2+2x_2^2=(x_1+x_2)^2+x_1^2+x_2^2>0$ ($x\ne 0$).

**例 2**: 判断 $A=\begin{pmatrix}1&2\\2&1\end{pmatrix}$ 是否正定.

答: 顺序主子式 $\Delta_1=1>0$, 但 $\Delta_2=1-4=-3<0$, $\det A<0$; 特征值为 $3$ 和 $-1$, 一正一负, 所以不是正定 (为不定矩阵).

**例 3**: 证明正定矩阵的对角元均为正.

答: 取 $x=e_i$, 则 $e_i^HAe_i=a_{ii}>0$.

## 常见考点

- 二次型的矩阵表示, 对称化 $(A+A^T)/2$.
- Hermitian 矩阵的性质和酉对角化.
- 正定, 半正定的定义与等价判据 (特征值, 主子式, $P^HP$).
- Hessian 与凸性的关系.
