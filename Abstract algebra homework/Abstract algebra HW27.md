---
tags:
  - algebra
  - field-theory
---

___

>[!problem] Problem 1
>Let $[L:K]=d<\infty$. During the class we proved that $L/K$ being finite Galois implies that
>$$ L \otimes_K L \cong L^{\oplus d} $$
>as $K$-algebras. Now prove that the converse is true.

**Proof:**
For $\alpha\in L$ with minimal polynomial $f$, the subalgebra $L\otimes_K K(\alpha)\simeq L[x]/(f)$ is reduced. Since $f$ has a root in $L$, it cannot be inseparable (otherwise $(x-\alpha)^2\mid f$). Hence $L/K$ is separable.

By the [[Primitive element theorem and counterexample|primitive element theorem]], take $L=K(\alpha)$. Then $L[x]/(f)$ has $d$ maximal ideals, so $f$ has $d$ distinct linear factors over $L$. Thus $L$ is its splitting field.
___

>[!problem] Problem 2
>For a finite extension $L/K$, try to find a condition on $L\otimes_K L$ equivalent to normality.

**Proof:**
Use the first factor for the $L$-algebra structure. The condition is that every residue field at a maximal ideal is $L$ via this structure.

Indeed, any $K$-embedding $\sigma:L\to\bar L$ gives $a\otimes b\mapsto a\sigma(b)$ with image $L\sigma(L)$. Conversely, embed any such residue field into $\bar L$ over $L$. Restriction to the second factor gives just such a $\sigma$. Thus the condition says exactly that $\sigma(L)=L$ for all $\sigma$.

> [!note] Remark
>One variable need not suffice. In the last example of [[Primitive element theorem and counterexample]], $E\otimes_F E\simeq E[s,t]/(s^p,t^p)$, where $s,t$ are the differences of the two copies of the generators. The maximal ideal modulo its square has dimension $2$.
