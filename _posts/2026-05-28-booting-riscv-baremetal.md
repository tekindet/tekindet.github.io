---
layout: post
title: "Booting RISC-V Baremetal"
date: 2026-05-28
---

Baremetal programming on RISC-V is a great way to understand the architecture from the ground up. Here's a quick walkthrough of getting a minimal kernel booting on QEMU's `virt` board.

## What you need

- A RISC-V cross-compiler (riscv64-unknown-elf-)
- QEMU with RISC-V support

## Entry point

RISC-V cores start in machine mode (M-mode) at a hardcoded reset vector. On QEMU virt, this is at `0x80000000`. Your linker script must place code there:

```
SECTIONS {
  . = 0x80000000;
  .text : { *(.text) }
  ...
}
```

## Minimal start.S

The first thing the CPU runs is a tiny assembly stub that sets up a stack and jumps to C code:

```asm
.section .text
.globl _start
_start:
    li sp, 0x80100000
    jal main
```

In machine mode you have full access to CSRs like `mstatus` and `mepc`. No bootloader needed.

## Building and running

```bash
riscv64-unknown-elf-gcc -nostdlib -T linker.ld start.S main.c -o kernel
qemu-system-riscv64 -machine virt -bios none -kernel kernel -nographic
```

The `-bios none` flag tells QEMU there's no SBI/OpenSBI — you're running directly in M-mode.

## Next steps

From here you can enable interrupts, set up virtual memory, or drop to S-mode and hand off to an OS.
