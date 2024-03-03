# Z80 Maskable Interrupt

The [[previous guide|T80-NMI]] presented a demonstration of the [[Z80 non-maskable interrupt|T80-NMI]]. The Z80 maskable interrupt is triggered by an external signal source on the `/INT` pin. `/INT` is level-triggered and requires additional logic to latch the input source until the Z80 signals acknowledgement of the interrupt by asserting /M1 and /IORQ.

Interrupt Mode 1 transfers program execution to address $0038.

In the [VHDL code](https://github.com/red-bote/VHDL_Demos/tree/main/cpu/t80_irq), the source of the interrupt signal Vsync is latched onto /INT until the interrupt is acknowledged by the Z80 (/IORQ and /M1). [registers_2](https://github.com/red-bote/xilinx_xstug_examples/blob/master/HDL_Coding_Techniques/registers/registers_2.vhd) is a flip-flop with negative-edge clock and asynchronous reset.

```vhdl

    int_reg_clr <= not (cpu_iorq_l or cpu_m1_l);

    u_int_reg : entity work.registers_2
        port map(
            C     => vsync_int,
            D     => '1',         -- sets latch on falling edge of clk
            CLR   => int_reg_clr, -- IORQ == 0 and M1 == 0
            Q     => int_reg_out
        );
    cpu_int_l <=  not int_reg_out;
```

The assembly code implements a simple ISR to handle `rst $38`
```asm

;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
;-------------------------------
org 0
  di
  ld sp, l_stack_top
  jp l_entry

;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
; RST 38 /INT handler
;-------------------------------
ds  0x0038-$
org 0x0038
  di                  ; f3
;  exx                 ; exchanges BC, DE, and HL with shadow registers with BC', DE', and HL'.
;  ex   af, af'        ; save AF, it's not part of the exx exchange

  inc (hl)            ; 34

;  exx                 ; restore BC, DE, and HL
;  ex   af, af'        ; restore AF
  ei                  ; fb
  ret                 ; c9     reti?

;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
ds 0x0100-$
org 0x0100
;;=============================================================================
l_entry:
  ld hl, l_ram_start
  ld a, 0x5A
  ld (hl), a
  im 1
  ei

l_loop:
  inc a               ; 3c
  jr l_loop           ; 18 fd  jr $-1

org 0x8000
l_ram_start:
  db 00

org 0x8040
l_stack_top:          ; SP is pre-incremented i.e. 803F is first address push'd

```

The simulation trace illustrates one entire /INT sequence.

 * Flip-flop is set with !Vsync, and !Q is input to Z80 /INT
 * Z80 interrupt acknowledge is /M1 and /IORQ, which resets the flip-flop
 * $010A is pushed from PC to stack $803F-$803E
 * $0038 loaded to PC and begins fetching code from ISR

*   *   $F3: `di`
*   *   $34: `inc (HL)` $5B is read from RAM, incremented and $5C written back to RAM
*   *   $FB: `ei`
*   *   $C9: `ret` $010A is pop'd back to PC


[[images/T80-IRQ/iyBUxj.png]]

