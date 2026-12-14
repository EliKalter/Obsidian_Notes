
>Def ($Mod \: \Sigma$):
>	>Let $\Sigma$ be a set of [[Sentence]]s . We denote $Mod \: \Sigma$ the class of all [[Structure]]s of the language that are models of $\Sigma$ (That is, all the structures that satisfy every sentence in $\Sigma$).
>	
>	>For $\Sigma = \{\tau\}$ we denote $Mod \: \tau:=Mod \: \{\tau\}$
>	
>	>$Mod \: \Sigma$ is not empty
>	
>	>$Mod \: \Sigma$ is too big to be a set (Requires knowledge of set theory)

>Def (An elementary class):
>	Suppose that $\mathcal{K}$ is a class of structures for our language. We say that $\mathcal{K}$ is an "elementary class" ($EC$) when $\mathcal{K} = Mod \: \tau$ for some sentence $\tau$

>Def (An elementary class in the wider sense):
>	Suppose that $\mathcal{K}$ is a class of structures for our language. We say that $\mathcal{K}$ is an "elementary class in the wider sense" ($EC_\Delta$) when $\mathcal{K} = Mod \: \Sigma$ for $\Sigma$ a set of sentences

>Note:
>	The use of the term "elementary" comes to mean "first order"

>Examp (Graphs):
>	>Suppose our language has the symbol $\forall$ and a binary relation $E$ (And also $=$ the equality symbol).
>	>Then a graph is a structure for the language $\mathfrak{A} = (V, E^\mathfrak{A})$ that has $V$ a non empty set, called "the vertices", and and edge relation $E^\mathfrak{A}$ that is symmetric and irreflexive. The requirements of "symmetric" and "irreflexive" can be defined with the sentence $\forall x (\neg xEx \wedge \forall y (xEy \to yEx))$
>	>So we have $\mathcal{C}:=Mod \: \forall x (\neg xEx \wedge \forall y (xEy \to yEx))$ is the elementary class of all graphs
>	
>	>Note: A directed graph can be obtained by removing the symmetry requirement. And we can allow for loops by removing the irreflexive requirement
>	
>	>Note: All the finite graphs is not an elementary class, not even in the wider sense. We will see later why


>Examp (Ordered sets):
>	Suppose our language has $\forall, =$ and a two place relation $P$.
>	...

>Examp (Groups):
>	>...
>	
>	>Remark: The class of all infinite groups is an elementary class in the wider sense, as we can add $\lambda_n = \exists v_1 \exists v_2 \dots \exists v_n (v_1 \neq v_2 \wedge \dots \wedge v_1 \neq v_n \wedge v_2 \neq v_3 \wedge v_2 \neq v_n \wedge \dots \wedge v_{n-1} \neq v_n)$.
>	>Which means there are at least $n$ different elements, and by adding $\{\lambda_n\}_{n=2}^\infty$, on top of the $\tau$ sentence from before to $\Sigma$ we get the class $\mathcal{G}:= Mod \: \Sigma$ the class of all infinite groups

>Examp (Fields):
>	ddd

