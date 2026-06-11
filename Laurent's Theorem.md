Let $0 \le r < R \le \infty$ and $f: D_R(z_0) \setminus \overline{D_r(z_0)} \rightarrow \mathbb{C}$ be holomorphic. Then $f$ has a Laurent series expansion: 
$$
f(z) = \sum_{n=-\infty}^{\infty}{a_n(z-z_0)^n}
$$
on $D_R(z_0) \setminus D_r(z_0)$.
And $\forall n \in \mathbb{Z}$, $\forall \rho \in (r, R)$, 
$$
a_n = \frac{1}{2 \pi i} \int_{|z-z_0|=\rho} \frac{f(\zeta)}{(\zeta - z_0)^{n+1}}d\zeta
$$
Steps of proof using [[Cauchy's Integral Formula]]
