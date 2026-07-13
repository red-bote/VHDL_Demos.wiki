# VHDL Demos

<img align="right" width="221" height="126" src="images/redbote.png">

VHDL [demonstration projects](../blob/main/) for the [Digilent Basys 3 Artix-7 Fpga Trainer Board](https://digilent.com/shop/basys-3-artix-7-fpga-trainer-board-recommended-for-introductory-users/).

The Basys 3 is an entry-level development board built around a Xilinx Artix-7 FPGA. The Artix-7 remains in production and as stated on the [AMD (formerly Xilinx) website](https://www.xilinx.com/products/silicon-devices/fpga/artix-7.html), support is formally being extended for all 7 series devices until at least 2035. 

The built-in peripherals integrated onto the Basys 3 board include LEDs, switches, buttons, host USB, seven-segment display, and VGA. 

<img src="images/New-Vivado-Project-Setup/zfG5SX.png" alt="Basys 3">

For forgotten reasons, these project were developed in [Vivado 2020.2 HLx Edition](https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/vivado-design-tools/2022-2.html) (as opposed to one of the newer versions). 

The [VHDL Demos Readme](../blob/main/README.md) includes more extensive setup instructions for Vivado.

# Board Configuration

Please refer to the [Basys 3 user manual](https://digilent.com/reference/_media/basys3:basys3_rm.pdf) to ensure that the board is installed and configured properly.

<img src="images/New-Vivado-Project-Setup/Hh5zQt.png" alt="power supply">

Connecting the board and powering it from the USB port on the development PC, and JTAG programming can be done using the hardware server in Vivado is the most straightforward configuration.

* JP2 set for USB power
* micro-USB cable plugs into J4 _PROG_ port - power is indicated by LD20
* board is powered and and the Artix-7 FPGA is programmed through USB connection from PC to J4
* the FPGA configuration data (bitstream) is sent to the Artix-7e by JTAG and stored in SRAM-based memory cells within the FPGA
* You can perform JTAG programming any time after the Basys 3 has been powered on regardless of what the mode jumper (JP1) is set to
* LD19 _DONE_ is solid green when the board is programmed
* With Programming Mode jumper JP1 set for _QSPI_, pushing _PROG_ button reloads FPGA with programming stored in SPI flash (the Basys 3 [board demo](https://digilent.com/reference/programmable-logic/basys-3/demos/gpio) as shipped)

# Page Directory

## Project Setup
- [New Vivado Project Setup](New-Vivado-Project-Setup)
- [VHDL Testbench](VHDL-Testbench)

## Component Demos
- [Up Counter](Up-Counter)
- [Cascaded Counters](Cascaded-Counters)
- [ROM Array](ROM-Array)
- [Seven Segment Display](Seven-Segment-Display)
- [BCD Counter](BCD-Counter)
- [Accumulator and Button Debouncer](Button-Debouncer)
- [Xilinx Block RAMs](Using-BRAMs)
- [Counter and BRAM](BRAM-Example)

## VGA Display
- [VGA Controller](VGA-Controller)
- [VGA ROM](VGA-ROM)
- [VGA Bitmap](VGA-Bitmap)
- [VGA Image Synchronization](VGA-Image-Sync)
- [VGA Clock](VGA-Sync-MMCM)
- [VGA Character Generator](VGA-Character-Generator)
- [VGA Tile Map](VGA-Tile-Map)

## T80 CPU Core
- [T80 Test Bench](T80-CPU-Sim)
- [T80 Non-maskable Interrupt](T80-NMI)
- [T80 Maskable Interrupt](T80-IRQ)
- [T80 Memory Mapped IO](T80-Memory-Mapped-IO)
- [T80 Port IO](T80-Port-IO)

[Next](New-Vivado-Project-Setup)
