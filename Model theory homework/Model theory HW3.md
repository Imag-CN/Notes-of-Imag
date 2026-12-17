---
tags:
  - logic
  - model-theory
---

___

> [!problem] [MAR] 3.4.1
> Let $\mathcal{L}=\{E\}$ where $E$ is a binary relation symbol. For each of the following theories either prove that they have quantifier elimination or give an example showing that they do not have quantifier elimination and a natural $\mathcal{L}'\supset\mathcal{L}$ in which they do have quantifier elimination.
>
> a) $E$ has infinitely many classes all of size $2$.
>
> b) $E$ has infinitely many classes all of which are infinite.
>
> c) $E$ has infinitely many classes of size $2$, infinitely many classes of size $3$, and every class has size $2$ or $3$.
>
> d) $E$ has one class of size $n$ for each $n<\omega$.

**Proof:**
By writing quantifier-free formulas in disjunctive normal form, it suffices to eliminate $\exists x$ from a conjunction of atomic and negated atomic formulas. By further splitting into cases, we may assume that the equalities and $E$-relations among the parameters are completely specified.

If $x=y_i$ for some parameter $y_i$, simply substitute $y_i$ for $x$. Otherwise, assume $x\neq y_i$ for every $i$.

**(a)** If $E(x,y_i)$ is required for some $i$, such an $x$ exists iff the class of $y_i$ contains only one distinct parameter and all the required $E$-relations are consistent. Otherwise, we can choose $x$ from a new class. These conditions are quantifier-free.

**(b)** The same argument applies, except that there is always an unused element in an existing class since every class is infinite.

**(c)** QE fails since elements in classes of sizes $2$ and $3$ have the same quantifier-free type but different types.

Let $\mathcal{L}'=\mathcal{L}\cup\{P_2\}$, where $P_2(x)$ means that the class of $x$ has size $2$.

If $x$ belongs to an existing class, its size is determined by $P_2(y_i)$, and the existence of an unused element is a quantifier-free condition. Otherwise, we can choose a new class of either size. Hence the expanded theory has QE.

**(d)** QE fails for the same reason as in (c).

Let $\mathcal{L}'=\mathcal{L}\cup\{P_n:n\geq 1\}$, where $P_n(x)$ means that the class of $x$ has size $n$.

If $x$ belongs to the class of $y_i$, which already contains $k$ distinct parameters, an unused element exists iff

$$
\bigwedge_{n=1}^{k}\neg P_n(y_i).
$$

Moreover, every condition $P_n(x)$ or $\neg P_n(x)$ can be replaced by the corresponding condition on $y_i$.

If $x$ belongs to a new class and $P_n(x)$ is required, such a class exists iff $\bigwedge_i\neg P_n(y_i)$, provided the size requirements are consistent. If only finitely many class sizes are forbidden, we can always choose a sufficiently large new class.

Thus all the existence conditions are quantifier-free, and the expanded theory has QE.
___

> [!problem] [MAR] 3.4.2
> Show that $\operatorname{DAG}_{\forall}$ is the theory of torsion-free Abelian groups.

**Proof:**
Let $T$ be the theory of torsion-free Abelian groups.

Since every divisible Abelian group considered in $\operatorname{DAG}$ is torsion-free and $T$ is universally axiomatizable (the torsion-free axioms are $\forall x(nx=0\rightarrow x=0)$ for $n\geq 1$), we have $\operatorname{DAG}_{\forall}\models T$.

Conversely, for any $G\models T$, the natural homomorphism

$$
G\longrightarrow G\otimes_{\mathbb{Z}}\mathbb{Q},\quad g\mapsto g\otimes 1
$$

is injective since $G$ is torsion-free. Moreover, $G\otimes_{\mathbb{Z}}\mathbb{Q}$ is a $\mathbb{Q}$-vector space, hence a divisible torsion-free Abelian group.

Thus every model of $T$ embeds into a model of $\operatorname{DAG}$. Since universal sentences are preserved under substructures, $T\models\operatorname{DAG}_{\forall}$.

Therefore $\operatorname{DAG}_{\forall}=T$.
___

