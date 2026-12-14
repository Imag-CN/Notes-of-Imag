---
tags:
  - analysis
  - measure-theory
  - vitali-sets
---

___

>[!question] The outer measure of a Vitali Set
>What values can the outer measure of a Vitali set take?

A Vitali set is non-measurable, and hence its outer measure is nonzero. Since, for any $a>0$, a Vitali set can be constructed within the interval $[0,a]$, its outer measure must depend on the choice of representatives. In particular, one can construct a Vitali set contained in $[0,1]$ whose outer measure is exactly $1$.
___

>[!problem] A special case
>There exists a Vitali set on $[0,1]$ with outer measure $1$.

Let $\mathfrak{c}$ denote the cardinal of the continuum and well-order the Borel subsets of $[0, 1]$ as $(B_\alpha)_{\alpha < \mathfrak{c}}$. We build by transfinite recursion a sequence $(x_\alpha)_{\alpha < \mathfrak{c}}$ of elements of $[0, 1]$ such that:

(a) $x_\alpha$ is Vitali inequivalent to $x_\beta$ for all $\beta < \alpha$, and

(b) $x_\alpha \in [0, 1] \setminus B_\alpha$ if $[0, 1] \setminus B_\alpha$ is uncountable.

Note that this process can't get stuck, since if the complement of $B_\alpha$ is uncountable then it has cardinality $\mathfrak{c}$, and thus it meets an unused Vitali equivalence class (since at most $|\alpha| < \mathfrak{c}$ have been used so far). Then by setting $X = \{x_\alpha : \alpha < \mathfrak{c}\}$ we obtain a set such that whenever $B$ is a Borel set with $X \subseteq B$, then $B$ has countable complement (and in particular has measure $1$). So $X$ has outer measure $1$ as desired.
___

So far $X$ meets each class at most once. Choose one point in $[0,1]$ from every remaining class (each class is dense). The resulting Vitali set contains $X$, hence still has outer measure $1$.

The same construction on $[0,a]$ gives outer measure $a$ for any $a>0$. If the representatives must lie in $[0,1]$, the possible values are exactly $(0,1]$.

> [!note] Remark
>A similar choice of representatives gives a nonmeasurable subset of a positive-measure Cantor image. See [[A Continuous but Non-Lebesgue-Lebesgue Function|the inverse Cantor map example]].
