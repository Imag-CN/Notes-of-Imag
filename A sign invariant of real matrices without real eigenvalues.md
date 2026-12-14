---
tags:
  - algebra
  - linear-algebra
  - real-matrices
---

___
Consider the following elementary-looking problem, whose standard proof is far from elementary.

> [!problem] 1.1 Problem
> Let $A,B\in M_n(\mathbb R)$. Suppose that for every nonzero vector $v\in\mathbb R^n$, the vectors $v,Av,Bv$ are linearly independent. Prove that $4\mid n$.

When $4\mid n$, identify $\mathbb R^n$ with $\mathbb H^{n/4}$ and let $A,B,C$ be the operators of left multiplication by $i,j,k$, respectively. Then $v,Av,Bv,Cv$ are pairwise orthogonal for every nonzero $v$. Thus we can actually obtain four linearly independent vectors.

However, proving that the existence of such $A,B$ forces $4\mid n$ is much more difficult.

The standard proof uses characteristic classes, specifically the Stiefel–Whitney classes of the tangent bundle of real projective space.

By introducing a sign invariant, we shall give a more elementary proof using only linear algebra and basic continuity arguments.
___

> [!definition] Definition 2.1 (Spectral Projection)
> Denote the space of real matrices without real eigenvalues by
> $$\Omega_{2m}=\{A\in M_{2m}(\mathbb R):\operatorname{Spec}(A)\cap\mathbb R=\varnothing\}.$$
> For $A\in\Omega_{2m}$, let $V_+(A)$ and $V_-(A)$ be the direct sums of the generalized eigenspaces corresponding to eigenvalues with positive and negative imaginary parts, respectively.
>
> Then
> $$\mathbb C^{2m}=V_+(A)\oplus V_-(A),\quad V_-(A)=\overline{V_+(A)}.$$
> Define $E_A$ to be the projection onto $V_+(A)$ along $V_-(A)$.

> [!proposition] Proposition 2.2
> For every $A\in\Omega_{2m}$,
> $$
> E_A^2=E_A,\quad \overline{E_A}=I-E_A,\quad E_{-A}=I-E_A.
> $$
> Moreover, the map $A\mapsto E_A$ is continuous.

**Proof:**
The first three identities follow directly from the definition.

Factor the characteristic polynomial uniquely as
$$\chi_A=f_A\overline{f_A},$$
where $f_A$ is monic and all its roots have positive imaginary parts.

By the continuous dependence of polynomial roots on their coefficients, counted with multiplicity, the map $A\mapsto f_A$ is continuous.

Since $f_A$ and $\overline{f_A}$ are relatively prime, there exist unique polynomials $u_A,v_A$ of degree less than $m$ satisfying
$$u_Af_A+v_A\overline{f_A}=1.$$
It follows that
$$E_A=v_A(A)\overline{f_A}(A).$$

The Bézout identity can be regarded as a linear system in the coefficients of $u_A,v_A$. Its coefficient matrix is a Sylvester matrix, whose determinant is, up to sign,
$$\operatorname{Res}(f_A,\overline{f_A})\neq0.$$

By Cramer's rule, the coefficients of $u_A,v_A$ depend continuously on those of $f_A$. Hence $A\mapsto E_A$ is continuous.
___

> [!definition] Definition 3.1 (Associated Complex Structure)
> For every $A\in\Omega_{2m}$, define
> $$
> J_A=i(2E_A-I).
> $$
> By Proposition 2.2,
> $$
> J_A\in M_{2m}(\mathbb R),\quad J_A^2=-I,\quad J_{-A}=-J_A.
> $$
> Moreover, $A\mapsto J_A$ is continuous.
> 
> Thus every element in $\Omega_{{2m}}$ induces a complex structure. 

> [!lemma] Proposition 3.2
> If $J\in M_{2m}(\mathbb R)$ satisfies $J^2=-I$, then $J-J^t$ is an invertible skew-symmetric matrix.

**Proof:**
Clearly, $J-J^t$ is skew-symmetric. Since $J^2=-I$,
$$J-J^t=J(I+JJ^t).$$
As $I+JJ^t$ is positive definite and $J$ is invertible, $J-J^t$ is invertible.

