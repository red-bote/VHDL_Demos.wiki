# VHDL Testbench and Counters Demo

This [demo](https://github.com/red-bote/VHDL_Demos/tree/main/counter) presents a simple example of a VHDL design with a basic test bench (simulation environment).

Several demos on this site make use of the example code made available from Xilinx in accompaniment to [XST User Guide for Virtex-6, Spartan-6, and 7 Series Devices UG687](https://docs.xilinx.com/v/u/en-US/xst_v6s6). UG687 was written in support of Xilinx ISE (previous generation FPGA tool-suite), and those devices may be out of production, but the information and code examples still seem to be useful overall. Unfortunately there is apparently no longer an official direct link to the *XSTUG Examples* archive, but it may still be posted [in the AMD Xilinx support forum](https://support.xilinx.com/s/question/0D52E00006hpNo9SAE/xstugexamples-disappeared?language=en_US). Alternatively, the *XSTUG Examples* files have been made available [on github](https://github.com/thomasrussellmurphy/xilinx_xstug_examples).

In a [[new Vivado project|New-Vivado-Project-Setup]]:

- create new top-level *counters_top*
- add *counters_1.vhd* from "xstug_examples" 
- add _Basys3.xdc_ constraints file
- I/O Port Definitions _clk_, _reset_, _led_


## Device Under Test

The VHDL top-level instantiates a [4-bit unsigned up counter with an asynchronous reset](https://github.com/red-bote/xilinx_xstug_examples/blob/master/HDL_Coding_Techniques/counters/counters_1.vhd). The top-level is instantiated as the DUT in a VHDL benchtest. New signals are added for the counter output. 

```vhdl
architecture archi of counters_top is
    signal count_n0 : std_logic_vector (3 downto 0);
begin
    u_counter0 : entity work.counters_1
    port map (
        C => clk,
        CLR => reset,
        Q => count_n0
        );
end archi;
```

## Testbench Top Level

These steps create a VHDL file that integrates the VHDL circuit design into the simulation environment.

[[images/new_prj/MIpewL.png|alt="test bench"]]

- in _Add Sources_ dialog, select _Add or create simulation sources_
- in _Add or Create Simulation Sources_ dialog, click _Create File_ 
- in _Create Source File_, enter a suitable file name for the test-bench file e.g. *project_name_tb*
- test benches have no external ports so just hit OK in _Module Definition_ to finish creating the file

<img align="center" src="https://github.com/red-bote/VHDL_Demos/blob/main/docs/images/AnsxPV.png">
<p>

Open *counters_tb* from within PROJECT MANAGER, under Simulation Sources.

[[images/XAlnWZ.png|alt="test bench"]]


The following architecture example illustrates the simple test bench in it's most basic form. It instantiates the device-under-test and generates signals to drive the *clk* and *reset* input ports. Unused outputs are mapped to the VHDL reserved word _open_. The clock period of 10 ns signifies the 100 Mhz system clock on the Basys3.

```vhdl
architecture testbench of counters_tb is
    SIGNAL clk : std_logic := '0'; -- must be initialized
    SIGNAL reset : std_logic;
begin
    clk <= NOT clk AFTER 5ns;
    reset <= '1', '0' AFTER 10ns;

    dut : entity work.counters_top
    port map(
        clk => clk,
        reset => reset,
        led => open
        );
end testbench;
```

With the DUT instantiated, *Simulation_Sources* will be refreshed to portray *counters_top* underneath the hierarchy of sim_1.

## Run Behavioral Simulation

From _Run Simulation_ menu, select _Run Behavioral Simulation_. 

<img align="center" src="https://github.com/red-bote/VHDL_Demos/raw/main/docs/images/eblflb.png">
<p>

Add signals to the waveform trace: 
 - expand *dut* in the _Scope_ tab
 - signals can be added to simulation traces by right-clicking objects in _Scope_ or _Objects_ and selecting _Add to Wave Window_
 - right click *u_counter0* and add it to the Wave Window to quickly plot all its signals
 - right-click _Run Simulation_ and select _Relaunch Simulation_, or click the _Relaunch Simulation_ icon in the main toolbar
 - click _Zoom Fit_ to fit the entire trace into the waveform viewer
 - click+drag on the Wave Window for _Zoom X Range_ a selected area on the trace
 - right-click in the waveform window to Add Marker from the Markers menu 
 - _Q_ does not increment until the next rising _clk_ after _reset_ is released

[[images/counter/ucSXGj.png|alt="test bench"]]

Close the simulation and select _Save_ to add *counters_tb_behav.wcfg* to the project.

## VHDL Types and Libraries
This part may get moved and expanded once my understanding is more complete.

New design sources files created in Vivado are provided with a default header template that includes references to the standard libraries installed with the tool:

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

-- Uncomment the following library declaration if using
-- arithmetic functions with Signed or Unsigned values
--use IEEE.NUMERIC_STD.ALL;
``` 

Missing library references result in errors such as 

```
`[Synth 8-944] 0 definitions of operator "+" match here`
```

so generally it can be assumed that `use IEEE.NUMERIC_STD.ALL` will be necessary.
A lot of existing VHDL files, such as the examples in the XSTUG archive, are likely to have the line `use ieee.std_logic_unsigned.all;` instead. 
For the most part, use of `ieee.numeric_std` [is encouraged](https://stackoverflow.com/questions/45704135/when-to-use-vhdl-library-std-logic-unsigned-and-numeric-std) instead of `ieee.std_logic_unsigned`, which is apparently a compatibility holdover from legacy vendor library implementations and not actually an IEEE standard. `ieee.numeric_std` provides similar capabilities to *std_logic_unsigned* but is not completely equivalent. As an example, *counters_1.vhd* is shown below, converted to use `ieee.numeric_std`:

```vhdl
library ieee;
use ieee.std_logic_1164.all;
--use ieee.std_logic_unsigned.all;
use IEEE.NUMERIC_STD.ALL;

entity counters_1 is
    port(C, CLR : in std_logic;
         Q : out std_logic_vector(3 downto 0));
end counters_1;

architecture archi of counters_1 is
--    signal tmp: std_logic_vector(3 downto 0);
    signal tmp: unsigned(3 downto 0);
begin
    process (C, CLR)
    begin
        if (CLR='1') then
            tmp <= "0000";
        elsif (C'event and C='1') then
            tmp <= tmp + 1;
        end if;
    end process;

--    Q <= tmp;
    Q <= std_logic_vector(tmp);

end archi;
```

`signal tmp` is now type _unsigned_, but otherwise is still a vector of 4 logic bits. However, the assignment to _Q_ becomes `Q <= std_logic_vector(tmp)`. 

[[Next|Up_Counter]]
