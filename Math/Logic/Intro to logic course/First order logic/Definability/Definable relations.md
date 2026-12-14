

>Def ($\varphi$ defines $\{(a_1,\dots,a_k) \mid \vDash_\mathfrak{A} \varphi [[a_1,\dots,a_k]]\}$):
>	Assume $\varphi$ is a [[Well formed formula|wff]]. $\mathfrak{A}$ is a [[Structure]]. And $v_1,\dots,v_k$ are the free variables in $\varphi$.
>	Then the relation on $\lvert \mathfrak{A} \rvert$ defined by $\varphi$ is:
>		$\{(a_1,\dots,a_k) \mid \vDash_\mathfrak{A} \varphi [[a_1,\dots,a_k]]\}$

>Example:
>	Let $\mathfrak{R} = (\mathbb{R}, 0,1,+,\cdot)$, and $\varphi:='\exists v_1 v_2 = v_1 \cdot v_1'$ defines the set $\{a \in \mathbb{R} \mid a \geq 0\}$.

^b68986

>Example:
>	With the same structure from the [[#^b68986|that example]], $\varphi:='\exists v_3 v_2 = v_1 + v_2 \cdot v_2'$ defines the set $\{(x,y) \in \mathbb{R}^2 \mid x \leq y\}$ (With the set of free variables in $\varphi$ being $v_1,v_2$).

>Example:
>	Let $\mathfrak{N}:=(\mathbb{N}, 0, S, +, \cdot)$.
>	Then some relations on $\mathfrak{N}$ are definable, and some are not. In order to be convinced some are not, notice that the set of all relations on $\mathbb{N}$ is not countable (Even the unary relations are not as an unary relation defines a subset of the original set), while in the language that has the symbols $\forall, 0, S, +, \cdot$ there are countably many wffs (Because there are countable variables, and every wff is obtained by applying some function to it finitely many times. We can order them, first put $v_1$ and then all the wffs obtained from it using at most 1 operation, then add $v_2$ and all the wffs obtained from the previously obtained ones by at most two operations and so on).

>Remark:
>	It is inherently difficult to show an example of a set that is not definable, as we can not define it. It is hard to say what it is. Later (TODO) we will give such example (Using the set of Godel numbers)

>Example:
>	$\exists v_3 v_2 = v_1 + S v_3$ defines $\{(v_1,v_2) \mid v_1 < v_2\}$

>Examp:
>	For any $n \in \mathbb{N}$ $\{n\}$ is definable. With $v_1 = S^n 0$ ($S^n$ denotes $SSSSS$  $n$ times)

>Examp:
>	The set of primes is definable. See the formula in the book TODO

>Examp:
>	Exponentiation (i.e. $\{(n,m,p) \mid p = n^m\}$) is also definable Proof later

>Note:
>	Later we will argue that any decidable (or even effectively enumerable set is definable)

