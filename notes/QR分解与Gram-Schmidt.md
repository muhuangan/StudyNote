---
created_at: "2026-12-27"
updated_at: "2026-12-27"
tags:
    - 数理基础
    - 矩阵理论
archived: false
---

[矩阵理论](./矩阵理论.md) / 4. 矩阵分解 / 4.2 QR 分解与 Gram-Schmidt

# QR 分解与 Gram-Schmidt

## 基本定义

QR 分解把矩阵 $A \in \mathbb{R}^{m \times n}$ ($m \ge n$, 列满秩) 写成

$$A = QR$$

其中 $Q$ 的列构成标准正交组 ($Q^T Q = I_n$), $R$ 是 $n \times n$ 上三角矩阵. 若允许 $R$ 的对角线元素可正可负, 分解不唯一; 通常规定 $R$ 的对角线为正.

- 复数情形用 $Q^H Q = I$, $R$ 仍为上三角.
- 经济型 (thin) QR: $Q \in \mathbb{R}^{m \times n}$, $R \in \mathbb{R}^{n \times n}$; 完整 QR 中 $Q$ 为 $m \times m$ 正交矩阵.
- 若 $A$ 列满秩, 则 $R$ 的对角线元素非零, 且 $|r_{ii}|$ 与列向量的正交化过程相关.

## Gram-Schmidt 正交化

设 $A$ 的列为 $a_1, a_2, \dots, a_n$.

1. 对第 1 列: $r_{11} = \|a_1\|_2$, $q_1 = a_1 / r_{11}$.
2. 对 $j = 2, \dots, n$:
    - 对 $i = 1, \dots, j-1$: $r_{ij} = q_i^T a_j$;
    - 令 $v_j = a_j - \sum_{i=1}^{j-1} r_{ij} q_i$;
    - $r_{jj} = \|v_j\|_2$, $q_j = v_j / r_{jj}$.

此时 $A = QR$, $Q = [q_1, \dots, q_n]$, $R = (r_{ij})$ 为上三角矩阵.

- 经典 Gram-Schmidt (CGS) 在有限精度下可能丢失正交性; 修正 Gram-Schmidt (MGS) 每次减去当前已有投影的一部分, 并在必要时做再正交化, 可改善稳定性.
- 若某一 $v_j = 0$, 说明列向量线性相关, 需使用列主元 QR 分解 $A\Pi = QR$, 其中 $\Pi$ 为列置换矩阵.
- 工程上还可使用 Householder 变换或 Givens 旋转实现正交三角化; 它们通过正交变换构造 $Q$, 数值稳定性更好.

## 例题

**例**: 求 $A = \begin{pmatrix} 1 & 1 \\ 1 & 0 \\ 0 & 1 \end{pmatrix}$ 的 QR 分解.

解: $q_1 = \frac{1}{\sqrt{2}}(1,1,0)^T$, $r_{11} = \sqrt{2}$; $r_{12} = q_1^T a_2 = 1/\sqrt{2}$; $v_2 = (1,0,1)^T - \frac{1}{\sqrt{2}} q_1 = (1/2, -1/2, 1)^T$; $\|v_2\| = \sqrt{1/4 + 1/4 + 1} = \sqrt{6}/2$, 故 $q_2 = \frac{1}{\sqrt{6}}(1,-1,2)^T$, $r_{22} = \sqrt{6}/2$. 从而

$$Q = \begin{pmatrix} 1/\sqrt{2} & 1/\sqrt{6} \\ 1/\sqrt{2} & -1/\sqrt{6} \\ 0 & 2/\sqrt{6} \end{pmatrix}, \qquad R = \begin{pmatrix} \sqrt{2} & 1/\sqrt{2} \\ 0 & \sqrt{6}/2 \end{pmatrix}$$

验证 $Q^T Q = I$, $QR = A$.

## 应用与数值性质

- 最小二乘问题 $\min_x \|Ax-b\|_2^2$: 由 $A = QR$, 得 $\|QRx-b\|_2^2 = \|Rx - Q^T b\|_2^2 + \|(I-QQ^T)b\|_2^2$; 令 $Rx = Q^T b$ 求解上三角方程即可得到最小二乘解.
- QR 方法避免显式形成 $A^T A$, 因而比正规方程更稳定; 对病态矩阵尤其重要.
- 条件数 $\kappa_2(A) = \sigma_{\max}(A)/\sigma_{\min}(A)$ (列满秩时); 正交变换不改变 2-范数, 因而不会放大误差.
- 特征值计算中的 QR 算法: 反复对矩阵做 QR 分解并迭代, 可逼近特征值 (课件未展开).
- 课件强调 Gram-Schmidt 的几何意义: 把一组基按投影逐次正交化, 得到标准正交基, 从而构造 $Q$ 和上三角 $R$.

## 易错点

- 忘记 $R$ 的对角线符号可以调整: 若把 $q_i$ 改为 $-q_i$, 则 $r_{ij}$ 和 $r_{jj}$ 的对应行/列符号也需调整以保持 $A=QR$.
- 认为 Gram-Schmidt 在数值上一定稳定; 原始形式可能发生正交性丢失, 需要修正 Gram-Schmidt 或 Householder/Givens.
- 把 $Q$ 的列数写成 $m$ 而忘记经济型 QR 的 $Q$ 只有 $n$ 列.

## 相关笔记

- 上一篇: [LU 三角分解](./LU三角分解.md)
- 下一篇: [奇异值分解 SVD](./奇异值分解SVD.md)
- 返回索引: [矩阵理论](./矩阵理论.md)
