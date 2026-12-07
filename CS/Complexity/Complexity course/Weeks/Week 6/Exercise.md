>Q1:
>	>a) 
>	>	We assumed $D$ decides $DECIDER_{TM}$, And we have $U$ a universal machine.
>	>	We want to construct $X$, a TM that will decide $L:=\{<M> \mid M \in R \text{ and } M \text{ rejects itself}\}$
>	>	$X:=$ "On input $<M>$ a TM.
>	>		Step 0: Make sure it is a TM, if it is not, reject.
>	>		Step 1: Use $D$ to check if $M$ is a decider, if it is not, reject.
>	>		Step 2: Use $U$ to simulate $M$ on the input $<M>$ (Give $U$ the input $<M, <M>>$), if it rejects, accept, if it accepts, reject. (We know it will halt because of step 1)
>	>	"
>	>	$X$ halts on all inputs because given a non decider it will halt on step 1 and given a decider it will halt on step 2. From the correctness of $D$, $U$, it is clear that $X$ accepts iff given a decider that rejects itself and rejects in all other cases. i.e. $X$ decides the language $L$.
>	
>	>b)
>	>	Now consider whether or not $X \in L$. Assume $X \in L$ then $X$ rejects $X$, thus, by definition $X \not\in L(X) = L$ so $X \not\in L$ contradiction. And if $X \not\in L$ then by $X$ being the decider of $L$ we get that $X$ rejects $X$ (itself), thus since it matches the definition of the elements of $L$ we get $X \in L$ contradiction.

>Q2:
>	>a)
>	>	We need to show that if $L \in R$ then $L^* \in R$.
>	>	We have a TM $T$ that decides $L$. We want to construct a new TM $M$ that decides $L^*$.
>	>	Given a word $w$, we will split $w$ into sub-words in any possible way, checking each time, if all the sub-words are in $L$ (Using $T$). If any of them is not, we will look at the next possible "split of $w$ into sub-words". At first we will have only one word, Then we will look at all the splits into two words, then three etc.
>	>	We will accomplish that by marking with a $\overset{*}{\square}$, the letters at the beginning blocks that represent a sub-word.
>	>	$M:=$ "
>	>		Step 1: If $w$ is empty, accept.
>	>		Step 2: Mark the first letter.
>	>		Step 3: Move the head to the beginning.
>	>		Step 4: Find the next marked letter. If there aren't any, accept. (If you are currently on one, you found it... Don't move on)
>	>		Step 5: Simulate $T$ to check if the word in the current block is in $L$ (Copying one letter at a time until you hit a new split mark or the end of the used tape). If it is, go back to step 4 (Moving the head down that block). If it isn't, move to step 6.
>	>		Step 6: Move stars forwards (Always skipping/ignoring the mark on the first letter), find the last star that is not backed up against the end, move it one to the right, then move all the stars to its right back against it, and go back to step 3. If all stars are backed up against the end, move all of them to the beginning and go to step 7.
>	>		Step 7: Add a star, If after the streak of stars in the beginning there is a unmarked letter, mark it, and go back to step 3. If there are no more unmarked letters left, reject.
>	>	"
>	>	Note: $M$ always halts as it checks one possible split of $w$ into sub-words at a time, and there are finitely many of them.
>	>	Note: Since $T$ is a decider for $L$, every simulation on it halts, thus, the parts in our algorithm that uses $T$ don't loop.
>	>	Thus, our algorithm does not loop.
>	
>	>b) We need to show that $RE$ is closed under concatenation, that is: If $L_1$, and $L_2$ are recognizable, then so is $L_1 \cdot L_2$.
>	>Solution description (In general terms): Given a word $w$ ($n := len(w)$), generate all the pairs $(w_i,w'_i)_{i=0}^{n}$ with $w = w_i \cdot w'_i$ and $len(w_i) = i$, $len(w'_i) = n-i$. Then for $k$ starting from $1$ and increasing to $\infty$, run both machines $M_1, M_2$ that recognize $L_1, L_2$ respectively, on all the $n + 1$ such pairs. If both of them accepts for any pair, accept.
>	>If $w \in L_1 \cdot L_2$ then there is some split $w_i,w'_i$ such that $w_i \in L_1$ and $w'_i \in L_2$, and there is some $k_1$ s.t. $M_1$ accepts $w_i$ after $k_1$ steps, and similarly with $k_2$ for $w'_i$ and $M_2$. Thus, after $max\{k_1,k_2\}$ iterations of the $k$ thing, both machines will accept of the $i$ pair, and our machine will accept. And if our machine accepts, then it has found such split and such $k$, so $w \in L_1 \cdot L_2$
>	
>	>c)
>	>	Need to show that if $L \in RE$ then $L^* \in RE$.
>	>	(Given the empty word, accept)
>	>	Again, splitting into all the possible ways to split $w$ into sub-words (we can do it in advance as we have infinite tape), and then for $k$ from $1$ to $\infty$ simulate the recognizer of $L$ on all the sub-words in all the different splits (There are finitely many of them), each for $k$ steps. If ever we find that all the sub-strings in one split are accepted, we accept.
>	
>	>d)
>	>	We need to show closure of $coRE$ under concatenation.
>	>	That is: If $L_1,L_2 \in coRE$ then $L_1\cdot L_2 \in coRE$.
>	>	Notice that for a word $w$: $w \in (L_1 \cdot L_2)^c$ $\iff$ $w$ can't be written as a split of two words which are $L_1,L_2$ respectively $\iff$ for every split of $w$, either the beginning of the split is not in $L_1$ or the end of the split is not in $L_2$. And since we can write every possible split, and for each of those, recognize if one of the parts of the split is not in the respective language, we can recognize the words that are not in $(L_1 \cdot L_2)^c$.
>	>	Given a word $w$, write all the different splits. For each of the splits, check for a limited amount of steps whether at least one of the parts of the split is not in the respective language. If you find that every split fails to be in the form of a concatenation after some amount of steps, accept. (Since if it is not in the concatenation then every split will fail after some finite number, then after the max on all this numbers, they all will fail, and we will finish)
>	
>	>e)
>	>	Need to show that if $L \in coRE$ then $L^* \in coRE$.
>	>	Here again we notice that there are finitely many ways to break a word down into sub-words, and that a word in not in $L^*$ $\iff$ every breaking down of it has some block that is not in $L$. We can test for it.

