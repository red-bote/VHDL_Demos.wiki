# BCD Counter

A [decimal counter (binary coded decimal)](../blob/main/ssd/bcd_counter/) that integrates a cascaded counter with a seven-segment display.

[mc14511](https://www.onsemi.com/pdf/datasheet/mc14511b-d.pdf) is an example of a dedicated BCD−to−seven segment decoder/driver.

<img src="https://github.com/red-bote/VHDL_Demos/assets/145801407/fdc5512a-71fc-42c6-aeb9-5888b0eb486a" alt="Screenshot_2023-12-21_19-46-05">

As shown in the RTL schematic above, the main components in the top-level design are the [prescaler](../blob/main/ssd/bcd_counter/counters.srcs/sources_1/imports/counters/counters_8.vhd), the [BCD counter](../blob/main/ssd/bcd_counter/counters.srcs/sources_1/new/bcd_counter.vhd), and the [SSD](../blob/main/ssd/bcd_counter/counters.srcs/sources_1/new/ssd.vhd).

Each BCD digit has a clock-enable input, and a carry output. The clock-enable input of each digit is connected to the carry-out of the preceding digit. 

<img src="images/bcd/A3FNkw.png">

The 4-bit outputs of the individual digits are concatenated into a 16-bit standard logic vector to be passed off to the SSD. 

The individual digits are built around an instance of [counters_5](../blob/main/ssd/bcd_counter/counters.srcs/sources_1/imports/counters/counters_5.vhd) imported from Xilinx XST User Guide examples. The register *cnt_q0* synchronizes the logic to the _CLR_ signal that resets the digit when it reaches a count of 10. The output _Q_ is also handed off to a comparator that sets the carry signal when the count rolls over from 9 to 0.

<img src="images/bcd/eAhg80.png">

[Next](Button-Debouncer)
