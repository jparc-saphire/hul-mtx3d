# Glossary

This page explains the words and abbreviations used in the hul-mtx3d documents.

[Back to the README](../README.md)


**Delay and width generator (DWG)**

A circuit in the firmware that delays each input signal and stretches it to a given width, so that signals from different detectors overlap in time before the coincidence.

**FPGA**

Field-programmable gate array: a chip whose logic is set by loading a firmware.

**hul-common-lib**

The library of the SPADI Alliance for talking to HUL and related boards over SiTCP. These programs are built against it.

**HUL**

Hadron Universal Logic module: an FPGA board with many logic inputs and outputs, used to build triggers.

**Matrix trigger**

A trigger that accepts an event only if the hit inputs form an allowed pair (2D) or triple (3D). The allowed combinations are the matrix pattern.

**MTX3D-E03E42**

The name of the firmware these programs set up: a 3D matrix trigger. The name refers to the J-PARC experiments E03 and E42.

**NIM**

A standard for logic signals in nuclear and particle physics electronics. The board has four NIM outputs.

**RBCP**

Remote Bus Control Protocol: the UDP protocol of SiTCP for reading and writing the registers of a board.

**Register**

A memory place in the firmware, at a fixed address, that holds a setting.

**SiTCP**

A TCP/IP implementation inside the FPGA of a board, used to talk to the board over Ethernet.

**TOF, SCH, BH2**

The names of the three input groups of the firmware, from the experiment it was first written for. See [the input groups](parameter-files.md#the-input-groups).

**Veto**

A signal that blocks a trigger while it is present.
