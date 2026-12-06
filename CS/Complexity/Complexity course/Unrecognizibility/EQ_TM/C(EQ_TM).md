$EQ_{TM}^c$


>Therm:
>	$EQ_{TM}^c$ is not recognizable
>Proof:
>	Here we use [[Using mapping reducability to show decidability and recognizability#^fdc73f]] by showing that $A_{TM} \leq_m (EQ_{TM}^c)^c = EQ_{TM}$.
>	
>	>$G(<M,w>):=$ 
>	
>	>Construct $M_1$ that accepting everything
>	
>	>Construct $M_2$ with "given input, simulate $M$ on it, if it accepts, accept"
>	
>	>Halt with $<M_1,M_2>$
>	
>	Now notice that that $<M,w> \in  A_{TM} \iff G(<M,w>) \in EQ_{TM}$. (If $M$ accepts $w$ then the language recognized by $M_1$ will be ALL which is the same as the language of $M_1$, and if $M$ does not accept $w$ then $L(M_1) = ALL \neq \emptyset = L(M_2)$)