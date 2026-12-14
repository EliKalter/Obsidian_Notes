


>Def ($\vDash_{\mathfrak{A}} \varphi [s]$):
>	(Note: We are defining $\vDash_{\mathfrak{A}} (\cdot) [s]: WFF \to \{\mathbb{T}, \mathbb{F}\}$)
>	
>	Let  $\varphi$ be a [[Well formed formula|wff]], $\mathfrak{A}$ is a [[Structure]] , And $s$ an [[Assignment]].
>	Denote $\overline{s}$ be [[Assignment#^21c83e|the expansion of s to the terms]].
>	Then we say that $\mathfrak{A}$ satisfies $\varphi$ with $s$ and denote $\vDash_{\mathfrak{A}} \varphi [s]$ when:
>	>If $\varphi$ is an [[Atomic formula]]:
>	>	>If $\varphi = "=t_1 t_2"$ for $t_1,t_2$ [[Term]]s, then $\vDash_{\mathfrak{A}} \varphi [s]$ when $\overline{s}(t_1) = \overline{s}(t_2)$

>	>	>O.w. $\varphi = "P t_1 \dots t_n"$ for $P$ a predicate and $t_i$'s terms. Then $\vDash_{\mathfrak{A}} \varphi [s]$ when $(\overline{s}(t_1),\dots,\overline{s}(t_n)) \in P^\mathfrak{A}$.

^849e3d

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

^6d8ce6


>Therm:
>	Let $\varphi$ be some [[Well formed formula|wff]] and $s_1,s_2$ [[Assignment]]s, $\mathfrak{A}$ a [[Structure]].
>	Denote $h:=\overline{h}(\varphi)$ (with $\overline{h}$ [[Free variable#^bb04ee|from here]], i.e. $h$ is the set of free vars in $\varphi$)
>	If $s_1,s_2$ agree on all vars in $h$ (That is $\forall x \in h: s_1(x) = s_2(x)$) then $\vDash_{\mathfrak{A}} \varphi [s_1] = \vDash_{\mathfrak{A}} \varphi [s_2]$.
>Proof:
>	Since satisfaction [[#^6d8ce6|was defined recursively]], we will show in [[induction]] (TODO, write the induction theorem).
>	>If $\varphi$ is [[Atomic formula|atomic]]:
>	>	$\varphi = P t_1 \dots t_n$
>	>	Every variable in $\varphi$ appears free. Thus $s_1,s_2$ agree on all the variables appearing in $\varphi$. Therefor $\overline{s_1}(t_i) = \overline{s_2}(t_i)$ for all $i$ (Should be shown in induction on the [[Term]]s). Thus $\overline{s_1}((t_1,\dots,t_n)) = \overline{s_2}((t_1,\dots,t_n))$ and so obviously $\overline{s_1}((t_1,\dots,t_n)) \in P^\mathfrak{A} \iff \overline{s_2}((t_1,\dots,t_n)) \in P^\mathfrak{A}$ which is exactly saying that $\vDash_{\mathfrak{A}} \varphi [s_1] \iff \vDash_{\mathfrak{A}} \varphi [s_2]$.
>	
>	>O.w $\varphi$ is complex. Split into cases based on the different forms $\varphi$ can take with the different [[Well formed formula#^a951e5|wff building formulas]], and for each observe that the theorem still holds (TODO).
>	>The only maybe interesting case is when $\varphi = \forall v_i \psi$. Then we can notice that $\overline{h}(\varphi) = \overline{h}(\psi) \setminus v_i$. And so on (TODO).

^23c3b3

>Corollary:
>	If $\sigma$ is a [[Sentence]] then either $\vDash_{\mathfrak{A}} \varphi [s]$ for every [[Assignment]] $s$ or $\nvDash_{\mathfrak{A}} \varphi [s]$ for every [[Assignment]] $s$ (Because all assignments agree on all the free variables in $\sigma$ vacuously)

^cd27bf

>Def ($\vDash_{\mathfrak{A}} \varphi [[a]]$):
>	(A structure, a wff)
>	>Suppose that $a = (a_1,\dots,a_n) \in \lvert \mathfrak{A} \rvert^n$ where $n$ is the amount or free variables in $\varphi$, and we  fixed ordering of them $v_{i_1},\dots,v_{i_n}$.
>	>Then $\vDash_{\mathfrak{A}} \varphi [[a]]:=\vDash_{\mathfrak{A}} \varphi [s]$ for some $s$ that has $\forall j \in [n]: s(v_{i_j}) = a_j$
>	
>	Note: Thanks to [[#^23c3b3]] we know that for any such $s_1,s_2$: $\vDash_{\mathfrak{A}} \varphi [s_1] = \vDash_{\mathfrak{A}} \varphi [s_2]$ so this is well defined

>Example:
>	Let $\mathfrak{A}:= (\mathbb{N},\leq, S, 0)$ (If what this means is not clear, check the book at page 85).
>	Then $\vDash_{\mathfrak{A}} \forall v_2 \leq v_1 v_2 [[0]]$ but $\nvDash_{\mathfrak{A}} \forall v_2 \leq v_1 v_2 [[5]]$ (Because we can plug in $d:=2$ as $v_2$, and $5 \not\leq 2$)



>Therm:
>	Let $\varphi$ be some [[Well formed formula|wff]] and $s$ an [[Assignment]], And $\mathfrak{A}, \mathfrak{B}$ [[Structure]]s.
>	If $\mathfrak{A}$ and $\mathfrak{B}$ agree on all the parameters that appear in $\varphi$ then $\vDash_{\mathfrak{A}} \varphi [s] = \vDash_{\mathfrak{B}} \varphi [s]$.
>Proof:
>	Similar to the proof of [[#^23c3b3]]. In induction, and observing that the only things that matter are the things that appear.

>Note:
>	[[Notation|The notation]] makes sense. For example $\vDash_\mathfrak{A} \exists x \alpha [s]$ exactly when there is some $d \in \lvert \mathfrak{A} \rvert$ s.t. $\vDash_\mathfrak{A} \alpha [s(x | d)]$.
>	Proof:
>		TODO