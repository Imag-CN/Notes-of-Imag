---
tags:
  - number-theory
  - algebraic-number-theory
---

___
*Using Chatgpt to help write markdown problem statements , provide ideas for problem 2, 3, 4, and enhance writing conventions.*
___

> [!problem] Problem 1 ([NEU] I.7.2)
> Check the following table of fundamental units $\varepsilon_1$ for $\mathbb{Q}(\sqrt{D})$:
>
> | $D$ | $2$ | $3$ | $5$ | $6$ | $7$ | $10$ |
> |---|---|---|---|---|---|---|
> | $\varepsilon_1$ | $1+\sqrt{2}$ | $2+\sqrt{3}$ | $(1+\sqrt{5})/2$ | $5+2\sqrt{6}$ | $8+3\sqrt{7}$ | $3+\sqrt{10}$ |

**Proof:**
Let $K=\mathbb{Q}(\sqrt{D})$. By Dirichlet's unit theorem, $\mathcal{O}_K^\times=\{\pm\varepsilon_1^n:n\in\mathbb{Z}\}$, where $\varepsilon_1>1$ is the smallest unit greater than $1$.

Write $\varepsilon=(x+y\sqrt D)/2$, where $x,y>0$ (if not, replace it with its conjugate or inverse) and $x^2-Dy^2=\pm4$. Here $x\equiv y\,(\operatorname{mod}\,2)$ and $x,y$ must be even when $D\not\equiv1\pmod4$. Since the fundamental unit has the smallest possible $y$, it suffices to check the smaller values of $y$.

- $D=2$: $y=2$ gives $x=2$. For $y=1$, $2\pm4$ are not squares.
- $D=3$: $y=2$ gives $x=4$. For $y=1$, $3\pm4$ are not squares.
- $D=5$: $y=1$ gives $x=1$. No smaller positive $y$ exists.
- $D=6$: $y=4$ gives $x=10$. For $y=2$, $24\pm4$ are not squares.
- $D=7$: $y=6$ gives $x=16$. For $y=2,4$, none of $7y^2\pm4$ is a square.
- $D=10$: $y=2$ gives $x=6$. No smaller positive even $y$ exists.

Thus all the listed units are fundamental.
___

> [!problem] Problem 2 ([NEU] I.7.4)
> Let $\zeta$ be a primitive $p$-th root of unity, $p$ an odd prime number. Show that $\mathbb{Z}[\zeta]^*=(\zeta)\mathbb{Z}[\zeta+\zeta^{-1}]^*$. Show that $\mathbb{Z}[\zeta]^*=\{\pm\zeta^k(1+\zeta)^n\mid 0\le k<5,n\in\mathbb{Z}\}$, if $p=5$.

**Proof:**
Let $K=\mathbb{Q}(\zeta)$ and $K^+=\mathbb{Q}(\zeta+\zeta^{-1})$.

For any $u\in\mathbb{Z}[\zeta]^*$, write $u=f(\zeta)$ with $f\in\mathbb{Z}[x]$. Since $\zeta\equiv1\pmod{1-\zeta}$, we have $\bar{\zeta}\zeta\equiv \bar{\zeta}\equiv1\equiv\zeta\pmod{1-\zeta}$, so $u\equiv\bar u\pmod{1-\zeta}$.

As $u$ is a unit, $u/\bar u\equiv1\pmod{1-\zeta}$. Also, $u/\bar u$ is an algebraic integer, and
$$
\left|\sigma\left(\frac{u}{\bar u}\right)\right|=1
$$
for every embedding $\sigma:K\hookrightarrow\mathbb{C}$.

Let $v=u/\bar u$. Since all conjugates of $v$ have absolute value $1$, the coefficients of the minimal polynomials of $v^n$ are bounded independently of $n$. Thus only finitely many such polynomials occur. Hence $v^m=v^n$ for some $m>n$, so $v$ is a root of unity.

The roots of unity in $K$ are $\{\pm\zeta^k\}$. Since $v\equiv1\pmod{1-\zeta}$ and $p$ is odd, we obtain $v=\zeta^k$.

Choose $j$ with $2j\equiv k\pmod p$. Then
$$
\frac{\zeta^{-j}u}{\overline{\zeta^{-j}u}}
=\zeta^{-2j}\frac{u}{\bar u}=1.
$$
Thus $\zeta^{-j}u\in\mathbb{Z}[\zeta+\zeta^{-1}]^*$, proving
$$
\mathbb{Z}[\zeta]^*=(\zeta)\mathbb{Z}[\zeta+\zeta^{-1}]^*.
$$

Now let $p=5$. Since $\zeta+\zeta^{-1}=(\sqrt5-1)/2$, the fundamental unit of $K^+=\mathbb{Q}(\sqrt5)$ is $\varepsilon=(1+\sqrt5)/2$. Moreover,
$$
1+\zeta=\zeta^3\varepsilon.
$$
Hence $\varepsilon=\zeta^2(1+\zeta)$, and therefore
$$
\mathbb{Z}[\zeta]^*=\{\pm\zeta^k(1+\zeta)^n:0\le k<5,\ n\in\mathbb{Z}\}.
$$
___

