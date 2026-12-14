---
tags:
  - geometry
  - convex-geometry
---
___

>[!theorem] Helly 定理 - 有限族
>设 $\mathcal{F}$ 是 $\mathbb{R}^d$ 中的有限非空凸集族, 且 $\mathcal{F}$ 的任意至多 $d+1$ 个成员的交集都非空, 则 $\bigcap_{F \in \mathcal{F}} F \neq \varnothing$.

**证明**:
假设不然, 取一个成员数最少的交为空的子族 $F_1,\dots,F_m$, 则 $m\geq d+2$. 去掉任意一个就有公共点, 取
$$x_i\in\bigcap_{j\neq i}F_j.$$

现在只需找一个点, 去掉任意一个 $x_i$ 后它还在剩下的点的凸包里.

由于 $(x_i,1)\in\mathbb R^{d+1}$ 线性相关, 存在不全为 $0$ 的 $\lambda_i$ 使得
$$\sum_i\lambda_i x_i=0,\qquad \sum_i\lambda_i=0.$$
将负项移到右边, 再同除以正系数之和 $s$, 即得
$$x=\sum_{\lambda_i>0}\frac{\lambda_i}{s}x_i
=\sum_{\lambda_i<0}\frac{-\lambda_i}{s}x_i.$$
对每个 $j$, 两个凸组合中至少有一个没用到 $x_j$, 故 $x\in F_j$, 矛盾.

> [!note] Remark · 无限族
>即使在 $\mathbb R$ 中, 取 $F_n=(0,1/n)$, 任意有限交都非空, 闭包的交也有 $0$, 但全体的交为空.

若各 $F$ 都闭且其中有一个紧集 $K$, 则有限交性质就够了. 考虑 $K$ 中的闭集族 $\{K\cap F:F\in\mathcal F\}$ 即可. 参见[[度量与全序的相似, 不同与统一|紧性]].
