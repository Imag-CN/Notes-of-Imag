---
tags:
  - probability
  - joint-distributions
---

___

>[!problem]
>(a) Let $X_{1}$ and $X_{2}$ be independent $\mathcal N(0,1)$ random variables. Find the pdf of $(X_{1}-X_{2})^{2}/2$.
>
>(b) If $X_{i}$ ($i=1,2$) are independent Gamma($\alpha_{i},1$) random variables, find the marginal distributions of $X_{1}/(X_{1}+X_{2})$ and $X_{1}+X_{2}$.

**(a)** $(X_1-X_2)/\sqrt2\sim\mathcal N(0,1)$, so the square has the $\chi^2_1$ density $e^{-x/2}/\sqrt{2\pi x}$ for $x>0$, zero otherwise.

**(b)** Put $U=X_1/(X_1+X_2)$ and $V=X_1+X_2$. The inverse is $(uv,(1-u)v)$ with Jacobian $v$. The density factors as a constant times
$$u^{\alpha_1-1}(1-u)^{\alpha_2-1}v^{\alpha_1+\alpha_2-1}e^{-v},\qquad 0<u<1,\ v>0.$$
Hence $U\sim\operatorname{Beta}(\alpha_1,\alpha_2)$ and $V\sim\operatorname{Gamma}(\alpha_1+\alpha_2,1)$ independently.

---

>[!problem]
>Let $X_{1},X_{2}$ and $X_{3}$ be uncorrelated random variables, each with mean $\mu$ and variance $\sigma^{2}$. Compute $\operatorname{Cov}(X_{1}+X_{2},X_{2}+X_{3})$ and $\operatorname{Cov}(X_{1}+X_{2},X_{1}-X_{2})$.

By bilinearity, the answers are $\sigma^2$ and $\sigma^2-\sigma^2=0$.

---

>[!problem]
>Let $X$ and $Y$ be independent $\mathcal N(0,1)$ random variables, and define a new random variable $Z$ by
>
>$$Z=\begin{cases}X&\text{if }XY>0\\-X&\text{if }XY<0.\end{cases}$$
>
>(a) Show that $Z$ has a normal distribution.
>
>(b) Show that the joint distribution of $Z$ and $Y$ is not bivariate normal.

Almost surely $Z=|X|\operatorname{sgn}Y$. Its sign is fair and independent of $|X|$, so $Z\sim\mathcal N(0,1)$. But $ZY>0$ a.s. A nonsingular bivariate normal has positive density in every quadrant, while a singular one here would require $Z=\pm Y$ a.s., also impossible.

> [!note] Remark
>Compare [[Uncorrelation and independence of normal distribution]]. Normal marginals alone do not imply joint normality.

---

>[!problem]
>Consider the discrete bivariate random vector $(X,Y)$, with joint pmf given by
>
>$$f(10,1)=f(20,1)=f(20,2)=\frac{1}{10},$$
>
>$$f(10,2)=f(10,3)=\frac{1}{5},\text{ and }f(20,3)=\frac{3}{10}.$$
>
>Check if $X$ and $Y$ are independent.

No. $P(X=10,Y=1)=1/10\ne(1/2)(3/10)$.

---

>[!problem]
>Suppose calls arrive according to a Poisson process with mean five calls per three minutes. What is the probability that there will be no calls in the next minute? At least two calls?

For $N\sim\operatorname{Poisson}(5/3)$, $P(N=0)=e^{-5/3}$ and $P(N\ge2)=1-(1+5/3)e^{-5/3}$.

---

>[!problem]
>Derive the moment generating function of the following pdfs.
>
>(a). $f(x)=\frac{1}{c},\quad 0<x<c.$
>
>(b). $f(x)=\frac{2x}{c^{2}},\quad 0<x<c.$
>
>(c). $f(x)=\frac{1}{2\beta}e^{-|x-\alpha|/\beta},\quad-\infty<x<\infty,-\infty<\alpha<\infty,\beta>0.$

Take $c>0$. Integrating $e^{tx}f(x)$ gives
$$
\begin{aligned}
M_a(t)&=\frac{e^{ct}-1}{ct},\\
M_b(t)&=\frac{2((ct-1)e^{ct}+1)}{c^2t^2},\\
M_c(t)&=\frac{e^{\alpha t}}{1-\beta^2t^2},\quad |t|<1/\beta.
\end{aligned}
$$
In (a), (b) take $M(0)=1$ by continuity. In (c) split the integral at $\alpha$.

