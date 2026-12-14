---
tags:
  - algebra
  - polynomials
  - irreducibility
---

___

>[!question]
>For $m>n\geq1$, determine the reducibility over $\mathbb Q$ of $x^{n}\pm x^{m}\pm 1$.

>[!definition] Definition
>The **reciprocal polynomial** $f^{*}(x)$ of a polynomial $f(x)$ is defined as $f^{*}(x)=x^{\operatorname{deg}f}f(x^{-1})$.
>
>Intuitively, it reverses the order of the coefficients of $f(x)$.


>[!theorem] Theorem 1
>Let $f(x)\in \mathbb{Z}[x]$ and $f(0)\neq 0$, $f(x)$ and $f^{*}(x)$ have no common roots (i.e. $\operatorname{gcd}(f,f^{*})=1$). If $f(x)$ is reducible over $\mathbb{Q}$, then there exists $p(x)\in \mathbb{Z}[x]$ other than $\pm f(x),\pm f^{*}(x)$ such that $\operatorname{deg}p(x)=\operatorname{deg}f(x)$, and $f(x)f^{*}(x)=p(x)p^{*}(x)$.
>
>Furthermore, if $f(x)$ is monic and $f(0)=\pm 1$, then we can require $p(x)$ to be monic.


**Proof:** Write $f=gh$ with $g,h\in\mathbb Z[x]$ nonconstant. Take $p=gh^*$. Equality up to sign with $f$ or $f^*$ would make $h$ or $g$ reciprocal up to sign, contradicting coprimality. If $f$ is monic with constant term $\pm1$, change the sign of $p$ if necessary.

>[!theorem] Theorem 2
>Normalize the leading coefficient to $1$. For $f=x^m+ax^n+b$, $a,b=\pm1$, assume $f\ne\pm f^*$. Then $f$ is reducible over $\mathbb Q$ iff $f$ and $f^*$ have a common root.

**Proof:** A common root gives a nonconstant proper gcd. Conversely, apply Theorem 1 if the gcd is $1$. The coefficient of $x^m$ in $pp^*$ is the sum of the squares of the coefficients of $p$, hence $3$. Thus $p=x^m+cx^k+b$ with $c=\pm1$ and $0<k<m$. Comparing the remaining terms gives
$$c(x^k+bx^{m-k})=a(x^n+bx^{m-n}).$$
The right side is nonzero, so $p=f$ or $p=bf^*$, a contradiction.

> [!note] Remark
>The reciprocal case is $m=2n,b=1$. Here $x^{2n}+x^n+1$ is irreducible iff $n$ is a power of $3$, and $x^{2n}-x^n+1$ iff $n=2^i3^j$ with $i,j\ge0$.
>
>Indeed these are $\Phi_d(x^n)$ for $d=3,6$ respectively. They contain $\Phi_{dn}(x)$ as a factor, and $\varphi(dn)=2n$ exactly when every prime divisor of $n$ divides $d$.
