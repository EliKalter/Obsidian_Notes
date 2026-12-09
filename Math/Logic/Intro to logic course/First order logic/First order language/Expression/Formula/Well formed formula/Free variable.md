
Intuition: TODO

>Def (Free variable):
>	Let $\alpha$ be a [[Well formed formula]] and $x$ a variable in the language.
>	We define when $x$ appears free in $\alpha$ recursively.
>	>If $\alpha$ is an [[Atomic formula]], $x$ appears in it free when $x$ appears in it (i.e. $x$ is a symbol of $\alpha$).
>	
>	>If $\alpha$ is of the form $\neg \beta$ then $x$ occurs free in it when it occurs free in $\beta$
>	
>	>If $\alpha$ is of the form $\beta \to \gamma$ then $x$ appear free in it when it occurs free in $\beta$ or it appears free in $\gamma$
>	
>	>Finally, if $\alpha$ is of the form $\forall v_i \gamma$ then $x$ appears free in it when $x \neq v_i$
>	
>>Note: Because of the way [[Well formed formula]]s are formed, we know those are all the cases. This uses the [[recursion theorem]] TODO

^2998b5

>Def (Equiv for [[#^2998b5|Free var]]):
>	We define $\overline{h}: WFF \to \rho(V)$ a function that takes a [[Well formed formula|wff]] and gives the set of variables that appear free in it.
>	First we define
>	>$h: A \to \rho(V)$ by $\alpha \mapsto \{v \in V \mid v \text{ appears in } \alpha\}$
>	
>	Then we define how it is expanded
>	>$\overline{h}(\neg \alpha):= \overline{h}(\alpha)$
>	
>	>$\overline{h}(\alpha \to \beta):= \overline{h}(\alpha) \cup \overline{h}(\beta)$
>	
>	>$\overline{h}(\mathcal{Q}_i(\alpha)):= \overline{h}(\alpha) \setminus v_i$
>	
>	And now we say that $x$ occurs free in $\alpha$ when $x \in \overline{h}(\alpha)$.

^bb04ee
