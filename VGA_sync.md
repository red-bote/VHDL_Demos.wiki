# VGA Demo in VHDL on Basys3

This demo uses the [VGA Controller](https://forum.digikey.com/t/vga-controller-vhdl/12794) tutorial from the DigiKey TechForum presented by [Scott_1767 DigiKey Employee](https://forum.digikey.com/u/Scott_1767), please checkout that tutorial but any questions about the information on this wiki page should be directed to [me](red.bote.dev@gmail.com).

Interfacing the Basys3 to a VGA monitor requires a circuit that drives 5 signals to the monitor:
 
 - Red
 - Green
 - Blue
 - Vsync
 - Hsync

The Basys3 design provides for 12-bit color to drive the VGA output, that is, 4-bits for each of red, green and blue color components.

The new project will require the following output pins defined. Note about case of port names: VHDL is not case sensitive. However, it seems that the Port Names must match the case of the pin labels given in the constraints (.xdc) file. 

| Port Name  | Direction  | Bus     | MSB  | LSB  |
| ---------- |:----------:| -----   | :---:| :---:|
| clk        | in         |         |      |      |
| reset      | in         |         |      |      |
| sw         | in         | Checked | 15   | 0    |
| Hsync      | out        | Checked | 15   |  0   

    | Vsync      | out        | Checked | 15  |  0   
    | vgaRed     | out        | Checked | 3   |  0   
    | vgaGreen   | out        | Checked | 3   |  0   
    | vgaBlue    | out        | Checked | 3   |  0   

    | Port Name  | Direction  | Bus     | MSB | LSB  
    | ---------- |:----------:| ------- |:---:| :---: 
    | clk        | in         |         |     |      
    | reset      | in         |         |     |  0   
    | sw         | in         | Checked | 15  |  0   
    | Hsync      | out        | Checked | 15  |  0   
    | Vsync      | out        | Checked | 15  |  0   
    | vgaRed     | out        | Checked | 3   |  0   
    | vgaGreen   | out        | Checked | 3   |  0   
    | vgaBlue    | out        | Checked | 3   |  0   

Uncomment the pin definitions in the Basys3 constraints (.xdc) file. The Basys3 doesn't really have a spare input that can be dedicated to reset but it's nice to have a reset button. In these examples the center button _btnC_ is mapped to the top-level reset port:

```
##Buttons
set_property -dict { PACKAGE_PIN U18   IOSTANDARD LVCMOS33 } [get_ports reset]
#set_property -dict { PACKAGE_PIN U18   IOSTANDARD LVCMOS33 } [get_ports btnC]
```

The VGA demo is setup to drive a display screen of size 640x480, requiring a pixel clock of just over 25 Mhz. The Basys 3 system clock is 100 Mhz. A counter is used to divide the system clock to the lower frequency, an easy workable option because 25 Mhz is can be obtained by dividing the 100 Mhz clock by 4. The resulting 25 Mhz is close enough to the standard that the monitor is able to synchronize the image. 

Signals with high fanout such as clocks and resets may require special attention to be implemented correctly in the FPGA. Design rule checks inside the implementation workflow will issue warnings if the tool is not able to implement the clock signals with adequate buffering.


I will incorporate [Scott's VGA Controller](https://forum.digikey.com/t/vga-controller-vhdl/12794) into several of my demos, I like that it can be used for the most part with essentially no modification in my projects. Even though the default timings are for an HDMI screen, the values are set with VHDL generics, allowing the screen size to be reconfigured to 640x480 without modifying the original code.

Download VGA Controller VHDL from the Code Downloads on [the project page](https://forum.digikey.com/t/vga-controller-vhdl/12794). Import *counters_1.vhd* from the XST examples in a new Vivado project.


## Create simulation test bench
Simulation is used to show that the counter is divided to create a VGA clock of 25 Mhz. 

These steps create a VHDL file that instantiates the VHDL circuit design into a simulation test-bench environment.
- In Add Sources dialog, select _Add or create simulation sources_
- In Create Source File, enter e.g. "vga_tb" as the file name
- Test benches have no external ports so just hit OK in Module Definition to finish creating the file

This test bench is not very original or sophisticated, it instantiates the device-under-test and generates signals to drive the _clk_ and _reset_ input ports. Unused outputs are mapped to the VHDL reserved word _open_. The clock period of 10 ns signifies the 100 Mhz system clock on the Basys3.

```
architecture Behavioral of vga_tb is
    SIGNAL clk : std_logic := '0'; -- must be initialized
    SIGNAL reset : std_logic;
begin
    clk <= NOT clk AFTER 5ns;
    reset <= '1', '0' AFTER 10ns;

    dut : entity work.vga_top
    port map(
        clk => clk,
        reset => reset,
        sw => (others => '0'),
        led => open,
        Hsync => open,
        Vsync => open,
        vgaRed => open,
        vgaGreen => open,
        vgaBlue => open
        );
end Behavioral;
```

## Clock Divider

Instantiate clock divider from *counters_1.vhd*. New signals are added for the counter output, VGA clock, inverted reset, and video on.

```
architecture Behavioral of vga_top is
    signal clk_count : std_logic_vector(3 downto 0);
    signal clk_vga : std_logic;
    signal reset_l : std_logic;
    signal video_on : std_logic;
begin
    q_clkdiv : entity work.counters_1
    port map(
        C => clk,
        CLR => reset,
        Q => clk_count
        );
    clk_vga <= clk_count(1); -- pixel clock set to 25Mhz
```

Simulation is used to show that the counter is divided to create a VGA clock of 25 Mhz.

Ideally, the VGA clock should be brought out to a spare output pin and connected to an oscilloscope to verify the frequency. 


## VGA Controller

The VGA controller is instantiated with the generic values setup for 640x480 VGA mode. An active low *reset_n* is generated to match the *reset_n* input to the controller. A very simple image generator uses the switches to set a 12-bit RGB color with which to fill the screen.

```
    reset_l <= not reset;
    u_vga_control : entity work.vga_controller
        GENERIC map (
            h_pulse  => 96,
            h_bp     => 46, -- verify
            h_pixels => 640,
            h_fp     => 16,
            h_pol    => '0',
            v_pulse  => 2,
            v_bp     => 33,
            v_pixels => 480,
            v_fp     => 10,
            v_pol    => '0')
        port map(
            pixel_clk => clk_vga, -- 25 Mhz
            reset_n => reset_l,
            h_sync => Hsync,
            v_sync => Vsync,
            disp_ena => video_on,
            column => open, -- pixel_x,
            row => open, -- pixel_y,
            n_blank => open,
            n_sync => open
        );
    vgaRed    <= sw(11 downto 8) when video_on = '1' else (others => '0');
    vgaGreen  <= sw(7 downto 4) when video_on = '1' else (others => '0');
    vgaBlue   <= sw(3 downto 0) when video_on = '1' else (others => '0');
```
*pixel_x* and *pixel_y* provide the current location of the raster scan, but are not required for this simple demonstration and are wired to _open_. 

The *video_on* signal is active only while the raster scan coincides with valid pixel data within the viewable area of the display. 


[Next](VGA_ROM)
