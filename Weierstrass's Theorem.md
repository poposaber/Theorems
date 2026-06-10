Let $\{f_n\}_{n=1}^{\infty}$ be sequence of holomorphic functions in open set $\Omega \subset \mathbb{C}$. If $f_n \rightarrow f$ uniformly on every compact subset of $\Omega$, then: 
(1) $f$ is holomorphic in $\Omega$.
(2) $f_n' \rightarrow f'$ uniformly on every compact subset of $\Omega$.

Steps of proof:
(1):
1. Clearly, $f \in C^0(\Omega)$.
2. For all Lipschitz rectangle $R$ in $\Omega$, $$\int_{\partial R}f(z)dz=\int_{\partial R}\lim_{n \rightarrow \infty}f_n(z)dz=\lim_{n \rightarrow \infty}\int_{\partial R}f_n(z)dz=0$$
3. By [[Morera's Theorem]], $f$ is holomorphic in $\Omega$.

(2):
1. Given $z_0 \in K$, take $\delta$ from openness of $\Omega$ and show $$\sup_{z \in D_{\frac{\delta}{2}}(z_0)}|f_n'(z)-f'(z)| \le M \sup_{\partial D_{\delta}(z_0)}|f_n-f|$$ for some $M>0$.
2. Choose $N_{z_0} \in \mathbb{N}$ such that RHS $<\epsilon$.
3. Since $K$ is compact, choose $N=\max\{N_{w_0}, ..., N_{w_k}\}$.