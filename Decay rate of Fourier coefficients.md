---
tags:
  - analysis
  - fourier-analysis
---
___

>[!problem]
>Let $f$ be a $2\pi$-periodic function on $\mathbb{R}$.  
>For $n \geq 1$, define Fourier coefficients  
>$$
>a_n = \frac{1}{\pi} \int_{-\pi}^{\pi} f(x) \cos(nx)\,dx
>$$  
>$$
>b_n = \frac{1}{\pi} \int_{-\pi}^{\pi} f(x) \sin(nx)\,dx
>$$  
>Discuss the decay rate of $a_n$ and $b_n$ when  
>(i) $f$ is Riemann integrable.  
>(ii) $f$ is continuous.  
>(iii) $f$ is $C^k$.
>(iv) $f$ is of bounded variation.  
>(v) $f$ is Lipschitz.

**(i) Riemann integrable function**  
By the Riemann–Lebesgue lemma, $a_n,b_n=o(1)$.

**(ii) Continuous function**  
Same as (i). In fact, there is no fixed power rate. Take
$$f(x)=\sum_{j=1}^\infty 2^{-j}\cos(2^{j^2}x).$$
The series converges uniformly, but $a_{2^{j^2}}=2^{-j}$. Thus $a_n$ is not $O(n^{-\delta})$ for any $\delta>0$.

Decay of the coefficients alone does not imply convergence of the series. See [[A continuous function with divergent Fourier series]].

**(iii) $C^k$ function**  
Integrate by parts $k$ times. All boundary terms vanish by periodicity. Up to a sign, $n^ka_n,n^kb_n$ are Fourier coefficients of $f^{(k)}$, hence
$$a_n,b_n=o(n^{-k}).$$
One more power does not follow. Just replace $2^{-j}$ in (ii) by $2^{-j}2^{-kj^2}$. The differentiated series up to order $k$ converge uniformly, but $n^{k+1}a_n$ is unbounded.

**(iv) Function of bounded variation**  
Integration by parts gives
$$a_n=-\frac{1}{n\pi}\int_{-\pi}^{\pi}\sin(nx)\,df(x).$$
Thus $|a_n|\leq \operatorname{Var}_{[-\pi,\pi]}(f)/(n\pi)$, and similarly for $b_n$.

**(v) Lipschitz function**  
Lipschitz implies bounded variation, so (iv) applies. In fact $f$ is absolutely continuous with $f'\in L^\infty$. Integrating by parts once and applying the Riemann–Lebesgue lemma to $f'$ gives $a_n,b_n=o(n^{-1})$.
