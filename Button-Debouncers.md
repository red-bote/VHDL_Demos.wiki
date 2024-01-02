First attempt at button debouncing from scratch. Recalling the idea of holding a string of samples in a series of latches or a shift register to allow the button contacts to settle. Also wanting to have buttons that could act on momentary presses and releases, and to also detect a held down button.

The code below is the crude attempt using a few registers to buffer the button sample. It creates a button action that increments a counter. The counter should increment 1 for each press (or release, depending upon the action desired). The momentary _make_ **almost** works glitch-free, but occasionally the counter increments a couple times on a button press rather than just once. The _break_ action surprisingly seems to operate without error and counter is incremented just once per button press (upon release of button).

```vhdl
    p_clk_pr : process(clk) is
    begin
        if rising_edge(clk) then

            btn_U_q3 <= btn_U_q2;
            btn_U_q2 <= btn_U_q1;
            btn_U_q1 <= btn_U_q0;
            btn_U_q0 <= btn_raw;

            make_flag <= '0';

            if btn_raw = '1' and btn_U_q0 = '1' and btn_U_q1 = '1' and btn_U_q2 = '1' and btn_U_q3 = '1' and b_dn_flag = '0'
            then
                make_flag <= '1';
                b_dn_flag <= '1';

            elsif btn_raw = '0' and btn_U_q0 = '0' and btn_U_q1 = '0' and btn_U_q2 = '0' and btn_U_q3 = '0' then
                b_dn_flag <= '0';
            end if;

            if btn_U_q0 = '0' and btn_U_q1 = '0' and btn_U_q2 = '1' and btn_U_q3 = '1' then
                break_flag <= '1';
            else
                break_flag <= '0';
            end if;

        end if;
    end process p_clk_pr;
```

 Thinking that a proper shift register of sufficient length would eliminate the ringing effectively leads to incorporation of a serial-in/parallel-out shift register in place of the flip-flops used in the crude example:

