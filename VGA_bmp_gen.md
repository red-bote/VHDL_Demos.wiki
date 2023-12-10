# Loading Data from Bitmap File

Demonstrates using VHDL file IO to load image data from a _.bmp_ file. The file is encoded as ASCII readable characters and the data formatted as a 32-bit binary representation.

A bitmap file can be encoded as 32-bit RGBx and to simplify things simply skip past the header to the actual image data. Header size can be expected 70 bytes. To confirm the example bitmap of 32x16 RGBx using shell commands:

```
$ ls -l rgb.bmp 
-rwxrwxr-x 1 xubuntu xubuntu 2118 Dec  4 19:34 rgb.bmp
$ file rgb.bmp 
rgb.bmp: PC bitmap, Adobe Photoshop with alpha channel mask, 32 x 16 x 32
$ echo 2118-32*16*4 | bc -l 
70

```

If _imagemagick_ is installed, the `identify` command is available to provide information about the file.

The following command reads the bitmap file, skips the header and dumps the image data to the rams data file in the expected format:

```

dd if=rgb.bmp bs=1 skip=70 | xxd -b -c 4  | cut -c11-45 | sed 's/\ //g' > vga_bitmap.srcs/sources_1/imports/rams/rams_20c.data

$ head  vga_bitmap.srcs/sources_1/imports/rams/rams_20c.data
11111111111111111111111100000000
11111111111111111111111100000000
11111111111111111111111100000000
11111111111111111111111100000000
00000000000000001111111100000000
00000000000000001111111100000000
00000000000000001111111100000000
00000000000000001111111100000000
00000000000000001111111100000000
00000000000000001111111100000000

```


Note: requires _Reset Behavioral Simulation_ or _Reset Synthesis Run_ in order to completely "rebuild" the circuit so that alterations to the external data are propagated into the data array of the RAM. 

The *hw_image_generator.vhd* file from the [VGA tutorial](https://forum.digikey.com/t/vga-controller-vhdl/12794) is modified with a crude address generator that interfaces with the data ROM and displays the image tile in a fixed location.

```
ARCHITECTURE behavior OF hw_image_generator IS

  signal pix_address : unsigned(5 downto 0) := (others => '0'); -- initialize for simulation
  signal pix_data : std_logic_vector(31 downto 0);

  signal column_r : unsigned(9 downto 0);
BEGIN

  p_pix_address : process(pixel_clk, row, column)
  begin
    if rising_edge(pixel_clk) then
      if(row < pixels_y AND column < pixels_x) THEN
        pix_address <= pix_address + 1;
      elsif (row >= pixels_y AND column >= pixels_x) OR (row = 0 AND column = 0) then
        pix_address <= (others => '0');
      end if;

      column_r <= to_unsigned(column, column_r'length);

    end if;
  end process p_pix_address;

  u_vram : entity work.rams_20c
    port map(
         clk => pixel_clk,
         we => '0',
         addr => std_logic_vector(pix_address),
         din => (others => '0'),
         dout => pix_data);
         
  PROCESS(disp_ena, row, column_r, pix_data)
  BEGIN
    IF(disp_ena = '1') THEN        --display time
--      IF(row < pixels_y AND column < pixels_x) THEN
      IF(row < pixels_y AND column_r < pixels_x) THEN
        red <= pix_data(15 downto 8);
        green  <= pix_data(23 downto 16);
        blue <= pix_data(31 downto 24);
      ELSE
        red <= (OTHERS => '0');
        green  <= (OTHERS => '0');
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

The test image is setup so that the data can be identified in the simulator window. The first column is off-red, followed by 3 pixels of white, then red green and blue stripes of 8 pixels each. 

<img align="center" width="128" height="64" src="images/1WJAEZ.bmp">


[[images/1WJAEZ.bmp]] 

![Alt text](/path/to/img.jpg "image title")
<br>

The screenshot below illustrates in simulation why the visible image is off by 1 pixel per column. *pix_data* is delayed 1 clock behind the corresponding *pix_address* which means that syncing the image to column 0 is incorrect. What is seen on the screen is the pixel from ROM address 0x00 appears in both scan column 0 and column 1, followed by 3 columns of white, then the red stripe and so on.

<img align="center" width="1560" height="364" src="images/a8RSXd.png">


The image displayed is affected on the right side, after the 3 pixel columns of white, the violet pixel at ROM address 0x31 doesn't clock out of the ROM until actually column 32 is scanned.

<img align="center" width="952" height="262" src="images/53cvKz.png">

*pix_data* is synchronized to *column_r* in the following simulation waveforms.

<img align="center" width="952" height="262" src="images/1L8xac.png">

column_r {29..31}

<img align="center" width="952" height="262" src="images/KmWMlH.png">


Note the simulation waveforms indicate that from reset, the *disp_ena* signal is not on until the first rising edge of *pixel_clk*. However on subsequent lines, rising edge of *disp_ena* will coincide with column=0.

[Next](VGA_bitmap)

