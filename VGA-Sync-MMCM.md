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

