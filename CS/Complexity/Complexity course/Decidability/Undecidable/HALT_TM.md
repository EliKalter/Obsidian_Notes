

>Def ($HALT_{TM}$):
>	$HALT_{TM}:= \{<T, w> \mid \text{T is a TM that halts on w}\}$

>Thrm:
>	$HALT_{TM}$ is not decidable.
>Proof:
>	We will show a way to decide $A_{TM}$ assuming $HALT_{TM}$ is decidable. Yielding a contradiction.
>	Given $<T,w>$, decide if $T$ halts on $w$. If it does not, reject. If it halts, give $U$ the universal TM $<T,w>$ and now we know that $U$ will give an answer, return that answer.