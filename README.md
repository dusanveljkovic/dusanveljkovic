### Dušan Veljković

Embedded software — the layer between software and silicon. Final-year Software Engineering at ETF Belgrade.

I write firmware without a vendor HAL: my own startup code, context switching in assembly, syscall boundary and device drivers, then measure what they actually cost on the board.

| Project | What it is |
|---|---|
| **[cortex-m4-kernel](https://github.com/dusanveljkovic/cortex-m4-kernel)** | Preemptive RTOS for the STM32F446RE written from the reset vector, running an RFC 2131 DHCP server over a W5500 on SPI. No HAL, no libc, no CMSIS. 272 cycles per context switch at `-O2`, 111 per syscall, 216-cycle worst interrupts-masked window. |
| **[XV6-SlabAllocator](https://github.com/dusanveljkovic/XV6-SlabAllocator)** | Buddy-system page allocator over powers of two, with a slab allocator on top, replacing xv6's free lists. |
| **[RISCV-Kernel](https://github.com/dusanveljkovic/RISCV-Kernel)** | Preemptive multithreaded kernel for 64-bit RISC-V, from the trap vector up. Verified under QEMU. |
| **[BluetoothAmp](https://github.com/dusanveljkovic/BluetoothAmp)** | Hand-written FLAC, MP3 and Vorbis parsers, MPD over its socket protocol, ships in Docker for a Raspberry Pi. |
| **[ClojureTorrent](https://github.com/dusanveljkovic/ClojureTorrent)** | A BitTorrent client with a GUI, in Clojure. |
| **[ExDashboard](https://github.com/dusanveljkovic/ExDashboard)** | Elixir, live data. |

C · ARM Cortex-M · RTOS · device drivers · bare metal · Linux

[LinkedIn](https://www.linkedin.com/in/dusanveljkovic) · dusanveljkovickv@gmail.com

