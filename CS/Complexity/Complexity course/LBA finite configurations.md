


>Lemma:
>	Let $M$ be an [[LBA]], with $q$ states, and $g$ letters in its tape alphabet. And let $w$ be a word in its input alphabet of length $n$.
>	Then there are at most $qng^n$ unique [[TM#^22c72c|configurations]] that $M$ takes on its [[TM#^e6ef5b|run]] on $w$.
>Proof:
>	Recall that a configuration of the machine is just a snapshot of its state, tape and head position. There are $q$ possible states, for which there are $n$ possible head positions, and for which there are $g^n$ different tape contents.