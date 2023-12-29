# Attempting to infer BRAM resources for ROM application on Xilinx FPGA with VHDL.

Another archive of Xilinx code sample, as mentioned on [edaboard](https://www.edaboard.com/threads/looking-for-ug901-vivado-synthesis-examples-zip.393493/) but it is a registered download, there is no direct link

[ug901-vivado-synthesis-examples.zip](https://www.xilinx.com/cgi-bin/docs/ctdoc?cid=bb4afc47-ac18-4267-8a5c-5eaa2c3f21d8;d=ug901-vivado-synthesis-examples.zip)

## ROMs Using Block RAM Resources

- `rams_21c` is a ROM with registered address 
- `rams_21a` is a ROM with registered output (template 1)
- `roms_1` is nearly identical to *rams_21a*, it was imported from *ug901-vivado-synthesis-examples* and infers a BRAM. 

Only the circuit using *roms_1* inferred a BRAM in this test. `roms_1` has 2 lines of code that *rams_21a* does not have:
```vhdl
  attribute rom_style : string;
  attribute rom_style of ROM : signal is "block";
```

The *ram_comp* entity shows an example of multiple alternate architectures that can instantiated from the component. 

```vhdl
entity ram_comp is
    Port ( clk : in STD_LOGIC;
           addr : in STD_LOGIC_VECTOR(5 downto 0);
           data : out STD_LOGIC_VECTOR(19 downto 0));
end ram_comp;

architecture arch_rams_21c of ram_comp is              -- arch_rams_21c
    signal ram_addr : std_logic_vector(5 downto 0);
    signal ram_data : std_logic_vector(19 downto 0);
begin
    ram_addr <= addr;

    u_rom : entity work.rams_21c
    port map (
        clk => clk,
        en => '1',
        addr => ram_addr,
        data => ram_data
    );
    data <= ram_data;
end arch_rams_21c;

architecture arch_roms_1 of ram_comp is              -- arch_roms_1
    signal ram_addr : std_logic_vector(5 downto 0);
    signal ram_data : std_logic_vector(19 downto 0);
begin
    ram_addr <= addr;

    u_rom : entity work.roms_1
    port map (
        clk => clk,
        en => '1',
        addr => ram_addr,
        data => ram_data
    );
    data <= ram_data;
end arch_roms_1;
```

The following code illustrates entity instantiation with the architecture name designated explicitly:

```
    u_ram : entity work.ram_comp(arch_roms_1)
    Port map(
        clk => clk,
        addr => ram_addr,
        data => ram_data
        );

    u_ram : entity work.ram_comp(arch_rams_21c)
    Port map(
        clk => clk,
        addr => ram_addr,
        data => ram_data
        );
```
