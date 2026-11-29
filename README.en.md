# MIPS CPU Lab · From Instructions to Circuits

**[Interactive Lab · English](https://wohuishuo.github.io/mips-cpu-lab/lab/?lang=en) · [在线交互演示 · 中文](https://wohuishuo.github.io/mips-cpu-lab/lab/?lang=zh) · [中文 README](README.md)**

![MIPS CPU Lab Cover](media/cover.png)

A progressive Verilog computer architecture project spanning MIPS assembly, a **single-cycle SoC verified on Xilinx Artix-7 FPGA (`EES-338 / XC7A35T`)**, a **5-stage pipelined CPU**, **CP0 precise exceptions**, and a **2-way set-associative cache**—with golden traces, co-simulation logs, hardware UART captures, and an interactive browser workbench preserved separately for verification and teaching.

- **Single-cycle SoC runs on physical `XC7A35T` FPGA; 5-stage pipeline & 2-way cache verified via co-simulation.**
- [▶ Watch 78s Hardware Demo](media/mips-cpu-demo.mp4) · [Releases & Bitstream (`v0.1.1`)](https://github.com/wohuishuo/mips-cpu-lab/releases/tag/v0.1.1) · [Reproduce Locally](docs/reproduce.md)

## Verified Results Summary

| Verification Path | Measured Outcome |
|---|---|
| **MARS → Single-Cycle RTL** | Matches all 12 Fibonacci RAM stores sequentially, terminating cleanly at `89` |
| **Single-Cycle Core** | 44 instructions, `2,113` checks; explicit branch delay slot & `PC+8` link |
| **5-Stage Pipeline** | Tested across 3 memory wait profiles (`494` independent retirements each) + `13` precise exceptions |
| **CP0 Exception Unit** | `25` checks covering `Count/Compare` write boundaries and interrupts |
| **CPU + 2-Way Cache** | `2` configurations × `3` wait modes: `391` retirements, `198` CPU transactions, `8,192` backing words matched |
| **Physical FPGA (`XC7A35T`)** | `10 MHz` single-cycle SoC (`2,858 LUT / 1,865 FF`, slack `+8.582 ns` setup / `+0.011 ns` hold, `0 DRC`); UART LED control & CPU reset passed with `0` errors |

Run `npm run lab` and open `http://127.0.0.1:4173/lab/` to inspect live RTL traces, datapaths, and custom assembly execution interactively in your browser.
