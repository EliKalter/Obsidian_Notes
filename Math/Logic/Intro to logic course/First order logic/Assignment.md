
>Def (Assignment):
>	Let $\mathfrak{A}$ be a structure, a function $s:V \to \lvert \mathfrak{A} \rvert$ is called an assignment. (Is assigns each variable in $V$ some element of the domain)

^7274af

>Def (The expansion of an assignment to the [[Term]]s):
>	Given $s$ an [[#^7274af|assignment]].
>	We will define $\overline{s}:T \to \lvert \mathfrak{A} \rvert$ recursively, given $t \in T$:
>	>If $t \in V$ we define $\overline{s}(t):= s(t)$. (The expansion agrees with $s$)
>	
>	>If $t \in C$ we define $\overline{s}(t):= c^{\mathfrak{A}}$. (The expansion agrees with $\lvert \mathfrak{A} \rvert$)
>	
>	>If $t = f t_1 \cdots t_n$ for $f \in F$ and the $t_i$'s are terms then $\overline{s}(t):=f^\mathfrak{A}(\overline{s}(t_1),\dots,\overline{s}(t_n)$.
>	
>	Since we defined the terms recursively, and this are all the ways they are formed, we have defined $\overline{s}$ well (by the [[recursion theorem]] TODO)

^21c83e
