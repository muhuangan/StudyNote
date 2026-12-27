---
created_at: "2026-12-27"
updated_at: "2026-12-27"
tags:
    - 数理基础
    - 矩阵理论
archived: false
---

[矩阵理论](./矩阵理论.md) / 2. 向量与矩阵的范数和内积 / 2.3 内积的度量矩阵与 Gram 矩阵

# 内积的度量矩阵与 Gram 矩阵

## Gram 矩阵的定义

设 $e_1,\dots,e_n$ 是 $n$ 维内积空间 $V$ 的一组基. 定义矩阵 $G=(g_{ij})_{n\times n}$, 其中

$$g_{ij}=\langle e_i,e_j\rangle, \quad i,j=1,\dots,n.$$

$G$ 称为这组基的度量矩阵或 Gram 矩阵. 它满足:

- $G$ 是 Hermitian 矩阵: $G^H=G$ (实情形为对称矩阵).
- $G$ 正定: 对任意非零坐标向量 $x\ne 0$, $x^H Gx>0$.
- 若基为标准正交基, 则 $G=I$.

## 坐标形式

若向量 $x=\sum_{i=1}^n x_i e_i$, $y=\sum_{j=1}^n y_j e_j$, 坐标向量分别为 $x,y\in F^n$, 则

$$\langle x,y\rangle=x^H G y, \qquad \|x\|^2=x^H G x.$$

因此, 在给定基下, 内积完全由 Gram 矩阵决定. 度量矩阵把抽象的向量内积转化为坐标向量的矩阵表达式 $x^H G y$ (实情形为双线性型, 复情形为 Hermitian 型). 这里沿用 2.2 节的内积约定 (对第一变元共轭线性, 对第二变元线性).

## 基变换下的变换

若从旧基 $e_1,\dots,e_n$ 到新基 $e'_1,\dots,e'_n$ 的过渡矩阵为 $P$, 即 $e'=eP$ (新基向量是旧基向量的线性组合), 则新基的 Gram 矩阵为

$$G'=P^H G P.$$

- 合同变换保持 Hermitian 性和正定性.
- 同一内积在不同基下的 Gram 矩阵合同; 可以选择标准正交基使 $G'=I$.

## 加权内积与 Gram 矩阵

- 加权内积 $\langle x,y\rangle_W=x^H W y$ 中, $W$ 就是标准基下的 Gram 矩阵; $W$ 必须 Hermitian 正定.
- 若 $W=\operatorname{diag}(w_1,\dots,w_n)$, $w_i>0$, 则为加权 $l_2$ 内积; 对应加权范数 $\|x\|_W=\sqrt{\sum w_i|x_i|^2}$.
- 两向量在 Gram 矩阵下正交当且仅当 $x^H G y=0$.

## 例题

**例 1**: 在 $\mathbb{R}^2$ 中取基 $e_1=(1,0)^T$, $e_2=(1,1)^T$, 内积为标准点积. 求 Gram 矩阵并计算坐标向量 $x=(1,0)^T$, $y=(0,1)^T$ (均指该基下坐标) 对应向量的内积.

答: $g_{11}=e_1^Te_1=1$, $g_{12}=e_1^Te_2=1$, $g_{21}=1$, $g_{22}=e_2^Te_2=2$, 所以 $G=\begin{pmatrix}1&1\\1&2\end{pmatrix}$. 坐标向量 $c_1=(1,0)^T$, $c_2=(0,1)^T$ 对应实际向量 $v=e_1$, $w=e_2$, 内积 $c_1^T G c_2=\begin{pmatrix}1&0\end{pmatrix}\begin{pmatrix}1&1\\1&2\end{pmatrix}\begin{pmatrix}0\\1\end{pmatrix}=1$ (正好等于 $e_1\cdot e_2=1$).

**例 2**: 为什么 Gram 矩阵必须正定? 若 $G$ 不正定会怎样?

答: 若存在非零坐标向量 $x$ 使 $x^H Gx\le 0$, 则对应非零向量 $v=\sum x_i e_i$ 满足 $\langle v,v\rangle=x^H Gx\le 0$, 违反内积的正定性; 因此内积的 Gram 矩阵必须 Hermitian 正定.

## 常见考点

- Gram 矩阵的定义, Hermitian 性与正定性.
- 坐标形式 $\langle x,y\rangle=x^H G y$ 的计算.
- 基变换公式 $G'=P^H G P$.
- 标准正交基对应 $G=I$.