>Q3:
>	>a)
>	>	Are there $L_1 \in RE \setminus R$ and $L_2 \in coRE \setminus R$ s.t. $L_1 \cup L_2 \in R$?
>	>	Answer: YES.
>	>	Take any language that is recognizable but not decidable ($A_{TM}$ will suffice). Call it $L_1$. Then $L_1 \in RE \setminus R$. Then take $L_2:=L_1^c$. Obviously $L_2 \in coRE \setminus R$. And now notice that $L_1 \cup L_2 = \Sigma^*$ which is decidable with the machine that always accepts.
>	
>	>b)
>	>	If $L_1 \subseteq L_2$ and $L_1 \not\in RE$ is it possible that $L_2 \in RE$?
>	>	Answer: YES.
>	>	Take $L_1 := A_{TM}^c$ and $L_2:= \Sigma^*$. Obviously $L_1 \not\in RE$. $L_2 \in R \subset RE$, and $L_1 \subset L_2$.
>	
>	>c)
>	>	Let $A,B \in coRE$ with $A \cap B = \emptyset$. Prove that there is some $C \in R$ s.t. $A \subseteq C$ and $B \subseteq C^c$.
>	>	Proof:
>	>		Let $M_1$ be a machine that recognizes $A^c$ and $M_2$ a machine that recognizes $B^c$. Construct a new machine $M$, that given a word $w$ (Since $A \cap B = \emptyset$, $w \in A^c \cup B^c$), it will simulate $M_1$ and $M_2$ on it one step at a time, and at any point, if $M_1$ accepts it ($w \not\in A$) reject, and if $M_2$ accepts it $w \not\in B$, accept. We are promised it will halt, thus it is a decider, denote $C:=L(M) \in R$. Let us show $A \subseteq C$ and $B \subseteq C^c$. Suppose $w \in A$, then we are given $w \not\in B$ (And obviously $w \not\in A^c$) thus $M$ will halt on $w$ when $M_2$ accepts is as being in $B^c$, and we accept. Similarly, suppose $w \in B$. then $w \not\in A$ and $w \not\in B^c$ thus $M$ stops on it when $M_1$ accepts if for being in $A^c$, and we reject, so $w \in C^c$ as required.
>	
>	>d)
>	>	Show that there are $A,B \in RE$ with $A \cap B = \emptyset$. S.t. for all $C \in R$ $C$ does not separate between $A$ and $B$.
>	>	Proof:
>	>		Def $A:=\{<M,w> \mid \text{M accepts w}\}, B:=\{<M,w> \mid \text{M rejects w}\}$. Both $A, B$ are recognizable (See the proof of $A_{TM}$ is recognizbale), And obviously $A \cap B = \emptyset$. But if we had $C$ decidable s.t. $A \subseteq C \wedge B \subseteq C^c$. Then we'd also have $M_C$ that decides $C$. Construct a machine $D$ that given $<M>$ does the opposite of $M_C$ does on it (Since $M_C$ is a decider, $D$ is also, thus $<D> \in A \cup B$). If $D$ accepts $<D>$ then by def $<D> \in A$, and since we know $A \subseteq C$ we conclude $<D> \in C$ thus $M_C$ accepts $<D>$ and therefor since $D$ does the opposite of $M_C$, $D$ must reject $<D>$ contradiction. And if $D$ rejects $<D>$ then $D \in B$ thus $D \not\in C$ and therefor $C$ rejects $<D>$ so $D$ must accept itself, contradiction.

