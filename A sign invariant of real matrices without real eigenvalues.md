___
Consider the following elementary-looking problem, whose standard proof is far from elementary.

> [!problem] 1.1 Problem
> Let $A,B\in M_n(\mathbb R)$. Suppose that for every nonzero vector $v\in\mathbb R^n$, the vectors $v,Av,Bv$ are linearly independent. Prove that $4\mid n$.

When $4\mid n$, identify $\mathbb R^n$ with $\mathbb H^{n/4}$ and let $A,B,C$ be the operators of left multiplication by $i,j,k$, respectively. Then $v,Av,Bv,Cv$ are pairwise orthogonal for every nonzero $v$. Thus we can actually obtain four linearly independent vectors.

However, proving that the existence of such $A,B$ forces $4\mid n$ is much more difficult.

The standard proof uses characteristic classes, specifically the Stiefel–Whitney classes of the tangent bundle of real projective space.

By introducing a sign invariant, we shall give a more elementary proof using only linear algebra and basic continuity arguments.
___

Before introducing our sign invariant, we first make a few elementary deductions from the original problem:

The problem is equivalent to
$$
\det(xI+yA+zB)\neq0
$$
for every $(x,y,z)\neq(0,0,0)$.

Equivalently, for every $(y,z)\neq(0,0)$, the matrix $yA+zB$ has no real eigenvalues.

In particular, $A$ has no real eigenvalues, so $n$ must be even, thus let $n=2m$.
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
> $$J_A\in M_{2m}(\mathbb R),\quad J_A^2=-I,\quad J_{-A}=-J_A.$$
> Moreover, $A\mapsto J_A$ is continuous.

> [!lemma] Proposition 3.2
> If $J\in M_{2m}(\mathbb R)$ satisfies $J^2=-I$, then $J-J^t$ is an invertible skew-symmetric matrix.

**Proof:**
Clearly, $J-J^t$ is skew-symmetric. Since $J^2=-I$,
$$J-J^t=J(I+JJ^t).$$
As $I+JJ^t$ is positive definite and $J$ is invertible, $J-J^t$ is invertible.

> [!definition] 3.3 Sign Invariant
> Define
> $$\varepsilon:\Omega_{2m}\to\{\pm1\}$$
> by
> $$\varepsilon(A)=\operatorname{sgn}\operatorname{Pf}(J_A-J_A^t).$$
> Equivalently,
> $$\varepsilon(A)=\operatorname{sgn}\operatorname{Pf}\big(i(E_A-E_A^t)\big).$$
> By Lemma 3.2 and the identity $\operatorname{Pf}(M)^2=\det M$, this invariant is well-defined.

> [!theorem] 3.4 Properties of the Sign Invariant
> - $\varepsilon$ is continuous.
> - $\varepsilon(-A)=(-1)^m\varepsilon(A)$.

**Proof.**

Since $A\mapsto J_A$ is continuous and the Pfaffian is a polynomial in the matrix entries, the map
$$A\mapsto\operatorname{Pf}(J_A-J_A^t)$$
is continuous and nowhere vanishing. Hence $\varepsilon$ is continuous.

On the other hand, $J_{-A}=-J_A$. By the homogeneity of the Pfaffian,
$$\operatorname{Pf}(-M)=(-1)^m\operatorname{Pf}(M).$$
Therefore $\varepsilon(-A)=(-1)^m\varepsilon(A)$. $\square$

## 4. Application

> [!theorem] 4.1
> Let $A,B\in M_n(\mathbb R)$. If $v,Av,Bv$ are linearly independent for every nonzero vector $v\in\mathbb R^n$, then $4\mid n$.

**Proof.**

By Remark 1.2, $n=2m$ and $xA+yB\in\Omega_{2m}$ for every $(x,y)\neq(0,0)$.

Consider the continuous path
$$C:[0,\pi]\to\Omega_{2m},\quad t\mapsto\cos t\,A+\sin t\,B.$$

Since $\varepsilon$ is continuous and $\{\pm1\}$ is discrete, $\varepsilon\circ C$ must be constant. Thus
$$\varepsilon(A)=\varepsilon(-A)=(-1)^m\varepsilon(A).$$

Hence $m$ is even, and therefore $4\mid n$. $\square$

> [!corollary] 4.2 Real Closed Fields
> Theorem 4.1 holds over every real closed field.

**Proof.**

For each fixed $n$, the assertion of Theorem 4.1 is expressible as a first-order sentence in the language of ordered fields.

The result follows from the completeness of $\operatorname{RCF}$. $\square$

> [!remark] 4.3
> Alternatively, the entire construction can be carried out over an arbitrary real closed field. The resulting invariant $\varepsilon$ is continuous and semialgebraic.
>
> Replacing the trigonometric path by a piecewise linear path from $A$ to $B$ and then to $-A$, the proof follows from semialgebraic connectedness.

## 5. Further Properties

> [!proposition] 5.1 Orientation
> Let $z_1,\ldots,z_m$ be any basis of $V_+(A)$. Then
> $$\varepsilon(A)=\operatorname{sgn}\det(\operatorname{Re}z_1,\operatorname{Im}z_1,\ldots,\operatorname{Re}z_m,\operatorname{Im}z_m).$$
> In particular, for every $P\in\operatorname{GL}_{2m}(\mathbb R)$,
> $$\varepsilon(PAP^{-1})=\operatorname{sgn}(\det P)\varepsilon(A).$$

