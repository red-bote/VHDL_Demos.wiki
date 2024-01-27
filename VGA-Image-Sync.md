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

Refer to timing chart on [Tiny VGA](http://tinyvga.com/vga-timing/640x480@60Hz)

VGA Pixel clock period is 40ns (100 Mhz / 4 or 10ns * 4) which only _approximates_ correct frequency of 	25.175 MHz.
In Vivado simulation, click wave trace, hold shift and click wave trace again to measure time between two points on waveform.
 
  Horizontal Timing

  | Scanline Part | Time      | Pixels | Comment
  | ------------- | --------- | -----: | -------
  | Visible       | 25.6 us   |    640 | 
  | Fp            | 640.0 ns  |     16 |
  | Bp            | 1840.0 ns |     46 | spec says 48 pixels
  | Sync Pulse    | 3.84 us   |     96 |
  | 1 Line        | 31.92 us  | 
 
  Vertical Timing

  | Frame Part | Time     | Lines | Comment
  | ---------- | -------- | ----: | -------
  | Visible    |          |       | 
  | Fp         |          |       |
  | Bp         |          |       | 
  | Sync Pulse | 63.84 us | 2     | 0.00000004 * 800 * 2 = 0.000064
