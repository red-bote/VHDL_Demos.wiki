# Seven Segment Display Demo

The built-in peripherals integrated onto the Basys 3 board include a seven-segment display with 4 digits. For reference regarding the pinout from the Artix-7, it shown in the [Basys 3 user manual](https://digilent.com/reference/_media/basys3:basys3_rm.pdf) or a quick link to the diagram is [[here|Home]].

The individual digits of the SSD have 7 cathode connections for all the segments, as well as an additional cathode connection to the decimal point. The anodes of each digit are connected together for a common-anode configuration. To illuminate a segment the anode driven high and the cathode is driven low. Note that the Basys 3 has the anode signal from the FPGA driving the base of a transistor to provide adequate current to the LED segment so from the perspective of the VHDL code, a logic-low signal drives the anode. 

The image of a typical SSD is from a manufacturer data sheet downloaded from [Farnell](https://www.farnell.com/datasheets/2095789.pdf). Schematic _A_ is a single SSD digit with all the anodes tied together to pin 3 and pin 8 of the IC package. _B_ has all the cathodes tied together to pin 3 and pin 8.

[[images/bcd/EeaLy3.png]]

# Project Setup

This demo makes use of counter and _BRAM_ components described in [XST User Guide for Virtex-6, Spartan-6, and 7 Series Devices UG687](https://docs.xilinx.com/v/u/en-US/xst_v6s6). Contents of that archive are here on [this GitHub repo](https://github.com/red-bote/xilinx_xstug_examples.git). 

Follow the instructions in the [[setup guide|New-Vivado-Project-Setup]] to create a new Vivado project or use the project created in that tutorial.

The following external IO ports can be defined in the Module Definition:

  | Port Name  | Direction  | Bus     | MSB  | LSB  |
  | :--------- | :-------:  | :---:   | :--: | :--: |
  | clk        | in         |         |      |      |
  | reset      | in         |         |      |      |
  | sw         | in         | Checked | 15   |  0   |
  | seg        | out        | Checked | 6    |  0   |
  | an         | out        | Checked | 3    |  0   |

In the constraints file, _clk_, _seg_, and _an_ signals should be uncommented. Port definitions for _an_ and _seg_ signals in the top-level entity are:

```vhdl
           an : out STD_LOGIC_VECTOR (3 downto 0);
           seg : out STD_LOGIC_VECTOR (6 downto 0);
```

# Basic Example, Single SSD Digit

A VHDL _case_ block specifies a lookup table that takes 4-bits as input and outputs the set of bits to be applied to the _seg_ pins (cathode terminals of the SSD) to display the corresponding hex-digit. The lookup table is shown here inside a process block, with the 4-bit input *digit_bits* indicated in the sensitivity list and *seg_data* as the table output.  

The _ssd_ entity is shown below. Ports are connected to the module from the top-level, but _clk_ is not actually used yet as it's purely combinatorial logic at this point. As an initial example, the module only drives a single SSD digit, there is no multiplexing logic or timing yet.

```vhdl
entity ssd is
    Port ( clk : in STD_LOGIC;
           data : in STD_LOGIC_VECTOR (15 downto 0);
           seg : out STD_LOGIC_VECTOR (6 downto 0);
           an : out STD_LOGIC_VECTOR (3 downto 0));
end ssd;

architecture Behavioral of ssd is
    signal digit_bits : std_logic_vector(3 downto 0);
    signal seg_data : std_logic_vector(7 downto 0);
begin
    digit_bits <= data(3 downto 0);    -- only lower 4-bits of data are displayed
    seg_decode_p : process (digit_bits)

    begin
        case digit_bits is
            when "0000" => seg_data <= "01000000"; -- "0" 
            when "0001" => seg_data <= "01111001"; -- "1"
            when "0010" => seg_data <= "00100100"; -- "2"
            when "0011" => seg_data <= "00110000"; -- "3"
            when "0100" => seg_data <= "00011001"; -- "4"
            when "0101" => seg_data <= "00010010"; -- "5"
            when "0110" => seg_data <= "00000010"; -- "6"
            when "0111" => seg_data <= "01111000"; -- "7"
            when "1000" => seg_data <= "00000000"; -- "8" 
            when "1001" => seg_data <= "00010000"; -- "9"
            when "1010" => seg_data <= "00001000"; -- "A"
            when "1011" => seg_data <= "00000011"; -- "B"
            when "1100" => seg_data <= "01000110"; -- "C"
            when "1101" => seg_data <= "00100001"; -- "D"
            when "1110" => seg_data <= "00000110"; -- "E"
            when others => seg_data <= "00001110"; -- "F" (1111) 
        end case;
    end process seg_decode_p;

    seg <= seg_data(6 downto 0);
    an <= (others => '0');  -- all 4 SSD digits active with the same segments illuminated

end Behavioral;
```

# Multiplexed Digits

[[images/ssd/w9ZUxt.png]]

The SSD is used to display a 16-bit value in hexadecimal format. A 2-bit counter provides the timing that cycles the anode driving logic between the 4 digits. The refresh counter also works to split the 16-bit value into the sets of 4-bits that comprise each hex digit for display on the appropriate SSD.  

From  *xstug_examples* add to the project:
 * HDL_Coding_Techniques/counters/counters_5.vhd
 * HDL_Coding_Techniques/counters/counters_8.vhd
 * HDL_Coding_Techniques/decoders/decoders_2.vhd

The refresh counter uses *counters_8* as a prescaler to set the overall refresh rate, and drives the clock-enable of *counters_5* that generates the actual refresh count.

```vhdl
entity refresh_counter is
    generic (PRESCALER : integer := 150000000/1000);
    Port (
        reset : in STD_LOGIC;
        sys_clk : in STD_LOGIC;
        rfsh_cnt : out STD_LOGIC_VECTOR (1 downto 0));
end refresh_counter;

architecture Behavioral of refresh_counter is
    signal presc_cnt : integer range 0 to PRESCALER-1;
    signal bin_count : std_logic_vector(3 downto 0);
    signal bin_cntr_ce : std_logic;
begin
    u_presc : entity work.counters_8
    generic map(MAX => PRESCALER)
    port map(
        C => sys_clk,
        CLR => reset,
        Q => presc_cnt -- integer range 0 to MAX-1);
    );

    bin_cntr_ce <= '0' when presc_cnt < (PRESCALER-1) else '1';

    u_bcntr : entity work.counters_5
    port map(
        C => sys_clk,
        CLR => reset,
        CE => bin_cntr_ce,
        Q => bin_count -- out std_logic_vector(3 downto 0)
        );
    rfsh_cnt <= bin_count(1 downto 0);
end Behavioral;
```

The multiplexed SSD has an instance of the refresh counter and uses the lower 2-bits to the digit selection process *p_digits*. The anode selection is handled by *decoders_2* as a "One-Cold" 1-of-8 decoder. Since only 2-bits input and therefore 4 of the output selections are needed from the decoder, *anode_sel* and *decoder_out* are used as intermediate signals that match up to the port width of the decoder.

```vhdl
architecture Behavioral of ssd is
    signal digit_bits : std_logic_vector(3 downto 0);
    signal seg_data : std_logic_vector(7 downto 0);
    signal rfsh_cnt : std_logic_vector(1 downto 0);
    signal anode_sel : std_logic_vector(2 downto 0); -- temp for 1-8 decoder
    signal decoder_out : std_logic_vector(7 downto 0); -- temp for 1-8 decoder
begin
    -- 2-bits counter selects 1 of 4 anodes, and also selects 1 of the 4 sets 
    -- of 4-bit digits from the 16-bit data value
    u_rfsh_cnt : entity work.refresh_counter
    Port map (
        reset => reset,
        sys_clk => clk,
        rfsh_cnt => rfsh_cnt
    );

    -- digit selection
    p_digits : process (rfsh_cnt, data)
    begin
        if    (rfsh_cnt = "00") then digit_bits <= data(3 downto 0);
        elsif (rfsh_cnt = "01") then digit_bits <= data(7 downto 4);
        elsif (rfsh_cnt = "10") then digit_bits <= data(11 downto 8);
        else                         digit_bits <= data(15 downto 12);
        end if;
    end process p_digits;

    -- segment lookup table
    seg_decode_p : process (digit_bits)
    begin
        case digit_bits is
            when "0000" => seg_data <= "01000000"; -- "0" 
            when "0001" => seg_data <= "01111001"; -- "1"
.
.
.
            when "1110" => seg_data <= "00000110"; -- "E"
            when others => seg_data <= "00001110"; -- "F" (1111) 
        end case;
    end process seg_decode_p;

    seg <= seg_data(6 downto 0);

    -- anode selection is low 4-bits of the 1-8 decoder
    anode_sel <= '0' & rfsh_cnt;
    u_decoder : entity work.decoders_2
        port map(
            sel => anode_sel,
            res => decoder_out
        );
    an <= decoder_out(3 downto 0);
end Behavioral;
```

# Segment Lookup from ROM

The centerpiece of this design has been the VHDL _case_ block that maps a 4-bit data vector to a set of bits that selects the cathode terminals out of the seven segments needed to display the corresponding hex-digit. In the RTL schematic, it can be seen that the tool maps this VHDL construct into an RTL Memory. As a way to make the design more modular, a block-RAM can be used explicitly to infer a ROM that loads the segment data from an external data file. It's possibly that the resulting RTL schematic may not even be any different. 

Add *HDL_Coding_Techniques/rams/rams_21c.vhd* to the project.

Be sure to uncomment `use IEEE.NUMERIC_STD.ALL;` to allow using _unsigned_ signals.


_counters_8_ provides both the output to show on the SSD, as well as the refresh timing that multiplexes the anode drive signal to the segments. The refresh timing derives from a 2-bit counter with high enough rate that the all 4 digits appear to be on continuously.

To display a 16-bit counter is straightforward, with each 4-bit nibble of the counter mapped to 1 of the 16 available segment encodings stored in the lookup table (_rams_21c_). The digit-selection process selects the visible digit according to the 2-bit counter/selector. The 4-bit digit data is used as address into the ROM to select the segment encoding. 

In the following architecture definition, the lookup-table is implemented by importing and modifying _rams_21c_:

```vhdl
architecture archi of ssd_top is
    signal counter_out : integer range 0 to 2**CNTR_BITS-1;
    signal counter_reg : std_logic_vector(15 downto 0);
    signal digit_sel : std_logic_vector(2 downto 0); -- 3 bits, to be compatible with q_decoder
    signal digit_bits : std_logic_vector(3 downto 0);
    signal ram_data : std_logic_vector(7 downto 0);
    signal decoder_out : std_logic_vector(7 downto 0);
begin
    u_counter : entity work.counters_8
        generic map(MAX => 2 ** CNTR_BITS)
        port map(
            C => clk,
            CLR => reset, -- active high
            Q => counter_out); -- integer output

    dig_sel_p : process(clk)
        variable counter_var : unsigned (CNTR_BITS-1 downto 0);
    begin
        if rising_edge (clk)
        then
            counter_var := to_unsigned(counter_out, counter_var'length);
            counter_reg <= std_logic_vector(counter_var(CNTR_BITS-1 downto 14));

            digit_sel <= (others => '0');
            digit_sel(1 downto 0) <= std_logic_vector(counter_var(19 downto 18)); 
        end if;
    end process dig_sel_p;

    -- digit selection
    p_digits : process (digit_sel, counter_reg)
    begin
        if    (digit_sel = "000") then digit_bits <= counter_reg(3 downto 0);
        elsif (digit_sel = "001") then digit_bits <= counter_reg(7 downto 4);
        elsif (digit_sel = "010") then digit_bits <= counter_reg(11 downto 8);
        else                           digit_bits <= counter_reg(15 downto 12);
        end if;
    end process p_digits;

    -- segment lookup table
    u_rom : entity work.rams_21c
        port map(
            clk => clk,
            en => '1',
            addr => digit_bits,
            data => ram_data
        );
    seg <= ram_data(6 downto 0);

    -- anode selection is low 4-bits of the 1-8 decoder
    u_decoder : entity work.decoders_2
        port map(
            sel => digit_sel,
            res => decoder_out
        );
    an <= decoder_out(3 downto 0);

```

ROM initialization from external data file

Import rams_20c.vhd into project from XST examples. Copyy rams_20c.data to the same directory.
With no modification to rams_20c.vhd, the following signals are defined for data and address connections to the RAM:

```vhdl
    signal ram_data_out : std_logic_vector (31 downto 0);
    signal ram_address : std_logic_vector (5 downto 0);
```

The RAM data file is populated to initialize the 64-word RAM with 32-bit wide data. Here the first 16 locations have been altered to contain the segment decoding patterns:

```
00000000000000000000000001000000
00000000000000000000000001111001
00000000000000000000000000100100
00000000000000000000000000110000
00000000000000000000000000011001
00000000000000000000000000010010
00000000000000000000000000000010
00000000000000000000000001111000
00000000000000000000000000000000
00000000000000000000000000010000
00000000000000000000000000001000
00000000000000000000000000000011
00000000000000000000000001000110
00000000000000000000000000100001
00000000000000000000000000000110
00000000000000000000000000001110
```

The rams_20c instance drives the segment signals in an equivalent manner to the previous lookup-table implementations:

```vhdl
    ram_address(5 downto 4) <= (others => '0');
    ram_address(3 downto 0) <= digit_bits;

    u_set_ram : entity work.rams_20c
        port map(
            clk => clk,
            we => '0',
            addr => ram_address,
            din => (others => '0'),
            dout => ram_data_out
            );
    seg <= ram_data_out(6 downto 0);
```

[[Next|BCD-Counter]]
