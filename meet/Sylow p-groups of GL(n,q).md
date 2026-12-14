---
tags:
  - algebra
  - sylow-theorems
---

___

> [!problem]
> Let $p$ be a prime, $n,r$ positive integers, and $q = p^r$. Find a Sylow $p$-subgroup of the finite group $G=\operatorname{GL}(n,q)$.

**Proof:**
Compute the order of the group:
$$
|G| = (q^n-1)(q^n-q)\cdots(q^n-q^{n-1})=q^{n(n-1)/2}\cdot(q^{n}-1)(q^{n-1}-1)\cdots(q-1).
$$
The $p$-part of the order is
$$
q^{n(n-1)/2} = p^{r n(n-1)/2},
$$

because $q^{n-i}-1$ is coprime to $p$ for $0\le i<n$.

Let $U$ be the set of upper unitriangular matrices (diagonal entries $1$, strictly upper triangular part arbitrary). $U$ is a subgroup, and $|U| = q^{n(n-1)/2}$. Hence $|U|$ equals the $p$-part of $|G|$, so $U$ is a Sylow $p$-subgroup of $G$.
___

> [!note] Remark
>To find the number $n_{p}$ of Sylow $p$-groups of $G$, we can compute the normalizer $N_{G}(U)$ of $U$. Then $n_{p}=\lvert G \rvert / \lvert N_{G}(U) \rvert$ due to the counting formula. 

**Claim:** $N_G(U) = B$, where $G = \operatorname{GL}(n,q)$ and $B$ is the Borel subgroup (invertible upper-triangular matrices).

**Proof:**
For $b \in B$, $u \in U$, the conjugate $b u b^{-1}$ remains upper triangular with diagonal 1. So $B \subseteq N_G(U)$.

Conversely, write $V_i=\langle e_1,\dots,e_i\rangle$, $V_0=0$. The common fixed space of $U$ on $V/V_i$ is $V_{i+1}/V_i$ for $0\le i<n$. Indeed, if $j>i+1$ and the $j$th coordinate is nonzero, $I+E_{i+1,j}$ moves the vector modulo $V_i$.

Any $g\in N_G(U)$ preserves $V_0$, hence successively each $V_{i+1}$ by the fixed space description. So $g$ is upper triangular.

Thus $N_G(U) = B$. Then $\lvert B \rvert=(q-1)^{n}\cdot q^{n(n-1)/2}$, and $|G| / |B|$ gives the number of Sylow $p$-groups of $G$.

> [!note] Remark
>For $q=p$, see [[Abstract algebra HW14]], Problem 1.
