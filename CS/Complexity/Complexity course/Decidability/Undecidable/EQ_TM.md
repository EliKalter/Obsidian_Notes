

>Def ($EQ_{TM}$):
>	$EQ_{TM}:= \{<M_1,M_2> \mid \text{Both are TM's and } L(M_1) = L(M_2)\}$

>Therm:
>	$EQ_{TM}$ is undecidable.
>Proof:
>	Remember that [[E_TM|E_TM is undecidable]] and notice that if $EQ_{TM}$ was decidable we could decide $E_{TM}$, given $M$ a TM we want to decide if empty, send to the machine that decides $EQ_{TM}$ $M$ and a machine that decides the empty language...