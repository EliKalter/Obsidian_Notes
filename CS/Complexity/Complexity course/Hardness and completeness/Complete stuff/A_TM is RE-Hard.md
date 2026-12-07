
>Therm:
>	$A_{TM}$ is $RE \text{ -Complete}$. (See definitions [[A_TM#^d88481|A_TM]] [[TM#^3a4040|Recognizable]] [[Complete]])
>Proof:
>	By def, we need to show:
>	>(1) $A_{TM} \in RE$
>	
>	>(2) $A_{TM}$ is $RE-Hard$ (See def [[Hard]])
>	
>	>(1): [[A_TM#^127327|Shown here]].
>	
>	>(2):
>	>	By def we need to show that $\forall K \in RE: K\leq_m A_{TM}$.
>	>	Given $K \in RE we need $f:\Sigma^* \to \Sigma^*$ that is [[Computable function|Computable]] and is a [[Mapping reducability|mapping reduction]] from $K$ to $A_{TM}$. That is, we need $\forall w \in \Sigma^*: w \in K \iff f(w) \in A_{TM}$.
>	>	Define $f(x):= <M_K,x>$ ($M_K$ is the machine that decides $K$ given by $K \in RE$.).
>	>	Now:
>	>	>(i) $f$ is computable, as the description of $M_K$ is a finite string that is hard coded, and appending $<x>$ to it is a computable process, Thus also $<M_K,x>$ is computable. (There is a machine that given input $x$ will push it forwards while writing the description of $M_K$ before it)
>	>	
>	>	>(ii) $w \in K \iff <M_K,w> \in A_{TM} \iff f(w) \in A_{TM}$.