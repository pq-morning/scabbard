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

From the repository root:

```bash
mkdir build
cd build
cmake ..
make
```

This creates the executables for each implementation and test target.

### AVX2

To run the AVX2 optimized implementation, you need to edit the `CMakeLists.txt` file. Please make sure `CMakeLists.txt` enables (set at "ON") the AVX2_OPT flag (on line 17) with the following line. 

```cmake
option(AVX2_OPT "Build the AVX2 optimised implementation instead of the Reference" ON)
```

Then run the following commands from the repository root:

```bash
mkdir build
cd build
cmake ..
make
```

## KAT generations

To generate the known-answer test (KAT) vectors for different instances of Scabbard, execute the following files from the `build` folder.

```bash
./scabbard128-genKat
./scabbard256-genKat
./scabbard512-genKat
```

## Test Speed 

To test the speed of the different instances of Scabbard, execute the following files from the `build` folder.

```bash
./scabbard128-test_speed
./scabbard256-test_speed
./scabbard512-test_speed
```

## Detailed Benchmark 

For a detailed benchmark of the speed of the different instances of Scabbard, execute the following files from the `build` folder.

```bash
./scabbard128-test_benchmark
./scabbard256-test_benchmark
./scabbard512-test_benchmark
```


