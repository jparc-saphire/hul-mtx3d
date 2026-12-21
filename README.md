# hul-mtx3d

Programs that set up the HUL matrix trigger firmware MTX3D-E03E42.

The firmware runs on a *HUL* board and makes trigger decisions from coincidences of its inputs: two two-dimensional matrices of 28 × 64 inputs, a three-dimensional matrix, a delay and width generator for every input group, and four NIM outputs.
These programs write the settings and the matrix patterns to the board over the network, and read back the firmware version.

The firmware itself is not kept here.

Words in *italics* are explained in the [glossary](docs/glossary.md).


## Who this is for

People who operate an experiment that uses an MTX3D-E03E42 board and need to load its trigger settings.


## Status

As of 2026-12-21:

- The six programs build with GCC 11.5 against hul-common-lib, without warnings, and print their use when run without arguments.
- The programs do not check their input files; see [Known limitations](docs/parameter-files.md#known-limitations).


## Documentation

| I want to … | Read |
|---|---|
| build the programs and see their use | [Quick start](#quick-start) below |
| know what each program writes | [Programs](#programs) below |
| write a register file or a matrix file | [Parameter files](docs/parameter-files.md) |
| know how this code differs from the original HUL software | [Changes from the original package](docs/changes-from-original.md) |
| look up a word | [Glossary](docs/glossary.md) |


## Quick start

You need a C++17 compiler, make, and an installed [hul-common-lib](https://github.com/spadi-alliance/hul-common-lib).
The steps below do not contact any board.

### 1. Build

```bash
git clone https://github.com/jparc-saphire/hul-mtx3d.git
cd hul-mtx3d/software
make HUL_COMMON_LIB=<hul-common-lib-install>
```

`<hul-common-lib-install>` is the install directory of hul-common-lib: the one that holds `include/` and `lib64/` (or `lib/`).
The programs are written to `software/bin/`.

If make prints `hul-common-lib not found under HUL_COMMON_LIB=...`, the path does not contain `include/FPGAModule.hh`.

### 2. See the use of a program

Run a program without arguments. It prints its use and exits without contacting a board:

```bash
bin/load_matrix2d
```

Expected output:

```
Usage
load_matrix2d [IP address] [matrix_file] [Mtx2D num (1 or 2)]
```

### 3. Talk to a board

Only when you are allowed to access the board: check that it answers, which reads but does not write.

```bash
bin/debug <board-ip>
```

It prints the firmware ID and version (`FW ID`, `FW version`).
`<board-ip>` is the IP address of the board. The other programs write to the board; see [Programs](#programs).

### Next steps

- To prepare the files the programs load: [Parameter files](docs/parameter-files.md).


## Programs

Every program takes the IP address of the board as its first argument. No address is compiled in.

| Program | Arguments | What it does |
|---|---|---|
| `debug` | `<ip>` | reads and prints the firmware ID and version (read only) |
| `load_register` | `<ip> <register_file>` | writes the delay and width generator settings |
| `load_nimo` | `<ip> <nimo_file>` | selects the signal of every NIM output |
| `set_nimo` | `<ip> <signal> <port>` | selects the signal of one NIM output (port 1–4) |
| `load_matrix2d` | `<ip> <matrix_file> <1\|2>` | writes the pattern of two-dimensional matrix 1 or 2 |
| `load_matrix3d` | `<ip> <matrix_file>` | writes the pattern of the three-dimensional matrix |

Every program except `debug` writes to the board.
The files and the signal numbers are described in [Parameter files](docs/parameter-files.md).


## Repository layout

```
software/
  Makefile         builds every src/*_main.cc into bin/
  src/             programs, register addresses (RegisterMap.hh), matrix sizes (MtxConfig.hh)
  include/         network.hh, a small replacement of a header of the original package
docs/              the pages linked above
```


## Requirements

- A C++17 compiler and make.
- hul-common-lib, installed.
- A network path to the board, only to use the programs (not to build them).


## Origin

The programs come from the `Mtx3D_E03E42` directory of the HUL software package, adapted to hul-common-lib, the successor of its `CoreLib`.
See [Changes from the original package](docs/changes-from-original.md).
