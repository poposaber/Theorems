Suppose $f: \Omega \rightarrow \mathbb{C}$ is holomorphic in a region $\Omega$. Let $\{w_k\}_{k=1}^\infty \subseteq \Omega$ be a sequence of distinct points with $\lim_{k \rightarrow \infty}w_k=z_0 \in \Omega$. Suppose $\forall k \in \mathbb{N}, f(w_k)=0$, then $f \equiv 0$ on $\Omega$.

Steps of proof:
1. Define $A:=f^{-1}(\{0\})$ and show that $\forall z \in acc(A), \exists \delta>0, f|_{D_\delta(z)} \equiv 0$ by [[Taylor Expansion]] and proof by contradiction. (Hint: $0=f(w_k)=a_m(w_k-z_0)^m[1+g(w_k-z_0)] \ne 0$)
2. Define $U:=int(A)$, we have $U$ is open by definition, nonempty by plugging $z=z_0$ at statement in 1., and closed by exactly the statement in 1.
3. By connectedness argument, $A \supseteq U = \Omega$ and so $A = \Omega$.