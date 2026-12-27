---
created_at: "2026-12-27"
updated_at: "2026-12-27"
tags:
    - 数理基础
    - 积分变换
archived: false
---

[积分变换](./积分变换.md) / 3. Laplace 变换 / 3.2 Laplace 变换的性质与应用

# Laplace 变换的性质与应用

## Laplace 变换的性质

设 $\mathcal{L}\{f(t)\}=F(s)$, $\mathcal{L}\{g(t)\}=G(s)$. 以下时域微分公式中的 $f(0)$ 按 $f(0^-)$ 理解.

- 线性: $\mathcal{L}\{af(t)+bg(t)\}=aF(s)+bG(s)$ (收敛域一般取二者收敛域的交集, 零极点相消时可能扩大).
- 时域微分: $\mathcal{L}\{f'(t)\}=sF(s)-f(0)$; 二阶 $\mathcal{L}\{f''(t)\}=s^2F(s)-sf(0)-f'(0)$; 一般

$$\mathcal{L}\{f^{(n)}(t)\}=s^nF(s)-\sum_{k=0}^{n-1}s^{n-1-k}f^{(k)}(0)$$

- 时域积分: $\mathcal{L}\{\int_0^t f(\tau)d\tau\}=\frac{1}{s}F(s)$, 重积分 $F(s)/s^n$.
- 频域微分: $\mathcal{L}\{t^n f(t)\}=(-1)^n\frac{d^nF(s)}{ds^n}$, 即 $\mathcal{L}\{t f(t)\}=-F'(s)$.
- 频域积分: $\mathcal{L}\{f(t)/t\}=\int_s^\infty F(\sigma)\,d\sigma$ (需适当条件).
- 频移: $\mathcal{L}\{e^{at}f(t)\}=F(s-a)$.
- 时移: 对 $t_0\ge 0$, $\mathcal{L}\{f(t-t_0)u(t-t_0)\}=e^{-st_0}F(s)$.
- 尺度变换: $\mathcal{L}\{f(at)\}=\frac{1}{a}F(s/a)$, $a>0$.
- 卷积定理: $\mathcal{L}\{f(t)*g(t)\}=F(s)G(s)$.
- 初值定理: 若 $f(0^+)$ 存在, 则 $f(0^+)=\lim_{s\to\infty}sF(s)$.
- 终值定理: 若 $F(s)$ 的极点均在左半平面, 至多在原点有一个单极点 (等价地, $sF(s)$ 的极点均在左半平面), 则 $\lim_{t\to\infty}f(t)=\lim_{s\to0}sF(s)$.

## Laplace 逆变换

常用方法:

1. 查表并结合性质.
2. 部分分式展开: 将 $F(s)$ 分解为常见项之和.
3. 留数法: 对有理真分式 $F(s)$, 当 $t>0$ 时 $f(t)=\sum_k \operatorname{Res}[F(s)e^{st},s_k]$, 其中求和遍历 $F(s)$ 的全部极点 (沿收敛轴左侧的闭路积分).

## 简单应用: 求解常系数线性微分方程

解 $y''(t)+ay'(t)+by(t)=x(t)$, 初值 $y(0),y'(0)$:

1. 对等式两边做 Laplace 变换, 利用微分性质代入初值.
2. 解出 $Y(s)$.
3. 做部分分式分解, 查表或留数法求逆变换得 $y(t)$.

例: 一阶系统 $y'(t)+ay(t)=u(t)$ ($a>0$), $y(0)=0$. 变换得

$$sY(s)+aY(s)=\frac{1}{s} \Rightarrow Y(s)=\frac{1}{s(s+a)}=\frac{1}{a}\left(\frac{1}{s}-\frac{1}{s+a}\right)$$

$$y(t)=\frac{1}{a}(1-e^{-at})u(t)$$

## 例题

**例 1**: 求 $\mathcal{L}\{t e^{at}\}$.

答: 先 $\mathcal{L}\{e^{at}\}=1/(s-a)$, 由频域微分 $\mathcal{L}\{t e^{at}\}=-\frac{d}{ds}\frac{1}{s-a}=\frac{1}{(s-a)^2}$, 收敛域为 $\operatorname{Re}s>\operatorname{Re}a$.

**例 2**: 求 $F(s)=\frac{1}{s(s^2+1)}$ 的逆变换.

答: 部分分式

$$F(s)=\frac{1}{s}-\frac{s}{s^2+1}$$

所以 $f(t)=(1-\cos t)u(t)$ (收敛域为 $\operatorname{Re}s>0$).

**例 3**: 求 $\mathcal{L}\{f(t)*g(t)\}$, 已知 $\mathcal{L}\{f\}=F(s)$, $\mathcal{L}\{g\}=G(s)$.

答: 由卷积定理, 结果为 $F(s)G(s)$.

## 常见考点

- 时域微分/积分, 频移, 时移, 卷积定理和初值/终值定理.
- 用部分分式或性质求 Laplace 逆变换.
- 用 Laplace 变换求解线性微分方程和简单电路响应.

## 相关笔记

- 定义与存在条件: [Laplace 变换的定义与存在定理](./Laplace变换的定义与存在定理.md)
- 逆变换工具: [留数与留数定理](./留数与留数定理.md)
- 相关: [卷积与卷积定理](./卷积与卷积定理.md)
