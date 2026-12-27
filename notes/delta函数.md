---
created_at: "2026-12-27"
updated_at: "2026-12-27"
tags:
    - 数理基础
    - 积分变换
archived: false
---

[积分变换](./积分变换.md) / 2. Fourier 变换 / 2.2 δ 函数

# δ 函数

## δ 函数的直观定义

单位脉冲 $\delta(t)$ 不是普通函数, 而是广义函数, 可看作宽度趋于 0, 高度趋于无穷但面积保持 1 的脉冲极限:

$$
\delta_\varepsilon(t)=
\begin{cases}
1/\varepsilon, & 0 \le t \le \varepsilon \\
0, & \text{其他}
\end{cases}
$$

其基本性质为 $\int_{-\infty}^{\infty}\delta(t)\,dt=1$, 且支集只在 $t=0$.

## 基本性质

- 筛选性质: 对连续函数 $f(t)$,

$$\int_{-\infty}^{\infty}\delta(t)f(t)\,dt=f(0)$$

$$\int_{-\infty}^{\infty}\delta(t-t_0)f(t)\,dt=f(t_0)$$

- 偶性: $\delta(t)=\delta(-t)$.
- 尺度性质: $\delta(at)=\frac{1}{|a|}\delta(t)$ ($a\ne 0$).
- 导数: $\int_{-\infty}^{\infty}\delta'(t)f(t)\,dt=-f'(0)$; 一般地,

$$\int_{-\infty}^{\infty}\delta^{(n)}(t-t_0)f(t)\,dt=(-1)^n f^{(n)}(t_0)$$

- 与阶跃函数的关系: $u(t)=\int_{-\infty}^{t}\delta(\tau)\,d\tau$, 形式上有 $\delta(t)=u'(t)$.

## Fourier 变换与 δ 函数

- $\mathcal{F}\{\delta(t)\}=1$.
- $\mathcal{F}\{\delta(t-t_0)\}=e^{-i\omega t_0}$.
- $\mathcal{F}\{1\}=2\pi\delta(\omega)$.
- $\mathcal{F}\{e^{i\omega_0 t}\}=2\pi\delta(\omega-\omega_0)$.
- $\mathcal{F}\{u(t)\}=\pi\delta(\omega)+\frac{1}{i\omega}$.

## 例题

**例 1**: 计算 $\int_{-\infty}^{\infty}\delta(t-2)(t^2+1)\,dt$.

答: 由筛选性质, 结果为 $2^2+1=5$.

**例 2**: 求 $\mathcal{F}\{\delta(t-t_0)\}$.

答: $\int_{-\infty}^{\infty}\delta(t-t_0)e^{-i\omega t}dt=e^{-i\omega t_0}$.

## 常见考点

- δ 函数的筛选性质, 导数和尺度性质.
- δ 函数及其时移的 Fourier 变换.
- δ 函数与阶跃函数的关系.

## 相关笔记

- 相关: [Fourier 变换及其性质](./Fourier变换及其性质.md), [Laplace 变换的定义与存在定理](./Laplace变换的定义与存在定理.md)
