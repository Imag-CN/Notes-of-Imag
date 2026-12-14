---
tags:
  - algebra
  - linear-algebra
  - matrix-factorization
---

___
It follows immediately from the Jordan canonical form theorem that every square matrix over an algebraically closed field is the product of an invertible symmetric matrix and a symmetric matrix. We shall prove that this property holds over an arbitrary field.

> [!theorem]
> Let $K$ be an arbitrary field. For every $A\in M_n(K)$, there exist symmetric matrices $S,T\in M_n(K)$ with $S$ invertible such that $A=ST$.

The following conditions are equivalent:

(1) $A$ is the product of an invertible symmetric matrix and a symmetric matrix.
(2) There exists an invertible symmetric matrix $B$ such that $BA=A^tB$.
(3) There exists a nondegenerate symmetric bilinear form $g$ with respect to which $A$ is self-adjoint.

The equivalence between (1) and (2) is obvious. The equivalence between (2) and (3) follows by taking $B$ to be the Gram matrix of $g$ with respect to the original basis.

We shall prove the third condition.

**Proof:**
Regard $V=K^n$ as a $K[x]$-module, where $x$ acts by $A$. By the structure theorem for finitely generated torsion modules over a PID,
$$
V\cong\bigoplus_{j=1}^r K[x]/(f_j).
$$
By taking orthogonal direct sums, it suffices to consider the case $r=1$.

Let $f\in K[x]$ be a monic polynomial of degree $d$, and let $R=K[x]/(f)$. Define the linear functional
$$
\lambda:R\to K,\quad \sum_{j=0}^{d-1}a_jx^j\mapsto a_{d-1}.
$$
Then
$$
g(u,v)=\lambda(uv)
$$
is a nondegenerate symmetric bilinear form with respect to which multiplication by $x$ is self-adjoint:

- By commutativity, $g$ is symmetric.
- For any nonzero $u\in R$, let $k$ be the degree of its canonical representative. Taking $v=x^{d-1-k}$ gives $g(u,v)\neq0$. Hence $g$ is nondegenerate.
- Since $g(xu,v)=\lambda(xuv)=g(u,xv)$, multiplication by $x$ is self-adjoint.

This completes the proof.
___

The structure theorem for finitely generated torsion modules over a PID can be interpreted here as the rational canonical form theorem. Viewed from this perspective, our construction of the symmetric bilinear form yields an explicit matrix construction, thereby providing a direct proof:

> [!proposition]
> Let $f(x)=x^d+a_{d-1}x^{d-1}+\cdots+a_0$, with companion matrix
> $$
> C_f=\begin{pmatrix}
> 0&0&\cdots&0&-a_0\\
> 1&0&\cdots&0&-a_1\\
> 0&1&\cdots&0&-a_2\\
> \vdots&\vdots&\ddots&\vdots&\vdots\\
> 0&0&\cdots&1&-a_{d-1}
> \end{pmatrix}.
> $$
> Define the symmetric Hankel matrix
> $$
> H_f=\begin{pmatrix}
> a_1&a_2&\cdots&a_{d-1}&1\\
> a_2&a_3&\cdots&1&0\\
> \vdots&\vdots&⋰&\vdots&\vdots\\
> a_{d-1}&1&\cdots&0&0\\
> 1&0&\cdots&0&0
> \end{pmatrix}.
> $$
> Then
> $$
> C_fH_f=H_fC_f^t,\quad \det H_f=(-1)^{\frac{d(d-1)}2}.
> $$
> In particular, $C_f=H_f(H_f^{-1}C_f)$ is a symmetric factorization.
> 
> In fact, $H_f^{-1}$ is precisely the Gram matrix of the bilinear form constructed above with respect to the cyclic basis $1,x,\ldots,x^{d-1}$.

The identities follow by direct computation.

More generally, let $A=PCP^{-1}$ be a rational canonical form decomposition, where
$$
C=\operatorname{diag}(C_{f_1},\ldots,C_{f_r}).
$$
Set $H=\operatorname{diag}(H_{f_1},\ldots,H_{f_r})$. Then
$$
A=(PHP^t)(P^{-t}H^{-1}CP^{-1})
$$
is the desired symmetric factorization.

> [!note] Remark
> The construction is independent of the characteristic, perfectness, or algebraic closedness of $K$. In particular, it remains valid in characteristic $2$.
>
> The underlying algebraic fact is that $K[x]/(f)$ is a commutative Frobenius algebra.
