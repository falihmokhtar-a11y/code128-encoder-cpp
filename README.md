# Code128 Encoder (C++)

A small C++ learning project that converts printable ASCII text into Code 128 subset B symbol values. It includes input validation, checksum calculation and basic unit test cases.

## What it does

- Accepts printable ASCII characters (32–126).
- Rejects empty input and unsupported characters.
- Produces start code 104, data codewords, a weighted checksum modulo 103, and stop code 106.

Example for the input `A`:

```text
104 33 34 106
```

The program outputs symbol values, not a rendered barcode image.

## Build and run

Requirements: a C++17 compiler and CMake 3.16 or later.

```bash
cmake -S . -B build
cmake --build build
```

Run the generated `code128-encoder` executable in the build directory (or its configuration subdirectory, such as `Debug`, with a multi-configuration generator).

## Project structure

| File | Purpose |
| --- | --- |
| `Cd128Encoder.cpp/.h` | Encoding and checksum calculation |
| `Validator.cpp/.h` | Input validation |
| `mein.cpp` | Command-line interface |
| `tests.cpp` | Catch2 unit test cases |
| `CMakeLists.txt` | Application build configuration |

## Unit tests

The repository includes Catch2 amalgamated source files and test cases for valid, empty and invalid inputs. The current CMake configuration builds the application only. With MSVC, the tests can be built separately:

```bat
cl /EHsc /std:c++17 tests.cpp Cd128Encoder.cpp Validator.cpp catch_amalgamated.cpp /Fe:tests.exe
tests.exe
```

The tests have not been rerun as part of this documentation update.

## Scope

This project implements subset B for printable ASCII. It does not generate barcode graphics or implement automatic switching between Code 128 subsets.
