
>Def (An homomorphism between structures):
>	>Let $\mathfrak{A}, \mathfrak{B}$ be two [[Structure]]s of our language.
>	>$h:\lvert \mathfrak{A} \rvert \to \lvert \mathfrak{B} \rvert$ is called an "homomorphism" when:

>	>	>(1): $h$ respects the relations, that is: For every $P$ a predicate symbol of the language ($n$-place), and every $a = (a_1,\dots,a_n) \in \lvert \mathfrak{A} \rvert ^n$: $a \in P^\mathfrak{A} \iff h(a) \in P^\mathfrak{B}$

^c8df7d

>	>	>(2): $h$ respects the functions, that is: For every $f$ a function symbol of the language and every $a = (a_1,\dots,a_n) \in \lvert \mathfrak{A} \rvert ^n$: $h(f^\mathfrak{A}(a))=f^\mathfrak{B}(h(a))$

>	>	>(3): $h$ respects the constants assignment of the structures, that is: For every $C$ a constant symbol of the language: $h(C^\mathfrak{A})=C^\mathfrak{B}$
>	>	

^5c8052

>	>When that $h$ is injective we say that $h$ is an "isomorphic embeddign"

^a86f8f

>	>When $h$ is surjective we say that $h$ is an "epimoriphism"

^226894

>	>When $h$ is a bijection we say that $h$ is an "isomorphism" and that $\mathfrak{A}$ and $\mathfrak{B}$ are isomoriphic and denote $\mathfrak{A} \cong \mathfrak{B}$

^b76e30

>Example:
>	The natural numbers can be sent to $\mathbb{Z}_2$ with the evens mapped to $0$ and the odds mapped to $1$, then the functions $+,\cdot$ on the naturals are respected

>Example:
>	The positive integers an the natural numbers (assuming the naturals include 0), can be mapped either onto (with $h(n) = n-1$) or just into (with $id$), both are injective so the positives are both the same structure and a sub structure of the naturals.

>Corollary:
>	>When $\lvert \mathfrak{A} \rvert \subseteq \lvert \mathfrak{B} \rvert$  and considering the $id$ function. Then $id$ is an embeddign iff...
>	
>	>In that case we say that $\lvert \mathfrak{A} \rvert$ is a substructure of $\lvert \mathfrak{B} \rvert$ and that $\lvert \mathfrak{B} \rvert$ is a superstructure or an extension of $\lvert \mathfrak{A} \rvert$.

>Corollary:
>	Substructure iff closed under the functions restricted.

