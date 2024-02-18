# t80 VHDL CPU IP Core

On [Open Cores](https://opencores.org/projects/t80) (requires registration).

Equivalent to Open Cores [Version : 0247](https://github.com/lipro/t80)

From [Pac-Man VHDL original sources](https://github.com/GadgetFactory/Papilio-Arcade/tree/master/pacman_rel004_sp3e_papilio/original_sources/pacman_rel004_sp3e.zip)
... pacman_rel004_sp3e/t80_latest/T80_v301.zip
... T80/t80_original_latest/t80.tar.gz

Version 0350 [standalone project repo](https://github.com/EisernSchild/t80)

Version 351 [MIST FPGA board github](https://github.com/mist-devel/T80]


# Minimal t80 Instantiation

Import files from trunk/rtl/vhdl/:
 - T80se.vhd (synchronous version with clock-enable)
 - T80.vhd
 - T80_MCode.vhd
 - T80_ALU.vhd
 - T80_Reg.vhd (not extended register set)
 - T80_Pack.vhd (T80 package library)

Instantiate T80 Minimal Connections

```vhdl
architecture Behavioral of rtl_top is
    signal reset_l : std_logic;
    signal clk_cpu : std_logic;
    signal clk_cnt : std_logic_vector (3 downto 0);
    signal cpu_addr : std_logic_vector (15 downto 0);
    signal cpu_data_in : std_logic_vector (7 downto 0);
    signal cpu_data_out : std_logic_vector (7 downto 0);
begin
    u_clk : entity work.clock_div
    port map (
        C => clk,
        CLR => reset,
        Q => clk_cnt -- out std_logic_vector(3 downto 0)
        );
    clk_cpu <= clk_cnt(3);

    reset_l <= not reset;

    u_cpu : entity work.T80s
        port map(
            RESET_n => reset_l,
            CLK_n   => clk_cpu,
            WAIT_n  => '1', -- cpu_wait_l,
            INT_n   => '1', -- cpu_int_l,
            NMI_n   => '1', -- cpu_nmi_l,
            BUSRQ_n => '1', -- cpu_busrq_l,
            M1_n    => open, -- cpu_m1_l,
            MREQ_n  => open, -- cpu_mreq_l,
            IORQ_n  => open, -- cpu_iorq_l,
            RD_n    => open, -- cpu_rd_l,
            WR_n    => open, -- cpu_wr_l,
            A       => cpu_addr,
            DI      => cpu_data_in,
            DO      => cpu_data_out
        );
    led <= cpu_addr;
end Behavioral;
```

With only a clock source connected, the Z80 state can be evaluated for some minimal functionality.

[[images/t80-CPU-Sim/HxiUzl.png]]

* At init: PC=0, SP=$FFFF
* DI tied to $FF (RST $38)
* @t= ?ns, M1=0, read $FF from DI and PC+=1
* RST $38: push PCl and PCh to stack
* SP decrement, $FFFE to address bus, PCh ($00) to DO
* SP decrement, $FFFD to address bus, PCl ($01) to DO
* DI tied to $FF (RST $38)
* @t=?ns, Read $FF from DI and PC+=1: RST $38 again
* $0038 to A, then read opcode $FF to DI 
* PC=$0038+1=$0039, $0039 pushed to $FFFC and $FFFB

# Program ROM

Create z80 test code and run assembler:

```
org 0
l_loop:
  inc a             ;0100   3c
  jr  l_loop        ;0101   18 fd  (jr $-1)
```

Disassembly in code comments from output of `z80dasm -t a.bin`

Convert binary to VHDL:

```shell
hex2rom -b  a.bin  prog_rom 6l8s > t80_vga/t80_vga.srcs/sources_1/new/prog_rom.vhd 
```

