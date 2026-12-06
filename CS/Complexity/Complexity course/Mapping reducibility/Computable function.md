

>Def (Computable function):
>	Let $\Sigma$ be some alphabet. And $f:\Sigma^* \to \Sigma^*$.
>	Then $f$ is called "computable" when there is some TM $T$ s.t. for every word $w$, If $T$ starts on $w$ as input, it halts with $f(w)$ on its tape (and nothing else).

>Examp:
>	All the arithmetic operationsd
>	For instance $f(<m,n>) = <n+m>$. (Show that it is computable TODO)

>Examp:
>	Assume $f$ is a func that takes $w$. If $w = <M>$ for some TM $M$ it gives $<M'>$ a machine that regocnizes the same language as $M$, but never tries to move its head off the left size of its tape. And it gives $\varepsilon$ if $w$ is not a description of a TM.
>	(It does that by adding several states to the description of $M$)