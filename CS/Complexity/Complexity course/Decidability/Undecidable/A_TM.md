

>Def ($A_{TM}$):
>	$A_{TM}:=\{<T,w> \mid \text{ T is a TM that accepts } w\}$

^d88481

>Note:
>	A_TM is recognizable.
>Proof:
>	Machine $U$ that takes in $<T,w>$, simulates $T$ on $w$ and returns the answer when it gets it if it gets it.

^127327

>Thrm:
>	A_TM is not decidable
>Proof:
>	Assume the contrary. That $A_{TM}$ is decidable. We will show that we can obtain from that a contradiction.
>	By the assumption there is $H$ a decider TM such that $L(H) = A_{TM}$. That is to say that $$H(<M,w>) = \begin{cases} \text{accept} && M(w) = \text{accept} \\ \text{reject} && \text{M failes to accept w} \end{cases}$$
>	Now construct a new machine $D$ that takes in a machine $M$ (as string representation) and is given by: $$D(M) = \begin{cases} \text{accept} && H(M, <M>) = \text{reject} \\ \text{reject} && H(M, <M>) = \text{accept} \end{cases}$$
>	$D$ gives $H$ the machine $M$ and the string representation of $M$ itself. Then it gives back the answer opposite of what $H$ gives. Meaning if $M$ accepts itself, $D$ does not accept it, and if $M$ does not accept itself, $D$ does accept it.
>	Notice that $D$ is a decider as $H$ was
>	And consider what should be $D(<D>)$. If $D$ accepts $D$ (Meaning $D(<D>) = \text{accept}$) then $H(D, <D>)$ would be accept and thus $D(<D>)$ would be the opposite of that, i.e. reject, and we have a contradiction. And similarly, if $D(<D>) = \text{reject}$ then it must be that $D(<D>) = \text{reject}$ which is also a contradiction. Thus we are done.

^6c93cc
