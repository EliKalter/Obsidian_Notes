


>Therm (Homomorphism theorem):
>	>Let $\mathfrak{A}, \mathfrak{B}$ be [[Structure]]s and $s:V\to \lvert \mathfrak{A} \rvert$ an [[Assignment]] into $\mathfrak{A}$.
>	>Let $h$ be an [[Homomorphism#^5c8052|homomorphism]] of $\mathfrak{A}$ into $\mathfrak{B}$.
>	>Then:
>	
>	>(1): For every [[Term]] $t$ we have $h(\overline{s}(t)) = \overline{h \circ s}(t)$ (Note that $\overline{h \circ s}$ is as [[Assignment#^21c83e|expantion of an assignment]] into $\mathfrak{B}$ )
>	
>	>(2): For any $\alpha$ a [[Well formed formula|wff]] that does not contain $\forall, =$: $\vDash_\mathfrak{A} \alpha [s] \iff \vDash_\mathfrak{B} \alpha [h \circ s]$
>	
>	>(3): If $h$ is an [[Homomorphism#^a86f8f|embedding]] Then we have (2) even for when $\alpha$ does contain the symbol $=$ (And even for $h$ that is not one-to-one we have the right arrow in the presence of the equality symbol)
>	
>	>(4): If $h$ is an [[Homomorphism#^226894|epimorphism]] Then we have (2) even for when $\alpha$ does contain the symbol $\forall$
>	>(And even for $h$ that is not onto we have the left arrow in presence of the all quantifier)
>	
>Proof:

>	>(1): In induction on the set of terms.
>	>	>If $t = C$ for some constant $C$: $h(\overline{s}(t)) = h(C^\mathfrak{A}) = C^\mathfrak{B} = \overline{h \circ s}(t)$ (where the first eqaulity is because $\overline{s}$ is an expantion assignment into $\mathfrak{A}$, the second is becuase $h$ is an homomorphism, and the last because $\overline{h \circ s}$ is an expantion assignment into $\mathfrak{B}$).
>	>	
>	>	>If $t = v$ for $v \in V$: $h(\overline{s}(t)) = h(s(v)) = h \circ s (v) = \overline{h \circ s}(t)$ (where the first eqaulity is because $\overline{s}$ is the expantion of $s$ which behaves as $s$ on the variables, the sedond equality is the definition of composition, and the last is because $\overline{h \circ s}$ is the expantion of $h \circ s$ and what an expantion does to a variable).
>	>	
>	>	>If $t = \mathcal{F}_f (t_1,\dots,t_n)$ for $f$ a $n$-place function symbol, and $t_i$ are terms: $h(\overline{s}(t)) \overset{*1}{=} h(f^\mathfrak{A}(\overline{s}(t_1),\dots,\overline{s}(t_n))) \overset{*2}{=} f^\mathfrak{B}(h(\overline{s}(t_1)),\dots,h(\overline{s}(t_n))) \overset{*3}{=}$ $\overset{*3}{=} f^\mathfrak{B}(\overline{h \circ s}(t_1),\dots,\overline{h \circ s}(t_n)) \overset{*4}{=} \overline{h \circ s}(\mathcal{F}_f(t_1,\dots,t_n)) \overset{*5}{=} \overline{h \circ s}(t)$ Where $*1$ is because of the way an expantion acts on a function. $*2$ is because of the way $h$ as an homomorphism acts on a function. $*3$ is because of the induction hypothesis on the $t_i$'s (We can assume the $t_i$'s were from the set that holds our theorem, not exactly general terms). $*4$ is by the definition of how an expantion ($\overline{h \circ s}$) acts on a function. And finialy $*5$ is just the injection $t = \mathcal{F}_f (t_1,\dots,t_n)$.

^6dfacf

>	>(2):
>	>	>If $\alpha = Pt$ is an [[Atomic formula]] ($t$ is a term and $P$ an unary predicate. The same holds for a multi place predicate): $\vDash_\mathfrak{A} Pt [s] \overset{*1}{\iff} \overline{s}(t) \in P^\mathfrak{A} \overset{*2}{\iff} h(\overline{s}(t)) \in P^\mathfrak{B} \overset{*3}{\iff} \overline{h \circ s}(t) \in P^\mathfrak{B} \overset{*1}{\iff} \vDash_\mathfrak{B} Pt [h \circ s]$
>	>	>Where $*1$ is by the definition of [[Satisfaction under assignment#^849e3d|satisfaction under stracture]] of an atomic. $*2$ is because of the respect of $h$ as an homomorphism for the relations ([[Homomorphism#^c8df7d|See here]]). $*3$ Is thanks to [[Homomorphism theorem#^6dfacf|(1)]].
>	>	
>	>	>If $\alpha = \neg \beta \vee \alpha = (\beta \to \gamma)$: Using induction and standard moves.
>	>	
>	
>	>(3): $\vDash_\mathfrak{A} u = t [s] \overset{*1}{\iff} \overline{s}(u) = \overline{s}(t) \: \overset{*2}{\mathcal{R}} \: h(\overline{s}(u)) = h(\overline{s}(t)) \overset{*3}{\iff}$ $\overset{*3}{\iff} \overline{h \circ s}(u) = \overline{h \circ s}(t) \overset{*1}{\iff} \vDash_\mathfrak{B} u = t [h \circ s]$
>	>Where $*1$ is the definition of satisfactoin for the equality symbol
>	>$*2$ is $\mathcal{R}='\implies'$ even when $h$ is not an injection, and we can also have $\mathcal{R}='\iff'$  when $h$ is one-to-one. And it is simply by the definition of a function
>	>$*3$ is by [[Homomorphism theorem#^6dfacf|(1)]]
>	>Note:
>	>	Here we showed that parts of the $\alpha$ wff of that form also follow our imlication, so it joins the induction argument even when the equlity is just part of $\alpha$ and not $\alpha$ itself.
>	
>	>(4): 

>	>	>$\impliedby$: Suppose we have $\vDash_\mathfrak{B} \forall x \varphi [h \circ s]$. We want to show $\vDash_\mathfrak{A} \forall x \varphi [s]$. Let $a \in \lvert \mathfrak{A} \rvert$. Denote $b:= h(a) \in \lvert \mathfrak{B} \rvert$. Then $\vDash_\mathfrak{B} \forall x \varphi [h \circ s] \overset{*1}{\implies} \vDash_\mathfrak{B} x \varphi [h \circ s (x | b)] \overset{*2}{\iff} \vDash_\mathfrak{B} x \varphi [h \circ (s (x | a))] \overset{*3}{\iff} \vDash_\mathfrak{A} \varphi [s(x|a)]$
>	>	>Where $*1$ is by the definitoin of satisfiing the forall quantifier applied for the case $d=b$.
>	>	>$*2$ is because the two functions are the same (check)
>	>	>$*3$ is thanks to the induction hypothesis on $\varphi$ and the assignment $s(x|a)$

^f48db7

>	>	>$\implies$: Let $b \in \lvert \mathfrak{B} \rvert$. If there is $a \in \lvert \mathfrak{A} \rvert$ s.t. $b = h(a)$ then a similar argument to [[Homomorphism theorem#^f48db7|the left direction]] can be used.
>	>	>Now, assuming that $h$ is onto, then clearly there is such $a$, and we are done.
>	>	>Note: In some cases, even if $h$ is not onto, there is such $a$, and the argument works not the less.

 

