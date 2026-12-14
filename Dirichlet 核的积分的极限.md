---
tags:
  - analysis
  - fourier-analysis
---

___

>[!question] 求Dirichlet 核的积分的极限
>求下列积分的极限 (允许无穷大).
>$$
>\lim_{n \to \infty} \int_{\delta}^{\pi} \left| \dfrac{\sin\left(\dfrac{2n+1}{2}t\right)}{\sin\left(\dfrac{1}{2}t\right)} \right|\, \mathrm{d}t
>$$
>其中 $\delta \in[0,2\pi]\setminus \{ \pi \}$.

让我们先回顾一下推广的 Riemann-Lebesgue 引理:

>[!theorem] 推广的 Riemann-Lebesgue 引理
>设 $g$ 是周期为 $T$ 的有界可测函数, 其均值为
>$$
>\overline{g}=\dfrac{1}{T}\int_{0}^{T}g(t)\,\mathrm{d}t,
>$$
>并且 $f \in L^{1}([a,b])$, 则
>$$
>\lim_{\lambda \rightarrow \infty} \int_{a}^{b} f(t) g(\lambda t) \, \mathrm{d}t = \overline{g} \int_{a}^{b} f(t) \, \mathrm{d}t.
>$$

先设 $0<\delta<2\pi$. 当 $\delta>\pi$ 时交换积分上下限再取负号. 应用到这个问题中, 则 $g(t)=|\sin{t}|,T=\pi,\overline{g}=\dfrac{2}{\pi},\lambda_{n}=\dfrac{2n+1}{2},f(t)=\dfrac{1}{\sin{\left( \dfrac{1}{2}t \right)}},[a,b]=[\min(\delta,\pi),\max(\delta,\pi)]$.
因此原积分存在, 且它的值为
$$
\overline{g} \int_{\delta}^{\pi} f(t) \, \mathrm{d}t=\dfrac{2}{\pi}\int_{\delta}^{\pi} \dfrac{1}{\sin{\left( \dfrac{1}{2}t \right) }} \, \mathrm{d}t=\dfrac{2}{\pi}\cdot \left.   \left( 2\ln{\tan{\dfrac{t}{4}}} \right) \right|_{t=\delta}^{\pi}=-\dfrac{4}{\pi}\cdot\ln{\tan{\dfrac{\delta}{4}}}
$$
综上我们有结论:
$$
\lim_{n \to \infty} \int_{\delta}^{\pi} \left| \dfrac{\sin\left(\dfrac{2n+1}{2}t\right)}{\sin\left(\dfrac{1}{2}t\right)} \right|\, \mathrm{d}t=-\dfrac{4}{\pi}\cdot\ln{\tan{\dfrac{\delta}{4}}}
$$
当 $\delta\to\pi^-$ 时, 令 $h=\pi-\delta$, 则
$$
\ln\tan\frac{\pi-h}{4}
=\ln\frac{1-\tan(h/4)}{1+\tan(h/4)}
\sim-\frac h2,\qquad \ln\frac{\pi}{\delta}\sim\frac h\pi.
$$
所以这个极限与 $2\ln(\pi/\delta)$ 等价.

> [!note] Remark
>当 $\delta=0$ 时, 对任意 $0<a<\pi$, 原积分都不小于从 $a$ 到 $\pi$ 的积分. 先令 $n\to\infty$, 再令 $a\to0^+$ 即得极限为 $+\infty$. 由 $t\mapsto 2\pi-t$ 的对称性, $\delta=2\pi$ 时极限为 $-\infty$.
>
>取 $g(t)=\cos t$ 或 $\sin t$ 就回到[[Decay rate of Fourier coefficients|傅里叶系数的衰减]].
