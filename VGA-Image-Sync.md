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

