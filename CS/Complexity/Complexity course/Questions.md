How do we show that not every language is regular? There were a few proofs. I'm yet not sure
Ans: By the pumping lemma $\{ 0^n 1^n \mid n \in \mathbb{N} \}$ is not regular

What is the connection between "there are non regular languages" to "some algorithmic problems don't have a program in python"?

Need to show that the number of Nyhill - Nerode equivalency classes is the same as the minimal states DFA


Why is it ok to ignore some non legal objects when moving to the completion?
For example, when wanting to show a reduction for $HALT_{TM}^c$ we only care that machines that don't halt are sent to the right place, and we don't care about strings that are not a machine at all (Show that since that "not interesting" part of the complition is decidable, than assuming something over the rest of the set is enough to learn about the all set, and thus, we can revert to talking about the interesting part)

When we say "Let C be a class of computation and L some lang" in [[Hard]], over what alphabet? Does it matter at all? Are the classes a function of the alphabet?