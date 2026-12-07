

>Def (Mapping reducability):
>	Let $\Sigma$ be some alphabet.
>	And $A,B$ languages.
>	>$A$ is called "mapping reducable" to $B$ when there is some [[Computable function]] $f$, s.t. for every word $w$: $$w \in A \iff f(w) \in B$$
>	
>	>In that case, $f$ is called the reduction form $A$ to $B$
>	
>	>In this case we denote $A \leq_m B$

^ba19ef

>Lemma:
>	The relation $\leq_m$ on languages is transitive and reflexive(TODO: Import defs from other projects).
>Proof:
>	Show transitivity. easy TODO
>	Reflexivity is obvious.

^ac0dbf

>Lemma:
>	$A \leq_m B \iff A^c \leq_m B^c$

^c39c3f
