---
tags:
  - combinatorics
  - algebraic-combinatorics
---

___

> [!problem] 17.1
> Prove that there exists a bijection between reverse plane partitions of shape $\lambda$ such that $\lambda_1+\lambda'_1=n$ and sequences of partitions
> $$
> \lambda^{(0)},\ldots,\lambda^{(n)}
> $$
> such that $\lambda^{(0)}=\lambda^{(n)}=\varnothing$ and $\lambda^{(i)}\succeq\lambda^{(i+1)}$ or $\lambda^{(i+1)}\succeq\lambda^{(i)}$ for all $i\in\{0,\ldots,n-1\}$. Explain how the shape of $\lambda$ tells whether $\lambda^{(i)}\succeq\lambda^{(i+1)}$ or $\lambda^{(i)}\succeq\lambda^{(i-1)}$. For example $\lambda^{(i)}\succeq\lambda^{(i-1)}$ for $i=1,\ldots,m_{\lambda_1}(\lambda)$.

**Proof:**
Rotate the Young diagram of $\lambda$ by $45^\circ$ (Russian convention). Read each diagonal from southeast to northwest to obtain a partition $\lambda^{(i)}$, and add empty partitions at both ends.

The weakly increasing conditions along rows and columns are exactly the interlacing conditions between consecutive partitions. Tracing the southeast boundary from northeast to southwest, each downward step gives $\lambda^{(i)}\succeq\lambda^{(i-1)}$, and each leftward step gives $\lambda^{(i-1)}\succeq\lambda^{(i)}$. In particular, the first $m_{\lambda_1}(\lambda)$ steps are downward.

Conversely, any sequence with these prescribed interlacing directions reconstructs a unique reverse plane partition by placing its parts along the corresponding diagonals, padding with zeros if necessary. Hence the correspondence is bijective.
___

> [!problem] 17.2
> Let $\lambda$ and $\mu$ be partitions into parts less or equal to $k$. Use the first vertex model presented in class to prove that if we take a lattice made of one row of $k+1$ vertices (labelled from $0$ to $k$ from left to right), and fix the boundary such that $0$ arrows enter from the left and $0$ arrows exit from the right and for all $i$, $m_i(\lambda)$ (resp. $m_i(\mu)$) arrows exit from the top (resp. enter from the bottom) of the $i^{th}$ vertex. Compute the partition function of this lattice model.

**Proof:**
Let $h_i\in\{0,1\}$ be the number of horizontal arrows leaving the $i^{th}$ vertex. By arrow conservation,
$$
h_i=h_{i-1}+m_i(\mu)-m_i(\lambda).
$$
Since $h_{-1}=h_k=0$, we obtain
$$
h_i=\sum_{j=i+1}^k(m_j(\lambda)-m_j(\mu))
=\lambda'_{i+1}-\mu'_{i+1}.
$$
Thus there is a unique admissible configuration if $\lambda'_j-\mu'_j\in\{0,1\}$ for all $j$, and none otherwise. This is precisely the condition $\lambda\succeq\mu$.

The weight of this configuration is
$$
\prod_{i=0}^k x^{h_i}=x^{|\lambda|-|\mu|}.
$$
Therefore, the partition function is
$$
Z_{\lambda/\mu}(x)=
\begin{cases}
x^{|\lambda|-|\mu|},&\lambda\succeq\mu,\\
0,&\text{otherwise}.
\end{cases}
$$
___

> [!problem] 18.1
> Show that the Young Baxter Equation holds for the first vertex model defined in class.

**Proof:**
Let $V=\mathbb{C}^2$ and $F=\bigoplus_{m\geq0}\mathbb{C}|m\rangle$. Define the vertex operator $L(x)$ by
$$
L(x)(|a\rangle\otimes|m\rangle)
=\sum_{\substack{b\in\{0,1\}\\m+a-b\geq0}}
x^b|b\rangle\otimes|m+a-b\rangle.
$$

With respect to the basis $(00,01,10,11)$ of $V\otimes V$, define
$$
R(x,y)=
\begin{pmatrix}
y&0&0&0\\
0&y-x&y&0\\
0&x&0&0\\
0&0&0&y
\end{pmatrix}.
$$

We need to prove
$$
R_{12}(x,y)L_{23}(y)L_{13}(x)
=L_{13}(x)L_{23}(y)R_{12}(x,y).
$$

Let $U|m\rangle=|m+1\rangle$ and $D|m\rangle=|m-1\rangle$ for $m\geq1$, with $D|0\rangle=0$. Then $DU=I$ and
$$
L(x)=
\begin{pmatrix}
I&U\\
xD&xI
\end{pmatrix}.
$$

Substituting these matrices into both sides of the Yang-Baxter equation and using $DU=I$, both sides equal
$$
\begin{pmatrix}
yI&yU&yU&yU^2\\
y^2D&y^2I&y(y-x)I+xyUD&y^2U\\
xyD&xyI&xyI&xyU\\
xy^2D^2&xy^2D&xy^2D&xy^2I
\end{pmatrix}.
$$

Hence the Yang-Baxter equation holds.
___

> [!problem] 17.2
> Use the first and second vertex models introduced in class and give a direct bijection between the configurations of the first and second model (when the partition functions is $s_\lambda(x_1,\ldots,x_n)$).

**Proof:**
By the previous exercise, a configuration of the first model is uniquely determined by a sequence of interlacing partitions
$$
\varnothing=\lambda^{(0)}\preceq\lambda^{(1)}
\preceq\cdots\preceq\lambda^{(n)}=\lambda.
$$

Label the paths from top to bottom according to the parts of the partitions. Shift the $j^{th}$ path horizontally by $-j$. Since
$$
\lambda_j^{(i)}\geq\lambda_j^{(i-1)}
\geq\lambda_{j+1}^{(i)},
$$
the shifted paths are non-intersecting and form a configuration of the second model.

Conversely, shifting the $j^{th}$ path back by $j$ recovers the original configuration. These constructions are inverse to each other.

Moreover, the shifts preserve the number of horizontal steps in each row, so both configurations have weight
$$
\prod_{i=1}^n x_i^{|\lambda^{(i)}|-|\lambda^{(i-1)}|}.
$$
Hence this is a weight-preserving bijection.
___

> [!problem] 19.1
> Compute $s_{(2,2,0)}(x_1,x_2,x_3)$ using three different vertex models.

**Proof:**
In all three models, each horizontal arrow in row $i$ contributes a factor $x_i$, and all other local weights are $1$.

**First model.** The horizontal edges have multiplicities in $\{0,1\}$, while the vertical edges have arbitrary nonnegative integer multiplicities. The bottom and top boundary multiplicities are $(3,0,0)$ and $(1,0,2)$, respectively.

By arrow conservation, the possible intermediate vertical multiplicities and their corresponding weights are

| After row 1 | After row 2 | Weight |
|---|---|---|
| $(3,0,0)$ | $(2,0,1)$ | $x_2^2x_3^2$ |
| $(2,1,0)$ | $(2,0,1)$ | $x_1x_2x_3^2$ |
| $(2,1,0)$ | $(1,1,1)$ | $x_1x_2^2x_3$ |
| $(2,0,1)$ | $(2,0,1)$ | $x_1^2x_3^2$ |
| $(2,0,1)$ | $(1,1,1)$ | $x_1^2x_2x_3$ |
| $(2,0,1)$ | $(1,0,2)$ | $x_1^2x_2^2$ |

Each pair of intermediate multiplicities uniquely determines the horizontal arrows.

**Second model.** Replace the zero-position column by an infinite reservoir of vertical arrows. The remaining two columns have bottom multiplicities $(0,0)$ and top multiplicities $(0,2)$.

In each row, let $(a_i,b_i)\in\{0,1\}^2$ denote the horizontal arrows between consecutive columns. By arrow conservation, the changes in the two finite vertical multiplicities are $(a_i-b_i,b_i)$.

