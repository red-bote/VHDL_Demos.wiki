Demonstrate VGA Controller with clock reference from Xilinx MMCM.

# Vivado Clocking Wizard

Open the _Clocking Wizard_ by selecting it from the IP Catalog.

[[images/VGA-Sync-MMCM/VKqJhr.png]]

(Optionally) uncheck “Show disabled ports”. 
On the **Board** tab, _sys clock_ and _reset_ are selected under the Board Interface column .

[[images/VGA-Sync-MMCM/efZL5P.png]]

On the **Output Clocks** tab, under _Output Freq_, 25.0 Mhz is entered for use as the pixel clock for a VGA screen size of 800x600.
On the **Summary** tab, the Mult Counter field is set to 9.125 and the Divider Value is 36.5 which provide a 25 Mhz clock from the 100 Mhz system clock.

[[images/VGA-Sync-MMCM/dTAUfU.png]]

After hitting OK on the Clocking Wizard dialog, hit _Generate_ from the Generate Output Products setup confirmation.

[[images/VGA-Sync-MMCM/Ll7rKX.png]]

In the Sources window, select IP Sources and then expand under `clk_wiz_0`. Expand Instantiation Template then open `clk_wiz_0.vho` to find the Component Declaration and Instantiation Template that should be copied into the project. 

[[images/VGA-Sync-MMCM/UBEdu7.png]]


The Clocking Wizard generated a template for the [MMCME2_ADV](https://docs.xilinx.com/r/en-US/ug953-vivado-7series-libraries/MMCME2_ADV) component. 

See example:
https://forum.digilent.com/topic/4180-mmcm-dynamic-clocking/

From Clocking Wizard project:
vga_mmcm.cache/ip/2020.2/3a08821f3800a1b4/clk_wiz_0_sim_netlist.vhdl


# IP Generator
Create new RTL project with Basys3 constraints and board definition. It will be a temporary project for running the Clock Wizrd

From PROJECT MANAGER, IP INTEGRATOR, Create Block Design

Design name: default (design_1)
Director: <Local to Project>  (or Choose Location...)
Specify source set: Design Sources

Press the **+** button to add IP. Search 'clk' and choose Clocking Wizard

Designer Assistance available. Run Connection Automation
Check `clk_wiz_0` and *clk_in1* and *reset* should be populated. After clicking OK the *clk_in1* port should be connected to *sys_clock*. 

In the Diagram double click the *Clocking Wizard* component. Proceed with clock settings as described in the section above.

Under the Design Sources Hierarchy, right-click on *design_1 (design_1.bd)* and select *Generate Output Products* from the menu. Under Synthesis Options, *Out of context per IP* (default).


project_1/project_1.gen/sources_1/bd/design_1/ip/design_1_clk_wiz_0_0/design_1_clk_wiz_0_0_sim_netlist.vhdl

Comment out or remove:
```
  attribute NotValidForBitStream : boolean;
  attribute NotValidForBitStream of design_1_clk_wiz_0_0 : entity is true;
```
