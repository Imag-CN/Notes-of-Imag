---
tags:
  - 豪斯多夫
  - 分离公理
  - 度量
  - 第二可数
  - 拓扑
  - topology/general-topology/first-countability
  - topology/general-topology/product-spaces
---

>[!example] Hausdorff space with no metric
>
>$\mathbb{R}^{\mathbb{R}}$ with the product topology is Hausdorff but not metrizable.
>Basic open sets have the form
>$$\prod_{x\in \mathbb{R}}U_x$$
>where $U_x$ is an open set in $\mathbb{R}$ and all but finitely many $U_x=\mathbb{R}$.

---
### 0. First-countability
A topological space $(X, \tau)$ is called **first-countable** if every point $p \in X$ has a **countable neighborhood basis**.

A **neighborhood basis** $\mathcal{B}_p$ at a point $p$ is a collection of neighborhoods of $p$ such that for every neighborhood $U$ of $p$, there exists some $B \in \mathcal{B}_p$ satisfying $B \subseteq U$.

We may take each $B_n$ to be a basic open neighborhood of $p$ by choosing one inside it. If needed, replacing $B_n$ by $\bigcap_{j=1}^n B_j$ gives a decreasing basis (not necessarily strictly decreasing).

A metric space $(X,\tau_d)$ is first-countable since $\{B(p,1/n):n\in\mathbb Z^+\}$ is a countable neighborhood basis at $p$.

---
### 1. Hausdorff
For any two distinct real functions $f \ne g$, $\exists x_0 \in \mathbb{R}$ such that $f(x_0) \ne g(x_0)$.
Take disjoint open intervals:
  $$U = (f(x_0)-\epsilon, f(x_0)+\epsilon)$$
  $$V = (g(x_0)-\epsilon, g(x_0)+\epsilon)$$
  where $\epsilon = \frac{|f(x_0)-g(x_0)|}{2}$.
Their preimages:
$$\pi_{x_0}^{-1}(U) = \{ h \in \mathbb{R}^{\mathbb{R}} : h(x_0) \in U \}$$
$$\pi_{x_0}^{-1}(V) = \{ h \in \mathbb{R}^{\mathbb{R}} : h(x_0) \in V \}$$
  are disjoint open neighborhoods of $f$ and $g$.

---
### 2. Failure of first-countability
Consider the zero function $f(x)=0$.
Suppose $\{B_n\}_{n\geq 1}$ is a countable neighborhood basis at $f$ consisting of basic open sets. Write
$$B_n=\prod_{x\in\mathbb R}U_{n,x},\qquad F_n=\{x:U_{n,x}\ne\mathbb R\}.$$
Each $F_n$ is finite, so we can pick $x_0\notin\bigcup_n F_n$.

Now $V=\pi_{x_0}^{-1}(]-1,1[)$ is a neighborhood of $f$, but no $B_n$ is contained in $V$. Indeed, the function which is $2$ at $x_0$ and $0$ elsewhere belongs to every $B_n$ and misses $V$.

Thus the space is not first-countable, hence not metrizable.

The same argument works for $[0,1]^{\mathbb R}$ (use $1$ instead of $2$), which is even compact by [[Proof of Tychonoff's Theorem using Nets|Tychonoff’s theorem]].
