

This entire subject should be expanded on later (Maybe chapter 9)

>Def (Linear bounded automation):
>	A linear bounded automation is similar to a TM, but it is only allowed to use the tape area where the input was. If it tries to move to the left (or right) of the input, the movement is ignored

^277a60


>Examples:
>	The machines that decide:
>	[[A_DFA]] (You can mark the state we are currently in with a special tape character)
>	[[A_CFG]] (TODO)
>	[[E_DFA]] (TODO)
>	[[E_CFG]] (TODO)

>Def (Linear bounded automation (Allowing linear space)):
>	There is some constant $c$ such that the machine does not use more than $c \cdot len(w)$.
>Therm:
>	It is equiv in power to [[#^277a60|the other def]]. Meaning, any such machine, has a [[#^277a60|LBA]] that is equiv to it.
>Proof:
>	You can simulate by having special letter in $\Gamma^n$, each of each configurations of $n$ different cells in the bigger tape.

