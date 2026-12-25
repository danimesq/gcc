# Redox ARMv7 GCC porting notes

This document tracks the GCC work needed for Redox ARMv7-A / AArch32, with
Cortex-A7 / Allwinner H3 as the initial hardware target.

## Existing ARM backend

This GCC tree contains an ARM backend and Cortex-A7 tuning documentation.
That is necessary compiler support, but it is not the same as a complete
Redox ARMv7 target configuration. The `gcc/config.gcc` target cases inspected
for this branch did not show an explicit ARM/Redox target entry.

## Porting and validation checklist

- Define and review the Redox ARMv7 target tuple and the required GCC target
  configuration.
- Verify AAPCS32, float ABI, instruction-set defaults, endianness, and Cortex-A7
  tuning options against the Rust target and the Redox userspace ABI.
- Build and test `gcc`, `as`, and `ld` integration with the matching binutils
  and Redox sysroot.
- Validate `libgcc`, compiler runtime helpers, unwinding, and any required
  multilib variants.
- Compile representative C programs and libraries, link them for Redox, and
  execute them under the ARMv7 QEMU bring-up environment.

## Status

**A complete Redox ARMv7 GCC target is not established by this note.** Existing
ARM instruction selection and Cortex-A7 tuning must not be interpreted as a
working Redox cross-toolchain.
