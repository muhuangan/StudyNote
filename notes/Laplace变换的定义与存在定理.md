---
created_at: "2026-12-27"
updated_at: "2026-12-27"
tags:
    - 数理基础
    - 积分变换
archived: false
---

[积分变换](./积分变换.md) / 3. Laplace 变换 / 3.1 Laplace 变换的定义与存在定理

# Laplace 变换的定义与存在定理

## Laplace 变换的定义

对定义在 $t\ge 0$ 上的函数 $f(t)$, 其 Laplace 变换定义为:

$$F(s)=\mathcal{L}\{f(t)\}=\int_{0}^{\infty} f(t)e^{-st}\,dt$$

其中 $s=\sigma+i\omega$ 为复参数. $F(s)$ 称为象函数, $f(t)$ 称为象原函数.

Laplace 逆变换为:

$$f(t)=\mathcal{L}^{-1}\{F(s)\}=\frac{1}{2\pi i}\int_{\beta-i\infty}^{\beta+i\infty}F(s)e^{st}\,ds$$

其中 $\beta$ 位于 $F(s)$ 的收敛域内.

## 收敛域与存在定理

Laplace 变换存在定理: 若 $f(t)$ 在 $t\ge 0$ 的任意有限区间上分段连续, 且存在常数 $M>0$, $c\ge 0$ 使

$$|f(t)|\le Me^{ct}, \qquad t\ge 0$$

则 $F(s)$ 在 $\operatorname{Re}s>c$ 时存在且解析, 该区域称为收敛域 (ROC).

- 典型情况: $\operatorname{Re}s > c$; 不同函数的 ROC 不同.
- 两个 Laplace 变换相加时, 收敛域一般取二者收敛域的交集; 若发生零极点相消, 收敛域可能扩大.
- 与 Fourier 变换相比, 因子 $e^{-\sigma t}$ 提供了更强的衰减, 因此指数增长信号 $e^{\alpha t}u(t)$ 在 $\operatorname{Re}s>\alpha$ 时仍可变换; Fourier 变换要求绝对可积, 条件更强.
- 常用函数 $u(t)$, $\cos kt$, $t^m$ ($m\ge0$), $e^{at}$ 等均满足 Laplace 存在条件.

## 常见变换表

| $f(t)$          | $F(s)$               | 收敛域                                  |
| --------------- | -------------------- | --------------------------------------- |
| $u(t)$          | $\frac{1}{s}$        | $\operatorname{Re}s>0$                  |
| $e^{at}u(t)$    | $\frac{1}{s-a}$      | $\operatorname{Re}s>\operatorname{Re}a$ |
| $t^n u(t)$      | $\frac{n!}{s^{n+1}}$ | $\operatorname{Re}s>0$                  |
| $\sin kt\,u(t)$ | $\frac{k}{s^2+k^2}$  | $\operatorname{Re}s>0$                  |
| $\cos kt\,u(t)$ | $\frac{s}{s^2+k^2}$  | $\operatorname{Re}s>0$                  |
| $\delta(t)$     | $1$                  | 全平面                                  |
| $\delta(t-t_0)$ | $e^{-st_0}$          | 全平面                                  |

表中 $\delta$ 函数两行按广义函数意义理解, 其中 $\delta(t-t_0)$ 需 $t_0\ge0$.

## 例题

**例 1**: 求 $f(t)=e^{at}u(t)$ 的 Laplace 变换及其收敛域.

答:

$$F(s)=\int_0^{\infty} e^{at}e^{-st}\,dt=\int_0^{\infty}e^{-(s-a)t}\,dt=\frac{1}{s-a}$$

要求 $\operatorname{Re}(s-a)>0$, 即 $\operatorname{Re}s>\operatorname{Re}a$.

**例 2**: 求 $f(t)=u(t)$ 的 Laplace 变换.

答: $F(s)=\int_0^\infty e^{-st}dt=1/s$, $\operatorname{Re}s>0$.

## 常见考点

- Laplace 变换定义, 逆变换形式和收敛域.
- 存在定理的指数增长条件.
- 常见函数的 Laplace 变换表.

## 相关笔记

- 相关: [Laplace 变换的性质与应用](./Laplace变换的性质与应用.md)
- 数学工具: [复变函数](./复变函数.md)
