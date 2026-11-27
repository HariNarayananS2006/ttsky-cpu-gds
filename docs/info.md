<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

A small 32-bit RISC-V CPU. The chip contains only the CPU: the instruction and data memory are outside the chip, on a byte-wide bus. Any device that can answer the bus can act as memory: the demo board's RP2350, an FPGA, or a microcontroller.

**Instructions:** `addi`, `add`, `lw`, `sw`, `beq`, `jal`, `jalr`. `funct3`/`funct7` are not decoded, so every OP-IMM instruction acts as `addi`, every OP instruction as `add`, and every branch as `beq`. There are 16 registers (x0–x15, as in RV32E). x0 always reads 0. The PC starts at 0 after reset.

**Memory bus:** every instruction fetch, and every `lw`/`sw`, is one 6-byte transaction. Addresses are 16-bit byte addresses (64 KB), and data is little-endian.

| Byte | ADDR | IDX | uo_out (BUS_DOUT) | ui_in (BUS_DIN) |
|------|------|-----|-------------------|-----------------|
| A0 | 1 | 0 | address[7:0] | - |
| A1 | 1 | 1 | address[15:8] | - |
| D0 | 0 | 0 | store data[7:0] | load / instruction data[7:0] |
| D1 | 0 | 1 | store data[15:8] | data[15:8] |
| D2 | 0 | 2 | store data[23:16] | data[23:16] |
| D3 | 0 | 3 | store data[31:24] | data[31:24] |

- A byte is transferred at a rising clock edge where **READY** (uio[0]) = 1. With READY = 0 the CPU waits and holds every output, so slow memory can add wait states.
- **START** (uio[1]) marks byte A0. **WRITE** (uio[2]) = 1 for a store and **FETCH** (uio[3]) = 1 for an instruction fetch; both hold for the whole transaction.
- **EXEC** (uio[7]) = 1 during the one execute cycle of each instruction, when there is no bus activity.
- Without wait states, an instruction takes 7 clock cycles (13 for `lw`/`sw`).

## How to test

The external device plays memory. Load a program at address 0, then for every clock cycle:

1. Before the rising edge, look at the outputs. If EXEC = 1, do nothing.
2. Otherwise:
   - If ADDR = 1, the byte on uo_out is address byte IDX. Remember it.
   - If ADDR = 0 and WRITE = 0, put memory byte (address + IDX) on ui_in.
   - If ADDR = 0 and WRITE = 1, write the byte on uo_out to memory at address + IDX.
3. Set READY = 1 for this byte, or 0 to make the CPU wait. Then give a rising clock edge.

Single-stepping the clock from the RP2350 with READY held at 1 is the simplest setup. Results appear as stores (WRITE = 1 transactions), so a program shows its output by storing to memory.

Example program (sum of 1..10, stored to address 0x100 onward):

```
00: addi x1, x0, 10
04: addi x2, x0, 0
08: addi x3, x0, 0
0C: addi x5, x0, 0x100
10: beq  x3, x1, +24
14: addi x3, x3, 1
18: add  x2, x2, x3
1C: sw   x2, 0(x5)
20: addi x5, x5, 4
24: jal  x0, -20
28: jal  x0, 0        # halt
```

## External hardware

A device that acts as memory on the bus, e.g. the demo board's RP2350, an FPGA, or another microcontroller. It needs 8 data-in lines (to ui_in), 8 data-out lines (from uo_out) and the uio control pins.
