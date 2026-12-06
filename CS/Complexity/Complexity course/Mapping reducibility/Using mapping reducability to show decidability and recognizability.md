


>Therm:
>	Let $A,B$ be languages, with $A \leq_m B$ and $B$ is decidable
>	Then $A$ is decidable
>Proof:
>	Let $R$ be a decider for $B$ and $f$ the reduction from $A$ to $B$. We will show a decider for $A$:
>	On input $w$, compute $f(w)$ (using the machine that computes $f$ which exists [[Mapping reducability#^ba19ef|by definition]]) then run $R$ on $f(w)$ and return what it returns.
>	Clearly this process accepts iff $R$ accepts $f(w)$ iff $f(w) \in B$ iff $w \in A$ and it rejects iff $R$ rejects $f(w)$ iff $f(w) \not\in B$ iff $w \not\in A$.

>Therm:
>	Let $A,B$ be languages, with $A \leq_m B$ and $B$ is recognizable
>	Then $A$ is recognizable
>Proof:
>	Similar to the last proof, but only one side is needed

>Corollary:
>	Notice that from the def of [[Mapping reducability]], $A \leq_m B$ iff $A^c \leq_m B^c$. Thus, since [[Unrecognizability#^2e5ed4|we know]] $A_{TM}^c$ is not turing recognizable, given $B$, if we want to show that $B$ is unrecognizable, then it suffices to show that: $$A_{TM} \leq_m B^c \implies A_{TM}^c \leq_m B \implies B \text{ is not recognizable}$$

^fdc73f
