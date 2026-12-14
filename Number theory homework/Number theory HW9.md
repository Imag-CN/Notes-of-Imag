---
tags:
  - number-theory
  - algebraic-number-theory
---

___
*Using Chatgpt to help write markdown problem statements and enhance writing conventions.*
___

> [!problem] Problem 1 ([Neu] I.4.3)
> Let
> 
> $$
> L_i(x_1,\ldots,x_n)=\sum_{j=1}^n a_{ij}x_j,\quad i=1,\ldots,n,
> $$
> 
> be real linear forms such that $\det(a_{ij})\neq 0$, and let $c_1,\ldots,c_n$ be positive real numbers such that $c_1\cdots c_n>|\det(a_{ij})|$. Show that there exist integers $m_1,\ldots,m_n\in\mathbb{Z}$ such that
> 
> $$
> |L_i(m_1,\ldots,m_n)|<c_i,\quad i=1,\ldots,n.
> $$

**Proof:**
Consider the convex centrally symmetric body
$$
D=\{x\in\mathbb R^n:|L_i(x)|<c_i,\ i=1,\ldots,n\}.
$$

Since the matrix $A=(a_{ij})$ is invertible, by the change of variables formula,
$$
\operatorname{vol}(D)
=\frac{2^n c_1\cdots c_n}{|\det A|}
>2^n.
$$

By Minkowski's convex body theorem, since $\mathbb Z^n$ has covolume $1$, there exists a nonzero point
$$
(m_1,\ldots,m_n)\in D\cap\mathbb Z^n.
$$

By the definition of $D$, we obtain
$$
|L_i(m_1,\ldots,m_n)|<c_i,
\quad i=1,\ldots,n.
$$

This completes the proof.
___

> [!problem] Problem 2
> Let $\alpha\in\mathbb{R}$ be a positive irrational number. Then there are infinitely many pairs of relatively prime positive integers $m,n$ such that
> 
> $$
> \left|\frac{n}{m}-\alpha\right|<\frac{1}{m^2}.
> $$

**Proof:**
Let $\epsilon>0$ and choose $M=1/\epsilon$. Consider
$$
D=\{(x,y)\in\mathbb R^2:|x|<M,\ |y-\alpha x|<\epsilon\}.
$$
Its area is $4M\epsilon=4$. By Minkowski's theorem, there exists a nonzero $(m,n)\in D\cap\mathbb Z^2$. Hence
$$
|m|<M,\qquad |n-\alpha m|<\epsilon.
$$
Taking $M=1/\epsilon$ gives
$$
|m(n-\alpha m)|<1,
$$
and therefore
$$
\left|\frac nm-\alpha\right|<\frac1{m^2}.
$$
After changing signs and dividing by $\gcd(m,n)$, we may assume $m,n$ are relatively prime positive integers.

Finally, taking $\epsilon\to0^+$ gives infinitely many such pairs, since otherwise finitely many rational numbers would approximate the irrational number $\alpha$ arbitrarily closely.
___

> [!problem] Problem 3
> The following subproblems are designed to let you apply Minkowski's theorem to prove Lagrange's four-square theorem.
>
> [Theorem] For every $n\in\mathbb{Z}_{\geq 0}$, there exist $w,x,y,z\in\mathbb{Z}$ such that
> 
> $$
> n=w^2+x^2+y^2+z^2.
> $$
>
> (1) Reduce to the case where $n$ is square-free and, say, $n\geq 3$.
>
> If you like, you can further reduce to the case where $n$ is prime: if two numbers are sums of four squares, so is their product. This can be shown, for example, by considering quaternionic norms of $w+xi+yj+zk$.
>
> (2) Show that there exist $a,b\in\mathbb{Z}$ such that
>
> $$
> a^2+b^2\equiv -1\pmod n.
> $$
>
> By the Chinese remainder theorem, it suffices to do this when $n$ is prime. You can then prove it by elementary number theory.
>
> (3) Complete the proof by applying Minkowski's theorem to suitably chosen $\Gamma,D\subseteq\mathbb{R}^4$.

**Proof:**
**(1)** If $n=d^2r$, where $r$ is square-free, a representation
$$
r=w^2+x^2+y^2+z^2
$$
immediately gives one for $n$ by multiplying each variable by $d$. The cases $n=0,1,2$ are trivial. Thus we may assume $n$ is square-free and $n\geq 3$.

**(2)** By the Chinese remainder theorem, it suffices to consider a prime $p$.

