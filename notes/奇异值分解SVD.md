---
created_at: "2026-12-27"
updated_at: "2026-12-27"
tags:
    - 数理基础
    - 矩阵理论
archived: false
---

[矩阵理论](./矩阵理论.md) / 4. 矩阵分解 / 4.3 奇异值分解 SVD

# 奇异值分解 SVD

## 定义

对任意实矩阵 $A \in \mathbb{R}^{m \times n}$, 存在正交矩阵 $U \in \mathbb{R}^{m \times m}$, $V \in \mathbb{R}^{n \times n}$ 和对角矩阵 $\Sigma \in \mathbb{R}^{m \times n}$, 使得

$$A = U \Sigma V^T$$

其中 $\Sigma$ 的对角线元素 $\sigma_1 \ge \sigma_2 \ge \dots \ge \sigma_r > 0$, 其余为 0; $r = \operatorname{rank}(A)$. 复数情形为 $A = U \Sigma V^H$, $U,V$ 为酉矩阵.

- $\sigma_i$ 称为奇异值, 等于 $A^T A$ (或 $A A^T$) 的非零特征值 (均为非负实数) 的算术平方根.
- $U$ 的列称为左奇异向量 (对应 $AA^T$ 的特征向量), $V$ 的列称为右奇异向量 (对应 $A^T A$ 的特征向量).
- 薄 SVD 保留 $p=\min(m,n)$ 对奇异向量 (包含零奇异值对应的部分); 截断 SVD (truncated SVD) 只保留前 $r$ 个非零奇异值: $A = U_r \Sigma_r V_r^T$.

## 几何解释

$A$ 对任意向量 $x$ 的作用可分解为:

1. 用 $V^T$ 旋转/反射坐标;
2. 用 $\Sigma$ 沿坐标轴分别拉伸 $\sigma_1, \sigma_2, \dots$;
3. 用 $U$ 再旋转/反射到输出空间.

因此单位球在 $A$ 的映射下变为半轴长度为 $\sigma_i$ 的椭球 (不满秩时会退化到低维子空间). 最大奇异值 $\sigma_1$ 是 $A$ 在所有单位方向上的最大放大倍数; 当 $A$ 列满秩时, 最小奇异值衡量最弱放大方向, 不满秩时则存在非零方向被映为零.

## 基本性质

- $\|A\|_2 = \sigma_1$; $\|A\|_F^2 = \sum_i \sigma_i^2$; $\|A\|_* = \sum_i \sigma_i$ (核范数).
- $\operatorname{rank}(A) = \#\{i: \sigma_i > 0\}$.
- 列满秩时 $\kappa_2(A) = \sigma_1 / \sigma_n$; 方阵可逆时即通常意义下的条件数.
- 若 $A$ 可逆, $A^{-1} = V \Sigma^{-1} U^T$; 对不可逆或非方阵, 伪逆 $A^+ = V \Sigma^+ U^T$.
- $A A^T = U \Sigma \Sigma^T U^T$, $A^T A = V \Sigma^T \Sigma V^T$.
- Eckart-Young 定理: 保留前 $k$ 个最大奇异值得到的 $A_k = \sum_{i=1}^k \sigma_i u_i v_i^T$ 是 $A$ 的最佳秩 $k$ 逼近, 在谱范数和 Frobenius 范数下误差分别为 $\sigma_{k+1}$ 和 $\sqrt{\sum_{i>k} \sigma_i^2}$.

## 应用

- 图像压缩与低秩近似: 把图像矩阵做 SVD, 只保留前 $k$ 个奇异值及其左右奇异向量, 用 $A_k = U_k \Sigma_k V_k^T$ 重构; 存储量约为 $(m+n)k$ 个数.
- 数据降维与特征提取 (如 PCA): 主方向对应最大奇异值方向.
- 最小二乘与病态问题: 用截断 SVD (truncated SVD) 丢弃过小的奇异值, 抑制噪声放大; 用伪逆给出最小范数最小二乘解.
- 常见练习: 根据给定矩阵求奇异值和 SVD, 并比较截尾 SVD 重构误差.

## 例题

**例**: 设 $A = \operatorname{diag}(5, 3, 1)$, 用截尾 SVD 保留前 2 个奇异值, 求近似矩阵及误差.

解: 保留 $5, 3$, 得 $A_2 = \operatorname{diag}(5,3,0)$. 误差矩阵为 $\operatorname{diag}(0,0,1)$; 谱范数误差为 $\sigma_3 = 1$, Frobenius 范数误差为 $\sqrt{1} = 1$.

## 易错点

- 求奇异值时漏掉零奇异值; 零奇异值虽然不改变 $\|A\|_2$, 但会影响秩和奇异矩阵条件数的判断.
- 把 $SVD$ 与特征分解混同: 一般非方阵或非对称矩阵不能直接特征分解, 但总有 SVD.
- 截尾 SVD 选择 $k$ 过小会导致偏差增大, 过大则不能有效压缩; 需在重构误差与存储量间权衡.

## 相关笔记

- 上一篇: [QR 分解与 Gram-Schmidt](./QR分解与Gram-Schmidt.md)
- 下一篇: [Jacobian 矩阵与矩阵梯度](./Jacobian矩阵与矩阵梯度.md)
- 返回索引: [矩阵理论](./矩阵理论.md)
