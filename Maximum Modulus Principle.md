Let $f$ be holomorphic and non-constant in a region $\Omega \subseteq \mathbb{C}$, then $|f|$ cannot attain maximum in $\Omega$.
In particular, if $\bar{\Omega}$ is bounded and $f \in C^0(\bar{\Omega})$, then:
$$
|f(z)| \le \sup_{w \in \partial \Omega}|f(w)|
$$

Steps of proof 1:
1. Given $z_0 \in \Omega$ and $w_0:=f(z_0)$, then $\exists \epsilon > 0, D_\epsilon(w_0) \subseteq f(\Omega)$ by [[Open Mapping Theorem]].
2. Observe $w':=(|w_0|+\frac{\epsilon}{2})e^{i\arg(w_0)} \in D_\epsilon(w_0) \subseteq f(\Omega)$
3. Take $z'$ such that $f(z')=w'$, then: $$|f(z')|=|w_0|+\frac{\epsilon}{2}>|w_0|=|f(z_0)|$$

Steps of proof 2:
1. Given $z_0 \in \Omega$, there exists $R>0$ such that $D_{z_0}(R) \subseteq \Omega$.
2. By [[Cauchy's Integral Formula]], $$f(z_0)=\frac{1}{2 \pi}\int_0^{2 \pi}f(z_0+\delta e^{it})dt$$
3. Assume towards contradiction that $|f(z_0)|$ attains the maximum, then we can get $$|f(z_0)|=\frac{1}{2 \pi}\int_0^{2 \pi}|f(z_0+\delta e^{it})|dt$$
4. Hence, we can get $$\forall \delta \in (0, R), t \in [0, 2 \pi ], |f(z_0+\delta e^{it})|=|f(z_0)|$$ by continuity of $|f|$. 
5. Therefore, $f(D_{z_0}(R)) \subseteq \partial D_{|f(z_0)|}(0)$ is not open. Contradicting [[Open Mapping Theorem]].