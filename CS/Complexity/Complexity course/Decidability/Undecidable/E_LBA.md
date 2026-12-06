


>Therm:
>	$E_{LBA}$ is undecidable.
>Proof:
>	We will use the [[Computation history]] method.
>	Given $<T,w>$ we construct $B$ a LBA that recognizes the language of [[Computation history#^56070e|accepting computation histories]] of $T$ on $w$. Then, $L(B) = \emptyset$ (Which given a decider for $E_{LBA}$ we can test for) iff $T$ does not accept $w$.
>	The way $B$ works, is by:
>	>Taking in a sequence $C_1,\dots, C_l$.
>	
>	>Testing that $C_1$ is the starting state of $M$ on $w$ ($q_0w_1\dots w_n$)
>	
>	>Testing that $C_l$ is accepting state for $M$ (checking if $q_{accept}$ is in it)
>	
>	>Testing for every single link, that the next link follows legally from it. The two configurations have to be identical except for in the places adjacent to the head in $C_{i}$. Also, the changed symbol in that position, must be legal according to $M$ (It zig-zags between the positions of $C_i$ and $C_{i+1}$, marking the current position etc).

