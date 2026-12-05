## How it works

This project is a cycle-exact, reprogrammable serial protocol emulator ASIC designed in Hardcaml (OCaml) targeting the IHP 130nm CMOS5L process (8x4 tiles). Instead of hardwiring fixed protocol blocks, it uses a compact programmable pin-timing core so UART, SPI, and aerospace drone protocols (DShot and SBUS) can run on the same unchanged silicon.

## How to test

Load a protocol program into the on-chip instruction memory, release active-low reset (`rst_n`), and observe the generated serial waveforms on `uo_out`. Verification is performed using Hardcaml_waveterm simulations, cocotb testbenches, and SymbiYosys formal checks.

## External hardware

No external hardware is required for simulation. On a Tiny Tapeout demo board, a logic analyzer or microcontroller can be connected to the input/output pins to capture UART, SPI, DShot, and SBUS frames.
