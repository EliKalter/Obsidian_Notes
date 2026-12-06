

>Therm:
>	The languages $CFL_{TM}$ (Testing if the language of a TM is a CFL), $DECIDABLE_{TM}$ (Testing if the language of a TM is decidable) and even $FINITE_{TM}$ (Testing if the language of a TM is finite) are all undecidable.
>Proof:
>	Similar to the proof of [[REG_TM]].
>	
>	>$CFL_{TM}$: $M':=$ Fix a language that is not a $CFL$. Accept it. If $T$ accepts $w$, accept all.
>	
>	>$DECIDABLE_{TM}$: $M':=$ Fix a language that is not decidable. Accept it, if $T$ accepts $w$, accept all.
>	
>	>$FINITE_{TM}$: $M':=$ If $T$ accepts $w$ accept all. (If the language of $M'$ is empty, and thus finite, $T$ does not accept $w$. o.w. $T$ accepts $w$ so the language will be infinite, and the decider of "finite" will accept).
>	
>	In all this cases we have built $M'$ such that the assumed (In contrary) decider will decide one way if $T$ accepts $w$ and the other way o.w., thus we can build a decider for $A_{TM}$ in contradiction.

