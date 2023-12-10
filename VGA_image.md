# VGA Test Image

A new VHDL entity _CRTC_ is defined, having ports to encapsulate the entire VGA interface. 

*vga_controller.vhd* and *hw_image_generator.vhd* are required from the previously mentioned [VGA Controller](https://forum.digikey.com/t/vga-controller-vhdl/12794) tutorial.

The (optional) naming convention for the ports is intended to help differentiate input and output ports by prepending 'i_' or 'i_' in the port definition.

```vhdl
entity CRTC is
    Port ( i_clk_vga : in STD_LOGIC; -- 25 Mhz
           i_reset_l : in STD_LOGIC;
           o_hsync : out STD_LOGIC;
           o_vsync : out STD_LOGIC;
           o_red : out STD_LOGIC_VECTOR (3 downto 0);
           o_green : out STD_LOGIC_VECTOR (3 downto 0);
           o_blue : out STD_LOGIC_VECTOR (3 downto 0));
end CRTC;
```

The VGA controller will reside inside the CRTC architecture, which also has a few signals defined for interconnection of the components:

```vhdl
architecture archi of CRTC is
    signal vga_col : integer;
    signal vga_row : integer;
    signal hsync : std_logic;
    signal vsync : std_logic;
    signal disp_ena : std_logic;
    signal RGB : std_logic_vector(23 downto 0);
begin
    u_vga_control : entity work.vga_controller
        generic map (
            h_pulse  => 96,
            h_bp     => 46,
            h_pixels => 640,
            h_fp     => 16,
            h_pol    => '0',
            v_pulse  => 2,
            v_bp     => 33,
            v_pixels => 480,
            v_fp     => 10,
            v_pol    => '0')
        port map(
            pixel_clk => i_clk_vga, -- 25 Mhz
            reset_n => i_reset_l,
            h_sync => hsync,
            v_sync => vsync,
            disp_ena => disp_ena,
            column => vga_col,
            row => vga_row,
            n_blank => open,
            n_sync => open
        );
end archi;

```

The *hw_image_generator* block is going to generate a very simple test image on the screen. The generic x y parameters are changed for the VGA standard screen. Finally, the signals from the component are connected to output ports. The image generator outputs 24-bit RGB so there is an intermediate step to remap that signal to the outgoing 12-bit RGB port.

```vhdl
    u_image_gen : entity work.hw_image_generator
    generic map(
        pixels_y => 240,
        pixels_x => 320)
    port map(
        disp_ena => disp_ena,
        row => vga_row,
        column => vga_col,
        red => RGB(23 downto 16),
        green => RGB(15 downto 8),
        blue => RGB(7 downto 0)
    );
    o_hsync <= hsync;
    o_vsync <= vsync;
    o_red <= RGB(23 downto 20);
    o_green <= RGB(15 downto 12);
    o_blue <= RGB(7 downto 4);
```

The top level instantiates the counter and the CRTC entities and connects the external IO ports.

```vhdl
architecture archi of vga_top is
    signal clk_count : std_logic_vector (3 downto 0);
    signal reset_l : std_logic;
begin
    reset_l <= not reset;

    u_clkdiv : entity work.counters_1
    port map(
        C => clk,
        CLR => reset,
        Q => clk_count
        );

    u_crtc : entity work.CRTC
    port map(
        i_clk_vga => clk_count(1),
        i_reset_l => reset_l,
        o_hsync => Hsync,
        o_vsync => Vsync,
        o_red => vgaRed,
        o_green => vgaGreen,
        o_blue => vgaBlue
        );
end archi;
```

[Next](VGA_file)
