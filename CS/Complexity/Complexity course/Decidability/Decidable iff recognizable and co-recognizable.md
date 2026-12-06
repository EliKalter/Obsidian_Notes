

>Therm:
>	Let $A$ be a language. Then $A$ is [[Decidability]] iff it is [[TM#^3a4040|recognizable]] and [[TM#^c20e96|co-recognizable]].
>Proof:
>	>($\implies$): $A$ is decidable. So $A = L(T)$. So $A$ is recognizable. Define a new machine $T'$ that acts exactly the opposite of $T$. Now $A^c = L(T')$ so $A^c$ is also recognizable.
>	
>	>($\impliedby$): We have $A = L(T)$ and $A^c = L(T')$. Given a word, it is either in $A$ or in $A^c$. Thus one and only one of $T, T'$ accept it. Run the two machines in parallel, whenever one of them accepts (which will happen in finite time) if it is $T$ accept, and if it is $T'$ reject.