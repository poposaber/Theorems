Suppose $f: \Omega \rightarrow \hat{\mathbb{C}}$ be meromorphic in an open set $\Omega$ where $\Omega$ contains a circle $C$ and its interior.
If $f$ has no zeros and poles on $C$, then:
$$
\frac{1}{2 \pi i} \int_C \frac{f'(z)}{f(z)}dz=N_f(0)-N_f(\infty)
$$
where $N_f(0):=$ # of zeros of $f$ inside $C$ counting multiplicities and $N_f(\infty):=$ # of poles of $f$ inside $C$ counting multiplicities.

Steps of proof:
1. show that $\frac{(f_1f_2)'}{f_1f_2} = \frac{f_1'}{f_1} + \frac{f_2'}{f_2}$.
2. $f(z)=(z-z_0)^ng(z)$ if $z_0$ "has order $n$ at $f$ " ($n>0$ if $z_0$ is zero of order $n$ of $f$ and $n<0$ if $z_0$ is pole of order $-n$ of $f$) where $g$ is holomorphic and nowhere vanishing in an open neighborhood of $z_0$.
3. Get $$\frac{f'(z)}{f(z)}=\frac{n}{z-z_0}+\frac{g'(z)}{g(z)}$$and hence $\frac{f'}{f}$ has simple pole with residue $n$ at $z_0$.
4. By [[Cauchy's Residue Theorem]], $$\frac{1}{2 \pi i} \int_C \frac{f'(z)}{f(z)}dz=\sum_{\text{simple poles inside C}}Res\frac{f'}{f}=N_f(0)-N_f(\infty)$$