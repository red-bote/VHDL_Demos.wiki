The example project presented on this page demonstrates reading and writing a block RAM in VHDL. 

[[images/bram/XlBYeU.png]]

*btn_U* advances a counter through *u_accum* that in turn steps the address input of *u_ram*.
_SUM_ output of *u_adder* is connected to data input _di_ of *u_ram*. 
The _A_ input of *u_adder* is connected to the _do_ output of *u_ram*. The _B_ input of *u_adder* is connected to a std_logic_vector that is all 0 most of the time, except on the rising edge of *btn_D* the input _B_ becomes a vector of "0001". The signal from *btn_D* is also wired to write enable port _we_ on the RAM causing the incremented SUM to be stored at the presently addressed RAM location.

The address bus (6 bits) is connected to LEDs [15:10]. In the circuit shown in the diagram above, just the lower 4 data bits are connected to LEDs [3:0]. The accumulator width is intentionally limited to 4 bits so the *btn_U* is pushed 16 times to cycle the entire 4-bit address space. Similarly *u_adder* is 4-bits wide so *btn_D* can cycle the data space with 16 pushes. 

 