**Proof.**

Since $V_+(A)\oplus\overline{V_+(A)}=\mathbb C^{2m}$, the determinant above is nonzero.

A complex change of basis $Q\in\operatorname{GL}_m(\mathbb C)$ induces a real change of basis whose determinant is
$$\det Q\cdot\overline{\det Q}=|\det Q|^2>0.$$
Thus the sign is independent of the choice of basis.

Let
$$P_0=(\operatorname{Re}z_1,\operatorname{Im}z_1,\ldots,\operatorname{Re}z_m,\operatorname{Im}z_m).$$
Then $J_A=P_0J_0P_0^{-1}$, where
$$J_0=\operatorname{diag}\left(
\begin{pmatrix}0&1\\-1&0\end{pmatrix},
\ldots,
\begin{pmatrix}0&1\\-1&0\end{pmatrix}
\right).$$

Set $G=P_0^tP_0$. Then
$$P_0^t(J_A-J_A^t)P_0=GJ_0+J_0G.$$

For every positive definite $G$, the matrix $GJ_0+J_0G$ is invertible, since
$$GJ_0+J_0G=(G+J_0^tGJ_0)J_0.$$

By deforming $G$ to $I$ through positive definite matrices, we obtain
$$\operatorname{sgn}\operatorname{Pf}(GJ_0+J_0G)=\operatorname{sgn}\operatorname{Pf}(2J_0)=1.$$

The Pfaffian congruence identity
$$\operatorname{Pf}(P^tMP)=\det(P)\operatorname{Pf}(M)$$
therefore gives $\varepsilon(A)=\operatorname{sgn}\det P_0$.

The similarity transformation formula follows immediately. $\square$

> [!proposition] 5.2 Connected Components
> The space $\Omega_{2m}$ has exactly two path-connected components, distinguished by $\varepsilon$.

**Proof.**

Let
$$\mathcal J_{2m}=\{J\in M_{2m}(\mathbb R):J^2=-I\}$$
be the space of linear complex structures.

The map
$$H:\Omega_{2m}\times[0,1]\to\Omega_{2m},\quad H(A,t)=(1-t)A+tJ_A$$
defines a strong deformation retraction onto $\mathcal J_{2m}$.

Indeed, $A$ commutes with $J_A$, and the eigenvalues of $H(A,t)$ on $V_\pm(A)$ are of the form $(1-t)\lambda\pm ti$. Their imaginary parts remain nonzero throughout the deformation.

Moreover, $J_A=A$ whenever $A\in\mathcal J_{2m}$.

Every linear complex structure is conjugate to the standard complex structure, whose stabilizer is $\operatorname{GL}_m(\mathbb C)$. Hence
$$\mathcal J_{2m}\cong\operatorname{GL}_{2m}(\mathbb R)/\operatorname{GL}_m(\mathbb C).$$

Since $\operatorname{GL}_m(\mathbb C)$ is contained in $\operatorname{GL}_{2m}^+(\mathbb R)$, the quotient has exactly two path-connected components, distinguished by the induced orientation. By Proposition 5.1, these components are precisely the fibers of $\varepsilon$. $\square$

> [!remark] 5.3 Homotopy Type
> The space of linear complex structures deformation retracts onto the space of orthogonal complex structures. Consequently,
> $$\Omega_{2m}\simeq\operatorname{O}(2m)/\operatorname{U}(m).$$
> The invariant $\varepsilon$ can therefore be interpreted as the connected-component invariant of this homogeneous space.

## 6. Further Questions

> [!question] 6.1 Polynomial Realization
> Does there exist a polynomial $F_m\in\mathbb R[x_{11},\ldots,x_{2m,2m}]$ such that
> $$\operatorname{sgn}F_m(A)=\varepsilon(A)$$
> for every $A\in\Omega_{2m}$?

> [!question] 6.2 Hurwitz–Radon Function
> For an arbitrary field $K$, define
> $$r_K(n)=\max\{\dim_K W:W\leq M_n(K),\ W\setminus\{0\}\subseteq\operatorname{GL}_n(K)\}.$$
>
> For every real closed field $K$, it is known that $r_K(n)=\rho(n)$, where $\rho$ is the Hurwitz–Radon function given by
> $$\rho(2^{4a+b}u)=8a+2^b,$$
> with $u$ odd and $0\leq b\leq3$.
>
> Can this upper bound be established using algebraic or semialgebraic invariants analogous to $\varepsilon$, without invoking algebraic topology?

> [!question] 6.3 Ordered Fields
> Let $K$ be a formally real field and $X_K$ its space of orderings.
>
> Suppose $A\in M_{2m}(K)$ has no real eigenvalues over the real closure corresponding to any ordering $\alpha\in X_K$.
>
> What properties does the induced sign function
> $$\varepsilon_A:X_K\to\{\pm1\}$$
> satisfy? Can it be interpreted in terms of quadratic forms, signatures, or the Witt ring of $K$?

*References*
- J. F. Adams, P. D. Lax, R. S. Phillips, *On matrices whose real linear combinations are nonsingular*, Proceedings of the American Mathematical Society 16 (1965), 318–322.
