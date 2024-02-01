Display an image using alpha-numeric characters, demonstrates a video RAM using tile-mapping. 

# Image Preparation

Scale the image to 80 x 60 pixels (640/8 x 480/8 tiles)

 - Clip [source image](https://github.com/neiderm/pgge/blob/master/android/assets/data/redbote.png) to 960 x 720 (1.33 aspect ratio)
 - Scale image to 80 x 60
 - Flip vertical (bitmap files encode image data upside-down)
 - Save as 256 color bitmap (Used Windows Paint for this, could not get GIMP to convert to 8-bit index color)
 
od the file to find data offset (`file` command _may_ give this info)

DataOffset	4 bytes	000Ah	Offset from beginning of file to the beginning of the bitmap data

dd if=redbote_80x60_8bpp_test.bmp  of=tempvram.bin  bs=1 > tempvram.bin 

hex2rom -b tempvram.bin char_vram 14l8s > vga_tilemap.srcs/sources_1/imports/vga/char_vram.vhd

