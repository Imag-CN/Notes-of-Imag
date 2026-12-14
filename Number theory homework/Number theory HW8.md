---
tags:
  - number-theory
  - local-fields
---

___
*Using Chatgpt to help write markdown problem statements, provide ideas for problem 3, 4, and enhance writing conventions.*
___

> [!problem] Problem 1 ([SER] III.4.1)
> $A$ and $B$ are Dedekind domains, and $B$ is the integral closure of $A$ in a finite separable extension $L/K$. Let $C$ be a subring of $B$, containing $A$, and having the same field of fractions as $B$.
>
> a) Show that among all the ideals of $B$ contained in $C$, there is a largest one, and that it is the annihilator of the $C$-module $B/C$; it is denoted $\mathfrak{f}_{C/B}$ (the “conductor” of $B$ in $C$).
>
> b) Show that $\mathfrak{f}_{C/B}=(B^*:C^*)$, i.e., that $\mathfrak{f}_{C/B}$ is the set of all $x\in L$ such that $xC^*\subset B^*$.
>
> c) Suppose that $C^*$, considered as a fractional $C$-ideal, is invertible; let $\mathfrak{c}$ be its inverse (so that $\mathfrak{c}C^*=C$). Deduce from b) the formula
> $$
> \mathfrak{f}_{C/B}=\mathfrak{c}\cdot\mathfrak{D}_{B/A}^{-1}.
> $$

**Proof:**
**(a)** The annihilator of the $C$-module $B/C$ is
$$
\mathfrak{f}_{C/B}=\{x\in C:xB\subset C\}.
$$
This is a $B$-ideal contained in $C$. For any $B$-ideal $I\subset C$, we have $IB=I\subset C$, so $I\subset\mathfrak{f}_{C/B}$. Thus $\mathfrak{f}_{C/B}$ is the largest ideal of $B$ contained in $C$.

**(b)** By trace duality, $(C^*)^*=C$. Hence, for $x\in L$,
$$
\begin{aligned}
xC^*\subset B^*
&\iff \operatorname{Tr}_{L/K}(xC^*B)\subset A\\
&\iff xB\subset(C^*)^*=C\\
&\iff x\in\mathfrak{f}_{C/B}.
\end{aligned}
$$
Therefore $\mathfrak{f}_{C/B}=(B^*:C^*)$.

**(c)** Since $\mathfrak{c}C^*=C$, if $xC^*\subset B^*$, then $xC\subset\mathfrak{c}B^*$, so $x\in\mathfrak{c}B^*$. Conversely, if $x\in\mathfrak{c}B^*$, then $xC^*\subset B^*\mathfrak{c}C^*=B^*$. Thus
$$
\mathfrak{f}_{C/B}=(B^*:C^*)=\mathfrak{c}B^*
=\mathfrak{c}\cdot\mathfrak{D}_{B/A}^{-1}.
$$
___

> [!problem] Problem 2
> Let $n$ be a positive integer, $p$ a prime, and $\zeta_{p^n}$ a primitive $p^n$-th root of unity. Compute the different ideal $\mathfrak{D}_{B/A}$ and the discriminant ideal $\mathfrak{d}_{B/A}$, where
> $$
> B=\mathbb{Z}_p[\zeta_{p^n}],\qquad A=\mathbb{Z}_p.
> $$
>
> You need not justify that $B$ is a DVR and the integral closure of $A$ in $\mathbb{Q}_p(\zeta_{p^n})$, as this follows from [S, I, §6].
>

**Proof:**
Put $\zeta=\zeta_{p^n}$, $L=\mathbb{Q}_p(\zeta)$, and $\pi=\zeta-1$. The $p^{n}$-th cyclotomic polynomial $\Phi_{p^n}(1+X)$ is Eisenstein at $p$, so $L/\mathbb{Q}_p$ is totally ramified of degree $e=p^{n-1}(p-1)$, and $\pi$ is a uniformizer of $B$.

