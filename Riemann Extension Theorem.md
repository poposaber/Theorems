Let $f$ be holomorphic in an open set $\Omega \setminus {z_0}$. Then the followings are equivalent:
(1) $f$ is holomorphically extendable, i.e., $z_0$ is removable singularity.
(2) $f$ is continuously extendable.
(3) $f$ is bounded in $D_r^*(z_0)$ for some $r>0$.
(4) $lim_{z \rightarrow z_0}(z-z_0)f(z)=0$

Steps of proof:
1. Clearly, (1) $\Rightarrow$ (2) $\Rightarrow$ (3) $\Rightarrow$ (4).
2. Consider $$h(z)=\begin{cases}(z-z_0)^2f(z), z \ne z_0 \\ 0, z=z_0\end{cases}$$
3. Then $h$ is holomorphic since $h'(z_0)=lim_{z \rightarrow z_0}(z-z_0)f(z)=0$.
4. Hence, $h(z)=a_2(z-z_0)^2+a_3(z-z_0)^3+...$ by [[Taylor Expansion]] and so $f(z)=a_2+a_3(z-z_0)+...$ and so (1) holds.