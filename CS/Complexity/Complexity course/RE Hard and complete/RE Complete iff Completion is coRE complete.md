

>Therm:
>	Let $L$ be some language. Then $L$ is $RE-Complete$ iff $L^c$ is $coRE-Complete$.(Defs [[TM#^17e7aa|RE]] [[Complete]])
>Proof:
>	>$\implies$:
>	>	$L$ is $RE-Complete$ $\implies$ $L \in RE \implies L^c \in coRE$.
>	>	Let $\overline{K} \in coRE$ then $\overline{K}^c \in RE \implies \overline{K}^c \leq_m L \implies (\overline{K}^c)^c = \overline{K} \leq_m L^c$.
>	>	(Used [[Mapping reducability#^c39c3f]])
>	
>	>$\impliedby$:
>	>	Same as the other direction TODO