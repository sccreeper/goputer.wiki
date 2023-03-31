# Executable format <!-- omit in toc -->

**Contents**
- [Overall executable format](#overall-executable-format)
- [Data block format](#data-block-format)
- [Jump block format](#jump-block-format)
- [Interrupt table format](#interrupt-table-format)
- [Instruction format](#instruction-format)
- [Standalone executables](#standalone-executables)

### Overall executable format

- The executable is split into blocks with 4 `0xFF` padding bytes between each block. A blank column in the table below indicates the position of the padding bytes.

- **All data is little endian.**

- Order of the file header is the same as the data in the table.

| File identifer  | File header with block indexes |     | Data block      |     | Jump block      |     | Interrupt table         |     | Instructions    |     |
| --------------- | ------------------------------ | --- | --------------- | --- | --------------- | --- | ----------------------- | --- | --------------- | --- |
| 4 bytes: `GPTR` | 16 bytes (4 x uint32)          |     | Variable length |     | Variable Length |     | 72 bytes (6 bytes x 12) |     | Variable length |     |



### Data block format

| Data length `uint32` | Data            |
| -------------------- | --------------- |
| 4 bytes              | Variable length |

### Jump block format

- A jump block is the list of [instructions](#instruction-format) required for that jump statement.
- Each 'block' is separated by 5 `0x0` bytes

| Instructions           | Separator   |
| ---------------------- | ----------- |
| Variable multiple of 5 | 5 0x0 bytes |

### Interrupt table format

- Series of 6 byte values.
- Each 6 byte item is consists of the following values.
- If the interrupt doesn't have a subscription, the jump block address is set to `0x00000000`

| Interrupt code `uint16` | Jump block address `uint32` |
| ----------------------- | --------------------------- |
| First 2 bytes           | Last 4 bytes                |

### Instruction format

| Opcode   | Data `uint32` or 2 `uint16`, instruction dependent |
| -------- | -------------------------------------------------- |
| 1st byte | Last 4 bytes                                       |

### Standalone executables

Standlone executables combine a frontend plugin (.so/.dll), the compiled program binary and the [standalone runtime](https://github.com/sccreeper/goputer/blob/main/cmd/goputer/standalone/standalone.go) into one program.

zlib compression is used on the plugin file and the program binary to try and minimise the size of the executable.