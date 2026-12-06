

>Def (Computation history):
>	Let $M$ be a TM. And $w$ a word in the input alphabet of $M$. Then $C_1,\dots ,C_l$ is called an accepting (or rejecting) sequence of $M$ on $w$ when:
>	>(1): $C_1$ is the starting state of $M$
>	>(2): $C_l$ is an accepting (or rejecting) state of $M$
>	>(3): Every $C_i$ legally follows from $C_{i-1}$ in $M$ when running on $w$ (If $M$ is deterministic, only one such $C_i$ exists).
>	
>	>(For a word $w$ that $M$ does not halt on, no accepting nor rejecting sequence exists)
>	
>Note:
>	If $M$ is deterministic, only one such sequence might exist for a given $w$

^56070e

