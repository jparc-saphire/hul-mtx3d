# Changes from the original package

## Changes from the original package

- `RBCP::UDPRBCP::kNoDisp` became `RBCP::DebugMode::kNoDisp`, and the firmware version address is
  `LBUS::BCT::kAddrVersion`, following the hul-common-lib API.
- `include/network.hh` replaces the header of the same name in `CoreLib`; it only includes the
  standard socket headers.
- The Makefile builds against an installed hul-common-lib instead of the sibling `CoreLib`/`Common` directories.
- The board address is no longer written in shell scripts; it is passed on the command line.
