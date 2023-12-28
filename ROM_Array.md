# rams_21c Example

Introduces working with Block RAM resource in VHDL using an example from the [Xilinx XST User Guide UG687](https://docs.xilinx.com/v/u/en-US/xst_v6s6). 

The complete demo project can be found [in the VHDL Demos repo](../blob/main/xst/rams21c).

You can [clone a github repo](https://github.com/thomasrussellmurphy/xilinx_xstug_examples) to obtain the code files for the [Xilinx XST Examples](https://support.xilinx.com/s/question/0D52E00006hpNo9SAE/xstugexamples-disappeared?language=en_US).

## Setup

In a [[new Vivado project|New-Vivado-Project-Setup]], the top file should have external ports for _clk_, _reset_, _sw_, and _led_.


uncomment `use IEEE.NUMERIC_STD.ALL;` in the generated top file to make the VHDL _unsigned_ type available.

Add Sources, Add Files and browse to *xstug_examples/HDL_Coding_Techniques/counters/counters_8.vhd*

Add Sources, Add Files and browse to *xstug_examples/HDL_Coding_Techniques/rams/rams_21c.vhd*

*rams_21c* describes a read-only-memory realized as a VHDL array that implements a lookup table. In the code below, the address input of *rams_21c* is driven from output _Q_ of the counter. 

The data from the ROM is used to drive patterns onto the LEDs.

```vhdl
architecture archi of rams_top is
    signal counter_out : integer range 0 to 2**CNTR_BITS-1;
    signal ram_address : std_logic_vector(5 downto 0);
    signal ram_data : std_logic_vector(19 downto 0);
begin
    u_counter : entity work.counters_8
        generic map(MAX => 2**CNTR_BITS-1)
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
            ram_address <= std_logic_vector(counter_reg(CNTR_BITS-1 downto 25));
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
