# hul-mtx3d

Control programs for the HUL three-dimensional matrix trigger firmware MTX3D-E03E42
(two 28 x 64 two-dimensional matrices, a 3D matrix, delay/width generators for the inputs, and NIM outputs).

The programs talk to the board over SiTCP RBCP (UDP). They are derived from the `Mtx3D_E03E42`
directory of the HUL software package and are built against
[hul-common-lib](https://github.com/spadi-alliance/hul-common-lib), the successor of its `CoreLib`.
The firmware itself is not kept here.

## Build

Requirements: a C++17 compiler, make, and an installed hul-common-lib.

```bash
cd software
make HUL_COMMON_LIB=/path/to/hul-common-lib/install
```

The programs are written to `software/bin/`.

## Programs

All programs take the board IP address as the first argument; nothing is compiled in.

| Program | Arguments | What it does |
|---|---|---|
| `debug` | `<ip>` | Reads and prints the firmware ID and version (read only). |
| `load_register` | `<ip> <register_file>` | Writes the delay/width generator settings. |
| `load_nimo` | `<ip> <register_file>` | Writes the NIM output selection. |
| `set_nimo` | `<ip> <signal> <port>` | Selects the signal of one NIM output. |
| `load_matrix2d` | `<ip> <matrix_file> <1\|2>` | Writes a 2D matrix pattern to matrix 1 or 2. |
| `load_matrix3d` | `<ip> <matrix_file>` | Writes the 3D matrix pattern. |

Every program except `debug` writes to the board.

## Parameter files

Parameter files (register settings and matrix patterns) are not part of this repository; keep them
with the experiment configuration. Lines starting with `#` are comments.

## Changes from the original package

- `RBCP::UDPRBCP::kNoDisp` became `RBCP::DebugMode::kNoDisp`, and the firmware version address is
  `LBUS::BCT::kAddrVersion`, following the hul-common-lib API.
- `include/network.hh` replaces the header of the same name in `CoreLib`; it only includes the
  standard socket headers.
- The Makefile builds against an installed hul-common-lib instead of the sibling `CoreLib`/`Common` directories.
- The board address is no longer written in shell scripts; it is passed on the command line.
