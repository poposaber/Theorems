
Let $\Omega \subseteq \mathbb{C}$ be open and $f: \Omega \rightarrow \mathbb{C}$ be holomorphic on $\Omega$. Let $\bar{D}_R(z_0) \subseteq \Omega$, then:
$$
\forall z \in D_R(z_0), f(z)=\sum_{n=0}^{\infty}a_n(z-z_0)^n
$$
where $a_n=\frac{f^{(n)}(z_0)}{n!}$ for $n \ge 0$.

Steps of proofs:
1. Observe $$\frac{1}{\zeta-z}=\frac{1}{\zeta-z_0}(\frac{1}{1-\frac{z-z_0}{\zeta-z_0}})=\frac{1}{\zeta-z_0}\sum_{n=0}^{\infty}(\frac{z-z_0}{\zeta-z_0})^n$$
2. By [[Cauchy's Integral Formula]], $$\begin{aligned}f(z) &= \frac{1}{2 \pi i} \int_C \frac{f(\zeta)}{\zeta - z}d\zeta \\ &= \sum_{n=0}^{\infty}(\frac{1}{2 \pi i}\int_C\frac{f(\zeta)}{(\zeta-z_0)^{n+1}}d\zeta)(z-z_0)^n \\ &= \sum_{n=0}^{\infty}\frac{f^{(n)}(z_0)}{n!}(z-z_0)^n\end{aligned}$$