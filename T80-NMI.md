# Non-maskable Interrupt on Z80 (T80 VHDL)

A [VHDL project](https://github.com/red-bote/VHDL_Demos/tree/main/cpu/t80_nmi) that demonstrates the non-maskable interrupt vector of the T80 CPU core. See [[T80 Simulation|T80-CPU-Sim]] for more information.

In the assembly code the entry/reset vector at $0000 initializes the stack-pointer (SP) to the top of RAM. The Z80 fixes the NMI vector at address 0x0066. `l_entry` sets the address to `jp` past the interrupt vectors following the required power-up initialization. The NMI handler increments the content of the RAM location pointed to by `HL`. At `l_entry` the program initializes the RAM location `(HL)` and then goes into an infinite loop that does nothing but increment the `A` register. RAM is mapped to $8000 and the top of stack is initially set to $0040 for a 64-byte RAM. The `ds` and `org` assembler directives allow the ROM image to be filled with 0's with code located to fixed position addresses. Program main entry point is arbitrarily fixed at $0100. 

```asm

org 0
  ld sp, l_stack_top
  jp l_entry

;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
ds  0x0066-$
org 0x0066
;;=============================================================================
    ld (hl), a   ; $77
    retn         ; $ed $45

;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
ds 0x0100-$
org 0x0100
;;=============================================================================
l_entry:
  ld hl, l_ram_start
  ld a, 0x5A
  ld (hl), a

l_loop:
  inc a
  jr l_loop

org 0x8000
l_ram_start:
  db 00
org 0x8040
l_stack_top:

```

A [VGA controller](https://github.com/red-bote/VHDL_Demos/tree/main/vga) has been added to the [T80 VHDL simulation](https://github.com/red-bote/VHDL_Demos/tree/main/cpu/t80_sim) and will drive the `/NMI` input signal into the T80. 

[[images/T80-NMI/BYaaEG.png]]

The simulation trace shows the NMI detail:
- $3C is read from $0106 prior to NMI 
- PC and A advance to $0107 and $18 appears on DI prior to pushing PC
- $18 is first of 2 operands ($18 $FD) but the $FD is not fetched due to NMI response!
- content of Program Counter $0107 pushed to stack (SP address $803F and $803E)
- NMI ISR address $0066 to PC 
- ISR code: $77 $ED $45
- return from interrupt pops return address $0107 to PC
- after $07 and then $01 (of $0107) from DI, $18 is next opcode fetched from $0107

[[images/T80-NMI/km3wFo.png]]

[[Next|T80-IRQ]]