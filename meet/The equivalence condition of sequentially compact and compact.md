---
tags:
  - topology
  - general-topology
  - compactness
---

>[!note] Theorem
>In a first-countable space, compactness implies sequential compactness. In a second-countable space the two are equivalent.

>[!note] Definition
>(1) **Compact**: Every open cover has a finite subcover.
>(2) **Sequentially compact**: Every sequence has a convergent subsequence.
>(3) **Countably compact**: Every countable open cover has a finite subcover.
>(4) **Lindelöf**: Every open cover has a countable (possibly finite) subcover.

Clearly $(1)\Leftrightarrow ((3)\land(4))$.
___
### (1) $\Rightarrow$ (3) $\Rightarrow$ (2) in a first-countable space
Only the second implication needs proof. For a sequence $\{x_n\}$, consider
$$F_m=\overline{\{x_n:n\ge m\}}.$$
These are decreasing nonempty closed sets. By (3) their intersection contains some $p$ (otherwise take complements).

Take a decreasing countable neighborhood basis $\{U_k\}$ at $p$. Since each $U_k$ meets every tail, choose $n_k>n_{k-1}$ with $x_{n_k}\in U_k$, starting with $n_0=0$. Then $x_{n_k}\to p$.

> [!note] Remark
>Using tails also handles constant sequences. No $T_1$ assumption is needed.
>
>Without first-countability, consider $[0,1]^{\mathcal P(\mathbb N)}$, compact by [[Proof of Tychonoff's Theorem using Nets|Tychonoff’s theorem]]. Put $x_n(A)=\mathbf 1_A(n)$. Given any subsequence, the coordinate $A=\{n_2,n_4,\dots\}$ alternates between $0$ and $1$, so the subsequence cannot converge.

___
### (2) $\Rightarrow$ (3) in any topological space
Suppose $\{U_n\}$ is an open cover without a finite subcover. Choose $x_n\notin U_1\cup\cdots\cup U_n$. If $x_{n_k}\to x$, some $U_m$ contains $x$, hence eventually $x_{n_k}$, a contradiction.
___
### Second-countable $\Rightarrow$ (4)
Let $\mathcal{B}=\{B_n\}_{n\in\mathbb{Z}^+}$ be a countable basis of $X$.
Let $\mathcal{U}=\{U_{\alpha}\}_{\alpha\in I}$ be an open cover of $X$.
For any $x\in X$, there exists a $U_{\alpha_x}\ni x$, and a basic open set $x\in B_{n_x}\subseteq U_{\alpha_x}$.  
Let $J=\{n_x:x\in X\}$, then $J$ is at most countable.
For all $k\in J$, choose an $x_k\in X$ with $n_{x_k}=k$.
Then $\mathcal{U'}=\{U_{\alpha_{x_k}}\}_{k\in J}$ is a countable (or finite) subcover of $\mathcal{U}$.
Therefore, $X$ is Lindelöf.
> [!note] Remark
>With first-countability alone, (2) $\nRightarrow$ (1). According to the proof, we need to add Lindelöf, and second-countable is not necessary. In fact, first-countable Lindelöf space is not necessarily second-countable (see [Lower limit topology - Wikipedia](https://en.wikipedia.org/wiki/Lower_limit_topology)).
>
>The space $[0,\omega_1)$ (the set of countable ordinals with the order topology) is:
>**First-countable**: At $0$ use $\{0\}$. At each $\alpha>0$, a local basis is $\{(\beta,\alpha+1):\beta<\alpha\}$, which is countable.
>**Sequentially compact**: Any sequence in $[0,\omega_1)$ is contained in some compact segment $[0,\gamma]$ with $\gamma<ω_1$, hence has a convergent subsequence.
>**Non-compact and non-Lindelöf**: The open cover $\{[0,\alpha):\alpha<\omega_1\}$ has no countable or finite subcover.
