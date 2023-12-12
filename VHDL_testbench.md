# VHDL Testbench and Counters Demo

This demo presents a simple example of a VHDL design with a basic test bench (simulation environment).

Several demos on this site make use of the example code made available from Xilinx in accompaniment to [XST User Guide for Virtex-6, Spartan-6, and 7 Series Devices UG687](https://docs.xilinx.com/v/u/en-US/xst_v6s6). UG687 was written in support of Xilinx ISE (previous generation FPGA tool-suite), and those devices may be out of production, but the information and code examples still seem to be useful overall. Unfortunately there is apparently no longer an official direct link to the *XSTUG Examples* archive, but it may still be posted [in the AMD Xilinx support forum](https://support.xilinx.com/s/question/0D52E00006hpNo9SAE/xstugexamples-disappeared?language=en_US). Alternatively, the *XSTUG Examples* files have been made available [on github](https://github.com/thomasrussellmurphy/xilinx_xstug_examples).

In a [[new Vivado project|New-Vivado-Project-Setup]]:

- create new top-level *counters_top*
- add Files *counters_1.vhd* from "xstug_examples"
- add _Basys3.xdc_ constraints file
- I/O Port Definitions _clk_, _reset_, _led_


## Device Under Test

The following architecture example instantiates a counter from *counters_1.vhd* to use for the DUT. New signals are added for the counter output.

```vhdl
architecture archi of counters_top is
    signal count_q0 : std_logic_vector (3 downto 0);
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

Open *counters_tb* from within Project Manager, under Simulation Sources.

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

From Run Simulation menu, select Run Behavioral Simulation. 


<img align="center" src="https://github.com/red-bote/VHDL_Demos/raw/main/docs/images/eblflb.png">
<p>

Add signals to the waveform trace: 
 - expand *dut* in the _Scope_ tab
 - right click signals from the _Objects_ tab and select _Add to Wave Window_
 - expand *count_n0* to add the individual bits from the *std_logic_vector*
 - Right-click Run Simulation and select Relaunch Simulation, or click the Relaunch Simulation icon in the main toolbar.
 - Click _Zoom Fit_ to fit the entire trace into the waveform viewer
 - Zoom to inspect the clock signal and verify the clock period is 10 ns

Close the simulation and select Save to add *counters_tb_behav.wcfg* to the project.

## Counters Circuit

The pin definitions in the constraints file are required in order to implement a circuit. The external reset signal is assigned to the center button on the Basys3 board (_btnC_).

```
# Clock signal
set_property -dict { PACKAGE_PIN W5   IOSTANDARD LVCMOS33 } [get_ports clk]
create_clock -add -name sys_clk_pin -period 10.00 -waveform {0 5} [get_ports clk]

# LEDs
set_property -dict { PACKAGE_PIN U16   IOSTANDARD LVCMOS33 } [get_ports {led[0]}]
set_property -dict { PACKAGE_PIN E19   IOSTANDARD LVCMOS33 } [get_ports {led[1]}]
.
.
set_property -dict { PACKAGE_PIN E19   IOSTANDARD LVCMOS33 } [get_ports {led[15]}]

# Buttons
set_property -dict { PACKAGE_PIN U18   IOSTANDARD LVCMOS33 } [get_ports reset]
#set_property -dict { PACKAGE_PIN U18   IOSTANDARD LVCMOS33 } [get_ports btnC]

```

In this example, a series of 4-bit counters are cascaded together to create counts or word sizes wider than 4 bits. 

```vhdl
    u_counter0 : entity work.counters_1
    port map (
        C => clk,
        CLR => reset,
        Q => count_n0
        );

    u_counter1 : entity work.counters_1
    port map (
        C => count_n0(3), -- clocked from highest-bit of q_counter0
        CLR => reset,
        Q => count_n1
        );
.
.
.
    u_counter6 : entity work.counters_1
    port map (
        C => count_n5(3),
        CLR => reset,
        Q => count_n6
        );

    u_counter7 : entity work.counters_1
    port map (
        C => count_n6(3),
        CLR => reset,
        Q => count_n7
        );

    -- Form a 32-bit signal bus, but the tool will actually optimize the 
    -- circuit run time logic to drive the LEDs directly from the counters from
    -- which they are logically connected.
    count32(31 downto 28) <= count_n7;
    count32(27 downto 24) <= count_n6;
    count32(23 downto 20) <= count_n5;
    count32(19 downto 16) <= count_n4;
    count32(15 downto 12) <= count_n3;
    count32(11 downto 8) <= count_n2;
    count32(7 downto 4) <= count_n1;
    count32(3 downto 0) <= count_n0;
--    led(15 downto 12) <= count_n7;
--    led(11 downto 8) <= count_n6;
--    led(7 downto 4) <= count_n5;
--    led(3 downto 0) <= count_n4;
    led <= count32(31 downto 16);
```

[[Next|Up_Counter]]
