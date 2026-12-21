# Changes from the original package

The programs come from the `Mtx3D_E03E42` directory of the HUL software package.
That package built them against its own library `CoreLib`; this repository builds them against [hul-common-lib](https://github.com/spadi-alliance/hul-common-lib), the successor of `CoreLib`.

This page lists what had to change. The behaviour of the programs on the board is the same.

[Back to the README](../README.md)


## Changes

- **Library interface.** Two names follow the hul-common-lib interface:
  `RBCP::UDPRBCP::kNoDisp` became `RBCP::DebugMode::kNoDisp`, and the address of the firmware version is `LBUS::BCT::kAddrVersion`.

- **`include/network.hh`.** It replaces the header of the same name in `CoreLib`. It only includes the standard socket headers.

- **Makefile.** It builds against an installed hul-common-lib, given by `HUL_COMMON_LIB`, instead of the neighbouring `CoreLib` and `Common` directories.

- **Board address.** The address of the board is no longer written in shell scripts. Every program takes it on the command line.
