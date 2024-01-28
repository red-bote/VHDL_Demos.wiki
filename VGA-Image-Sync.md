This demo expands on the [[previous guide|VGA-Bitmap]] that discussed extracting data from bitmap a file to generate an image on a VGA display.

In this guide the image is extracted from the bitmap data and converted to VHDL by a conversion utility hex2rom. The [[synchronization of the image|VGA-Bitmap#synchronization-of-image-with-scan-signal]] synchronization of the image with the scan signal is analyzed more extensively.

# Converting Test Image

_hex2rom_ is distributed with the T80 CPU core from [OpenCores.org](https://opencores.org/projects/t80) but possibly found [other](https://github.com/bear24rw/sggoc/tree/master/fpga/sggoc/vhdl/rtl/t80/sw) [places](https://github.com/mist-devel/T80).

Compile with gcc and copy into _$PATH_. If there's a compile error try adding header for `cstring`
```
hex2rom.cpp:630:8: error: ‘strcmp’ was not declared in this scope
  630 |    if (strcmp(argv[1], "-b"))

< #include <cstring>
```

The bitmap file is converted to 32-bit to facilitate import into VHDL:

<p align="center">
[[images/VGA-Image-Sync/42R0mS.png]]
</p>

The bitmap file has a 70-byte information header that is stripped off so that just the RGB data is converted to a VHDL file. The file attributes of image size and data format are assumed and the header would interfere with aligning the data correctly into 32-bit words in the VHDL file.

```
# strip .bmp header and write to intermediate file
dd if=rgb.bmp  bs=1 skip=70 of=rgb.dat
# convert to a VHDL file
hex2rom -b rgb.dat bmp_rom   10l32s  >  rtl_project.srcs/sources_1/new/bitmap.vhd
```

The arguments used with _hex2rom_ are:

```
-b option is specified the file is read as a binary file

The format string has the format AEDOS where:
  A = Address bits (10)
  E = Endianness, l or b (l)
  D = Data bits (32)
  O = ROM type: (s) for synchronous ROM
```

# Verify Timings

The following table is based on [Tiny VGA 640 x 480 @ 60 Hz](http://tinyvga.com/vga-timing/640x480@60Hz) but the times are measured in simulation and the length in pixels calculated based on a VGA clock frequency of 25 Mhz. 

On the Basys 3 board, the VGA pixel clock period for 640x480@60Hz is 40 ns (100Mhz / 4 or 10ns * 4) which _approximates_ correct frequency of 25.175 MHz.
 
To measure a time interval in Vivado simulation, click wave trace at measurement start point, hold shift and then click wave trace at end point.
 
  **Horizontal Timing**

  | Scanline Part | Time      | Pixels | Comment
  | ------------- | --------- | -----: | -------
  | Visible       | 25.6 us   |    640 | 25.6us / 0.04us = 640
  | Fp            | 640.0 ns  |     16 | 640ns / 40ns = 16
  | Bp            | 1920.0 ns |     48 | 1920ns / 40ns = 48
  | Sync Pulse    | 3.84 us   |     96 | 3.84us / .04us = 96
  | 1 Line        | 32.0 us   |    800 | 32us / 0.040us = 800
 
  **Vertical Timing**

  | Frame Part | Time      | Lines | Comment
  | ---------- | --------  | ----: | -------
  | Visible    | 16.8 ms   | 525   | 16800us / 32us = 525
  | Fp         | 320.0 us  | 10    | 320.0us / 32us = 10 (Fp starts on line 479 at RE of column 0)
  | Bp         | 1056.0 us | 33    | 1056u / 32us = 33 (Bp ends on line 479 at FE of column 639)
  | Sync Pulse | 64.0 us   | 2     | 64.0us /32.0us = 2

