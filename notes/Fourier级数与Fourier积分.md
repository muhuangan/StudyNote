---
created_at: "2026-12-27"
updated_at: "2026-12-27"
tags:
    - 数理基础
    - 积分变换
archived: false
---

[积分变换](./积分变换.md) / 1. 积分变换的基本概念 / 1.2 Fourier 级数与 Fourier 积分

# Fourier 级数与 Fourier 积分

## 周期函数的 Fourier 级数

设 $f_T(t)$ 是以 $T$ 为周期的函数, 满足 Dirichlet 条件:

1. 在一个周期内连续或只有有限个第一类间断点.
2. 在一个周期内只有有限个极值点.

则 $f_T(t)$ 可以展开为三角形式和复指数形式的 Fourier 级数:

$$f_T(t) = \frac{a_0}{2} + \sum_{n=1}^{\infty} \left( a_n \cos n\omega_0 t + b_n \sin n\omega_0 t \right)$$

$$f_T(t) = \sum_{n=-\infty}^{\infty} c_n e^{i n \omega_0 t}$$

其中 $\omega_0 = 2\pi / T$ 为基频,

$$c_n = \frac{1}{T} \int_{-T/2}^{T/2} f_T(t) e^{-i n \omega_0 t} \, dt$$

- 级数在连续点收敛于 $f_T(t)$, 在第一类间断点收敛于左右极限的平均值.
- 复指数形式中正负频率成对出现, 系数 $c_n$ 一般为复数.

## 从 Fourier 级数到 Fourier 积分

当周期 $T \to \infty$ 时, 离散频率间隔 $\Delta\omega = 2\pi/T \to 0$, 谱线变得连续, 周期函数趋于非周期函数, Fourier 级数极限形式上变为 Fourier 积分:

$$f(t) = \frac{1}{2\pi} \int_{-\infty}^{\infty} F(\omega) e^{i\omega t} \, d\omega$$

$$F(\omega) = \int_{-\infty}^{\infty} f(t) e^{-i\omega t} \, dt$$

这两式就是 Fourier 变换与 Fourier 逆变换.

## 例题

**例 1**: 周期方波 $f_T(t)$ 在一个周期内定义为 $1$ ($|t| < T/4$) 和 $-1$ ($T/4 < |t| < T/2$), 说明其 Fourier 级数的基本特点.

答: 该方波为奇函数, 三角形式中只有正弦项和奇次谐波; 因为 $f_T(t)$ 在一个周期内有有限个第一类间断点, 满足 Dirichlet 条件, 其 Fourier 级数在连续点收敛于方波值, 在跳变点收敛于左右极限平均值 0.

**例 2**: 说明为什么周期趋于无穷时 Fourier 级数会变成 Fourier 积分.

答: $T\to\infty$ 时基频 $\omega_0=2\pi/T\to 0$, 相邻谱线间隔趋于 0, 离散求和变为积分, 级数系数 $c_n$ 与 $1/T$ 的组合趋于频率的连续函数, 从而得到 Fourier 变换对.

## 常见考点

- Dirichlet 条件及 Fourier 级数的收敛性.
- 周期函数 Fourier 级数的复指数系数公式.
- 从 Fourier 级数到 Fourier 积分的极限过程.