>Q4:
>	We need to show that if $L$ has a minlex enumerator $E$, then $L \in R$.
>	Given a word $w$, there are finitely many words in $\Sigma^*$ that are before $w$ in the minlex order (The minlex order is an order on $\Sigma ^ *$.). Meaning, in finite time $E$ will either halt without printing $w$, print $w$, or print stuff that are after $w$ in the minlex order.
>	Run $E$. If it prints $w$ accept. If it halts without printing $w$ reject. If it prints something that is after $w$ in the minlex order, reject.
>	If the language of $E$ was finite, after finite time either it prints $w$ (if $w \in L(E)$) or it halts without printing $w$. If the lang of $E$ is infinite, in finite time it finishes caring for the words that are before $w$ in the ordering, then it either prints $w$ in which case we accept, or it must go to print something after $w$ in which case we reject.

>Q5:
>	We need to show that $L:= COMMON_{TM}$ is recognizable.
>	>a)
>	>	They propose the machine that goes over all the words in minlex order, for each word, it runs the first machine, and only if the first machine accepts, it runs the second machine, and only if also that accepts, it accepts, but if both reject, it moves on to the next word. And they ask to explain why that machine does not recognize $L$.
>	>	Answer: Because if we define $M$ to loop on the input $\varepsilon$ and accept immediately anything else, then obviously $<M,M> \in L$ but that machine will never realise it because it will never move on from trying to wait for $M$ to accept the input $\varepsilon$.
>	
>	>b)
>	>	Let $T$ be a machine, that takes $<M_1,M_2,w>$ two machines and a word, and simulates the machines on that word one step at a time. If it ever reaches a step in which both machines have accepted, it accepts.
>	>	Suppose we are given $<M_1,M_2>$. Start with empty "simulation tape" and for every $k$ from $1$ to $\infty$ do:
>	>		Run one step in all the machines simulated on the "simulation tape", if any accepted, accept.
>	>		Add to the simulation tape a simulation of the machine $<T,<M_1,M_2,w_k>>$ where $w_k$ is the $k$'th word from the minlex ordering of $\Sigma ^*$.
>	>		(Increase $k$)
>	
>	>c)
>	>	If some word $w$ is accepted by both machines, after $k$ steps ($w = w_k$), the simulation of $T$ on the two machines running on $w$ will be added to the "simulation tape". And if $K$ is large enough so that both machines accept $w$ after that many steps (And there is such $K$ because we assumed...), then after that many runs of that simulation (Which will happen after $K$ runs of the outer loop as every existing simulation runs one step every round of the outer loop), both simulated machines under the simulation of $T$ will accept, so $T$ will accept so our machine will as well.