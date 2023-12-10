# rams_21c Example

Download Xilinx XST Examples:
_https://support.xilinx.com/s/question/0D52E00006hpNo9SAE/xstugexamples-disappeared?language=en_US_

The referring document for the example code is [XST User Guide for Virtex-6, Spartan-6, and 7 Series Devices UG687](https://docs.xilinx.com/v/u/en-US/xst_v6s6)

Follow the instructions in the [setup guide](../intro/Readme.md) to create a new Vivado project or use the project created in that tutorial.

Add Sources, Add Files and browse to _xstug_examples/HDL_Coding_Techniques/counters/counters_8.vhd_

Add Sources, Add Files and browse to _xstug_examples/HDL_Coding_Techniques/rams/rams_21c.vhd_


Be sure to uncomment `use IEEE.NUMERIC_STD.ALL;` to allow using _unsigned_ signals.

The example drives the address input of _rams_21c_ from output _Q_ of _counters_8_.

_rams_21c_ actually describes a read-only-memory realized as a VHDL array that implements a lookup table. Here the data from the ROM is used to drive patterns onto the LEDs.

```
architecture Behavioral of rams_top is
    signal counter_out : integer range 0 to 2**CNTR_BITS-1;
    signal ram_address : std_logic_vector(5 downto 0);
    signal ram_data : std_logic_vector(19 downto 0);
begin

    u_counter : entity work.counters_8
        generic map(MAX => 2 ** CNTR_BITS)
        port map(
            C => clk,
            CLR => reset, -- active high
            Q => counter_out); -- integer output

    clk_proc : process(clk)
        variable counter_reg : unsigned (CNTR_BITS-1 downto 0);
    begin
        if rising_edge (clk)
        then
            counter_reg := to_unsigned(counter_out, counter_reg'length);
            ram_address <= std_logic_vector(counter_reg(CNTR_BITS-1 downto 24));
        end if;
    end process clk_proc;

    u_rom : entity work.rams_21c
        port map(
            clk => clk,
            en => '1',
            addr => ram_address,
            data => ram_data
        );

    led(15 downto 0) <= ram_data(15 downto 0);
```

[[Next|Seven_Segment_Display]]
