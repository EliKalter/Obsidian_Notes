


>Def ($\vDash_{\mathfrak{A}} \varphi [s]$):
>	(Note: We are defining $\vDash_{\mathfrak{A}} (\cdot) [s]: WFF \to \{\mathbb{T}, \mathbb{F}\}$)
>	
>	Let  $\varphi$ be a [[Well formed formula|wff]], $\mathfrak{A}$ is a [[Structure]] , And $s$ an [[Assignment]].
>	Denote $\overline{s}$ be [[Assignment#^21c83e|the expansion of s to the terms]].
>	Then we say that $\mathfrak{A}$ satisfies $\varphi$ with $s$ and denote $\vDash_{\mathfrak{A}} \varphi [s]$ when:
>	>If $\varphi$ is an [[Atomic formula]]:
>	>	>If $\varphi = "=t_1 t_2"$ for $t_1,t_2$ [[Term]]s, then $\vDash_{\mathfrak{A}} \varphi [s]$ when $\overline{s}(t_1) = \overline{s}(t_2)$
>	>	
>	>	>O.w. $\varphi = "P t_1 \dots t_n"$ for $P$ a predicate and $t_i$'s terms. Then $\vDash_{\mathfrak{A}} \varphi [s]$ when $(\overline{s}(t_1),\dots,\overline{s}(t_n)) \in P^\mathfrak{A}$.
>	>	
>	>	Notice that since the atomic formulas were defined to be of this format with the predicate, we have covered all cases
>	
>	>O.w $\varphi$ is a complex formula.
>	>	>If $\varphi$ is of the form $\neg \alpha$ then $\vDash_{\mathfrak{A}} \varphi [s]$ when $\nvDash_{\mathfrak{A}} \alpha [s]$. ($\vDash_{\mathfrak{A}} \varphi [s] = \neg(\vDash_{\mathfrak{A}} \alpha [s])$)
>	>	
>	>	>If $\varphi$ is of the form $(\alpha \to \beta)$ then $\vDash_{\mathfrak{A}} \varphi [s]:= \mathcal{E}_{\to} (\vDash_{\mathfrak{A}} \alpha [s], \vDash_{\mathfrak{A}} \beta [s])$.
>	>	
>	>	>If $\varphi$ is of the form $\mathcal{Q_i}(\alpha) = \forall v_i \alpha$ then $\vDash_{\mathfrak{A}} \varphi [s]$ when $\forall d \in \lvert \mathfrak{A} \rvert: \vDash_{\mathfrak{A}} \alpha [s(v_i\mid d)]$. (Where $s(x \mid d)(z):= \begin{cases} s(z) && z \neq x \\ d && z = x \end{cases}$ is the assignment that acts like $s$ except for on $x$ where it sends it to $d$ instead of $s(x)$)
>	>	
>	>	Note that the complex formulas were defined recursively using this formulas, so have covered all the possibilities.


>Therm:
>	Let $\varphi$ be some [[Well formed formula|wff]] and $s_1,s_2$ [[Assignment]]s.
>	Denote $h:=\overline{h}(\varphi)$ (with $\overline{h}$ [[Free variable#^bb04ee|from here]], i.e. $h$ is the set of free vars in $\varphi$)
>	If $s_1,s_2$ agree on all vars in $h$ (That is $\forall x \in h: s_1(x) = s_2(x)$) then $\vDash_{\mathfrak{A}} \varphi [s_1] = \vDash_{\mathfrak{A}} \varphi [s_2]$.
>Proof:
>	