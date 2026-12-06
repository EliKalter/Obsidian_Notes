


>Def ($REGULAR_{TM}$):
>	$REGULAR_{TM}:=\{<T> \mid T \text{ is a TM and } L(T) \text{ is regular}\}$.

>Therm:
>	$REGULAR_{TM}$ is undecidable.
>Proof:
>	Assume the contrary. So we have $R$ a TM that decides $REG_{TM}$. Now we construct a new TM $M$ that decides $A_{TM}$ (In contradiction). Given $<T,w>$ to $M$ it will construct a new machine $M'$, that accepts all strings in some fixed non reg language, and, if $T$ accepts $w$, it will also accept all other strings (Thus recognizing a regular language that is $\Sigma^*$), so $M'$ accepts a reg lang iff $T$ accepts $w$. Now give that machine $M'$ to $R$, if $R$ accepts (i.e. $M'$ recognizes a reg language and thus $T$ accepts $w$), accept. And if $R$ rejects (i.e. $M'$ recognizes that original non reg lang, and $T$ does not accept $w$), reject.
>Note:
>	In this construction, $M'$ is never actually ran on any input, it is built solely for the purpose of sending it to $R$.