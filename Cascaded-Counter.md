# Demo of Cascaded Counters

The _VHDL_Demos/xst/cascade_cntr_ project is a demonstration of cascading a series of 4-bit counters. 

An example of simulating 74163 counters in VHDL http://www.ece.uah.edu/~gaede/cpe422/05s_cpe422_chap2.pdf was helpful for developing this demo.

Create a new RTL project in Vivado, create a top VHDL file, and copy the Basys3 constraints into the project. External ports are created for _clk_ and _reset_, and enabled in the constraints file. 

Also create a simulation source file for the testbench (no I/O ports defined for the testbench).

Add (copy) the *counters_5.vhd* file from the XSTUG examples to the project. *counters_5* is a 4-bit Unsigned Up Counter with Asynchronous Reset and Clock Enable.

An instance of *counters_5* is added to the architecture, along with signals for the _Q_ output and the _CE_ *clock_enable* input (first instance always enabled so 1).

```vhdl
architecture Behavioral of rtl_project_top is
    signal cntr5_out_n0 : std_logic_vector(3 downto 0);
    signal cntr5_ce0 : std_logic;
begin
    cntr5_ce0 <= '1';

    u_cntr5_0 : entity work.counters_5
    port map(
        C => clk,
        CLR => reset,
        CE => cntr5_ce0,
        Q => cntr5_out_n0
        );
```

Successive instances of *counters_5* are added, with a carry-in bit simulated on the _CE_ input port. The carry-out bit is generated from the previous counter when its clock enable _CE_ becomes logic high AND has reached its modulus count and therefore has all ones "1111" on its output _Q_.

 ```vhdl
    cntr5_ce1 <= cntr5_out_n0(3) and cntr5_out_n0(2) and cntr5_out_n0(1) and cntr5_out_n0(0) and cntr5_ce0;

    u_cntr5_1 : entity work.counters_5
    port map(
        C => clk,
        CLR => reset,
        CE => cntr5_ce1,
        Q => cntr5_out_n1
        );
```

The simulation waveform shows that the cascade counter provides an 8-bit count. Also noting that the effect of the asynchronous reset is shown on *u_cntr5_0*, it is held in reset for a few clock cycles before the count commences.  

<p align="center">
[[images/counter/0diOba.png]]
</p>


[[Next|ROM_Array]]
