

>Thrm:
>	Some languages are not Turing-recognizable
>Proof:
>	We will show that there are countably many TM's and uncountably many languages
>	>(1): There are uncountably many languages:
>	>	Notice that the amount of words in $\Sigma^*$ of each length is finite, so we can list all the words of length $0$ then all the words of length $1$ and so on (i.e. $\Sigma^*$ is countable). And now, for every element $\sigma \in \{0, 1\} ^ {\mathbb{N}}$ we have a language $L \subseteq \Sigma^*$, that is obtained by taking those words in the ordering for which the corresponding digit in $\sigma$ is $1$. And since that map is injective (it is a bijection), we obtain $\lvert \rho(\Sigma^*) \rvert \geq \lvert \{0, 1\} ^ {\mathbb{N}} \rvert$ and we know that $\{0, 1\} ^ {\mathbb{N}}$ is uncountable by diagonalization.
>	
>	>(2): There are countably many TM's
>	>	Notice that every TM $M$ has a finite string representation in the letters of $\Sigma$ $<M>$. Thus we have a mapping from the TM's to $\Sigma^*$ that is injective. So we get that $\lvert T \rvert \leq \lvert \Sigma^* \rvert$ and thus $T$ is countable. ($T$ is the set of all TM's)


>Example (Of an turing-unrecognizable language):
>	$A_{TM}^c$ is not [[TM#^3a4040|turing-recognizable]].
>	>Proof:
>	>	Assume the contrary.
>	>	[[A_TM#^127327|We already showed]] that $A_{TM}$ is recognizable. So we have that $A_{TM}$ is both recog and co-recog. Thus by [[Decidable iff recognizable and co-recognizable]] we get that $A_{TM}$ is decidabel. In contradiction to [[A_TM#^6c93cc|the fact that it is not]].