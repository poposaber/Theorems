Let $\Omega$ be region which is symmetric with respect to the real line. Consider $\Omega^+:=\{z \in \Omega:Im(z)>0\}$, $\Omega^-:=\{z \in \Omega:Im(z)<0\}$, $I:=\Omega \cap \mathbb{R}$.
If $f:\Omega^+ \cup I \rightarrow \mathbb{C}$ be continuous on $\Omega^+ \cup I$ and $f$ is holomorphic on $\Omega^+$ and $f(I) \subseteq \mathbb{R}$, then the function
$$
F(z):=
\begin{cases}
f(z), z \in \Omega^+ \cup I \\
\overline{f(\overline{z})}, z \in \Omega^-
\end{cases}
$$
is holomorphic on $\Omega$.

Steps of proof:
1. Show that $F$ is holomorphic in $\Omega \setminus I$ and $F \in C^0(\Omega)$.
2. By line segment lemma using [[Morera's Theorem]], we are done.