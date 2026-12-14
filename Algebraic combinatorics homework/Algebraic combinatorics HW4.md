---
tags:
  - combinatorics
  - algebraic-combinatorics
---

___

> [!problem] 13.1
> Given a matrix $M=(m_{ij})$ where $m_{ij}$ is a non negative integer for all $i$ and $j>0$. Let $(P,Q)$ be the image of $M$ by the Robinson-Schensted-Knuth correspondence and suppose that $P$ is of shape $\lambda$. Compute $\lambda_1$ in terms of the entries of $M$.

**Proof:**
For an $r\times s$ matrix $M$,
$$
\lambda_1=\max_{\pi}\sum_{(i,j)\in\pi}m_{ij},
$$
where $\pi$ ranges over paths from $(1,1)$ to $(r,s)$ with steps $(1,0)$ and $(0,1)$.

Indeed, list each pair $(i,j)$ with multiplicity $m_{ij}$ in lexicographic order. By the Schensted theorem, $\lambda_1$ is the longest weakly increasing subsequence of the bottom word. Such a subsequence selects positions with both coordinates weakly increasing, so its length is bounded by the weight of a path containing them. Conversely, all copies of the positions on any such path form a weakly increasing subsequence. Hence the formula.
___

> [!problem] 13.2
> Write a different insertion algorithm so that the insertion is a column insertion.

**Proof:**
Use tableaux with strictly increasing rows and weakly increasing columns. Insert $a$ into the first column by replacing its topmost entry $b>a$, then insert the bumped entry $b$ into the next column. If no such entry exists, append the incoming entry at the bottom and stop.

This is ordinary row insertion on the transpose tableau, followed by transposition. Thus it preserves the required inequalities and adds one box.
___