> [!problem] Problem 3 ([NEU] I.7.6)
> Let $K$ be a totally real number field, i.e., $X=\operatorname{Hom}(K,\mathbb{C})=\operatorname{Hom}(K,\mathbb{R})$, and let $T$ be a proper nonempty subset of $X$. Then there exists a unit $\varepsilon$ satisfying $0<\tau\varepsilon<1$ for $\tau\in T$, and $\tau\varepsilon>1$ for $\tau\notin T$.

**Proof:**
Let $n=[K:\mathbb{Q}]$ and consider the logarithmic embedding
$$
\ell:\mathcal{O}_K^\times\to H=\left\{(x_\tau)_{\tau\in X}\in\mathbb{R}^n:\sum_{\tau\in X}x_\tau=0\right\},
\qquad
\ell(u)=(\log|\tau(u)|)_{\tau\in X}.
$$
By Dirichlet's unit theorem, $\Lambda=\ell(\mathcal{O}_K^\times)$ is a full lattice in $H$.

Choose $v\in H$ with $v_\tau<0$ for $\tau\in T$ and $v_\tau>0$ for $\tau\notin T$, for example
$$
v_\tau=
\begin{cases}
-(n-|T|),&\tau\in T,\\
|T|,&\tau\notin T.
\end{cases}
$$

Since $\Lambda$ is a full lattice, there exists $R>0$ such that every point of $H$ is within distance $R$ of some lattice point. For sufficiently large $m$, choose $\ell(u)\in\Lambda$ with $\|\ell(u)-mv\|<R$. Then $\ell(u)$ has the same coordinate signs as $v$, so
$$
|\tau(u)|<1\quad(\tau\in T),\qquad
|\tau(u)|>1\quad(\tau\notin T).
$$

Finally, take $\varepsilon=u^2$. Then $\tau(\varepsilon)=|\tau(u)|^2>0$ for every $\tau$, and the required inequalities follow.
___

> [!problem] Problem 4 ([SER] IV.2.2(b))
> Suppose that $\bar K$ is a perfect field. Let $K_s$ be the separable closure of $K$, and let $G=G(K_s/K)$ be its Galois group. Define the subgroups $G_0$ and $G_1$ as in exer. 1.
>
> For every integer $n\ge1$, let $\mu_n$ be the group of $n$th roots of unity in $\bar K_s$. If $m$ divides $n$, let $f_{mn}:\mu_n\to\mu_m$ be the homomorphism $x\mapsto x^{n/m}$, and let $\mu$ be the projective limit of the system $(\mu_n,f_{mn})$. Show that $G_0/G_1$ is (canonically) isomorphic to $\mu$. Deduce that it is (non-canonically) isomorphic to the product $\prod\mathbb Z_q$ of the groups of $q$-adic integers, $q$ running through the set of primes distinct from the characteristic of $\bar K$. Show that the isomorphism $G_0/G_1=\mu$ is compatible with the operations of $G/G_0$ on $G_0/G_1$ and on $\mu$.

**Proof:**
For each finite Galois extension $L/K$, Exercise 1 gives
$$
G_0(L/K)/G_1(L/K)\hookrightarrow\bar L^\times,
\qquad
\sigma\mapsto\overline{\sigma(\pi_L)/\pi_L},
$$
where $\pi_L$ is a uniformizer of $L$.

More generally, if $M/L/K$ is a tower of finite Galois extensions with ramification index $e=e(M/L)$, then
$$
\overline{\frac{\sigma(\pi_M)}{\pi_M}}^{\,e}
=\overline{\frac{\sigma|_L(\pi_L)}{\pi_L}}.
$$
Thus these maps are compatible with the transition maps $f_{mn}$.

By the existence of totally tamely ramified extensions of every degree prime to $p=\operatorname{char}(\bar K)$, every group $\mu_n$ with $(n,p)=1$ occurs as a tame inertia quotient. Passing to the inverse limit gives a canonical isomorphism
$$
G_0/G_1\cong\varprojlim_n\mu_n=\mu.
$$

Since $\mu_n=\{1\}$ for the $p$-power part and $\mu_{q^r}$ is cyclic of order $q^r$ for each prime $q\ne p$, we obtain
$$
\mu\cong\prod_{q\ne p}\varprojlim_r\mu_{q^r}
\cong\prod_{q\ne p}\mathbb Z_q.
$$
The latter isomorphism is non-canonical, since it requires choosing compatible primitive roots of unity.

Finally, for $g\in G$ and $\sigma\in G_0$, the tame inertia character satisfies
$$
\theta(g\sigma g^{-1})=\bar g(\theta(\sigma)),
$$
where $\bar g\in G/G_0$ acts naturally on $\mu$. Hence the canonical isomorphism $G_0/G_1\cong\mu$ is $G/G_0$-equivariant.