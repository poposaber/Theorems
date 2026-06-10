Let $\Omega \subseteq \mathbb{C}$ be holomorphically simply connected and $z_1, ..., z_n \in \Omega$ be distinct. Let $f: \Omega \setminus \{z_1, ..., z_n\} \rightarrow \mathbb{C}$ be holomorphic.  Let $\gamma$ be simply closed curve in $\Omega \setminus \{z_1, ..., z_n\}$ containing $\{z_1, ..., z_n\}$, then:
$$
\int_{\gamma} f(z)dz=\sum_{k=1}^n 2 \pi i Res_{z_k}f
$$
Steps of proof:
1. Define circle $C_k$ with negative orientation with center $z_k$.
2. Connecting those $C_k$ with outer curve $\gamma$ to form a new curve.
3. Integrate this new curve to get: $$\int_{\gamma}f(z)dz=\sum_{k=1}^{n}\int_{C_k}f(z)dz=2 \pi i \sum_{k=1}^{n} Res_{z_k}f$$ by [[Cauchy's Theorem]] for the first equality and [[Laurent's Theorem]] for the second equality.