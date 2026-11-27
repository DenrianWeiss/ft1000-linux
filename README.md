# Linux for Galaxy FT kernel

For those who have cursed SPARC64 devices from legacy supercomputer

## About the platform

Galaxy FT-1000 series is a set of cursed chips based on UltraSPARC T2 and AMBA bus, due to its strange nature, mainline linux wont work directly on it, and its original vendor system is a lost media.

## What works

Tested on FT-1000/FT-1000a platform:

- USB
- SATA
- Display

## What doesn't

- LDOM (yes these chips actually supports LDOM, they ported LDOM drivers to linux, but we dont have it here)

## Usage

Apply patches in `series` order to clean Linux 7.3.

1. `0001`: FT platform/bus/DMA/peripheral support and original framebuffer port.
2. `0002`: SPARC64 32 KiB thread stacks for the 8 KiB page configuration.
3. `0003`: FBDBG stage and register write/readback logs; intentionally retained.
4. `0004`: consolidated display-controller window correction. Requires explicit
   enable, FT AMBA parent, observed `display@20` component and exact resource
   0x8d00000000..0x8d000fffff. Logs actual OF identity. No fabricated devices.
5. `0005`: bounded userspace mapping of sun4v framebuffer CPU RAM pages when
   the DMA implementation lacks mmap. Other DMA implementations retain the API.