The six admissible configurations are

| Row 1 | Row 2 | Row 3 | Weight |
|---|---|---|---|
| $(0,0)$ | $(1,1)$ | $(1,1)$ | $x_2^2x_3^2$ |
| $(1,0)$ | $(0,1)$ | $(1,1)$ | $x_1x_2x_3^2$ |
| $(1,0)$ | $(1,1)$ | $(0,1)$ | $x_1x_2^2x_3$ |
| $(1,1)$ | $(0,0)$ | $(1,1)$ | $x_1^2x_3^2$ |
| $(1,1)$ | $(1,0)$ | $(0,1)$ | $x_1^2x_2x_3$ |
| $(1,1)$ | $(1,1)$ | $(0,0)$ | $x_1^2x_2^2$ |

Here the weight of each row is $x_i^{a_i+b_i}$.

**Third model.** In the five-vertex model, every edge has multiplicity in $\{0,1\}$, and two paths cannot share a vertex. The bottom occupied positions are $(2,1,0)$, and the top occupied positions are $(4,3,0)$.

Enumerating the possible intermediate occupied positions subject to the five local vertex rules gives

| After row 1 | After row 2 | Weight |
|---|---|---|
| $(2,1,0)$ | $(4,1,0)$ | $x_2^2x_3^2$ |
| $(3,1,0)$ | $(4,1,0)$ | $x_1x_2x_3^2$ |
| $(3,1,0)$ | $(4,2,0)$ | $x_1x_2^2x_3$ |
| $(4,1,0)$ | $(4,1,0)$ | $x_1^2x_3^2$ |
| $(4,1,0)$ | $(4,2,0)$ | $x_1^2x_2x_3$ |
| $(4,1,0)$ | $(4,3,0)$ | $x_1^2x_2^2$ |

The number of horizontal arrows in each row equals the sum of the displacements of the three paths.

Therefore, summing the configuration weights in each of the three models gives
$$
\begin{aligned}
s_{(2,2,0)}(x_1,x_2,x_3)
={}&x_1^2x_2^2+x_1^2x_3^2+x_2^2x_3^2\\
&+x_1^2x_2x_3+x_1x_2^2x_3+x_1x_2x_3^2.
\end{aligned}
$$
___

> [!problem] 19.2
> Can you find an $R$ matrix for the third vertex model so that the YBE holds?

**Proof:**
Let $V=\mathbb{C}^2$ with basis $\{e_0,e_1\}$, where the indices indicate the absence or presence of an arrow.

Using the ordered basis $(00,01,10,11)$, with the horizontal component first, the five vertex weights give the $L$ matrix

$$
L(x)=
\begin{pmatrix}
1&0&0&0\\
0&1&1&0\\
0&x&x&0\\
0&0&0&0
\end{pmatrix}.
$$

We seek an $R$ matrix satisfying the Yang-Baxter equation

$$
R_{12}(x,y)L_{13}(x)L_{23}(y)
=L_{23}(y)L_{13}(x)R_{12}(x,y).
$$

By arrow conservation, we may assume that

$$
R(x,y)=
\begin{pmatrix}
a&0&0&0\\
0&b&c&0\\
0&d&e&0\\
0&0&0&f
\end{pmatrix}.
$$

Substituting into the Yang-Baxter equation and comparing matrix entries gives

$$
a=d,\quad b=0,\quad c=f,\quad
ya=xf,\quad e=a-f.
$$

Taking $f=y$, we obtain

$$
\boxed{
R(x,y)=
\begin{pmatrix}
x&0&0&0\\
0&0&y&0\\
0&x&x-y&0\\
0&0&0&y
\end{pmatrix}.
}
$$

Conversely, these relations imply the Yang-Baxter equation by direct matrix multiplication. Moreover, $\det R(x,y)=-x^2y^2$, so $R(x,y)$ is generically invertible.
___

