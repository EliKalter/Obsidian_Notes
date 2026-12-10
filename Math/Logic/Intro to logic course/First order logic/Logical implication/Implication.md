



>Def (Logical implication):
>	Let $\Gamma$ be a set of [[Well formed formula|wff]]s, and $\varphi$ a wff.
>	Then we say that $\Gamma$ implies $\varphi$ and denote $\Gamma \vDash \varphi$ when for all $\mathfrak{A}$ a [[Structure]] and $s$ an [[Assignment]]: $(\forall \gamma \in \Gamma: \vDash_\mathfrak{A} \gamma [s]) \implies \vDash_\mathfrak{A} \varphi [s]$.

>Def (Implication by one wff):
>	Let $\alpha, \varphi$ be  [[Well formed formula|wffs]]. Then we say that $\alpha$ implies $\beta$ and denote $\alpha \vDash \varphi$ when $\{ \alpha \} \vDash \varphi$

>Def (Logical equivalency):
>	Let $\alpha, \beta$ be [[Well formed formula|wffs]]. We say that $\alpha$ and $\beta$ are logically equivalent (And denote $\alpha \mathrel{|\hspace{-0.45em}=} \mathrel{=\hspace{-0.45em}|} \beta$) When $\alpha \vDash \beta \wedge \beta \wedge \alpha$.

>Corollary (Of [[Satisfaction under assignment#^cd27bf]]):
>	Let $\Sigma, \tau$ be a set of  [[Sentence]]s and a sentence. Then $\Sigma \vDash \tau$, when for every structure $\mathfrak{A}: \vDash_{\mathfrak{A}} \Sigma \implies \vDash_{\mathfrak{A}} \tau$


>Example:
>	$\forall v_1 \mathcal{Q} v_1\vDash \mathcal{Q} v_2$.
>	Because assume $\mathfrak{A}$ is a [[Structure]] and $s$ an [[Assignment]].
>	Denote $a:=s(v_2)$.
>	Since $\vDash_\mathfrak{A} \forall v_1 \mathcal{Q} v_1$, we know that (for $d = a$) $\vDash_\mathfrak{A} \mathcal{Q}v_1 [s(v_1 | d)]$ which means $s(v_2) = a= s(v_1 | d)(v_1) \in \mathcal{Q}^\mathfrak{A}$
 
>Example:
>	$\mathcal{Q} v_1 \nvDash \forall v_1 \mathcal{Q} v_1$.
>	It suffices to show one struct $\mathfrak{A}$ and one assignment $s$ s.t. $\vDash_\mathfrak{A} \mathcal{Q} v_1 [s]$ but $\nvDash_\mathfrak{A} \forall v_1 \mathcal{Q} v_1 [s]$
>	We can choose $\lvert \mathfrak{A} \rvert = \{a,b\}$ and $\mathcal{Q}=\{a\}$, and $s(v_1)=a, s(v_i) = b$ (for $i > 1$). And now the first part is satisfied but not the second.

>Example:
>	$\vDash ((\neg (\neg \sigma)) \to \sigma)$
>	We need to show that for a given structure $\mathfrak{A}$, $\vDash_\mathfrak{A} ((\neg (\neg \sigma)) \to \sigma)$
>	Indeed if $\mathfrak{A}$ is a structure s.t. $\vDash_\mathfrak{A} (\neg (\neg \sigma))$ then $\nvDash_\mathfrak{A} (\neg \sigma)$ thus $\vDash_\mathfrak{A} \sigma$

>Example:
>	$\vDash \exists x (\mathcal{Q} x \to \forall x \mathcal{Q} x)$
>	Because given a structure $\mathfrak{A}$, if there is some $a \in \lvert \mathfrak{A}  \rvert$ s.t. $x \not\in \mathcal{Q}^\mathfrak{A}$ then for that assignment ($s(x) = a$) the first part $\mathcal{Q} x$ is not true, thus the entire $\mathcal{Q} x \to \forall x \mathcal{Q} x$ is true (Notice the assignment does not touch the $\forall x \mathcal{Q} x$ part), and if non such $a$ exists, then the $\forall x \mathcal{Q} x$ part is true, and thus so is the entire $\mathcal{Q} x \to \forall x \mathcal{Q} x$, for every $x$ and thus such $x$ exists.

$\mathrel{=\hspace{-0.45em}|}$ $\mathrel{|\hspace{-0.45em}=} \mathrel{=\hspace{-0.45em}|}$