> [!problem] 13.3
> Use this new insertion algorithm to prove that
> $$
> \sum_{\lambda}s_{\lambda}(x_1,\ldots,x_n)s_{\lambda'}(y_1,\ldots,y_n)
> =\prod_{i,j=1}^{n}(1+x_i y_j).
> $$

**Proof:**
For each binary matrix $M=(m_{ij})$, list the pairs $(i,j)$ with $m_{ij}=1$, ordered by increasing $i$ and, for fixed $i$, decreasing $j$. Column-insert the $j$'s using the preceding algorithm to obtain $P$, recording each $i$ in the new box of $Q$.

Then $P^{\mathsf t}$ is semistandard. By the transposed row-bumping lemma, a strictly decreasing sequence creates boxes in strictly increasing columns. Thus equal entries of $Q$ form horizontal strips, so $Q$ is semistandard. Reverse column insertion, removing the rightmost box with maximal label in $Q$, recovers the pairs uniquely; the same bumping lemma ensures distinct $j$'s for each $i$. Hence this is a bijection.

If $Q$ has shape $\lambda$, then $P^{\mathsf t}$ has shape $\lambda'$, and their respective contents are the row and column sums of $M$. Therefore
$$
\sum_{\lambda}s_{\lambda}(x_1,\ldots,x_n)s_{\lambda'}(y_1,\ldots,y_n)
=\sum_{M\in\{0,1\}^{n\times n}}
\prod_{i,j}(x_i y_j)^{m_{ij}}
=\prod_{i,j=1}^{n}(1+x_i y_j).
$$
___

> [!problem] 14.1
> Prove that
> $$
> h_k(\mathbf{x})s_\lambda(\mathbf{x})
> =\sum_{\substack{\mu\succeq\lambda\\|\mu|-|\lambda|=k}}s_\mu(\mathbf{x}).
> $$

**Proof:**
Since $h_k(\mathbf{x})=\sum_{a_1\le\cdots\le a_k}x_{a_1}\cdots x_{a_k}$, the left-hand side enumerates pairs consisting of a semistandard tableau $T$ of shape $\lambda$ and a weakly increasing word $a_1\cdots a_k$.

Row-insert $a_1,\ldots,a_k$ into $T$. By the row-bumping lemma, successive new boxes lie in strictly increasing columns, so the resulting tableau has shape $\mu$ with $\mu/\lambda$ a horizontal strip of size $k$.

Conversely, reverse row-insert the boxes of $\mu/\lambda$ from right to left. The reverse row-bumping lemma gives extracted letters $a_k\ge\cdots\ge a_1$, recovering the pair uniquely.

This bijection preserves the product of the entries' variables. Summing weights proves the identity.
___

> [!problem] 15.1
> Large Schröder paths of semilength $n$ are paths from $(0,0)$ to $(n,n)$ that stay on or above the diagonal using steps $N=(0,1)$ $E=(1,0)$ and $D=(1,1)$. For $n=2$ the paths are
> $$
> NNEE,\quad NENE,\quad NED,\quad DNE,\quad NDE,\quad DD.
> $$
> Let $S_n$ be the number of large Schröder paths of semilength $n$. For example, $S_0=1$, $S_1=2$ and $S_2=6$.
>
> Let $H_n$ be an $n\times n$ matrix such that $H_{i,j}=S_{i+j-1}$ for $1\le i,j\le n$. Interpret $\det(H_n)$ as counting certain non intersecting paths.

**Proof:**
Set $A_i=(1-i,1-i)$ and $B_j=(j,j)$. Paths from $A_i$ to $B_j$ staying on or above $y=x$ are counted by $S_{i+j-1}$.

By the LGV lemma, $\det H_n$ counts vertex-disjoint families $(P_1,\ldots,P_n)$, where $P_i:A_i\to B_i$. Only the identity matching is possible: any other matching has two pairs of interlacing endpoints on $y=x$, forcing their paths to intersect.
___

> [!problem] 15.2
> Small Schröder paths are Schröder paths without diagonal steps $(1,1)$ on the main diagonal. Let $r_n$ be the number of small Schröder paths of length $n$. Let $G_n$ be an $n\times n$ matrix such that $G_{i,j}=r_{i+j-1}$ for $1\le i,j\le n$. Prove that for $n\ge1$, $S_n=2r_n$.

**Proof:**
Let $S(t)=\sum_{n\ge0}S_nt^n$ and $R(t)=\sum_{n\ge0}r_nt^n$, with $r_0=1$.

First-return decomposition gives $S=1+tS+tS^2$: a nonempty large path starts either with $D$, or with $N$, followed by a large path, its matching $E$, and another large path.

For small paths the initial $D$ is forbidden, so $R=1+tSR$. Thus
$$
R=\frac1{1-tS}=\frac{S+1}{2},
$$
where the second equality follows from $S=1+tS+tS^2$. Comparing coefficients gives $S_n=2r_n$ for $n\ge1$.
___

> [!problem] 15.3
> For $n\ge1$, prove that $\det H_n=2^n\det G_n$.

**Proof:**
Since $i+j-1\ge1$, the preceding identity gives $H_n=2G_n$. Taking determinants yields $\det H_n=2^n\det G_n$.
___

> [!problem] 15.4
> For $n\ge1$, prove that $\det G_n=\det H_{n-1}$ using non intersecting paths.

**Proof:**
With the same endpoints, LGV identifies $\det G_n$ with vertex-disjoint families of small Schröder paths $P_i:A_i\to B_i$.

Necessarily $P_1=NE$. For $i\ge2$, $P_i$ begins with $NN$: its first step must be $N$, after which $E$ would hit $A_{i-1}$ and $D$ would hit the first vertex of $P_{i-1}$. Similarly, $P_i$ ends with $EE$.

Delete $P_1$, remove the initial $NN$ and final $EE$ from each remaining path, and translate by $(1,-1)$. By nesting and disjointness, the retained portions satisfy $y-x\ge2$, so their translates stay above $y=x$. Their endpoints become
$$
A_i+(0,2)+(1,-1)=A_{i-1},
\qquad
B_i-(2,0)+(1,-1)=B_{i-1}.
$$
Thus we obtain a disjoint family of $n-1$ large Schröder paths.

The inverse translates by $(-1,1)$, attaches $NN$ and $EE$, and restores $P_1=NE$. Hence $\det G_n=\det H_{n-1}$, with $\det H_0=1$.
___

> [!problem] 15.5
> Conclude that for $n\ge1$, $\det H_n=2^{n(n+1)/2}$.

**Proof:**
The preceding results give $\det H_n=2^n\det H_{n-1}$. Since $\det H_0=1$, iteration yields
$$
\det H_n=\prod_{j=1}^n2^j=2^{n(n+1)/2}.
$$
___

> [!problem] 16.1
> Prove that for $\lambda$ and $\mu$ partitions
> $$
> \sum_\alpha s_{\alpha/\lambda}(x_1,\ldots,x_n)s_{\alpha/\mu}(y_1,\ldots,y_k)
> =\prod_{i=1}^n\prod_{j=1}^m\frac{1}{1-x_i y_j}\cdot\sum_\nu s_{\lambda/\nu}(y_1,\ldots,y_k)s_{\mu/\nu}(x_1,\ldots,x_n)
> $$
> using the operators $U(x)$, $D(x)$ defined in class.

**Proof:**
The upper bound $m$ in the product should be $k$.

Equip the space spanned by partitions with the orthonormal basis $\{|\lambda\rangle\}$. Recall that
$$
U(t)|\lambda\rangle
=\sum_{\alpha/\lambda\text{ horizontal strip}}t^{|\alpha|-|\lambda|}|\alpha\rangle,
\qquad
D(t)=U(t)^*,
$$
and $D(y)U(x)=(1-xy)^{-1}U(x)D(y)$.

Write $U(\mathbf{x})=\prod_{i=1}^nU(x_i)$ and $D(\mathbf{y})=\prod_{j=1}^kD(y_j)$. By the tableau definition of skew Schur functions,
$$
\langle\alpha|U(\mathbf{x})|\lambda\rangle=s_{\alpha/\lambda}(\mathbf{x}),
\qquad
\langle\mu|D(\mathbf{y})|\alpha\rangle=s_{\alpha/\mu}(\mathbf{y}).
$$
Commuting every $D(y_j)$ past every $U(x_i)$ gives
$$
D(\mathbf{y})U(\mathbf{x})
=\prod_{i=1}^n\prod_{j=1}^k(1-x_i y_j)^{-1}
U(\mathbf{x})D(\mathbf{y}).
$$
Taking the matrix coefficient $\langle\mu|\cdot|\lambda\rangle$ and inserting the partition basis on both sides yields
$$
\sum_\alpha s_{\alpha/\lambda}(\mathbf{x})s_{\alpha/\mu}(\mathbf{y})
=\prod_{i=1}^n\prod_{j=1}^k(1-x_i y_j)^{-1}
\sum_\nu s_{\mu/\nu}(\mathbf{x})s_{\lambda/\nu}(\mathbf{y}),
$$
as required.