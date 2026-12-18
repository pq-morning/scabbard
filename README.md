# Scabbard

This repository contains the implementations of the MLWR-based key encapsulation mechanism scheme, Scabbard:

- `scabbard128`
- `scabbard256`
- `scabbard512`

## Repository layout

- `ref/`
  - Reference C implementations for `scabbard128`, `scabbard256`, and `scabbard512`
- `avx2/`
  - AVX2-optimized implementations for `scabbard128`, `scabbard256`, and `scabbard512`
- `m4/`
  - Cortex-M4 implementations for `scabbard128`, `scabbard256`, and `scabbard512`

## Build instructions

To compile the test programs, go to the `ref/`, `avx2/` or `m4/` directory and run

```sh
make
```

This produces the executables

```sh
scabbard$ALG/genKAT$ALG
scabbard$ALG/test/test_speed$ALG
```

where `$ALG` ranges over `128`, `256` and `512`:

* `genKAT$ALG` generates the known-answer test vectors in `output/KAT_KEM_scabbard$ALG.txt`, relative to the working directory;
* `test_speed$ALG` reports the median and average cycle counts of the KEM operations; in `avx2/` this is `scabbard$ALG/test_avx$ALG`.

Use `make genkat` or `make speed` to build only one group, `make DEBUG=1` for a build with sanitizers, and `make clean` to remove the binaries.

### Cortex-M4

In `m4/`, `make` builds the host programs above (using the C multiplication). To build for the STM32F4 board, fetch [libopencm3](https://github.com/libopencm3/libopencm3) and run `make board`:

```sh
git submodule update --init
make board
```

This requires `arm-none-eabi-gcc` and produces `scabbard$ALG/board_{test,speed,stack}$ALG.{elf,bin}`:
the KAT self-test, the cycle counts of the KEM operations (`SPEED_RUN_COUNT`, default 50), and the stack usage.
The assembly multiplication is selected with `ASM_MUL$ALG` (e.g. `ASM_MUL512=mult_toom4_256_16.s`; empty for the C path).