Consider the two sets of quadratic residues
$$
A=\{x^2:x\in\mathbb F_p\},
\qquad
B=\{-1-y^2:y\in\mathbb F_p\}.
$$
Both have cardinality $(p+1)/2$, so $|A|+|B|=p+1>p$. Hence $A\cap B\neq\varnothing$, giving
$$
a^2+b^2\equiv-1\pmod p.
$$

**(3)** Let
$$
\Gamma=\{(w,x,y,z)\in\mathbb Z^4:
w\equiv ax+by,\quad z\equiv bx-ay\pmod n\}.
$$
Since the two congruence conditions are independent, $\Gamma$ is a sublattice of $\mathbb Z^4$. Since $\mathbb{Z}^{4}/\Gamma \cong (\mathbb{Z}/n\mathbb{Z})^{2}$, we have
$$
\operatorname{covol}(\Gamma)=n^2.
$$
Take
$$
D=\{(w,x,y,z)\in\mathbb R^4:
w^2+x^2+y^2+z^2<2n\}.
$$
Its volume is
$$
\operatorname{vol}(D)
=\frac{\pi^2}{2}(\sqrt{2n})^4
=2\pi^2n^2>16n^2.
$$
By Minkowski's theorem, there exists a nonzero
$(w,x,y,z)\in\Gamma\cap D$.

Now, by the definition of $\Gamma$,
$$
\begin{aligned}
w^2+z^2
&\equiv (ax+by)^2+(bx-ay)^2\\
&=(a^2+b^2)(x^2+y^2)\\
&\equiv -(x^2+y^2)\pmod n.
\end{aligned}
$$
Consequently,
$$
w^2+x^2+y^2+z^2\equiv0\pmod n.
$$
But this is a positive integer strictly smaller than $2n$. Therefore
$$
n=w^2+x^2+y^2+z^2.
$$
___

> [!problem] Problem 4 ([Neu] I.5.3)
> Show that in every ideal $\mathfrak a\neq 0$ of $\mathcal O_K$ there exists an $\alpha\neq 0$ such that
>
> $$
> |N_{K/\mathbb Q}(\alpha)|\leq M(\mathcal O_K:\mathfrak a),
> $$
>
> where
>
> $$
> M=\frac{n!}{n^n}\left(\frac{4}{\pi}\right)^s\sqrt{|d_K|}
> $$
>
> (the so-called Minkowski bound).

**Proof:**
Let $r$ and $s$ be the numbers of real embeddings and pairs of complex embeddings of $K$, respectively, so that $n=r+2s$.

Consider the Minkowski embedding
$$
\sigma:K\longrightarrow\mathbb R^r\times\mathbb C^s.
$$
The lattice $\sigma(\mathfrak a)$ has covolume
$$
\operatorname{covol}(\sigma(\mathfrak a))
=2^{-s}\sqrt{|d_K|}N(\mathfrak a).
$$

By [Neu] I.5.2, the convex centrally symmetric body
$$
X_t=\left\{(z_\tau):\sum_\tau |z_\tau|<t\right\}
$$
has volume
$$
\operatorname{vol}(X_t)
=2^{r-s}\pi^s\frac{t^n}{n!},
$$
where the sum runs over all embeddings, counting complex conjugates separately.

Choose $t$ sufficiently close to
$$
t_0=\left(n!\left(\frac4\pi\right)^s
\sqrt{|d_K|}N(\mathfrak a)\right)^{1/n}
$$
from above. Then
$$
\operatorname{vol}(X_t)
>2^n\operatorname{covol}(\sigma(\mathfrak a)).
$$

By Minkowski's theorem, there exists a nonzero $\alpha\in\mathfrak a$ such that
$$
\sum_\tau|\tau(\alpha)|<t.
$$

By AM-GM,
$$
|N_{K/\mathbb Q}(\alpha)|
=\prod_\tau|\tau(\alpha)|
\leq\left(\frac1n\sum_\tau|\tau(\alpha)|\right)^n
<\frac{t^n}{n^n}.
$$

Since $(\alpha)\subseteq\mathfrak a$, we have
$$
\frac{|N_{K/\mathbb Q}(\alpha)|}{N(\mathfrak a)}
=[\mathfrak a:(\alpha)]\in\mathbb Z_{>0}.
$$
Taking $t$ sufficiently close to $t_0$, the preceding inequality and integrality give
$$
|N_{K/\mathbb Q}(\alpha)|
\leq \frac{t_0^n}{n^n}
=M N(\mathfrak a).
$$

This completes the proof.