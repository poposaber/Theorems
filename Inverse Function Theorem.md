Let $\Omega \subseteq \mathbb{C}$ be open and $f: \Omega \rightarrow \mathbb{C}$ be holomorphic. Let $z_0 \in \Omega$ and $w_0 := f(z_0)$. Then $f'(z_0) \ne 0 \iff \exists \delta>0, f:D_\delta (z_0) \rightarrow f(D_\delta (z_0))$ is bijective.
Moreover, $z_w:=f^{-1}(w)=\frac{1}{2 \pi i} \int_{|z-z_0|=\delta}\frac{\zeta f'(\zeta)}{f(\zeta)-w}d\zeta$.

Steps of proof:
($\Rightarrow$)
1. $z_0$ is a simple root of $f(z)-w_0$, by [[m-sheet Theorem]], $\exists \epsilon, \delta>0,\forall w \in D_{\epsilon}^*(w_0), f(z)-w$ has exactly $1$ simple zero in $D_{\delta}^*(z_0)$. Then we are done.

($\Leftarrow$)
1. Let $f'(z_0) = 0$, then we have $f(z)-w_0=(z-z_0)^mg(z)$ where $m \ge 2$ and $g$ is holomorphic near $z_0$ and $g(z_0) \ne 0$.
2. Hence, we have a function $h$ such that $$h(z)^m=g(z)$$ by [[Existence of log, power root of a function]].
3. Define $\phi(z)=(z-z_0)h(z)$, then $\phi(z_0)=0$ and $\phi'(z_0) = h(z_0) \ne 0$.
4. So by [[m-sheet Theorem]], $\phi(z)$ is injective near $z_0$, meaning that $\exists z_1 \ne z_2, \phi(z_1)=r$ and $\phi(z_2)=re^{i \frac{2 \pi}{m}}$ for small $r$.
5. This gives $f(z_1) = w_0+\phi(z_1)^m=w_0+\phi(z_2)^m=f(z_2)$ and so $f$ is not injective.

(Moreover)
1. Define $g(\zeta)=\frac{\zeta f'(\zeta)}{f(\zeta)-w}$.
2. Derive $Res_{z_w}g=z_w$.
3. By [[Cauchy's Residue Theorem]], $$z_w=\frac{1}{2 \pi i} \int_{|z-z_0|=\delta}g(\zeta)d\zeta$$