Renders text on a VGA display using a [character generator ROM](https://github.com/mobluse/chargen-maker.git) implemented in VHDL.

# Generate Character ROM

Build the binary image of the zx81 character set (64 8x8 characters):

```shell
xubuntu@xubuntu-VirtualBox:~/hdl/chargen-maker$ ls -l  zx81.txt 
-rw-rw-r-- 1 xubuntu xubuntu 4671 Jan 28 20:50 zx81.txt
xubuntu@xubuntu-VirtualBox:~/hdl/chargen-maker$ ./build.sh 
xubuntu@xubuntu-VirtualBox:~/hdl/chargen-maker$ ls -l  zx81.bin 
-rw-rw-r-- 1 xubuntu xubuntu 512 Jan 28 20:52 zx81.bin
```

Create new VHDL file in the project. Run _hex2rom_ to convert character set binary image to VHDL ROM and write output to new VHDL file:

```shell
xubuntu@xubuntu-VirtualBox:~/hdl/VHDL_Coding/vga/vga_tilemap$ hex2rom -b ~/hdl/chargen-maker/zx81.bin charg_rom 9l8s > vga_tilemap.srcs/sources_1/imports/vga/charg_rom.vhd

xubuntu@xubuntu-VirtualBox:~/hdl/VHDL_Coding/vga/vga_tilemap$ tail -n12  vga_tilemap.srcs/sources_1/imports/vga/charg_rom.vhd
		when 000504 => D <= "00000000";	-- 0x01F8
		when 000505 => D <= "01111110";	-- 0x01F9
		when 000506 => D <= "00000100";	-- 0x01FA
		when 000507 => D <= "00001000";	-- 0x01FB
		when 000508 => D <= "00010000";	-- 0x01FC
		when 000509 => D <= "00100000";	-- 0x01FD
		when 000510 => D <= "01111110";	-- 0x01FE
		when 000511 => D <= "00000000";	-- 0x01FF
		when others => D <= "--------";
		end case;
	end process;
end;
```

The character ROM is organized as an array 512 deep by 8-bit words. Each word is 1 row of a 8x8 pixel character with 64 tiles in all.

# Character Generator Test Screen

The character ROM is addressed by the VGA scan row and column. Bits `(2 downto 0)` are decoded from the VGA scan column to select the pixel from the ROM data word. Decoding the ROM address from the scan row and column is simplified by using 8x8 character tiles.

```vhdl 
    -- address the ROM by vga_row
    p_charg_rom_addrgen : process(vga_row, vga_col)
    begin
        row_vector <= std_logic_vector(to_unsigned(vga_row, row_vector'length));
        col_vector <= std_logic_vector(to_unsigned(vga_col, col_vector'length));
        --charg_rom_addr <= row_vector(8 downto 0);
        --All 64 characters fit on 1 row of 640x480 display
        charg_rom_addr(8 downto 3) <= col_vector(8 downto 3);
        charg_rom_addr(2 downto 0) <= row_vector(2 downto 0);
    end process p_charg_rom_addrgen;

    u_charg_rom : entity work.charg_rom
	port map (
        Clk => clk_vga,
        A => charg_rom_addr, -- in std_logic_vector(8 downto 0);
        D => charg_rom_data -- out std_logic_vector(7 downto 0)
	);

    -- "shift" the pixel of the current scan column out of the character row data
    u_char_pix_mux: entity work.multiplexers_1
    port map(
        di => charg_rom_data,
        sel => col_vector(2 downto 0),
        do => pixel_bit
    );
    RGB <= (others => '1') when pixel_bit = '1' else (others => '0') ;
```

[Complete project](../blob/main/vga/vga_chargen/)
