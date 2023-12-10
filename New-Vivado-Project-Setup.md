# Creating a New VHDL Project in Vivado

These [VHDL](https://en.wikipedia.org/wiki/VHDL) projects target the [Digilent Basys 3 Artix-7 Fpga Trainer Board](https://digilent.com/shop/basys-3-artix-7-fpga-trainer-board-recommended-for-introductory-users/).


Launch Vivado and create a new Vivado project for the Basys 3 board
- Select _Create Project_ under _Quick Start_ menu on Vivado welcome page
- **Project Name** Assign _Project name_ and _Project location_
- **Project Type** Be sure RTL Project is selected

Create a new source file and add it to your project
- Be sure _Target language_ and _File type_ is __VHDL__
- File name: the filename of the top-level entity is often named *<project-name>_top.vhd*

Add Constraint file for the Basys 3 board
- Download constraints files for Digilent boards from [their GitHub repo](https://github.com/Digilent/digilent-xdc)
- Be sure “Copy constraints files into project” is checked, then _Add Files_ and browse to select _Basys-3-Master.xdc_ 

Assign Basys3 board file to project
 - Be sure [Digilent board files](https://github.com/Digilent/vivado-boards.git) have been copied to `Vivado/2020.2/data/boards/board_files/` 
 - in the _Default Part_ dialog select the _Boards_ tab and then select _Basys3_

Define Module
 - Default _Entity name_ is the name already given to the VHDL top file under _Project Name_ 
 - The Architecture name can be left as the default _Behavioral_ 
 - Enter I/O Port Definitions 

    | Port Name  | Direction  | Bus     | MSB  | LSB  |
    | :--------- | :-------:  | :---:   | :--: | :--: |
    | clk        | in         |         |      |      |
    | sw         | in         | Checked | 15   |  0   |
    | led        | out        | Checked | 15   |  0   |


Note about case of port names: VHDL is not case sensitive. However, it seems that the Port Names must match the case of the pin labels given in the constraints (.xdc) file.

Inside the project open _top.vhd_

The entity should have the following port definition:

```
ENTITY top IS
	PORT (
		clk : IN STD_LOGIC;
		sw : IN STD_LOGIC_VECTOR(15 DOWNTO 0);
		led : OUT STD_LOGIC_VECTOR(15 DOWNTO 0)
	);
END top;
```

The LEDs are connected directly to the switches, allowing the switch states to update continuously.

```
begin

    led <= sw; -- LEDs connected directly to switches

end Behavioral;
```

Configure Constraints for the Basys3 Board
 - Inside the project open _Basys3-Master.xdc_
 - Uncomment the lines under Clock signal, Switches, LEDs (line in the .xdc file are commented with __#__ character)
 - Tip: highlight a series of lines, right-click and select "Toggle Line Comments" (or Ctrl+'/')

Program the FPGA 
- Generate Bitstream
- Open Hardware Manager
- Open Target
- Program Device

Additional notes on working with the hardware within a Virtual Box VM:
- Don't forget to select the USB device under Virtual Box USB device menu after connecting Basys3 to USB port.
- Hardware Manager errors may be avoided by closing HM after each programming session.
- Avoid switching out of the VM back to the Host, as HM may not be able to connect to target again other than rebooting the VM.


[Next](VHDL_testbench)
