---
tags:
  - topology
  - algebraic-topology
  - fundamental-group
---

___

>[!definition] The Topology on Loop Spaces and Fundamental Groups
>
>Let $(X, x_0)$ and $(Y, y_0)$ be pointed topological spaces. We denote their loop spaces by $\Omega(X, x_0)$ and $\Omega(Y, y_0)$, both equipped with the **compact-open topology**.
>The fundamental groups are the quotient spaces $\pi_1(X, x_0) = \Omega(X, x_0)/\simeq$ and $\pi_1(Y, y_0) = \Omega(Y, y_0)/\simeq$, endowed with the corresponding quotient topologies induced by the compact-open topology.

___

>[!definition] Induced Maps on Loop Spaces
>
>Let $f: (X, x_0) \to (Y, y_0)$ be a continuous map. It induces a map on the level of loop spaces: $\hat{f}: \Omega(X, x_0) \to \Omega(Y, y_0)$ defined by
>$$
>\hat{f}(\gamma) = f \circ \gamma \text{ for any } \gamma \in \Omega(X, x_0).
>$$

**Key Property:** The map $\hat{f}$ is **continuous** in the compact-open topology.

**Reason:** Postcomposition with a continuous map is a continuous operation in the compact-open topology. More formally, for a subbasic open set $\langle K, V \rangle = \{ \alpha \in \Omega(Y, y_0) \mid \alpha(K) \subset V \}$ in $\Omega(Y, y_0)$, its preimage under $\hat{f}$ is $\hat{f}^{-1}(\langle K, V \rangle) = \langle K, f^{-1}(V) \rangle$, which is open in $\Omega(X, x_0)$.
___

>[!definition] Induced Homomorphisms on Fundamental Groups
>The map $\hat{f}$ descends to a well-defined group homomorphism on the homotopy classes: $f_*: \pi_1(X, x_0) \to \pi_1(Y, y_0)$ defined by
>$$f_*([\gamma]) = [f \circ \gamma] = [\hat{f}(\gamma)].$$

>[!theorem] Continuity of $f_*$
>The induced homomorphism $f_*$ is continuous with respect to the compact-open (quotient) topologies on the fundamental groups.

**Proof Sketch:** Consider the commutative diagram:
$$
\begin{array}{ccc}
\Omega(X, x_0) & \xrightarrow{\hat{f}} & \Omega(Y, y_0) \\
q_X \downarrow & & \downarrow q_Y \\
\pi_1(X, x_0) & \xrightarrow{f_*} & \pi_1(Y, y_0)
\end{array}
$$
where $q_X$ and $q_Y$ are the quotient maps. Since $\hat{f}$ is continuous and $q_X$ is a quotient map and $q_Y$ is continuous, the map $f_*$ is continuous. (If $h \circ q$ is continuous and $q$ is a quotient map, then $h$ is continuous; apply this with $h = f_*$ and $q = q_X$, noting that $f_* \circ q_X = q_Y \circ \hat{f}$).

> [!note] Remark
>This gives a functor to quasitopological groups. Inversion and translations descend from continuous maps on loops. Joint continuity of multiplication is a separate question.

___

>[!problem] The Product of Loop Spaces
>For two spaces $X$ and $Y$, consider the product space $X \times Y$. There is a natural map between loop spaces:
>$$\Psi: \Omega(X, x_0) \times \Omega(Y, y_0) \to \Omega(X \times Y, (x_0, y_0))$$
>defined by $$\Psi(\gamma, \eta)(t) = (\gamma(t), \eta(t)).$$
>
>The map $\Psi$ is a **homeomorphism** when the domain has the product topology (of the compact-open topologies) and the codomain has the compact-open topology.

**Reason:** The compact-open topology on a mapping space $Z^I$ respects products nicely: $(X \times Y)^I$ is homeomorphic to $X^I \times Y^I$ with the product topology. The map $\Psi$ provides this explicit identification for the subspace of loops.
___

>[!problem] The Product of Fundamental Groups
>Passing to homotopy classes, the homeomorphism $\Psi$ induces a group isomorphism on the fundamental groups:
>$$\psi: \pi_1(X, x_0) \times \pi_1(Y, y_0) \to \pi_1(X \times Y, (x_0, y_0))$$
>defined by
>$$\psi([\gamma], [\eta]) = [(\gamma, \eta)]\text{ where }(\gamma, \eta)(t) = (\gamma(t), \eta(t)).$$
>
>Algebraically, this is the standard isomorphism: $\pi_1(X \times Y) \cong \pi_1(X) \times \pi_1(Y)$.

>[!failure]
>**The Topological Problem:** While $\Psi$ is a homeomorphism of loop spaces, the induced map $\psi$ on the quotients is **not a homeomorphism** in general.
>
>**Which direction is continuous?** The two projections induce continuous maps. Together they give $\psi^{-1}$. Thus the quotient topology on $\pi_1(X\times Y)$ is at least as fine as the product topology under this identification.
>
>For the other direction, $\psi\circ(q_X\times q_Y)=q_{X\times Y}\circ\Psi$ is continuous, but $q_X\times q_Y$ need not be a quotient map.

> [!note] Remark
>Take $X=Y$ to be the Hawaiian earring, with base point the common point of the circles. By [Fabel’s example](https://arxiv.org/abs/0909.3086), $q_X\times q_X$ is not a quotient map. Since $q_{X\times X}\circ\Psi$ is quotient, $\psi$ cannot be a homeomorphism.
>
>The countable CW wedge of circles is different. Its fundamental group with the quotient topology is discrete, so it does not give this counterexample.
