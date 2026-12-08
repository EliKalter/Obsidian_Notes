

>Q1:
>	Assume $L_1 \leq_m L_2$.
>	>a)
>	>	If $L_2 \in coRE$ then $L_1 \in coRE$:
>	>		$L_1 \leq_m L_2 \implies L_1^c \leq_m L_2^c$
>	>		$L_2 \in coRE \implies L_2^c \in RE \implies L_1^c \in RE \implies L_1 \in coRE$.
>	>		(Here I used the reduction theorem on $RE$)
>	
>	>b)
>	>	If $L_2 \in  R$ then $L_1 \in R$:
>	>		Let $f$ be the reduction from $L_1$ to $L_2$. Then we have $F$ a machine that computes $f$.
>	>		Also, since $L_2 \in R$ we have $M$ a machine that decides $L_2$.
>	>		Now design $M'$ that decides $L_1$:
>	>		On input $w$, simulate $F$ to have $f(w)$ on the tape, then simulate $M$ on $f(w)$. Return what $M$ returns.
>	>		From the correctness of $F$ and $M$, $M'$ decides whether or not $f(w) \in L_2$ which by $f$ being a reduction is the same as deciding whether $w \in L_1$.

>Q2:
>	Assuming all languages in question are not empty nor ALL. Prove:
>	>a)
>	>	If $L_1 \leq_m L_2$ and $L_2 \leq_m L_3$ then $L_1 \leq_m L_3$:
>	>		Assume $f_1, f_2$ are the corresponding reductions.
>	>		Def $f(w) := f_2(f_1(w))$.
>	>		Now for $w \in \Sigma^*$: $$w \in L_1 \iff f_1(w) \in L_2 \iff f_2(f_1(w)) \in L_3 \iff f(w) \in L_3$$
>	>		Also, $f$ is computable: Assume $F_1, F_2$ are the machines that compute $f_1,f_2$ respectively, then 
>	>		$F:=$ "On input $w$:
>	>			Simulate $F_1$
>	>			Simulate $F_2$
>	>			"
>	>		Computes $f$.
>	
>	>b)
>	>	If $L_1 \leq_m L_2$ then $L_1^c \leq_m L_2^c$:
>	>		We have $f$ a reduction from $L_1$ to $L_2$ that is computable. So $\forall w \in \Sigma^*: (w \in L_1 \iff f(w) \in L_2) \implies (w \in L_1^c \iff f(w) \in L_2^c)$. So $f$ is also a reduction from $L_1^c$ to $L_2^c$.
>	
>	>c)
>	>	If $L, L^c \in RE$ then $L \in R$:
>	>		We have $M,M'$ machines that recognize $L, L^c$ (respectively).
>	>		We can build a machine $F$ that uses both machines to decide $L$ (We have already seen that...)
>	
>	>d)
>	>	If $L \in RE$ and $L \leq_m L^c$ then $L \in R$:
>	>		$L \in RE \implies L^c \in coRE$.
>	>		$L \leq_m L^c \wedge L^c \in coRE \implies L \in coRE$
>	>		$L \in coRE \implies L^c \in RE$
>	>		$L \in RE \wedge L^c \in RE \implies L \in R$ (Used c)
>	
>	>e)
>	>	$L \in R \iff$ for every non trivial $L'$: $L \leq_m L'$:
>	>		>$\impliedby$:
>	>		>	Choose $L'$ to be some non trivial decidable language ($L' = \{a\}$ will suffice). Then by the assumption $L \leq_m L'$ and by the reduction theorem, $L \in R$.
>	>		
>	>		>$\implies$:
>	>		>	Given a non trivial (and not ALL) $L'$, there is some $x \in L'$ and $y \not\in L'$. Let $f(z):= \begin{cases} x && z \in L \\ y && z \not\in L \end{cases}$.
>	>		>	By the assumption $f$ is computable, and obviously $f(w) \in L' \iff w \in L$
>	>		>	So $f$ is a reduction from $L$ to $L'$.
>	
>	>f) There is a pair of non trivial languages $L_1, L_2$ s.t. $L_1 \leq_m L_2$ but $L_2 \cancel\leq_m L_1$:
>	>	Let $L_1$ be some (non trivial) decidable language, and $L_2:=A_{TM}$.
>	>	Now $L_1 \leq_m L_2$ because $f(w) := <T,w>$ (With $T$ the machine that decides $L_1$) is a reduction
>	>	But $L_2 \cancel\leq_m L_1$ because assuming the contrary would yield $L_2 \in R$ which we know not to be the case

