

>Def ($\mathcal{C} \text{ Hard}$):
>	Let $\mathcal{C}$ be some class of computation ($\mathcal{C} \in \{R, RE, coRE, NP,\dots\}$).
>	Let $L$ be some language.
>	Then we say  that $L$ is $\mathcal{C} \text{ Hard}$ when for all $K \in \mathcal{C}:$ $K \leq_m L$.

^0ee0cd

>Lemma:
>	Assume $L$ is $\mathcal{C}-Hard$ and $S$ a lang s.t. $L \leq_m S$ then $S$ is $\mathcal{C}-hard$
>Proof:
>	Let $K \in \mathcal{C}$. From $L$ is $\mathcal{C}-Hard$ we get that $K \leq_m L$. And by [[Mapping reducability#^ac0dbf|transitivity]] of $\leq_m$, combined with the given $L \leq_m S$ we conclude that $K \leq_m S$. Thus, [[#^0ee0cd|by the definition]], we get that $S$ is also $\mathcal{C}-Hard$.