This demo expands on the [[previous guide|VGA-Bitmap]] that discussed extracting data from bitmap a file to generate an image on a VGA display.

In this guide the image is extracted from the bitmap data and converted to VHDL by a conversion utility hex2rom. The [[synchronization of the image|VGA-Bitmap#synchronization-of-image-with-scan-signal]] synchronization of the image with the scan signal is analyzed more extensively.

# Converting Test Image

_hex2rom_ is distributed with the _t80_ processor core and possibly [other places](https://github.com/bear24rw/sggoc/tree/master/fpga/sggoc/vhdl/rtl/t80/sw)

