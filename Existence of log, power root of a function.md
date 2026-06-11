Let $\Omega$ be h.s.c domain.
If $f$ is a nowhere vanishing holomorphic function, then:
(a) $\exists g: \Omega \rightarrow \mathbb{C}, e^g \equiv f$
(b) $\forall n \ge 2, \exists h:  \Omega \rightarrow \mathbb{C}, h^n \equiv f$

Steps of proof:
(a)
1. Since $f$ is a nowhere vanishing, $\frac{f'}{f}$ is holomorphic in $\Omega$ and so has primitive, say $\tilde{g}$.
2. Define $G(z):=fe^{-\tilde{g}}$ and verify $G' \equiv 0$. Hence, $\exists z_0 \ne 0$ such that $G \equiv z_0$.
3. Since $\exists w_0, e^{w_0}=z_0$, we can take $w_0$ and define $g(z)=\tilde{g}(z)+w_0$ and show $\exp(g(z))=f$.

(b)
1. Given $n$, take $g$ from (a) and define $h(z):=\zeta_n^k\exp(\frac{1}{n}g)$ for some $k \in \{0, ..., n-1\}$, where $\zeta_n$ denotes the $n$-th root of unity.