> [!definition] Definition 3.3 (Sign Invariant)
> Define
> $$\varepsilon:\Omega_{2m}\to\{\pm1\}$$
> by
> $$\varepsilon(A)=\operatorname{sgn}\operatorname{Pf}(J_A-J_A^t).$$
> Equivalently,
> $$\varepsilon(A)=\operatorname{sgn}\operatorname{Pf}\big(i(E_A-E_A^t)\big).$$
> By Proposition 3.2 and the identity $\operatorname{Pf}(M)^2=\det M$, this invariant is well-defined.

> [!theorem] Proposition 3.4
> - $\varepsilon$ is continuous.
> - $\varepsilon(-A)=(-1)^m\varepsilon(A)$.

**Proof:**
Since $A\mapsto J_A$ is continuous and the Pfaffian is a polynomial in the matrix entries, the map
$$A\mapsto\operatorname{Pf}(J_A-J_A^t)$$
is continuous and nowhere vanishing. Hence $\varepsilon$ is continuous.

On the other hand, $J_{-A}=-J_A$. By the homogeneity of the Pfaffian,
$$\operatorname{Pf}(-M)=(-1)^m\operatorname{Pf}(M).$$
Therefore $\varepsilon(-A)=(-1)^m\varepsilon(A)$.
___
We now return to the original problem.

**Proof of 1.1:**
The condition is equivalent to
$$
\det(xI+yA+zB)\neq0
$$
for every $(x,y,z)\neq(0,0,0)$.

Equivalently, for every $(y,z)\neq(0,0)$, the matrix $yA+zB$ has no real eigenvalues.

In particular, $A$ has no real eigenvalues, so $n$ must be even. Write $n=2m$. Then $yA+zB\in\Omega_{2m}$ for every $(y,z)\neq(0,0)$.

Consider the continuous path
$$
C:[0,\pi]\to\Omega_{2m},\quad t\mapsto\cos t\,A+\sin t\,B.
$$

Since $\varepsilon$ is continuous and $\{\pm1\}$ is discrete, $\varepsilon\circ C$ must be constant. Thus
$$
\varepsilon(A)=\varepsilon(-A)=(-1)^m\varepsilon(A).
$$

Hence $m$ is even, and therefore $4\mid n$. 

> [!corollary] Corollary 4.1
>The conclusion of Problem 1.1 remains valid over every real closed field.|

**Proof:**
For each fixed $n$, the assertion of Problem 1.1 is expressible as a first-order sentence in the language of ordered fields.

The result follows from the completeness of $\operatorname{RCF}$.

> [!note] Remark 4.2
> Alternatively, the entire construction can be carried out over an arbitrary real closed field. The resulting invariant $\varepsilon$ is continuous and semialgebraic.
>
> Replacing the trigonometric path by a piecewise linear path from $A$ to $B$ and then to $-A$, the proof follows from semialgebraic connectedness.

___
This sign invariant has some further properties.

> [!proposition] Proposition 5.1 (Orientation)
> Let $z_1,\ldots,z_m$ be any basis of $V_+(A)$. Then
> $$
>\varepsilon(A)=\operatorname{sgn}\det(\operatorname{Re}z_1,\operatorname{Im}z_1,\ldots,\operatorname{Re}z_m,\operatorname{Im}z_m).
>$$
> In particular, for every $P\in\operatorname{GL}_{2m}(\mathbb R)$,
>$$
>\varepsilon(PAP^{-1})=\operatorname{sgn}(\det P)\varepsilon(A).
>$$

**Proof:**
Since $V_+(A)\oplus\overline{V_+(A)}=\mathbb C^{2m}$, the determinant is nonzero. Moreover, a complex change of basis $Q$ induces a real change of basis with determinant $|\det Q|^2>0$. Hence its sign is independent of the choice of basis.

Let
$$P=(\operatorname{Re}z_1,\operatorname{Im}z_1,\ldots,\operatorname{Re}z_m,\operatorname{Im}z_m).$$
Then $J_A=PJ_0P^{-1}$, where
$$J_0=\operatorname{diag}\left(
\begin{pmatrix}0&1\\-1&0\end{pmatrix},
\ldots,
\begin{pmatrix}0&1\\-1&0\end{pmatrix}
\right).$$

