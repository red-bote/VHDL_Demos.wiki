
Two out instructions are shown in the simulation timing diagram. 

$8A is placed on the bottom half (A0 through A7) of the address bus 

The contents of Register A ($AB) also appear on the top half (A8 through A15) of the address bus at this time. 

Then the byte contained in A ($AB) is placed on the data bus (DO)

The details of the output port timing is not quite as a real Z80, but overall is compatible. There is [some discussion here](https://www.fpgarelated.com/showthread/comp.arch.fpga/78948-3.php)

3 M-cycles, 11 T-states (4, 3, 4)  (T-state #1 in M-state #3 lengthened to 2 clock cycles)

[[images/T80-Port-IO/WYKWmE.png]]