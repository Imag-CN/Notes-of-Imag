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

> [!problem] [MAR] 3.4.3
> a) Show that the theory of $(\mathbb{Z},s)$ has quantifier elimination where $s(x)=x+1$. Show that this theory is strongly minimal and that $\operatorname{acl}(A)$ is the set of elements “reachable” from $A$.
>
> b) Show that the theory of $(\mathbb{N},s)$ does not have quantifier elimination.

**Proof:**
**(a)** By disjunctive normal form, it suffices to eliminate $\exists x$ from a conjunction of atomic and negated atomic formulas.

Since $s$ is a bijection without finite cycles, every formula involving $x$ of the form $s^m(x)=s^n(x)$ is equivalent to either $\top$ or $\bot$. Thus it suffices to consider

$$
\exists x\left(\bigwedge_i s^{m_i}(x)=t_i(\bar y)\land
\bigwedge_j s^{n_j}(x)\neq u_j(\bar y)\right).
$$

If there is an equality, say $s^m(x)=t(\bar y)$, then $x$ is uniquely determined. Each remaining equality or inequality can be rewritten by applying suitable powers of $s$. For example,

$$
s^n(x)=u(\bar y)\iff s^n(t(\bar y))=s^m(u(\bar y)).
$$

If there is no equality, only finitely many elements are excluded, so such an $x$ always exists. Hence the theory has quantifier elimination.

By QE, every definable subset in one variable is a Boolean combination of singletons, hence finite or cofinite. Therefore the theory is strongly minimal.

Moreover, each $s^n(a)$ for $a\in A$ and $n\in\mathbb Z$ is definable over $A$. Conversely, by QE, every finite $A$-definable set consists of such elements. Thus

$$
\operatorname{acl}(A)=\operatorname{dcl}(A)
=\{s^n(a):a\in A,\ n\in\mathbb Z\}.
$$

**(b)** All elements of $\mathbb N$ have the same quantifier-free $1$-type, since $s^m(x)=s^n(x)$ holds iff $m=n$. However, the least element is distinguished by the formula $\neg\exists y(s(y)=x)$. Therefore the theory does not have quantifier elimination.
___

> [!problem] [MAR] 3.4.4
> Show that the theory of $(\mathbb{N},<)$ admits quantifier elimination in the language where we add a function symbol $s$ for the function $s(x)=x+1$ and a constant symbol for $0$. Show that every definable $X\subseteq\mathbb{N}$ is either finite or cofinite but that $(\mathbb{N},<)$ is not strongly minimal.

**Proof:**
By disjunctive normal form and trichotomy, it suffices to eliminate $\exists x$ from a conjunction of equalities and strict inequalities.

Every comparison between $s^m(x)$ and $s^n(x)$ is equivalent to $\top$ or $\bot$. Let $k$ be the largest exponent of $s$ occurring on $x$. By applying suitable powers of $s$ to both sides of each comparison and setting $z=s^k(x)$, we reduce the formula to

$$
\exists z\left(z\geq s^k(0)\land\bigwedge_i z=t_i\land\bigwedge_j z>u_j\land\bigwedge_l z<v_l\right),
$$

where $t_i,u_j,v_l$ are terms not involving $z$.

If an equality occurs, simply substitute $t_i$ for $z$. Otherwise, the least possible value of $z$ satisfying all lower bounds is

$$
\max\{s^k(0),s(u_1),\ldots,s(u_m)\}.
$$

Thus such a $z$ exists iff every term in this set is less than every $v_l$, which is a quantifier-free condition. Hence the theory has quantifier elimination.

By QE, every definable subset of $\mathbb{N}$ is a Boolean combination of singletons and intervals, and is therefore finite or cofinite.

However, by compactness, there exists an elementary extension $M$ of $\mathbb{N}$ containing an element $c$ such that $c>s^n(0)$ for every $n\in\mathbb{N}$. The definable set $X=\{x\in M:x<c\}$ is infinite, and its complement is also infinite since it contains $s^n(c)$ for every $n\in\mathbb{N}$.

Therefore $(\mathbb{N},<)$ is not strongly minimal.
___

> [!problem] [MAR] 3.4.5
> Show that in models of $\operatorname{DAG}$, algebraic closure and definable closure agree and $\operatorname{acl}(A)$ is the $\mathbb{Q}$-vector space span of $A$.

**Proof:**
Let $M\models\operatorname{DAG}$ and $A\subseteq M$.

Every element $b\in\operatorname{span}_{\mathbb{Q}}(A)$ can be written as $b=\sum_{i=1}^k q_i a_i$, where $q_i\in\mathbb{Q}$ and $a_i\in A$. Clearing denominators, $b$ is the unique solution to an equation

$$
nx=\sum_{i=1}^k m_i a_i,
$$

