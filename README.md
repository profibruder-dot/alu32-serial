# OS0202: 32-bit serial ALU
Open `index.html` for an animated, clock-by-clock view (bits, gates, RTL, waveform). It simulates generic gates synthesised from `alu32_scl.v`, not SCL cells.

- `alu32_scl.v`: RTL
- `tb_alu32_serial.v`: testbench (`iverilog alu32_scl.v tb_alu32_serial.v && vvp a.out`)

Frame: send `{a[31:0], b[31:0], op[3:0]}` MSB first with `shift_en=1`, give one clock with `shift_en=0`, then read `{y, zero, negative, carry, overflow}` on `sdo`.

Author: S. Eshwar Rao, Sarala Birla University. Licence: MIT.