Set $G=P^tP$ and $D=G+J_0^tGJ_0$. Then
$$P^t(J_A-J_A^t)P=DJ_0.$$

Since $D$ is positive definite and commutes with $J_0$, so does $D^{1/2}$. Hence
$$DJ_0=D^{1/2}J_0D^{1/2}.$$

By the Pfaffian congruence identity,
$$\det(P)\operatorname{Pf}(J_A-J_A^t)
=\det(D^{1/2})\operatorname{Pf}(J_0)>0.$$

Therefore $\varepsilon(A)=\operatorname{sgn}\det P$.

The similarity transformation formula follows immediately.

> [!proposition] 5.2 Connected Components
> The space $\Omega_{2m}$ has exactly two path-connected components, distinguished by $\varepsilon$.

**Proof:**
Let
$$
\mathcal J_{2m}=\{J\in M_{2m}(\mathbb R):J^2=-I\}
$$
be the space of linear complex structures.

The map
$$
H:\Omega_{2m}\times[0,1]\to\Omega_{2m},\quad H(A,t)=(1-t)A+tJ_A
$$
defines a strong deformation retraction onto $\mathcal J_{2m}$.

Indeed, $A$ commutes with $J_A$, and the eigenvalues of $H(A,t)$ on $V_\pm(A)$ are of the form $(1-t)\lambda\pm ti$. Their imaginary parts remain nonzero throughout the deformation.

Moreover, $J_A=A$ whenever $A\in\mathcal J_{2m}$.

Every linear complex structure is conjugate to the standard complex structure, whose stabilizer is $\operatorname{GL}_m(\mathbb C)$. Hence
$$
\mathcal J_{2m}\cong\operatorname{GL}_{2m}(\mathbb R)/\operatorname{GL}_m(\mathbb C).
$$

Since $\operatorname{GL}_{2m}(\mathbb R)$ has exactly two path-connected components and $\operatorname{GL}_m(\mathbb C)$ is contained in $\operatorname{GL}_{2m}^+(\mathbb R)$, the quotient also has exactly two path-connected components, distinguished by the induced orientation. By Proposition 5.1, these components are precisely the fibers of $\varepsilon$.

> [!note] Remark · 5.3 Homotopy Type
> The space of linear complex structures deformation retracts onto the space of orthogonal complex structures. Consequently,
> $$\Omega_{2m}\simeq\operatorname{O}(2m)/\operatorname{U}(m).$$
> The invariant $\varepsilon$ can therefore be interpreted as the connected-component invariant of this homogeneous space.

**Proof:**
For $J\in\mathcal J_{2m}$, set $G_J=I+J^tJ$. Then $G_J$ is positive definite and $J^tG_JJ=G_J$.

Define
$$H(J,t)=G_J^{t/2}JG_J^{-t/2}.$$

Clearly, $H(J,t)^2=-I$. Moreover, $H(J,1)$ is orthogonal. If $J$ is already orthogonal, then $G_J=2I$, so $H(J,t)=J$ for every $t$.

Thus $H$ defines a strong deformation retraction onto the space of orthogonal complex structures, which is homeomorphic to $\operatorname{O}(2m)/\operatorname{U}(m)$.
___
By dropping the sign function in the definition of $\varepsilon$ and introducing a normalization factor, we obtain a geometric refinement of the sign invariant.

> [!definition] Definition 6.1 (Geometric Invariant)
> For every $A\in\Omega_{2m}$, define
> $$\eta(A)=2^{-m}\operatorname{Pf}(J_A-J_A^t)=\operatorname{Pf}\big(i(E_A-E_A^t)\big).$$
> In particular, $\varepsilon(A)=\operatorname{sgn}\eta(A)$.

> [!proposition] Proposition 6.2
> The invariant $\eta$ satisfies the following properties:
> - $\eta$ is continuous and nowhere vanishing.
> - $\eta(-A)=(-1)^m\eta(A)$.
> - For every $P\in\operatorname{O}(2m)$,
> $$\eta(PAP^{-1})=\det(P)\eta(A).$$
> - $|\eta(A)|\geq1$, with equality if and only if $J_A$ is an orthogonal complex structure.

