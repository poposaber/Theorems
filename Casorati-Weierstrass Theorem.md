Let $f$ be holomorphic. Then if $f$ has an essential singularity at $z_0$ and if $D^*$ is a deleted neighborhood of $z_0$, then $f(D^*)$ is dense in $\mathbb{C}$.

Steps of proof:
1. Suppose $f(D^*)$ is not dense in $\mathbb{C}$. Then $\exists w \in \mathbb{C}, \delta>0$ such that $\forall z \in D^*, |f(z)-w| \ge \delta$.
2. By [[Riemann Extension Theorem]], $g(z) := \frac{1}{f(z)-w}$ has a removable singularity at $z_0$.
3. Then $f(z)=w+\frac{1}{g(z)}$ has either a pole (case $g(z_0)=0$) or a removable singularity (case $g(z_0) \ne 0$).