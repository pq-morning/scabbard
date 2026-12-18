# Scabbard

This repository contains the implementations of the MLWR-based key encapsulation mechanism scheme, Scabbard:

- `scabbard128`
- `scabbard256`
- `scabbard512`

## Repository layout

- `ref/`
  - Reference C implementations for `scabbard128`, `scabbard256`, and `scabbard512`

## Build instructions

To compile the test programs, go to the `ref/` directory and run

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
* `test_speed$ALG` reports the median and average cycle counts of the KEM operations.

Use `make genkat` or `make speed` to build only one group, `make DEBUG=1` for a build with sanitizers, and `make clean` to remove the binaries.
