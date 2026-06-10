Let $f$, $g$ be holomorphic in an open set containing circle $C$ and its interior.
Suppose
$$
\forall z \in C, |f(z)|>|g(z)|
$$
then: 
$$
N_f(0)=N_{f+g}(0)
$$
Steps of proof:
1. Define $f_t:=f+tg$ and show $\forall t, z, |f_t(z)|>0$ by triangular inequality. Also, $f_t$ has no poles in $C$ since $f$, $g$ be holomorphic on $C$.
2. Define $n_t:=\frac{1}{2 \pi i} \int_C \frac{f_t'(z)}{f_t(z)}dz$. Applying [[Argument Principle]] to get $$n_t=N_{f_t}(0) \in \mathbb{Z}_{\ge 0}$$
3. Since $f_t$ is continuous on $t,z$, $n_t$ is a continuous function of $t$. By IVT, $n_t$ is const and so $$N_f(0)=n_0=n_1=N_{f+g}(0)$$