**Proof:**
The first two properties follow directly from Proposition 3.4 and its proof.

For every orthogonal matrix $P$, we have $J_{PAP^{-1}}=PJ_AP^t$. Hence the third property follows from the Pfaffian congruence identity.

For the last property, recall that
$$J_A-J_A^t=J_A(I+J_AJ_A^t).$$
Since $\det J_A=1$, we obtain
$$|\eta(A)|=2^{-m}\sqrt{\det(I+J_AJ_A^t)}.$$

As $J_A^{-1}=-J_A$, the singular values of $J_A$ occur in reciprocal pairs, say $s_1,s_1^{-1},\ldots,s_m,s_m^{-1}$. Therefore
$$|\eta(A)|=\prod_{k=1}^m\frac{s_k+s_k^{-1}}{2}\geq1.$$

Equality holds if and only if $s_k=1$ for every $k$, or equivalently, $J_A^tJ_A=I$.

> [!note] Remark 6.3 (Geometric Interpretation)
> Define the alternating bilinear form
> $$\omega_A(u,v)=\frac12\langle u,(J_A-J_A^t)v\rangle.$$
> Since $J_A-J_A^t$ is invertible, $\omega_A$ is a symplectic form. By the exterior algebra interpretation of the Pfaffian,
> $$\frac{1}{m!}\omega_A^{\wedge m}=\eta(A)\operatorname{vol}_{\mathbb R^{2m}}.$$
> Thus $\eta(A)$ is the ratio of the induced symplectic volume form to the standard Euclidean volume form.
>
> Its sign records the orientation of the associated complex structure, while its absolute value measures its deviation from orthogonality.
>
> In particular, the restriction of $|\eta|$ to $\mathcal J_{2m}$ attains its minimum precisely on the space of orthogonal complex structures $\operatorname{O}(2m)/\operatorname{U}(m)$.

> [!note] Remark 6.4
> The essential difference between $\varepsilon$ and $\eta$ is that the former is a topological invariant, while the latter is a metric-dependent geometric quantity.
>
> The invariant $\varepsilon$ depends only on the orientation induced by the associated complex structure, whereas $\eta$ also depends on the choice of Euclidean inner product. This explains why the transformation law for $\varepsilon$ holds under arbitrary similarity transformations, while that for $\eta$ holds under orthogonal similarity transformations.
>
> In this sense, $\eta$ refines $\varepsilon$ by incorporating continuous geometric information in addition to discrete topological information.

___
We conclude with several related questions.

> [!question] 7.1 Polynomial Realization
> Does there exist a polynomial $F_m\in\mathbb R[x_{11},\ldots,x_{2m,2m}]$ such that
> $$\operatorname{sgn}F_m(A)=\varepsilon(A)$$
> for every $A\in\Omega_{2m}$?

For $m=1$, the answer is affirmative. Let
$$A=\begin{pmatrix}a&b\\c&d\end{pmatrix}\in\Omega_2.$$
Since $A$ has no real eigenvalues, $(a-d)^2+4bc<0$. Moreover,
$$J_A=\frac{2A-\operatorname{tr}(A)I}{\sqrt{-((a-d)^2+4bc)}}.$$
Hence
$$\varepsilon(A)=\operatorname{sgn}(b-c).$$
Thus we may take $F_1(A)=b-c$.

The question is whether such a polynomial exists for $m\geq2$.

> [!question] 7.2 Hurwitz–Radon Function
> For an arbitrary field $K$, define
> $$
> r_K(n)=\max\{\dim_K W:W\leq M_n(K),\ W\setminus\{0\}\subseteq\operatorname{GL}_n(K)\}.
> $$
>
> For every real closed field $K$, it is known that $r_K(n)=\rho(n)$, where $\rho$ is the Hurwitz–Radon function given by
> $$\rho(2^{4a+b}u)=8a+2^b,$$
> with $u$ odd and $0\leq b\leq3$.
>
> Can this upper bound be established using algebraic or semialgebraic invariants analogous to $\varepsilon$, without invoking algebraic topology?

