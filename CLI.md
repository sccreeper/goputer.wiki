# Using the CLI <!-- omit in toc -->

### Assembling code

Assembling code can be done by running `goputer assemble <asm file>`

**e.g.**

Running `goputer assemble test.gpasm`

### Disassembling code

Disassembling a compiled executable can be done by running `goputer disassemble <binary file>`.

**e.g.**

Running `goputer disassemble ./test`, would disassemble the executable with the path `./test` and output something similar to this:

![console output for running disassemble command](assets/build_output.png "Console output")