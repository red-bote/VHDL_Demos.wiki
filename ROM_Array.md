# rams_21c Example

Introduces working with Block RAM resource in VHDL using an example from the [Xilinx XST User Guide UG687](https://docs.xilinx.com/v/u/en-US/xst_v6s6). 

The complete demo project can be found [in the VHDL Demos repo](../blob/main/xst/rams21c).

You can [clone a github repo](https://github.com/thomasrussellmurphy/xilinx_xstug_examples) to obtain the code files for the [Xilinx XST Examples](https://support.xilinx.com/s/question/0D52E00006hpNo9SAE/xstugexamples-disappeared?language=en_US).

## Setup

In a [[new Vivado project|New-Vivado-Project-Setup]], the top file should have external ports for _clk_, _reset_, _sw_, and _led_.

The *rams_21c* instance is instantiated and signals are defined for the 6-bit *addr* input vector and the 20-bit *data* output vector. The address vector is input to the ROM from switches [0:6]. The data in the ROM array, although 20-bits wide, has the upper 4 bits set to 0, and the output data will use the lower 16-bits to drive the 16 LEDs on the Basys3 board.

```vhdl
entity rams_top is
    Port ( clk : in STD_LOGIC;
           reset : in STD_LOGIC;
           sw : in STD_LOGIC_VECTOR (15 downto 0);
           led : out STD_LOGIC_VECTOR (15 downto 0));
end rams_top;

architecture Behavioral of rams_top is
    signal ram_addr : std_logic_vector(5 downto 0);
    signal ram_data : std_logic_vector(19 downto 0);
begin
    ram_addr <= sw(5 downto 0);

    u_rom : entity work.rams_21c
    port map (
        clk => clk,
        en => '1',
        addr => ram_addr, -- in std_logic_vector(5 downto 0);
        data => ram_data -- out std_logic_vector(19 downto 0));
    );
    led <= ram_data(15 downto 0);
end Behavioral;
```

Note that in the architecture definition of *rams_21c*, the *rom_type* is defined as a descending order array, so address "000000" should be expected to output 0x0400D.

```vhdl
architecture syn of rams_21c is
    type rom_type is array (63 downto 0) of std_logic_vector (19 downto 0);                 
    signal ROM : rom_type:= (X"0200A", X"00300", X"08101", X"04000", X"08601", X"0233A",
                             X"00300", X"08602", X"02310", X"0203B", X"08300", X"04002",
.
.
.
                             X"04004", X"00304", X"04040", X"02500", X"02500", X"02500",
                             X"0030D", X"02341", X"08201", X"0400D");                        

    signal raddr : std_logic_vector(5 downto 0);
begin
    process (clk)
    begin
        if (clk'event and clk = '1') then
            if (en = '1') then
                raddr <= addr;
            end if;
        end if;
    end process;
    data <= ROM(conv_integer(raddr));
end syn;
```

## Tool Warnings

A novice attempt to explain and correct some Vivado warnings.

### place_design is not in timing mode

The design operates as expected, but there is a warning from the Vivado synthesis tool:

`[Place 46-29] place_design is not in timing mode. Skip physical synthesis in placer`

The _data_ connection inside *rams_21c* not within the synchronous process, and _data_ is being connected directly to _led_.

The *rams_top* architecture is updated with the _led_ connection moved inside a process synchronized to rising edge of _clk_, which clears away the warning. 

```vhdl
begin
    ram_addr <= sw(5 downto 0);
    u_rom : entity work.rams_21c
    port map (
        clk => clk,
        en => '1',
        addr => ram_addr,
        data => ram_data
    );

    out_proc : process(clk)
    begin
        if rising_edge(clk) then
            led <= ram_data(15 downto 0);
        end if;
    end process out_proc;

end Behavioral;
```

### TIMING input delay is missing, output delay is missing

These warnings would be encountered typically when running the Design Rule Checks. Under the _SYNTHESIS_ section of the Flow Navigator, select Run Synthesis and Report Methodology.

It may be safe to ignore these warnings, they have to do with the fact that Vivado doesn't have enough information to determine the timing impact of connections from the external I/O pins on the board to the FPGA. The warnings can be suppressed with directives in the constraints file telling Vivado to ignore these "false paths" and avoid adding all the verbose warnings to the message log.

If you know the correct syntax, the directives can be added directly to the constraints file:

```
set_false_path -from [get_ports *sw*] -to [get_clocks sys_clk_pin]
set_false_path -from [get_clocks sys_clk_pin] -to [get_ports *led*]
```

The Set False Path wizard tool in the Vivado IDE is available to help generate the *false_path* directives. Under the _SYNTHESIS_ section of the Flow Navigator, select *Open Synthesized Design* and *Edit Timing Constraints*. 

[[images/rams/rb0pkT.png]]

In the *Set False Path* dialog shown below, the _sw_ is searched in endpoints of type I/O port and the Set button populates the Command string with the *get_ports* directive. In a similar fashion *sys_clk_pin is appended to the command string as the End Point of the false path. 

[[images/rams/tEkLl7.png]]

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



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
