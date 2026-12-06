

>Def ($A_{LBA}$):
>	$A_{LBA}:=\{<L,w> \mid L \text{ is an LBA that accepts } w\}$.

>Therm:
>	$A_{LBA}$ is decidable.
>Proof:
>	[[LBA finite configurations|Recall]] that any LBA has finitely many configurations for a given word. Now, calc that number for the given LBA and word. Simulate the LBA for that many steps. If you ever reach a halting state, halt with the same status. If halting state was never reached, we are never going to halt (We have been to one config more than once, o.w. we would have need to cover one new config in each step, but we have made more steps than we have unique configs (dropping the halting states). Thus the chain from that config is going to repeat, and we are in a loop, that does not include a haling state), thus reject.


>Note:
>	Although $A_{LBA}$ is the same as $A_{TM}$ just restricted down to those TM's that are LBA's, and $A_{TM}$ is undecidable, still $A_{LBA}$ is decidable.
>	May not be very surprising as $A_{DFA}$ is also recognizable
>	May be surprising still as the DFA's are not TM's