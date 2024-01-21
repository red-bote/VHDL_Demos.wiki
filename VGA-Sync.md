This demo uses the [VGA Controller](https://forum.digikey.com/t/vga-controller-vhdl/12794) tutorial from the DigiKey TechForum presented by [Scott_1767 DigiKey Employee](https://forum.digikey.com/u/Scott_1767). Please checkout that tutorial but any questions about the information on this wiki page should be directed to [me](red.bote.dev@gmail.com).

# Interfacing the *Basys 3* to a VGA Display

The circuit drives 5 signals to the monitor:
 
 - Red
 - Green
 - Blue
 - Vsync
 - Hsync

The VGA output is, 4-bits for each of red, green and blue color components.

In a new project the following external ports are defined.

  | Port Name  | Direction  | Bus     | MSB | LSB  |
  | ---------- |:----------:| ------- |:---:| :---:|
  | clk        | in         |         |     |      |
  | reset      | in         |         |     |  0   |
  | sw         | in         | Checked | 15  |  0   |
  | Hsync      | out        | Checked | 15  |  0   |
  | Vsync      | out        | Checked | 15  |  0   |
  | vgaRed     | out        | Checked | 3   |  0   |
  | vgaGreen   | out        | Checked | 3   |  0   |
  | vgaBlue    | out        | Checked | 3   |  0   |

In the Basys 3 constraints (.xdc) file the center button _btnC_ is mapped to the top-level reset port:

```
##Buttons
set_property -dict { PACKAGE_PIN U18   IOSTANDARD LVCMOS33 } [get_ports reset]
#set_property -dict { PACKAGE_PIN U18   IOSTANDARD LVCMOS33 } [get_ports btnC]
```

The VGA demo is setup to drive a display screen of size 640x480, requiring a pixel clock of just over 25 Mhz. The VGA clock is derived with a counter dividing the 100 Mhz clock by 4.

## Clock Divider

Instantiate clock divider from [counters_1.vhd](https://github.com/red-bote/xilinx_xstug_examples/blob/master/HDL_Coding_Techniques/counters/counters_1.vhd). New signals are added for the counter output, VGA clock, inverted reset, and video on.

```vhdl
architecture Behavioral of vga_top is
    signal clk_count : std_logic_vector(3 downto 0);
    signal clk_vga : std_logic;
    signal reset_l : std_logic;
    signal video_on : std_logic;
begin
    u_clkdiv : entity work.counters_1
    port map(
        C => clk,
        CLR => reset,
        Q => clk_count
        );
    clk_vga <= clk_count(1); -- pixel clock set to 25Mhz
```

## VGA Controller

The default timings are for an HDMI screen, the VGA controller is instantiated with the generic values setup for 640x480 VGA mode. An active low *reset_n* is generated to match the *reset_n* input to the controller. The 12-bits of color signals are connected directly to switches allowing the screen to be filled with any combination of 4-bit red green and blue.

```vhdl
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

The *video_on* signal is active only while the raster scan location is within the viewable area of the display. 

[Next](VGA_ROM)
