Renders text on a VGA display using a [character generator ROM](https://github.com/mobluse/chargen-maker.git) implementated in VHDL.

Character generator ROM was used once to generate a binary file containing the zx81 character set (64 8x8 characters) and then use hex2rom to convert the binary to a VHDL ROM.

Hex2ROM is also used to generate a simulated VRAM containing a meaningful image or pattern.

# Generate Character ROM

Build the binary image of the zx81 character set:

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


