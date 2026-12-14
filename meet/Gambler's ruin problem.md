---
tags:
  - probability
  - random-walks
---

>[!problem] Gambler's ruin problem
>Consider the following game: You begin with $n$ coins. In each round of the game, you win a coin with probability $p$ and lose a coin with probability $1-p$, independently of the other rounds. The game continues infinitely until you lose all the coins. What's the probability $p_n$ that the game ends?

We have recursive relation and boundary condition:
$$p_n=p\cdot p_{n+1}+(1-p)\cdot p_{n-1},p_0=1.$$
First stop at $0$ or $N$, where $0<n<N$. Write $u_n$ for the probability of hitting $0$ first. We have the same recurrence with $u_0=1,u_N=0$.

For $0<p<1$, put $r=(1-p)/p$. Then $u_{n+1}-u_n=r(u_n-u_{n-1})$. Summing gives
$$u_n=\begin{cases}
( r^n-r^N)/(1-r^N),&p\ne 1/2,\\
1-n/N,&p=1/2.
\end{cases}$$
Any path that reaches $0$ does so in finitely many steps, hence has a finite maximum before ruin. Thus these events increase to eventual ruin as $N\to\infty$, and
$$p_n=\begin{cases}
1,&p\leq 1/2,\\
((1-p)/p)^n,&p>1/2.
\end{cases}$$
The cases $p=0,1$ are immediate for $n>0$.
___
**Generating function**

Let $T$ be the first hitting time of $0$ starting at $1$, and $F(s)=\sum_{k\ge1}P(T=k)s^k$. Starting at $n$, the generating function is $F(s)^n$ since we must first go from $n$ to $n-1$, then to $n-2$, etc., with independent increments after each hitting time.

Conditioning on the first step gives $F=s(1-p+pF^2)$. Since $F(0)=0$, for $0<p<1$ and $0<s<1$ we have
$$F(s)=\frac{1-\sqrt{1-4p(1-p)s^2}}{2ps}.$$
Letting $s\uparrow1$ gives $p_n=F(1)^n$ as above.

> [!note] Remark
>For $2n$ initial coins, the probability of first hitting $0$ at step $2n+2m$ is
>$$[s^{2n+2m}]F(s)^{2n}=\frac{2n}{2n+2m}\binom{2n+2m}{m}p^m(1-p)^{2n+m},\qquad m\ge0,$$
>by Lagrange inversion. All other hitting times have probability zero.
