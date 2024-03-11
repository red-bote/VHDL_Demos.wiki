Demonstrate memory mapped IO with VHDL T80 simulation. 

The VHDL project demonstrates [Memory mapped output to LEDs](https://github.com/red-bote/VHDL_Demos/tree/main/cpu/t80_mmio).

A Single-Port [BRAM Read-First Mode](https://github.com/red-bote/VHDL_Demos/wiki/Using-BRAMs#bram-read-first-mode) is incorporated into the project, it is defined with storage array size of 1024 bytes.  

The [Single-Port RAM with Read First (VHDL)](https://www.amd.com/content/dam/xilinx/support/documents/sw_manuals/xilinx2022_1/ug901-vivado-synthesis.pdf) is described in Vivado Design Suite User Guide (UG901). 

[UG901](https://www.amd.com/content/dam/xilinx/support/documents/sw_manuals/xilinx2022_1/ug901-vivado-synthesis.pdf) is a [registered download](https://www.xilinx.com/cgi-bin/docs/ctdoc?cid=bb4afc47-ac18-4267-8a5c-5eaa2c3f21d8;d=ug901-vivado-synthesis-examples.zip)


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


## Output Register

Registers_5 is a [4-bit Register with Positive-Edge Clock, Asynchronous Set and Clock Enable](https://github.com/red-bote/xilinx_xstug_examples/blob/master/HDL_Coding_Techniques/registers/registers_5.vhd) and can be used in an equivalent manner to a latch with the `CE` input port as the gate.

```vhdl

    outp_enable <= '1' when cpu_addr(15 downto 12) = "0101" and ram_wr_en = '1' else '0';
    outp_gate_0 <= (outp_enable and not cpu_addr(0));
    outp_gate_1 <= (outp_enable and cpu_addr(0));

    u_outp0 : entity work.registers_5
    port map (
        C => clk_sys,
        CE => outp_gate_0, -- use as gate input
        PRE => reset,
        D => cpu_data_out(3 downto 0),
        Q => outp_dout_0
    );

    u_outp1 : entity work.registers_5
    port map (
        C => clk_sys,
        CE => outp_gate_1, -- use as gate input
        PRE => reset,
        D => cpu_data_out(3 downto 0),
        Q => outp_dout_1
    );

    ext_outp <= outp_dout_1 & outp_dout_0;
```
