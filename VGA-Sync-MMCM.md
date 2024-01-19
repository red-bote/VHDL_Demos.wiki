Demonstrate VGA Controller with clock reference from Xilinx MMCM.

# Vivado Clocking Wizard

Open the _Clocking Wizard_ by selecting it from the IP Catalog.

[[images/VGA-Sync-MMCM/VKqJhr.png]]

(Optionally) uncheck “Show disabled ports”. 
In the Board tab, _sys clock_ and _reset_ are selected under the Board Interface column .

[[images/VGA-Sync-MMCM/efZL5P.png]]

Under _Output Freq_, 25.0 Mhz is entered for use as the pixel clock for a VGA screen size of 800x600.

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

