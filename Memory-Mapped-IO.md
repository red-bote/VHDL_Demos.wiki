Demonstrate memory mapped IO with VHDL T80 simulation. 

 - Memory mapped output to LEDs
 - Memory mapped input from switches

Pretty good quick-reference for Z80 on [homepage of Watis Leelapatra](https://gear.kku.ac.th/~watis/courses/178320/handout06.pdf) Khon Kaen University.

## Output Latch

Memory mapped [4-bit Latch with Inverted Gate and Asynchronous Set](https://github.com/red-bote/xilinx_xstug_examples/blob/master/HDL_Coding_Techniques/latches/latches_3.vhd) combined to make an 8-bit output.

Control signals equivalent to writing a RAM, partial address decode 0x5100 and 0x5101.

```
    ram_wr_en <= not (cpu_wr_l or cpu_mreq_l);
    outp_enable <= '0' when cpu_addr(15 downto 12) = "0101" and ram_wr_en = '1' else '1';
    outp_gate_0_l <= (outp_enable or cpu_addr(0));
    outp_gate_1_l <= (outp_enable or not cpu_addr(0));

    u_outp0 : entity work.latches_3
    port map (
        D => cpu_data_out(3 downto 0),
        G => outp_gate_0_l, -- Inverted Gate 
        PRE => reset,
        Q => outp_dout_0
    );
    u_outp1 : entity work.latches_3
    port map (
        D => cpu_data_out(7 downto 4),
        G => outp_gate_1_l, -- Inverted Gate 
        PRE => reset,
        Q => outp_dout_1
    );
```

Latches are generally to be avoided:
```
[Synth 8-327] inferring latch for variable 'Q_reg' ["/home/xubuntu/hdl/VHDL_Demos/cpu/t80_io/t80_io.srcs/sources_1/imports/latches/latches_3.vhd":21]
```

[[images/T80_IO/HL9sb7.png]]

