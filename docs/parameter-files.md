# Parameter files

This page describes the files that `load_register`, `load_nimo`, `load_matrix2d` and `load_matrix3d` read, and the signal numbers of `set_nimo`.

The files are not part of this repository: keep them with the configuration of your experiment, so that the settings of every run can be found again.

Words in *italics* are explained in the [glossary](glossary.md).

[Back to the README](../README.md)


## Common rules

- A line that starts with `#` is a comment. Empty lines are skipped.
- Fields are separated by spaces.


## The input groups

The firmware names its input groups TOF, SCH and BH2, after the experiment it was first written for.
The names do not have to match the detectors of your experiment.

| Group | Inputs | Used by |
|---|---|---|
| TOF | 28 (24 TOF and 4 TOF-Ext) | the 2D and 3D matrices |
| SCH | 64 | the 2D and 3D matrices |
| BH2 | 8 | the 3D matrix only |


## Register file (`load_register`)

One delay or width per line, as `<matrix>::<group>::<Delay|Width> <value>`:

```
MTX2D1::Tof::Delay 0
MTX2D1::Tof::Width 1
```

| Part | Values |
|---|---|
| `<matrix>` | `MTX2D1`, `MTX2D2`, `MTX3D` |
| `<group>` | `Tof`, `TofExt`, `Sch`, `Trig`; `MTX3D` also has `Bh2` |
| value | delay 0–31, width 1–32, in steps of the *delay and width generator* |

A delay above 31 is set to 31, a width above 32 to 32, and a width of 0 to 1; the program prints an error line in each case.
A setting that the file does not give is written as delay 0 and width 1.
The program writes every group of every matrix, whether the file gives it or not.


## NIM output file (`load_nimo`)

One output per line, as `OUT<n> <signal>`, with `<n>` from 1 to 4:

```
OUT1  3
OUT2  4
OUT3  5
OUT4  6
```

Only the outputs named in the file are written.
`set_nimo <ip> <signal> <port>` writes one output in the same way.

| Signal | Name in the firmware | Output |
|---|---|---|
| 0 | `Trig3D` | trigger of the 3D matrix |
| 1 | `Trig2Dveto1` | 2D trigger with veto, matrix 1 |
| 2 | `Trig2Dveto2` | 2D trigger with veto, matrix 2 |
| 3 | `Trig2D1` | trigger of 2D matrix 1 |
| 4 | `Trig2D2` | trigger of 2D matrix 2 |
| 5 | `TofOR` | OR of the TOF inputs |
| 6 | `SchOR` | OR of the SCH inputs |
| 7 | `Bh2OR` | OR of the BH2 inputs |

The names come from `software/src/RegisterMap.hh` (`IOM::OutputSubbAddress`).
What the veto of signals 1 and 2 is made of is defined by the firmware, not by these programs.


## Matrix files (`load_matrix2d`, `load_matrix3d`)

A matrix file has one line for every pair of a TOF input and an SCH input: 28 × 64 = 1792 lines, without comments.
The lines go through the TOF inputs in order, and for each TOF input through the 64 SCH inputs:

```
# TOF segment 0
SCH00 0
SCH01 1
...
SCH63 0
# TOF segment 1
SCH00 0
...
```

The first field is a label that the program skips. The second field says whether the pair is accepted:

- **2D matrix:** `1` accepts the pair, `0` rejects it.
- **3D matrix:** eight characters `0` or `1`, one for each BH2 input. The first character is BH2 input 0.

`load_matrix2d` takes a third argument, `1` or `2`, which chooses the matrix.

The program reads the lines in order; their labels and comments are not checked. A file must therefore have exactly 1792 data lines in this order.


## Known limitations

The programs do not check their files before writing. Check a file yourself, or with your own tool, before loading it:

- **Names.** A misspelled name in a register file or a NIM output file is not rejected. In a NIM output file such a line is written to address 0.
- **Matrix size.** A matrix file with more than 1792 data lines overflows the table of the program. With fewer lines, the missing pairs are written as 0.
- **3D words.** A 3D matrix word shorter than eight characters is read past its end.
- **Arguments.** Every program except `load_matrix2d` checks only that some argument is given; a missing file or port argument makes it fail.
- **No read-back.** The matrices and the delay and width generators cannot be read back from the board, so a load cannot be verified by reading.