>Q3:
>	Show that $REG_{TM} \not\in RE$:
>		Fix some non regular decidable lang $S$ ($a^nb^n$ will suffice).
>		We will show that $A_{TM}^c \leq_m REG_{TM}$. Thus, if we assume the contrary, we would get (by the reduction hypothesis) that $A_{TM}^c \in RE$ which is a contradiction.
>		Description of $F$:
>		Given a word $x$, if it is not in the form $<T,w>$, reject. If it is of the correct format, Write on the tape the description of the following machine ($M_{T,w}$):
>		On input $x$:
>			Simulate $T$ on $w$.
>			If it accepts, decide if $x$ is in $S$ and do as it does.
>			If it rejects reject.
>		(End desc of $F$)
>		Now that machine ($M_{T,w}$) has a reg lang (the empty lang) iff $T$ does not accept $w$, and it has a non reg lang ($S$) iff $T$ does not accept $w$.
>		So we have $f(w):= \begin{cases} \varepsilon && w \text{ is NOT of the correct format} \\ <M_{T,w}> && w \text{ IS of the correct format} \end{cases}$
>		And we get that $w \in A_{TM}^c \iff f(w) \in REG_{TM}$. Also, $f$ is computable, we described the $F$ that computes it.

>Q4:
>	For a given language, classify it in the classes $R, RE \setminus R, coRE \setminus R, (RE \cup coRE)^c$.
>	>a)
>	>	$L_a:=L:= \{<M_1,M_2> \mid L(M_1) \cap L(M_2) = \emptyset\}$:
>	>	$L \in coRE$. Because given two language that have some $w$ in their intersection, we can find it by going over all the words in minlex order, simulation both machines on each word for an increasing amount of steps, adding a new word to the simulation list.
>	>	(In the exercise of last week, we have constructed a machine that recognizes $COMMON_{TM}$)
>	>	$L \not\in RE$. Because assuming the contrary, we would get that $L$ is decidable, and we'd be able to decide $A_{TM}$. Because given a pair $<T,w>$ we can send the decider of $L$ the pair $<ALL, M_{T,w}>$ with $M_{T,w}$ acting in the following manner:
>	>	$M_{T,w}:=$ "on input $x$
>	>		if $x$ is not $w$ reject"
>	>		if $x = w$ simulate $T$ on $x$ and if it accepts, accept
>	>	"
>	>	The lang of $M_{T,w}$ will be $\{w\}$ if $T$ accepts $w$, which is not empty, and it will be $\emptyset$ if $T$ does not accept $w$. And we can decide that (By checking the emptiness of the intersection of that machine with the ALL machine) thus deciding whether or not $T$ accepts $w$.
>	>	Conclusion: $L \in coRE \setminus R$.
>	
>	>b)
>	>	$L_b:=L:=\{<M_1,M_2> \mid \exists w \in \Sigma^*: M_1(w) = \text{accept} \wedge M_2(w) = reject\}$
>	>	$L \in RE$. Similar to how we recognized $COMMON_{TM}$, go over all the words, but this time make sure that the first machine accepted and the second rejected.
>	>	$L \not\in coRE$. Given $M_2$, construct $M_2'$ that accepts when $M_2$ rejects. Then $<M_1,M_2> \in L_b \iff <M_1,M_2'> \in L_a$. So we have a mapping reduction from $L_a$ to $L_b$ (and vise versa). And we know  that $L_a \not\in RE$ thus also (reduction theorem) $L_b \not\in RE$.
>	>	Conclusion: $L \in RE \setminus R$.
>	
>	>c)
>	>	$L_c:=L:= \{<M> \mid \text{M rejects at least 2025 different words}\}$
>	>	$L \in RE$. We can go over the words one by one, simulating on each an increasing amount of steps at each iteration, and if there are enough rejected words, we will eventually find them. (We cont the amount of rejected words we have found in each iteration.)
>	>	$L \not\in coRE$. o.w. we could recognize $A_{TM}^c$. Given $<T,w>$, fix a lang $F$ of size $2024$ s.t. $w \not\in F$ (you  can take the first 2024 words in minlex order if $w$ is not there, or the first 2025 words in that order, skipping $w$). And then construct a new machine, that for input $x$, if $x \in F$, it rejects. if $x = w$, it simulates $T$ on $w$, if $T$ accepts, it rejects. Now this machine rejects less than $2025$ words if $T$ does not accept $w$ and it rejects exactly $2025$ words if $T$ accepts $w$, thus that machine is in $L^c$ iff $T$ does not accept $w$. And we can recognize $L^c$ (contrary assumption) so we can recognize $A_{TM}^c$.
>	>	Conclusion: $L \in RE \setminus R$.
>	
>	>d)
>	>	$L:=\{<M,k> \mid M(\varepsilon) \text{ reaches } \leq k \text{ unique cells on the tape}\}$
>	>	$L \in coRE$ because we can simulate and accept when it uses more.
>	>	$L \in RE$ [[LBA|We know that]] a bounded machine has finite configurations it can go through (Use the proof of LBA to show that the same is true here). Call it $l$. In the first $l$ steps, if it every goes beyond the limits, reject. If it halts, accept. If it didn't go off bounds in that many steps, it must have repeated a configuration, it is in a loop, and so it will never go off bounds.

>Q5:
>	I don't feel like it.