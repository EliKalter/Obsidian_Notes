


>Therm:
>	Let $A,B$ be languages, with $A \leq_m B$ and $B$ is decidable
>	Then $A$ is decidable
>Proof:
>	Let $R$ be a decider for $B$ and $f$ the reduction from $A$ to $B$. We will show a decider for $A$:
>	On input $w$, compute $f(w)$ (using the machine that computes $f$ which exists [[Mapping reducability#^ba19ef|by definition]]) then run $R$ on $f(w)$ and return what it returns.
>	Clearly this process accepts iff $R$ accepts $f(w)$ iff $f(w) \in B$ iff $w \in A$ and it rejects iff $R$ rejects $f(w)$ iff $f(w) \not\in B$ iff $w \not\in A$.

