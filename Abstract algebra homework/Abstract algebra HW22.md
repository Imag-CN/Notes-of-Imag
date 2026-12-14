---
tags:
  - algebra
  - field-theory
---

___

> [!problem] Problem 1
> Write $\cos\frac{2\pi}{13}$ in terms of successive radicals of rational numbers.

**Proof:**
Write $u_j=2\cos(2\pi j/13)$ and $s=u_1+u_3+u_4$. Using $u_i u_j=u_{i+j}+u_{i-j}$ and $\sum_{j=1}^6u_j=-1$, we get
$$s^2=3-s,\quad u_1u_3+u_3u_4+u_4u_1=-1,\quad u_1u_3u_4=1-s.$$
Since $s>0$, $s=(\sqrt{13}-1)/2$. Thus $u_1$ is the largest root of
$$x^3-sx^2-x+s-1=0.$$
Put $x=y+s/3$. Then $y^3+py+q=0$, where
$$p=-1-s^2/3,\qquad q=2s/3-1-2s^3/27.$$
Take $A=\sqrt[3]{-q/2+i\sqrt{-(q/2)^2-(p/3)^3}}$ with the principal cube root. The three roots are distinct and real, so $A\bar A=-p/3$. Since $0<\arg A<\pi/3$, $A+\bar A$ is the largest of the three choices. Hence
$$\cos\frac{2\pi}{13}=\frac12\left(\frac s3+A+\bar A\right).$$
___

> [!problem] Problem 2
> Let $P(x)\in\mathbb{Q}[x]$ be an irreducible polynomial of degree $n$. Prove that $P(x)$ has no multiple roots in $\mathbb{C}$.

**Proof:**
Since $P$ is irreducible and $0\le\deg P'<\deg P$ in characteristic zero, $\gcd(P,P')=1$. A Bézout identity over $\mathbb Q$ still holds over $\mathbb C$, so there is no common root. See [[Abstract algebra HW21]] for the cubic case.