> [!question] 7.3 Ordered Fields
> Let $K$ be a formally real field and $X_K$ its space of orderings.
>
> Suppose $A\in M_{2m}(K)$ has no real eigenvalues over the real closure corresponding to any ordering $\alpha\in X_K$.
>
> What properties does the induced sign function
> $$\varepsilon_A:X_K\to\{\pm1\}$$
> satisfy? Can it be interpreted in terms of quadratic forms, signatures, or the Witt ring of $K$?

> [!question] 7.4 Higher Homotopy Invariants
> The sign invariant $\varepsilon$ completely detects the path-connected components of $\Omega_{2m}$.
>
> Can one construct analogous explicit invariants for continuous families of matrices
> $$A:S^k\to\Omega_{2m}$$
> that detect their higher homotopy classes?
>
> In particular, can such invariants be expressed directly in terms of the spectral projections $E_A$, without passing through the homogeneous space $\operatorname{O}(2m)/\operatorname{U}(m)$?

> [!question] 7.5 Equivariant Homotopy and Nonsingular Matrix Spaces
> Suppose that $A_1,\ldots,A_r\in M_{2m}(\mathbb R)$ are such that $v,A_1v,\ldots,A_rv$ are linearly independent for every nonzero $v$.
>
> Then the map
> $$\Phi:S^{r-1}\to\Omega_{2m},\quad x\mapsto\sum_{j=1}^r x_jA_j$$
> satisfies $\Phi(-x)=-\Phi(x)$.
>
> Can higher equivariant homotopy invariants of $\Omega_{2m}$ provide obstructions to the existence of such maps? To what extent can these obstructions recover the Hurwitz–Radon bound?

*References*
- J. F. Adams, P. D. Lax, R. S. Phillips, *On matrices whose real linear combinations are nonsingular*, Proceedings of the American Mathematical Society 16 (1965), 318–322.

%%
> 设 $A,B\in M_n(\mathbb R)$, 若对任意非零向量 $v\in\mathbb R^n$, $v,Av,Bv$ 线性无关, 则 $4\mid n$.

**证明:** 题设等价于对任意 $(x,y)\neq(0,0)$, 矩阵 $xA+yB$ 无实特征值. 特别地, $n$ 为偶数, 记 $n=2m$.

记 $\Omega$ 为所有无实特征值的 $2m$ 阶实矩阵构成的集合. 对任意 $M\in\Omega$, 将特征多项式分解为 $\chi_M=f_M\overline{f_M}$, 其中 $f_M$ 为首一多项式且其根均位于复平面上半平面. 由多项式根的连续性, $f_M$ 连续依赖于 $M$.

由于 $f_M,\overline{f_M}$ 互素, 存在唯一的次数小于 $m$ 的多项式 $u_M,v_M$ 满足 $u_Mf_M+v_M\overline{f_M}=1$. 由克拉默法则, $u_M,v_M$ 连续依赖于 $M$. 令 $E_M=v_M(M)\overline{f_M}(M)$, 由 Cayley–Hamilton 定理及上述恒等式可得
$$E_M^2=E_M,\quad\overline{E_M}=E_{-M}=I-E_M.$$

令 $J_M=i(2E_M-I)$, 则 $J_M$ 为连续依赖于 $M$ 的实矩阵, 且 $J_M^2=-I,\ J_{-M}=-J_M$. 注意到
$$J_M-J_M^t=J_M(I+J_MJ_M^t),$$
右侧两因子均可逆, 故 $J_M-J_M^t$ 为可逆反对称矩阵.

定义 $\eta(M)=\operatorname{Pf}(J_M-J_M^t)$. 由 Pfaffian 的基本性质 $\operatorname{Pf}(S)^2=\det S$ 及 $\operatorname{Pf}(-S)=(-1)^m\operatorname{Pf}(S)$, 可知 $\eta$ 为处处非零的连续实值函数, 且 $\eta(-M)=(-1)^m\eta(M)$.

由题设, $M(t)=A\cos t+B\sin t\in\Omega$ 对所有 $t\in[0,\pi]$ 成立. 若 $m$ 为奇数, 则 $\eta(M(0))=\eta(A)$ 与 $\eta(M(\pi))=-\eta(A)$ 异号, 由介值定理, $\eta(M(t))$ 必在某处为零, 矛盾. 故 $m$ 为偶数, 即 $4\mid n$. $\square$
%%