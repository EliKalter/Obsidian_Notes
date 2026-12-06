Post correspondence problem

This is supposed to be an example of a problem that is not decidable, that does not involve automata (Or computation models in general?)


>Def (Domino):
>	$(a,b)$ is a domino when $a,b$ are words (over a mutual alphabet).


>Def (Dominos set):
>	$P:=\{(a_i,b_i)_{i = 1}^k\}$. Where $(a_i,b_i)$ are a domino for all $i \in [k]$ (over a common alphabet).

^d4fdc6

>Def (Match of dominos):
>	Given a [[#^d4fdc6|dominos set]] $P$. A match is $i_1, i_2, \dots, i_l$ (with $l \leq k$) s.t. $\circ_{j=1}^l a_{i_j} = \circ_{j=1}^l b_{i_j}$ (with the $\circ$ operator acting as concatenation).

>Def ($PCP$):
>	$PCP:=\{P \mid P \text{ is a set of dominos that has a match}\}$

>Def ($MPCP$):
>	(Modified post correspondence problem)
>	
>	$MPCP:=\{P \mid P \text{ is a set of dominos that has a match starting with the first domino}\}$

>Therm:
>	$PCP$ is undecidable.
>Proof:
>	>The  proof is by [[Reduction]] of [[A_TM]] to $PCP$.
>	
>	>TODO