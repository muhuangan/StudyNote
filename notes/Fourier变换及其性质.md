---
created_at: "2026-12-27"
updated_at: "2026-12-27"
tags:
    - 数理基础
    - 积分变换
archived: false
---

[积分变换](./积分变换.md) / 2. Fourier 变换 / 2.1 Fourier 变换及其性质

# Fourier 变换及其性质

## Fourier 变换的定义

若 $f(t)$ 在任意有限区间上满足 Dirichlet 条件, 且在 $(-\infty,\infty)$ 上绝对可积, 即

$$\int_{-\infty}^{\infty} |f(t)| \, dt < \infty$$

则 Fourier 变换及其逆变换定义为:

$$F(\omega) = \mathcal{F}\{f(t)\} = \int_{-\infty}^{\infty} f(t) e^{-i\omega t} \, dt$$

$$f(t) = \mathcal{F}^{-1}\{F(\omega)\} = \frac{1}{2\pi} \int_{-\infty}^{\infty} F(\omega) e^{i\omega t} \, d\omega$$

- 在 $f(t)$ 的连续点, 反演公式收敛于 $f(t)$; 在第一类间断点收敛于左右极限的平均值.
- $F(\omega)$ 一般是复函数, 可写成 $F(\omega)=|F(\omega)|e^{i\varphi(\omega)}$.
- $|F(\omega)|$ 称为振幅频谱, $\varphi(\omega)$ 称为相角频谱.
- 记号和归一化约定可能不同: 本笔记采用正变换前无系数, 逆变换前乘 $1/(2\pi)$ 的约定; 常见还有正变换与逆变换前各乘 $1/\sqrt{2\pi}$ 的对称约定. 使用时须与定义一致.

## 常见变换

| 原函数 $f(t)$                     | Fourier 变换 $F(\omega)$                    |
| --------------------------------- | ------------------------------------------- |
| $e^{-\beta t}u(t)$, $\beta>0$     | $\frac{1}{\beta+i\omega}$                   |
| 矩形脉冲 $E$ ($0<t<\tau$)         | $E\frac{1-e^{-i\omega\tau}}{i\omega}$       |
| 矩形脉冲 $E$ ($-\tau/2<t<\tau/2$) | $\frac{2E}{\omega}\sin\frac{\omega\tau}{2}$ |
| $u(t)$                            | $\pi\delta(\omega)+\frac{1}{i\omega}$       |
| $\delta(t)$                       | $1$                                         |
| $1$                               | $2\pi\delta(\omega)$                        |
| $e^{i\omega_0 t}$                 | $2\pi\delta(\omega-\omega_0)$               |

## Fourier 变换的基本性质

设 $\mathcal{F}\{f(t)\}=F(\omega)$, $\mathcal{F}\{g(t)\}=G(\omega)$.

- 线性: $\mathcal{F}\{a f(t)+b g(t)\}=aF(\omega)+bG(\omega)$.
- 时移: $\mathcal{F}\{f(t-t_0)\}=e^{-i\omega t_0}F(\omega)$.
- 频移: $\mathcal{F}^{-1}\{F(\omega-\omega_0)\}=e^{i\omega_0 t}f(t)$.
- 尺度变换: $\mathcal{F}\{f(at)\}=\frac{1}{|a|}F(\omega/a)$, $a\ne 0$.
- 翻转: $\mathcal{F}\{f(-t)\}=F(-\omega)$.
- 时域微分: $\mathcal{F}\{f'(t)\}=i\omega F(\omega)$ (要求 $f(t)$ 在无穷远处趋于 0 等条件); 高阶 $\mathcal{F}\{f^{(n)}(t)\}=(i\omega)^nF(\omega)$.
- 频域微分: $\mathcal{F}\{-it f(t)\}=\frac{dF(\omega)}{d\omega}$, 即 $\mathcal{F}\{t^n f(t)\}=i^n\frac{d^nF(\omega)}{d\omega^n}$.
- 时域积分: $\mathcal{F}\{\int_{-\infty}^{t} f(\tau)\,d\tau\}=\frac{1}{i\omega}F(\omega)$ (需积分在 $t\to\infty$ 时趋于 0).
- 时域卷积: $\mathcal{F}\{f(t)*g(t)\}=F(\omega)G(\omega)$.
- 频域卷积: $\mathcal{F}\{f(t)g(t)\}=\frac{1}{2\pi}F(\omega)*G(\omega)$.

## 例题

**例 1**: 求 $f(t)=e^{-\beta t}u(t)$ ($\beta>0$) 的 Fourier 变换.

答:

$$F(\omega)=\int_0^\infty e^{-\beta t}e^{-i\omega t}\,dt=\frac{1}{\beta+i\omega}$$

其振幅频谱为 $|F(\omega)|=1/\sqrt{\beta^2+\omega^2}$, 相角频谱为 $-\arctan(\omega/\beta)$.

**例 2**: 已知 $\mathcal{F}\{f(t)\}=F(\omega)$, 求 $\mathcal{F}\{f(t-t_0)\}$.

答: 由时移性质, $\mathcal{F}\{f(t-t_0)\}=e^{-i\omega t_0}F(\omega)$.

**例 3**: 利用频域微分性质求 $\mathcal{F}\{t e^{-\beta t}u(t)\}$.

答: 由 $\mathcal{F}\{e^{-\beta t}u(t)\}=1/(\beta+i\omega)$, 得

$$\mathcal{F}\{t e^{-\beta t}u(t)\}=i\frac{d}{d\omega}\left(\frac{1}{\beta+i\omega}\right)=\frac{1}{(\beta+i\omega)^2}$$

## 常见考点

- Fourier 变换的定义, 存在条件和振幅频谱, 相角频谱.
- 常见函数的 Fourier 变换.
- 时移, 频移, 尺度, 微分, 积分和卷积性质及其简单计算.

## 相关笔记

- 数学基础: [傅里叶级数](./傅里叶级数.md)
- 相关: [狄拉克 δ 函数](./狄拉克δ函数.md), [卷积与卷积定理](./卷积与卷积定理.md)
