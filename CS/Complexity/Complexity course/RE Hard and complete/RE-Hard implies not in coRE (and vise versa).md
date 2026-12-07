

>Therm:
>	Let $L$ be a lang.
>	Then:
>		>(1) If $L$ is $RE-Hard$ (Deffs are [[TM#^17e7aa|RE]] [[Hard]]) Then $L \not\in coRE$ (Def [[TM#^e9dda0|coRE]])
>		
>		>(2) If $L$ is $coRE-Hard$ then $L \not\in RE$
>Proof:
>	>(1):
>	>	Assume the contrary (That $L \in coRE$).
>	>	By $HALT_{TM} \in RE$ (Where did I show it?) and $L$ is $RE-Hard$ we get $HALT_{TM} \leq_m L$, [[Mapping reducability#^c39c3f|which implies]] $HALT_{TM}^c \leq_m L^c$. Now from $L \in coRE$ (The contrary assumption), by definition $L^c \in RE$ and thus also $HALT_{TM}^c \in RE$ which is a contradiction (Because having both $HALT_{TM} \in RE$ and $HALT_{TM} \in RE$ we conclude using [[Decidable iff recognizable and co-recognizable]] that $HALT_{TM} \in R$ [[HALT_TM|which we know not to be true]])
>	
>	>(2):
>	>	Assume the contrary (That $L \in RE$).
>	>	By $HALT_{TM} \in RE$ we get $HALT_{TM}^c \in coRE$, and by $L$ is $coRE-Hard$ we get that $HALT_{TM}^c \leq_m L$. And by $L \in RE$ (The contrary assumption) we conclude that $HALT_{TM}^c \in RE$ which is the same contradiction.