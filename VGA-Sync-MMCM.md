# VGA Clock Generation with MMCM

Demonstrates Vivado IP Catalog, Clocking Wizard and instantiation of the Xilinx MMCM PRIMITIVE. First part of the guide shows how to use the IP with the clocking wizard added into the Vivado project. For situations where there is just a one-time need to setup an MMCM template for a certain configuration of clock reference then the second part of the guide shows how to generate the parameterized MMCM instance in a separate project and then import only the generated VHDL module without adding the clocking wizard to the final project. 

References:
 - [Vivado Design Suite 7 Series FPGA and Zynq 7000 SoC Libraries Guide (UG953)](https://docs.xilinx.com/r/en-US/ug953-vivado-7series-libraries/MMCME2_ADV)
 - [7 Series FPGAs Clocking Resources User Guide (UG472)](https://docs.xilinx.com/v/u/en-US/ug472_7Series_Clocking)
 - [Clocking Wizard LogiCORE IP Product Guide (PG065)](https://docs.xilinx.com/r/en-US/pg065-clk-wiz/Customizing-and-Generating-the-Core)

## Vivado Clocking Wizard

Open the _Clocking Wizard_ by selecting it from the IP Catalog.

<img src="images/VGA-Sync-MMCM/VKqJhr.png">

(Optionally) uncheck “Show disabled ports”. 
(Optionally) change Component Name `clk_wiz_0` to something else.
On the **Board** tab, _sys clock_ and _reset_ are selected under the Board Interface column .

<img src="images/VGA-Sync-MMCM/efZL5P.png">

On the **Output Clocks** tab, under _Output Freq_, 25.0 MHz is entered for use as the pixel clock for a VGA screen size of 800x600.
On the **Summary** tab, the Mult Counter field is set to 9.125 and the Divider Value is 36.5 which provide a 25 MHz clock from the 100 MHz system clock.

<img src="images/VGA-Sync-MMCM/dTAUfU.png">

After hitting OK on the Clocking Wizard dialog, hit _Generate_ from the Generate Output Products setup confirmation.

<p align="center">
<img src="images/VGA-Sync-MMCM/Ll7rKX.png" alt="Generate Output" width="464" height="552">
</p>

In the Sources window, select IP Sources and then expand under `clk_wiz_0`. Expand Instantiation Template then open `clk_wiz_0.vho` to find the Component Declaration and Instantiation Template that should be copied into the project. 

<img src="images/VGA-Sync-MMCM/UBEdu7.png">


## IP Generator
Create a new RTL project using the Basys 3 constraints and board definition. It will be a temporary project for running the Clock Wizard.

In FLOW NAVIGATOR pane, open IP INTEGRATOR, Create Block Design.

Design name: The default *design_1* can be changed to something more meaningful like `mmcm`
Directory: <Local to Project>  (or Choose Location...)
Specify source set: the default *Design Sources* seems fine

In the Diagram pane: Press the **+** button to add IP. Search 'clk' and choose Clocking Wizard.


In the Diagram pane, **Designer Assistance available**. *Run Connection Automation*
Check `clk_wiz_0`. *clk_in1* and *reset* should be populated in Select Board Part Interface. After clicking OK, *clk_in1* and *reset* have external port connection. 

<img src="images/VGA-Sync-MMCM/YlNPul.png">


## Customizing Block Design
After creating the new IP Block from the Clocking Wizard, the Block Design environment is active and the Diagram pane is opened up to the `clk_wiz_0` block. Otherwise the Block Design is opened by selecting _Open File_ from the properties menu.

<img src="images/VGA-Sync-MMCM/zhu5Va.png">


In the Diagram double-click the *Clocking Wizard* component (or select `Customize Block...` from *clk_wiz_0* in the menu). Proceed with clock settings as described in the section above.

<img src="images/VGA-Sync-MMCM/7DuanO.png">


Under the Design Sources Hierarchy, right-click on *design_1 (design_1.bd)* and select *Generate Output Products* from the menu. Under Synthesis Options, *Out of context per IP* (default).

<img src="images/VGA-Sync-MMCM/lCFDws.png">


The MMCM entity can be found in the generated file `<project>/ip/design_1_clk_wiz_0_0/design_1_clk_wiz_0_0_sim_netlist.vhdl`.

```vhdl
entity mmcm_clk_wiz_0_0 is
  port (
    clk_out1 : out STD_LOGIC;
    reset : in STD_LOGIC;
    locked : out STD_LOGIC;
    clk_in1 : in STD_LOGIC
  );
  attribute NotValidForBitStream : boolean;
  attribute NotValidForBitStream of mmcm_clk_wiz_0_0 : entity is true;
end mmcm_clk_wiz_0_0;
```

After importing the *sim_netlist.vhdl* into a project the `attribute NotValidForBitStream` must be removed or commented to use it in a synthesized design. 

```vhdl
architecture Behavioral of rtl_top is
    signal clk_25M : std_logic;
begin

    u_clk : entity work.mmcm_clk_wiz_0_0
    port map (
        clk_out1 => clk_25M,
        reset => reset,
        locked => open,
        clk_in1 => clk
    );
```

## Simulation Result

Simulation shows nearly 1us until the MMCM output clock is established. The output waveform period is 40 ns.

<img src="images/VGA-Sync-MMCM/WdyVUM.png">


Other helpful sources of information:
 - Some discussions on Digilent [here](https://forum.digilent.com/topic/4180-mmcm-dynamic-clocking/) and [here](https://forum.digilent.com/topic/24429-mmcm-configuration/)
 - Dr. R. James Duckworth [ECE 574: Modeling and Synthesis of digital systems](https://users.wpi.edu/~rjduck/ece574.htm) [MMCM Tutorial](https://users.wpi.edu/~rjduck/MMCM%20Vivado%20example%20VHDL.pdf)
 - [FPGA-Design-Flow-using-Vivado](https://github.com/xupgit/FPGA-Design-Flow-using-Vivado/blob/master/lab4.md)

[Next](VGA-Character-Generator)
