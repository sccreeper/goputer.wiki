# Executable format <!-- omit in toc -->

**Contents**
- [Overall executable format](#overall-executable-format)
- [Header](#header)
- [Data block format](#data-block-format)
- [Interrupt table format](#interrupt-table-format)
- [Instruction format](#instruction-format)
- [Standalone executables](#standalone-executables)

### Overall executable format

- The executable is split into several "blocks".
- While being contigous in memory, each block has different data stored in it.
- The file identifier is ignored when calculating offsets and sizes. It is also removed when loading a program into memory.

- **All data is little endian.**

| File identifier | Header   | Interrupt table          | Definitions     | Instructions    |
| --------------- | -------- | ------------------------ | --------------- | --------------- |
| `GPTR`          | 16 bytes | ($13 \times 6$) 78 bytes | Variable length | Variable length |

When the program is loading into memory, the file identifier (`GPTR`) is discarded. Any offsets in the file do not include the length of the identifier.

### Header

The header contains the locations of the start of the several blocks within the file as `uint32`'s. These locations are relative to the **start of the file minus the file identifer**, and do not include the size of the stack or other reserved regions of memory. It is laid out in the following order:

1. Interrupt table start (always 16)
2. Definition data start
3. Instruction data start
4. Instruction entry point

### Data block format

| Data length `uint32` | Data            |
| -------------------- | --------------- |
| 4 bytes              | Variable length |

### Interrupt table format

- Series of 6 byte values.
- Each 6 byte item is consists of the following values.
- If the interrupt doesn't have a subscription, the jump block address is set to `0x00000000`

| Interrupt code `uint16` | Jump block address `uint32` |
| ----------------------- | --------------------------- |
| First 2 bytes           | Last 4 bytes                |

### Instruction format

The format of the instruction depends on whether or not any immediate values are present. In all cases this is marked by 2 flag bits at the beginning of the instruction.

| First arg immediate? | Second arg immediate? | Opcode bits |
| -------------------- | --------------------- | ----------- |
| 1 bit                | 1 bit                 | 6 bits      |

In the case that the instruction contains an immediate value it is formatted as follows:

| Opcode | Register bits | Value bits |
| ------ | ------------- | ---------- |
| 8 bits | 6 bits        | 26 bits    |

Otherwise, it is formatted as so:

| Opcode | Data `uint32` or 2 `uint16`, instruction dependent |
| ------ | -------------------------------------------------- |
| 8 bits | 32 bits                                            |

### Standalone executables

Standlone executables combine a frontend plugin (.so/.dll), the compiled program binary and the [standalone runtime](https://github.com/sccreeper/goputer/blob/main/cmd/goputer/standalone/standalone.go) into one program.

zlib compression is used on the plugin file and the program binary to try and minimise the size of the executable.