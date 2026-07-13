# Creating a New VHDL Project in Vivado

Launch Vivado and create a new Vivado project for the Basys 3 board
- Select _Create Project_ under _Quick Start_ menu on Vivado welcome page
- **Project Name** Assign _Project name_ and _Project location_
- **Project Type** Be sure RTL Project is selected

Click the _Create File_ button to add a new source file to the project
- Be sure _Target language_ and _File type_ is __VHDL__
- File name: the top-level entity is often named *your-project-name_top.vhd*

<p align="center">
<img src="images/New-Vivado-Project-Setup/RUjKIr.png" alt="New file" width="765" height="552">
</p>

Add Constraints file for the Basys 3 board
- download constraints files for Digilent boards from [the Digilent GitHub repo](https://github.com/Digilent/digilent-xdc)
- click _Add Files_ and browse to select _Basys-3-Master.xdc_
- “Copy constraints files into project" should usually be checked 

<p align="center">
<img src="images/New-Vivado-Project-Setup/KmWMlH.png" alt="Constraints file" width="756" height="600">
</p>


Assign Basys 3 board file to project
 - Be sure [Digilent board files](https://github.com/Digilent/vivado-boards.git) have been copied to `Vivado/2020.2/data/boards/board_files/` 
 - in the _Default Part_ dialog select the _Boards_ tab and then select _Basys3_

<p align="center">
<img src="images/New-Vivado-Project-Setup/y9YYno.png" alt="Basys 3 board file">
</p>

Define Module
 - Default _Entity name_ is the name already given to the VHDL top file under _Project Name_ 
 - The Architecture name can be modified as desired, or left as the default _Behavioral_
 - Enter I/O Port Definitions 

  | Port Name  | Direction  | Bus     | MSB  | LSB  |
  | :--------- | :-------:  | :---:   | :--: | :--: |
  | sw         | in         | Checked | 15   |  0   |
  | led        | out        | Checked | 15   |  0   |

Note about case of port names: VHDL is not case sensitive. However, it seems that the Port Names must match the case of the pin labels given in the constraints (.xdc) file.

<p align="center">
<img src="images/New-Vivado-Project-Setup/DbZS3r.png" alt="Module definition" width="608" height="428">
</p>


Inside the project open _top.vhd_

The entity should have the following port definition:

```vhdl
entity rtl_top is
    Port ( sw : in STD_LOGIC_VECTOR (15 downto 0);
           led : out STD_LOGIC_VECTOR (15 downto 0));
end rtl_top;
```

In the architecture block below, the LEDs are connected directly to the switches, allowing the switch states to update continuously:

```vhdl
architecture Behavioral of rtl_top is
begin

    led <= sw; -- LEDs connected directly to switches

end Behavioral;
```

In order to implement the design and program it to the FPGA, it will be necessary to finish setting up the constraints file for the Basys 3 board:
 - inside the project open _Basys-3-Master.xdc_
 - uncomment the lines under Clock signal, Switches, LEDs (lines in the .xdc file are commented with __#__ character)
 - Tip: highlight a series of lines, right-click and select "Toggle Line Comments" (or Ctrl+'/')

```tcl
# Clock signal
set_property -dict { PACKAGE_PIN W5   IOSTANDARD LVCMOS33 } [get_ports clk]
create_clock -add -name sys_clk_pin -period 10.00 -waveform {0 5} [get_ports clk]

# Switches
set_property -dict { PACKAGE_PIN V17   IOSTANDARD LVCMOS33 } [get_ports {sw[0]}]
set_property -dict { PACKAGE_PIN V16   IOSTANDARD LVCMOS33 } [get_ports {sw[1]}]
.
.
set_property -dict { PACKAGE_PIN R2    IOSTANDARD LVCMOS33 } [get_ports {sw[15]}]

# LEDs
set_property -dict { PACKAGE_PIN U16   IOSTANDARD LVCMOS33 } [get_ports {led[0]}]
set_property -dict { PACKAGE_PIN E19   IOSTANDARD LVCMOS33 } [get_ports {led[1]}]
.
.
set_property -dict { PACKAGE_PIN L1    IOSTANDARD LVCMOS33 } [get_ports {led[15]}]
```

To program the FPGA: 
- under **PROGRAM AND DEBUG**, run _Generate Bitstream_
- select _Open Hardware Manager_
- select _Open Target_
- select _Program Device_

Additional notes on working with the hardware within a Virtual Box environment:
- under Virtual Box Devices menu, select _USB_ and then _Digilent USB Device [0700]_ after connecting the Basys 3 to a USB port on the host PC
- Vivado _Hardware Manager_ errors may be avoided by closing HM after each programming session
- avoid switching out of the VM and then back to the host which can cause HM to lose connection to the Basys 3
- if HM loses connection to the Basys 3, try un-selecting and then re-selecting _Digilent USB Device [0700]_ under the Virtual Box Devices menu 

[Next](VHDL-Testbench)