> [!problem] 20.1
> The branching rule for Schur polynomials is
> $$s_\lambda(x_1,\ldots,x_n)=\sum_{\mu\preceq\lambda}x_n^{|\lambda|-|\mu|}s_\lambda(x_1,\ldots,x_{n-1}).$$
> What is the branching rule for model 2 with quantization?

**Proof:**
In the quantized second vertex model, the local weights are

$$
\begin{aligned}
w_x(m,0;m,0)&=1,\\
w_x(m,1;m,1)&=x,\\
w_x(m+1,0;m,1)&=x,\\
w_x(m,1;m+1,0)&=1-q^{m+1}.
\end{aligned}
$$

Let $m_j(\lambda)$ denote the multiplicity of $j$ in $\lambda$. As in the unquantized model, a single-row configuration exists if and only if $\mu\preceq\lambda$, and such a configuration is unique.

The horizontal arrows contribute $x^{|\lambda|-|\mu|}$. An additional factor $1-q^{m_j(\lambda)}$ occurs precisely when $m_j(\lambda)=m_j(\mu)+1$.

Thus, defining

$$
\varphi_{\lambda/\mu}(q)=
\prod_{\substack{j\geq 1\\m_j(\lambda)=m_j(\mu)+1}}
(1-q^{m_j(\lambda)}),
$$

the single-row partition function is

$$
Q_{\lambda/\mu}(x;q)=
\varphi_{\lambda/\mu}(q)x^{|\lambda|-|\mu|}.
$$

By separating the last row, we obtain the branching rule

$$
Q_\lambda(x_1,\ldots,x_n;q)
=\sum_{\mu\preceq\lambda}
\varphi_{\lambda/\mu}(q)
x_n^{|\lambda|-|\mu|}
Q_\mu(x_1,\ldots,x_{n-1};q).
$$

These are the Hall-Littlewood $Q$-polynomials. Setting $q=0$, we have $\varphi_{\lambda/\mu}(0)=1$ and $Q_\lambda(x;0)=s_\lambda(x)$, recovering the branching rule for Schur polynomials.
___

> [!problem] 20.2
> Show the tableau formula for model 3 with column rapidities.
> $$\sum_{T\in SSYT(\lambda)}\prod_{(i,j)\in\lambda}(x_{T_{i,j}}+y_{T_{i,j}+j-i}).$$

**Proof:**
Consider the five-vertex model with column rapidities, where a horizontal arrow in row $r$ and column $c$ contributes $x_r+y_c$, and the remaining local weights are $1$.

Number the nonintersecting paths by $i=1,\ldots,n$, with path $P_i$ starting at column $n-i$ and ending at column $\lambda_i+n-i$. Thus $P_i$ contains exactly $\lambda_i$ horizontal steps.

For each $(i,j)\in\lambda$, define $T_{i,j}$ to be the row in which the $j$-th horizontal step of $P_i$ occurs. Since the paths move upwards and rightwards, the entries of $T$ are weakly increasing along rows. Since the paths are nonintersecting, the entries are strictly increasing down columns.

Conversely, every $T\in SSYT(\lambda)$ uniquely determines such a path configuration by placing the $j$-th horizontal step of $P_i$ in row $T_{i,j}$.

With the column rapidities indexed by the diagonal convention $c=r+j-i$, the horizontal step corresponding to $(i,j)$ has weight
$$
x_{T_{i,j}}+y_{T_{i,j}+j-i}.
$$

Therefore the weight of the configuration corresponding to $T$ is
$$
\prod_{(i,j)\in\lambda}(x_{T_{i,j}}+y_{T_{i,j}+j-i}).
$$

Summing over all admissible configurations gives
$$
Z_\lambda(x\mid y)=
\sum_{T\in SSYT(\lambda)}
\prod_{(i,j)\in\lambda}(x_{T_{i,j}}+y_{T_{i,j}+j-i}).
$$

This is the tableau formula for the factorial Schur polynomial.