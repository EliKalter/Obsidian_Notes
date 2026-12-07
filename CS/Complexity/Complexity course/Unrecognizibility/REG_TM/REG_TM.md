Note: [[CS/Complexity/Complexity course/Decidability/Undecidable/REG_TM|REG_TM]] We have already shown that it is undecidable.

We will now show that assuming $REG_{TM}$ is recognizable, we can recognize $A_{TM}^c$.
Given $<T,w>$ construct a machine that for every input simulates $T$ on $w$ and if it accepts, it checks if the input was in some fixed non reg language, and accepts if it was. This machine, has a reg lang iff $T$ does not accept $w$. Since we have a recognizer for $REG_{TM}$ we can recognize $A_{TM}^c$.