Given a polynomial $p(z) = a_nz^n + ... + a_0$ with all $a_k \in \mathbb{C}$ and $a_n \ne 0$, then $p$ has a root in $\mathbb{C}$.
Equivalently, $p$ has $n$ roots in $\mathbb{C}$ counting multiplicity.

Steps of proof 1:
1. Suppose $p(z)$ has no root in $\mathbb{C}$, then $\frac{1}{p(z)}$ is entire in $\mathbb{C}$. Also, since $\lim_{z \rightarrow \infty}|p(z)|=\infty$,  $\frac{1}{p(z)}$ is bounded.
2. By [[Liouville's theorem]], $\frac{1}{p(z)}$ is constant, which is a contradiction.

Steps of proof 2:
1. Let $f(z):=a_nz^n$ and $g(z):=p(z)-f(z)$. 
2. Clearly, $\exists R>0$ such that $\forall z \in \bar{D}_R(0),|f(z)|>|g(z)|$.
3. By [[Rouche's Theorem]], $N_p(0)=N_f(0)=n$.

Steps of proof 3:
1. Since $\bar{\mathbb{D}}$ is compact, $\exists M>0, \forall z \in \bar{\mathbb{D}}, |p(z)| \le M$.
2. Since $\lim_{z \rightarrow \infty}|p(z)|=\infty$, $\exists R>0, \forall |z|>R, |p(z)|>M$.
3. Therefore, $|p|$ attains minimum at $D_{R+1}(0)$.
4. By [[Minimum Modulus Principle]], $p$ has a root in $D_{R+1}(0)$.