Since $B=A[\zeta]$, the different is $\mathfrak{D}_{B/A}=\Phi_{p^n}'(\zeta)B$. Differentiating
$$
(X^{p^{n-1}}-1)\Phi_{p^n}(X)=X^{p^n}-1
$$
and evaluating at $\zeta$ gives
$$
\Phi_{p^n}'(\zeta)=\frac{p^n\zeta^{-1}}{\zeta^{p^{n-1}}-1}.
$$
Normalize $v_L$ by $v_L(\pi)=1$. Then $v_L(p)=e$. Since $\zeta^{p^{n-1}}$ is a primitive $p$-th root of unity and $\mathbb{Q}_p(\zeta)/\mathbb{Q}_p(\zeta^{p^{n-1}})$ has ramification index $p^{n-1}$, we have $v_L(\zeta^{p^{n-1}}-1)=p^{n-1}$. Thus
$$
d:=v_L(\Phi_{p^n}'(\zeta))
=ne-p^{n-1}
=p^{n-1}(np-n-1).
$$
Consequently,
$$
\mathfrak{D}_{B/A}=(\zeta_{p^n}-1)^{p^{n-1}(np-n-1)}B.
$$

The discriminant ideal is the norm of the different. Since the residue degree is $1$, $\operatorname{N}_{L/\mathbb{Q}_p}(\pi B)=pA$, hence
$$
\mathfrak{d}_{B/A}=p^{p^{n-1}(np-n-1)}\mathbb{Z}_p.
$$

> [!note] Remark
 >When $A=\mathbb{Z}$ and $B=\mathbb{Z}[\zeta_{p^n}]$, one can show that $B$ is the ring of integers in $\mathbb{Q}(\zeta_{p^n})$ in a way similar to the $n=1$ case, done in Problem Set 02. In this case the different $\mathfrak{D}_{\mathbb{Z}[\zeta_{p^n}]/\mathbb{Z}}$ is divisible only by primes above $p$. The powers with which those primes occur can be studied after localization or completion. In other words, your answer to Problem 2 determines $\mathfrak{D}_{\mathbb{Z}[\zeta_{p^n}]/\mathbb{Z}}$ as well.

___

> [!problem] Problem 3 ([SER] III.6.2)
> $A$ and $B$ are Dedekind domains. Let $\mathfrak{P}$ be a prime ideal of $B$ whose corresponding residue extension is separable. Show that there exists an $x\in B$, generating the extension $L/K$, such that the conductor $\mathfrak{r}$ of $B$ in $A[x]$ is prime to $\mathfrak{P}$.

**Proof:**
Put $\mathfrak p=\mathfrak P\cap A$, $R=\widehat{A_{\mathfrak p}}$, and $S=\widehat{B_{\mathfrak P}}$. By Proposition 6.10 of the course notes, $S=R[y]$. After translating $y$ by $1$ if necessary, assume $y\in S^\times$.

By the CRT, choose $x\in B$ sufficiently close to $y$ at $\mathfrak P$ and congruent to $0$ modulo every other prime above $\mathfrak p$. Then $R[x]=S$: sufficiently close approximations preserve the power basis of $y$. We may also arrange $K(x)=L$ by a sufficiently small perturbation $x\mapsto x+at$, where $t\in B$ is primitive. Only finitely many scalars $a\in K$ fail, since each proper intermediate field contains at most one element $x+at$.

Let $f\in A[T]$ be the minimal polynomial of $x$. Under the completion decomposition in §4 of the notes, write $f=hg$ in $R[T]$, where $h$ is the minimal polynomial of the $\mathfrak P$-component of $x$. The other components have zero residue, so $\overline g=T^{\deg g}$. Since the $\mathfrak P$-component is a unit, $g(x)\in S^\times$. Thus
$$
v_{\mathfrak P}(f'(x))
=v_{\mathfrak P}(h'(x)g(x))
=v_{\mathfrak P}(h'(x))
=v_{\mathfrak P}(\mathfrak D_{B/A}),
$$

Finally, Proposition 6.8 gives $\mathfrak r=f'(x)\mathfrak D_{B/A}^{-1}$, hence $v_{\mathfrak P}(\mathfrak r)=0$. Therefore $\mathfrak r$ is prime to $\mathfrak P$.

> [!note] Remark
>We want to compute the different $\mathfrak{D}_{B/A}$. If $B$ is generated by one element $\beta\in B$ as an $A$-algebra, then we can write
> $$
> B=A[\beta]\simeq A[x]/(f(x))
> $$
> for a monic polynomial $f$, necessarily the minimal polynomial of $\beta$. A main theorem of [S, III, §6] gives
> $$
> \mathfrak{D}_{B/A}=(f'(\beta)).
> $$
> If $A$ and $B$ are complete DVRs and the residue-field extension is separable, then this monogenic condition is satisfied ([S, III, §6, Proposition 12]). The residue-separability hypothesis is automatic for finite residue fields.
>
> However, if we do not want to take completions—for example, integers may be easier for computers to work with than $p$-adic integers—we cannot always achieve this condition. What can we do? To compute $\mathfrak{D}_{B/A}$, we may compute $v_{\mathfrak{P}}(\mathfrak{D}_{B/A})$ for one prime $\mathfrak{P}$ of $B$ at a time. Fix such a prime. Under the hypotheses of the cited Exercise 2, we can choose $\beta\in B$ (Serre writes $x$ for this element) such that, even if $B\supsetneq A[\beta]$, the conductor $\mathfrak{c}$ (see p. 56) is prime to $\mathfrak{P}$. Corollary 1 on p. 56 then implies
> $$
> v_{\mathfrak{P}}(\mathfrak{D}_{B/A})=v_{\mathfrak{P}}(f'(\beta)).
> $$
> Thus we can compute the valuation of the different by evaluating the derivative of a polynomial.

___

> [!problem] Problem 4 ([SER] III.6.3)
> Suppose that $A$ is a discrete valuation ring and that $B$ is “completely decomposed”, i.e., that there are $n=[L:K]$ prime ideals of $B$ above the prime ideal $\mathfrak{p}$ of $A$. Show that in order for there to exist an $x\in B$ such that $B=A[x]$, it is necessary and sufficient that $n\le\operatorname{Card}(\overline{K})$, where $\overline{K}$ is the residue field of $A$.

**Proof:**
Let $k=A/\mathfrak p$. Since $n=[L:K]$ primes $\mathfrak P_1,\ldots,\mathfrak P_n$ lie above $\mathfrak p$, the identity $\sum_i e_if_i=n$ implies $e_i=f_i=1$ for every $i$. Thus, by the CRT,
$$
B/\mathfrak pB\simeq\prod_{i=1}^n B/\mathfrak P_i\simeq k^n.
$$

If $B=A[x]$, the image $\overline x=(a_1,\ldots,a_n)$ generates $k^n$ as a $k$-algebra. The $a_i$ must be pairwise distinct: if $a_i=a_j$, every polynomial in $\overline x$ has equal $i$-th and $j$-th coordinates. Hence $n\le\operatorname{Card}(k)$.

Conversely, choose distinct $a_1,\ldots,a_n\in k$ and lift $(a_1,\ldots,a_n)$ to $x\in B$. Lagrange interpolation shows that $k[\overline x]=k^n$, so $B=A[x]+\mathfrak pB$. Therefore the finite $A$-module $M=B/A[x]$ satisfies $M=\mathfrak pM$. Nakayama's lemma gives $M=0$, hence $B=A[x]$.