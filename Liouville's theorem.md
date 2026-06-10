Let $f: \mathbb{C} \rightarrow \mathbb{C}$ be a function. Suppose $f$ is entire and bounded, then $f$ is constant.

Steps of proof:
1. Given $z_0 \in \mathbb{C}$ and $R>0$, derive $$|f'(z_0)| = |\frac{1}{2 \pi i}\int_{|\zeta-z_0|=R}\frac{f(\zeta)}{(\zeta-z_0)^2}d\zeta| \le \frac{M}{R}$$ by [[Cauchy's Integral Formula]], where $M>0$ is the upper bound of $|f|$.
2. Since $z_0, R$ are arbitrary, we get $f' \equiv 0$ and so $f$ is constant.