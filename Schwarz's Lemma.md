Let $f: \mathbb{D} \rightarrow \bar{\mathbb{D}}$ be holomorphic and $f(0)=0$. Then $\forall z \in \mathbb{D},|f(z)| \le |z|$ and $|f'(0)| \le 1$.
Moreover, if $|f(z_0)| = |z_0|$ for some $z_0 \in \mathbb{D} \setminus \{0\}$ or $|f'(0)| = 1$, then $f(z)=cz$ for some $|c|=1$.

Steps of proof:
1. Consider $$g(z)=\begin{cases}\frac{f(z)}{z}, 0<|z|<1 \\ f'(0), z=0\end{cases}$$
2. By [[Riemann Extension Theorem]], $g$ is holomorphic in $\mathbb{D}$.
3. Given $0<|z|=r<1$, since $|f(z)| \le 1$, $|g(z)| = \frac{|f(z)|}{r} \le \frac{1}{r}$.
4. By [[Maximum Modulus Principle]], $\forall |z| \le r, |g(z)| \le \frac{1}{r}$
5. Taking $r \rightarrow 1^-$, get $\forall z \in \mathbb{D}, |g(z)| \le 1$.

Moreover:
1. This shows that $|g|$ attains maximum in $\mathbb{D}$ and its maximum is $1$. So $\exists c \in \partial \mathbb{D}$ such that $\forall z \in \mathbb{D} \setminus \{0\}, f(z)=cz$.
2. By property of $f$, $f(0)=0=c \times 0$.