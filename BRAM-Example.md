The example project presented on this page demonstrates reading and writing a block RAM in VHDL. 

[[images/bram/XlBYeU.png]]

*btn_U* advances a counter through *u_accum* that in turn steps the address input of *u_ram*.
_SUM_ output of *u_adder* is connected to data input _di_ of *u_ram*. 
The _A_ input of *u_adder* is connected to the _do_ output of *u_ram*. The _B_ input of *u_adder* is connected to a std_logic_vector that is all 0 most of the time, except on the rising edge of *btn_D* the input _B_ becomes a vector of "0001". The signal from *btn_D* is also wired to write enable port _we_ on the RAM causing the incremented SUM to be stored at the presently addressed RAM location.

 