
>Thrm:
>	Let A be a CFL. Then there is a TM M_A such that L(M) = L
>Proof:
>	By def there is a CFG G such that L(G) = A. Since [[A_CFG| A_CFG is decidable]], we have a machine $S$ that decides it, meaning it tells for given $G'$ a CFG and $w$ a word, if $G'$ accepts $w$. Thus, there is a machine that simulates $G$ (it takes a word $w$, and gives $S$ the pair $<G,w>$).