


>Def ($ALL_{CFG}$):
>	$ALL_{CFG}:=\{ <G> \mid G \text{ is a CFG and } L(G) = \Sigma^* \}$

>Thrm:
>	$ALL_{CFG}$ is not decidable.
>Proof:
>	>We will use [[Computation history]].
>	
>	>First notice that $ALL_{CFG}$ is decidable iff $ALL_{PDA}$ is decidable (by [[NPDA to CFG]] and [[CFG to NPDA]] because given a decider for one type, and given the an example of the other type, we can construct an example of the first type that recognizes the same language, and use the given decider of the first type to test if the language realized by that example is ALL...)
>	
>	>Second, notice that given $T$ a TM and $w$ a word, the set of all accepting sequences of $T$ on $w$ is empty, iff "the set of all accepting sequences for $T$ on $w$ with the odd (Even?) steps reversed" is empty
>	
>	>Finally, given $<T,w>$ we construct a $PDA$ $P$ that accepts any word that is not a winning sequence for $T$ on $w$ (With its odd steps reversed). By (Complete TODO)
>	>
>	>Then using the assumed decider for $ALL_{PDA}$ we can test if the language of $P$ is ALL. If that language is ALL, we know that the set of accepting sequences for $T$ on $w$ is empty, thus we reject, o.w. if the language is not ALL, we know that the set of accepting sequences of $T$ on $w$ is not empty, thus we accept.