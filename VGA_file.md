# CRTC Controller

In this demo, image data is extracted from a bitmap (.bmp) file and used to initialize the memory array in *rams_20c* and displayed on a VGA monitor. This demo may possibly serve as a basis for a more generalized font/tile loader that can display text on screen out of the VHDL design (for example a CRT controller with character generator interfaced to a microprocessor core).

*rams_20c.data* must be copied to the same directory as *rams_20c.vhdl* e.g. 

`src/VHDL_Demos/vga/vga_bitmap/vga_bitmap.srcs/sources_1/imports/HDL_Coding_Techniques/rams/rams_20c.vhd`

The updated architecture has an instance of *rams_20c* with new signals defined to connect its ports. It is used as a ROM so _we_ and _din_ are terminated with 0. *ram_addr* is driven from *vga_row*, illustrating a VHDL _integer_ type converted to a *std_logic_vector* through the _unsigned_ macro. The VGA outputs are driven from *ram_dout*.

```vhdl
architecture archi of vga_top is

begin
    u_clkdiv : entity work.counters_1
    port map(
        C => clk,
        CLR => reset,
        Q => clk_count
        );

    clk_vga <= clk_count(1); -- pixel clock set to 25Mhz
    reset_l <= not reset;
    --------------------------------------------------

```

## Modify Image Generator for ROM Data

These modifications are made to the image generator:

 - *pixel_clk* added as input port to entity
 - *pix_address* and *pix_data* signals added to architecture
 - *p_pix_address* process provides the address to clock data out of the RAM
 - *u_vram* added to generate *pix_data* 
 - red green and blue signals from *pix_data*

```vhdl
ENTITY hw_image_generator IS
  PORT(
    pixel_clk :  IN   STD_LOGIC;
    disp_ena :  IN   STD_LOGIC;  --display enable ('1' = display time, '0' = blanking time)
    row      :  IN   INTEGER;    --row pixel coordinate
    column   :  IN   INTEGER;    --column pixel coordinate
    red      :  OUT  STD_LOGIC_VECTOR(7 DOWNTO 0) := (OTHERS => '0');  --red magnitude output to DAC
    green    :  OUT  STD_LOGIC_VECTOR(7 DOWNTO 0) := (OTHERS => '0');  --green magnitude output to DAC
    blue     :  OUT  STD_LOGIC_VECTOR(7 DOWNTO 0) := (OTHERS => '0')); --blue magnitude output to DAC
END hw_image_generator;

ARCHITECTURE behavior OF hw_image_generator IS

  signal pix_address : unsigned(5 downto 0);
  signal pix_data : std_logic_vector(31 downto 0);
BEGIN

  p_pix_address : process(pixel_clk, row, column)
  begin
    if rising_edge(pixel_clk) then
      if row = 0 and column = 0 then
        pix_address <= (others => '0');
      else
        pix_address <= pix_address + 1;
      end if;
    end if;
  end process p_pix_address;

  u_vram : entity work.rams_20c
    port map(
         clk => pixel_clk,
         we => '0',
         addr => std_logic_vector(pix_address),
         din => (others => '0'),
         dout => pix_data);
         
  PROCESS(disp_ena, row, column, pix_data)
  BEGIN

    IF(disp_ena = '1') THEN        --display time
      IF(row < pixels_y AND column < pixels_x) THEN
        red <= pix_data(23 downto 16);
        green  <= pix_data(15 downto 8);
        blue <= pix_data(7 downto 0);
      ELSE
        red <= (OTHERS => '1');
        green  <= (OTHERS => '1');
        blue <= (OTHERS => '0');
      END IF;
    ELSE                           --blanking time
      red <= (OTHERS => '0');
      green <= (OTHERS => '0');
      blue <= (OTHERS => '0');
    END IF;
  
  END PROCESS;
END behavior;
```

[Next](VGA_bmp_gen)