where $n\in\mathbb{Z}_{>0}$ and $m_i\in\mathbb{Z}$. Thus $b\in\operatorname{dcl}(A)$.

Conversely, by quantifier elimination, every $A$-definable subset of $M$ is a Boolean combination of solution sets of such linear equations. Each nontrivial equation defines a singleton contained in $\operatorname{span}_{\mathbb{Q}}(A)$. Hence every finite $A$-definable set is contained in $\operatorname{span}_{\mathbb{Q}}(A)$, so $\operatorname{acl}(A)\subseteq\operatorname{span}_{\mathbb{Q}}(A)$.

Therefore,

$$
\operatorname{span}_{\mathbb{Q}}(A)=\operatorname{dcl}(A)=\operatorname{acl}(A).
$$
___

> [!problem] [MAR] 3.4.15
> Let $\mathcal{M}$ be an $\mathcal{L}$-structure. We say that a definable $X\subseteq M^n$ is *strongly minimal* if $X$ is defined by an $\mathcal{L}_M$-formula $\phi(\bar v)$ and for any $\mathcal{M}\prec\mathcal{N}$, if $X^{\mathcal{M}}$ is the subset of $N^n$ defined by $\phi(\bar v)$, then every definable subset of $X^{\mathcal{N}}$ is finite or cofinite.
>
> Suppose that $X\subset M^n$ is strongly minimal. Let $\operatorname{acl}^X(A)=X\cap\operatorname{acl}(A)$ for $A\subset M$.
>
> a) Show that, if $x\in\operatorname{acl}^X(A\cup\{b\})$ and $x\notin\operatorname{acl}^X(A)$, then $b\in\operatorname{acl}^X(A\cup\{a\})$. (This is called the *exchange principle*.)
>
> b) We say that $A\subseteq X$ is *independent* if $a\notin\operatorname{acl}^X(A\setminus\{a\})$ for all $a\in X$. Show that for any $A\subseteq X$, there is an independent $B\subseteq A$ such that $A=\operatorname{acl}^X(B)$. We call $B$ a *basis* for $X$.
>
> c) Suppose that $B_0$ and $B_1$ are bases for $A$. Show that $|B_0|=|B_1|$.

**Proof:**
Let $C$ contain the parameters defining $X$, and write $\operatorname{cl}(A)=X\cap\operatorname{acl}(A\cup C)$.

**(a)** Since $x\in\operatorname{cl}(A\cup\{b\})$, there is an $A\cup C$-definable relation $R(u,v)\subseteq X^2$ such that $R(x,b)$ and $|\{u:R(u,v)\}|\leq k$ for every $v\in X$, for some $k<\omega$.

Suppose $b\notin\operatorname{cl}(A\cup\{x\})$. By strong minimality, $\{v:R(x,v)\}$ is cofinite in $X$.

By compactness and strong minimality, the finite fibers $\{v:R(u,v)\}$ have a uniform finite bound. Hence the set

$$
D=\{u\in X:\{v:R(u,v)\}\text{ is cofinite in }X\}
$$

is $A\cup C$-definable. Moreover, $|D|\leq k$, since otherwise the intersection of $k+1$ cofinite fibers would contain an element $v$, contradicting the bound on $|\{u:R(u,v)\}|$.

Thus $x\in D$ implies $x\in\operatorname{cl}(A)$, a contradiction. Therefore $b\in\operatorname{cl}(A\cup\{x\})$.

**(b)** By finite character of algebraic closure and Zorn's lemma, there is a maximal independent subset $B\subseteq A$.

Suppose $a\in A\setminus\operatorname{cl}(B)$. Then $B\cup\{a\}$ is independent: otherwise, for some $b\in B$,

$$
b\in\operatorname{cl}((B\setminus\{b\})\cup\{a\}).
$$

By independence of $B$ and the exchange principle, $a\in\operatorname{cl}(B)$, a contradiction.

By maximality, $A\subseteq\operatorname{cl}(B)$. Hence $\operatorname{cl}(A)=\operatorname{cl}(B)$.

**(c)** First, by repeated application of the exchange principle, if $F$ is finite and $I\subseteq\operatorname{cl}(F)$ is independent, then $|I|\leq|F|$: we can successively replace elements of $F$ by elements of $I$ while preserving the closure.

If $B_1$ is finite, this immediately gives $|B_0|\leq|B_1|$.

If $B_1$ is infinite, by finite character,

$$
B_0=\bigcup_{\substack{F\subseteq B_1\\F\text{ finite}}}(B_0\cap\operatorname{cl}(F)).
$$

Each $B_0\cap\operatorname{cl}(F)$ has at most $|F|$ elements by the finite case. Since $B_1$ has $|B_1|$ finite subsets, we obtain $|B_0|\leq|B_1|$.

By symmetry, $|B_1|\leq|B_0|$, and therefore $|B_0|=|B_1|$.