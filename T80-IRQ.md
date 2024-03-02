The [[previous guide|T80-NMI]] presented a demonstration of the [[Z80 non-maskable interrupt|T80-NMI]]. The Z80 maskable interrupt is triggered by an external signal source on the `/INT` pin. `/INT` is level-triggered and requires additional logic to latch the input source until the Z80 signals acknowledgement of the interrupt by asserting /M1 and /IORQ.

Interrupt Mode 1 transfers program execution to address $0038.

VHDL code to to latch a signal onto /INT from Vsync until the interrupt is acknowledged by the Z80 (/IORQ and /M1). [registers_2](https://github.com/red-bote/xilinx_xstug_examples/blob/master/HDL_Coding_Techniques/registers/registers_2.vhd) is a flip-flop with negative-edge clock and asynchronous reset.

```vhdl

    int_reg_clr <= not (cpu_iorq_l or cpu_m1_l);

    u_int_reg : entity work.registers_2
        port map(
            C     => vsync_int,
            D     => '1',         -- sets latch on falling edge of clk
            CLR   => int_reg_clr, -- IORQ == 0 and M1 == 0
            Q     => int_reg_out
        );
    cpu_int_l <=  not int_reg_out;
```

The simulation trace illustrates one entire /INT sequence.

 - Flip-flop is set with !Vsync, and !Q is input to Z80 /INT
 - Z80 interrupt acknowledge is /M1 and /IORQ, which resets the flip-flop
 - $010A is pushed from PC to stack $803F-$803E
 - PC goes to $0038 and executes ISR
 -- $F3: di
 -- $34: inc (HL) ($5B is read from RAM, incremented and $5C written back to RAM)
 -- $FB: ei
 -- $C9: ret ($010A is pop'd back to PC)


[[images/T80-IRQ/iyBUxj.png]]
