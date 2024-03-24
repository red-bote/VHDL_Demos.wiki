Start with [VGA Sync](https://github.com/red-bote/VHDL_Demos/wiki/VGA-Sync-MMCM)

A new wrapper for Xilinx clock will instantiate MMCM:
```vhdl
    u_clock_x : entity work.clocks_xilinx
    Port map (
        i_clk_ref => clk,
        i_reset_l => reset_l,
        o_clk_ref => open,
        o_ena_12 => open,
        o_ena_6 => open,
        o_clk => clk_25,
        o_reset => open
        );
```
These are the T80 files, but T80sed.vhd is custom to pacman VHDL!
T80_ALU.vhd  T80_MCode.vhd  T80_Pack.vhd  T80_RegX.vhd  T80sed.vhd  T80.vhd

Instantiate T80sed:

```vhdl
  u_cpu : entity work.T80sed
          port map (
              RESET_n => '1', -- watchdog_reset_l,
              CLK_n   => clk,
              CLKEN   => '1', -- cpu_ena,
              WAIT_n  => '1', -- cpu_wait_l,
              INT_n   => '1', -- cpu_int_l,
              NMI_n   => '1', -- cpu_nmi_l,
              BUSRQ_n => '1', -- cpu_busrq_l,
              M1_n    => open, -- cpu_m1_l,
              MREQ_n  => open, -- cpu_mreq_l,
              IORQ_n  => open, -- cpu_iorq_l,
              RD_n    => open, -- cpu_rd_l,
              WR_n    => open, -- cpu_wr_l,
              RFSH_n  => open, -- cpu_rfsh_l,
              HALT_n  => open, -- cpu_halt_l,
              BUSAK_n => open, -- cpu_busak_l,
              A       => open, -- cpu_addr,
              DI      => (others => '0'), -- cpu_data_in,
              DO      => open -- cpu_data_out
              );
```
