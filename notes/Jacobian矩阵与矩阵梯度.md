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
    - $\nabla_x \|x\|_2^2 = 2x$;
    - $\nabla_x \|Ax-b\|_2^2 = 2A^T(Ax-b)$.

## 矩阵函数的梯度矩阵

设 $f: \mathbb{R}^{m \times n} \to \mathbb{R}$ 是矩阵变量的标量函数. 定义梯度矩阵

$$\nabla_X f(X) = \begin{pmatrix} \frac{\partial f}{\partial x_{11}} & \dots & \frac{\partial f}{\partial x_{1n}} \\ \vdots & \ddots & \vdots \\ \frac{\partial f}{\partial x_{m1}} & \dots & \frac{\partial f}{\partial x_{mn}} \end{pmatrix}$$

与 $X$ 同形, 满足

$$df = \sum_{i,j} \frac{\partial f}{\partial x_{ij}} dx_{ij} = \operatorname{tr}\left((\nabla_X f)^T dX\right)$$

- $f(X) = a^T X b$: $\nabla_X f = a b^T$.
- $f(X) = \operatorname{tr}(A X)$: $\nabla_X f = A^T$.
- $f(X) = \|X\|_F^2 = \operatorname{tr}(X^T X)$: $\nabla_X f = 2X$.
- $f(X) = \frac{1}{2}\|AX-b\|_F^2$: $\nabla_X f = A^T(AX-b)$.

## 线性回归与网络训练中的梯度

- 线性回归损失: $J(w) = \frac{1}{2m}\|Xw-y\|_2^2 + \frac{\lambda}{2}\|w\|_2^2$; 梯度

$$\nabla_w J(w) = \frac{1}{m} X^T(Xw-y) + \lambda w$$

令梯度为 0 得正规方程 $(X^T X + m\lambda I)w = X^T y$ (取决于正则项系数定义).

- 全连接层 $Z = W X + b$, 标量损失 $L$ 对 $W$ 的梯度可由链式法则写成矩阵乘积形式, 这是神经网络反向传播的核心; 课件以 L 层网络说明每个权重矩阵偏导的传播.

## 易错点

- 混淆 Jacobian 的行列布局; 本课程采用 $m \times n$ 且第 $i$ 行为 $f_i$ 的梯度.
- 对矩阵变量求导时忽略形状和转置; 最好用微分 $df = \operatorname{tr}(G^T dX)$ 反推 $\nabla_X f$.
- 矩阵乘法的链式法则中矩阵顺序不能交换; 需要注意转置和维数匹配.

## 相关笔记

- 上一篇: [奇异值分解 SVD](./奇异值分解SVD.md)
- 下一篇: [矩阵微分法](./矩阵微分法.md)
- 返回索引: [矩阵理论](./矩阵理论.md)
