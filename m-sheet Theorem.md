Let $f$ be holomorphic and non-constant in a region $\Omega \subseteq \mathbb{C}$. Let $z_0 \in \Omega$ and $w_0:=f(z_0)$. Suppose $z_0$ is a zero of order $m$ of $f(z)-w_0$, then: 

$\exists \epsilon, \delta>0, \forall w \in D_{\epsilon}^*(w_0), f(z)-w$ has exactly $m$ simple zeros in $D_{\delta}^*(z_0)$.

Steps of proof:
1. Since $z_0$ is isolated zero of $f(z)-w_0$ and $f$ is non-constant, $$\exists \delta>0, \forall z \in \bar{D}_{\delta}(z_0) \setminus \{z_0\}, f(z)-w_0 \ne 0 \land f'(z) \ne 0$$ that $f'(z) \ne 0$ is derived from [[Identity Theorem]].
2. Choose $\epsilon>0$ such that: $$\forall z \in \partial D_{\delta}(z_0), |f(z)-w_0|\ge \epsilon$$
3. Given $w_0 \in D_{\epsilon}^*(w_0)$, have: $$|w_0-w| < \epsilon \le |f(z)-w_0|$$ $\forall z \in \partial D_{\delta}(z_0)$.
4. By [[Rouche's Theorem]], $N_{f-w}(0)=m$.
5. Since $\frac{d}{dz}(f(z)-w) = f'(z) \ne 0$, $f(z)-w$ has $m$ simple zeros in $D_{\delta}^*(z_0)$.