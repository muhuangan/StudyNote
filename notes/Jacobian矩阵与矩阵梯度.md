---
created_at: "2026-12-27"
updated_at: "2026-12-27"
tags:
    - 数理基础
    - 矩阵理论
archived: false
---

[矩阵理论](./矩阵理论.md) / 5. 矩阵梯度与优化 / 5.1 Jacobian 矩阵与矩阵梯度

# Jacobian 矩阵与矩阵梯度

## 向量值函数的 Jacobian 矩阵

设 $f: \mathbb{R}^n \to \mathbb{R}^m$, $f(x) = (f_1(x), \dots, f_m(x))^T$. 其 Jacobian 矩阵定义为

$$J_f(x) = \frac{\partial f}{\partial x} = \begin{pmatrix} \frac{\partial f_1}{\partial x_1} & \dots & \frac{\partial f_1}{\partial x_n} \\ \vdots & \ddots & \vdots \\ \frac{\partial f_m}{\partial x_1} & \dots & \frac{\partial f_m}{\partial x_n} \end{pmatrix}$$

- 第 $i$ 行是 $f_i$ 的梯度 (写成行向量), 第 $j$ 列是 $f$ 对 $x_j$ 的偏导向量.
- 链式法则: 若 $y = g(x)$, $z = f(y)$, 则 $J_{f \circ g}(x) = J_f(g(x)) J_g(x)$.
- 当 $m = n$ 时, $|\det J_f(x)|$ 表示映射在 $x$ 附近对体积的局部伸缩倍数.
- 例: $f(x,y) = (x^2 y, \sin x + y)^T$, 则 $J_f(x,y) = \begin{pmatrix} 2xy & x^2 \\ \cos x & 1 \end{pmatrix}$.

## 标量函数的梯度与 Hessian

对 $f: \mathbb{R}^n \to \mathbb{R}$, 梯度为列向量

$$\nabla f(x) = \begin{pmatrix} \frac{\partial f}{\partial x_1} \\ \vdots \\ \frac{\partial f}{\partial x_n} \end{pmatrix}$$

- 方向导数: 沿单位向量 $v$ 的方向导数为 $D_v f(x) = \nabla f(x)^T v$; 梯度方向是函数增长最快的方向, 模长为最大变化率.
- 二阶偏导数矩阵 (Hessian) $H_f(x)$ 的第 $(i,j)$ 项为 $\frac{\partial^2 f}{\partial x_i \partial x_j}$; $f$ 二阶连续可微时 Hessian 对称.
- 常见公式:
    - $\nabla_x (a^T x) = a$;
    - $\nabla_x (x^T A x) = (A + A^T)x$, 当 $A$ 对称时为 $2Ax$;
    - $\nabla_x \|x\|_2^2 = 2x$.
- 最小二乘梯度 (含向量与矩阵变量) 统一见 [矩阵微分法](./矩阵微分法.md).

## 反向传播中的链式法则

全连接层 $Z = W X + b$ 的标量损失 $L$ 对 $W$ 的梯度可由链式法则写成矩阵乘积形式, 这是神经网络反向传播的核心; 多层网络中每个权重矩阵的偏导按层传播. 矩阵乘法的链式法则中矩阵顺序不能交换, 需要注意转置和维数匹配.

## 矩阵变量函数与最小二乘

矩阵变量 $X$ 的标量函数 $f(X)$ 的梯度矩阵与 $X$ 同形. 其定义, 由微分提取梯度的规则, 典型函数 (线性函数, 迹, Frobenius 范数平方, 最小二乘损失) 的梯度, 以及最小二乘与线性回归的正规方程统一在 [矩阵微分法](./矩阵微分法.md) 维护, 本文不再重复推导.

## 易错点

- 混淆 Jacobian 的行列布局; 一种常见约定是 $m \times n$ 且第 $i$ 行为 $f_i$ 的梯度.
- 对矩阵变量求导时忽略形状和转置; 微分形式与转置约定见 [矩阵微分法](./矩阵微分法.md).
- 矩阵乘法的链式法则中矩阵顺序不能交换; 需要注意转置和维数匹配.

## 相关笔记

- 上一篇: [奇异值分解 SVD](./奇异值分解SVD.md)
- 下一篇: [矩阵微分法](./矩阵微分法.md)
- 返回索引: [矩阵理论](./矩阵理论.md)
