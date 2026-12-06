

>Def ($E_{TM}$):
>	...

>Thrm:
>	$E_{TM}$ is undecidable.
>Proof:
>	If it is decidable, then given $<T,w>$ construct a new machine $T'$ that rejects everything that is not $w$, and simulates $T$ on $w$. Then use the decider of $E_{TM}$ to decide if $T'$ has empty language. If it does, $T$ does not accept $w$, reject. If it is not empty, $T$ accepts $w$ (The only word $T'$ could accept, and it behaves on it like $T$), accept.j

