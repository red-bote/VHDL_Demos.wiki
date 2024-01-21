# Loading Bitmap Image Data from ROM

In this demo, [Block RAM (used as ROM](https://github.com/red-bote/xilinx_xstug_examples/blob/master/HDL_Coding_Techniques/rams/rams_20c.vhd) is _modified_**?** for loading image data from a _.bmp_ file for display on a VGA monitor.

The [data file](https://github.com/red-bote/xilinx_xstug_examples/blob/master/HDL_Coding_Techniques/rams/rams_20c.data) must also be copied to the same directory as *rams_20c.vhdl* e.g. 

`src/VHDL_Demos/vga/vga_bitmap/vga_bitmap.srcs/sources_1/imports/HDL_Coding_Techniques/rams/rams_20c.vhd`

In a [[new Vivado project|New-Vivado-Project-Setup]]

The updated architecture has an instance of *rams_20c* with new signals defined to connect its ports. It is used as a ROM so _we_ and _din_ are terminated with 0. *ram_addr* is driven from *vga_row*, illustrating a VHDL _integer_ type converted to a *std_logic_vector* through the `unsigned` macro. The VGA outputs are driven from *ram_dout*.  

```vhdl
architecture archi of vga_top is
    signal clk_count : std_logic_vector(3 downto 0);
    signal clk_vga : std_logic;
    signal reset_l : std_logic;
    signal video_on : std_logic;

    signal ram_dout : std_logic_vector(31 downto 0);
    signal ram_addr : std_logic_vector(5 downto 0);
    signal vga_col : integer;
    signal vga_row : integer;
begin

    vgaRed    <= ram_dout(11 downto 8) when video_on = '1' else (others => '0');
    vgaGreen  <= ram_dout(7 downto 4) when video_on = '1' else (others => '0');
    vgaBlue   <= ram_dout(3 downto 0) when video_on = '1' else (others => '0');

    ram_addr <= std_logic_vector( to_unsigned(vga_row, ram_addr'length ));

    u_vram : entity work.rams_20c
    port map(
         clk => clk,
         we => '0',
         addr => ram_addr,
         din => (others => '0'),
         dout => ram_dout
         );

    u_clkdiv : entity work.counters_1
    port map(
        C => clk,
        CLR => reset,
        Q => clk_count
        );

    clk_vga <= clk_count(1); -- pixel clock set to 25Mhz
    reset_l <= not reset;
    --------------------------------------------------
    u_vga_control : entity work.vga_controller
        GENERIC map (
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
            pixel_clk => clk_vga, -- 25 Mhz
            reset_n => reset_l,
            h_sync => Hsync,
            v_sync => Vsync,
            disp_ena => video_on,
            column => vga_col,
            row => vga_row,
            n_blank => open,
            n_sync => open
        );
```

[Next](VGA_image)
