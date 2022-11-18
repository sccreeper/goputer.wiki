# Using the CLI <!-- omit in toc -->

**Contents:**
- [Assembling code](#assembling-code)
  - [Switches](#switches)
  - [Examples](#examples)
- [Disassembling code](#disassembling-code)
- [Running programs](#running-programs)
  - [Switches](#switches-1)
  - [Example](#example)

### Assembling code

Assembling code can be done by running `goputer build <asm file>`

#### Switches

| Switch | Required | Usage                | Explanation                                                                     |
| ------ | -------- | -------------------- | ------------------------------------------------------------------------------- |
| o      | ❌        | -o \<exec name\>     | Output path of the binary, by default the same name as the file being compiled. |
| s      | ❌        | -s                   | Toggle for compiling a standalone executable, used in conjuction with `-f`      |
| f      | ❌        | -f \<frontend name\> | Frontend to use with standalone, used in conjuction with `-s`                   |

#### Examples

**Normal usage**

Running
```
goputer build -o testbin test.gpasm
```
would result in a binary called `testbin` in the current working directory.

**Standalone usage**
For an explanation of standalone executables see [here](Executable%20format#Standalone%20executables)

Running 

```
goputer build b -s -f gp32 test.gpasm
```

would result in standalone executable in the current directory.

### Disassembling code

Disassembling a compiled executable can be done by running `goputer disassemble <binary file>`.

**e.g.**

Running `goputer disassemble ./test`, would disassemble the executable with the path `./test` and output something similar to this:

![console output for running disassemble command](assets/build_output.png "Console output")

### Running programs

Assembled code can be run with the `run` subcommand.

#### Switches

| Switch | Required | Usage             | Explanation                          |
| ------ | -------- | ----------------- | ------------------------------------ |
| e      | ✔️        | -e \<executable\> | The executable file you want to run. |
| f      | ✔️        | -f \<frontend\>   | The frontend you want to use.        |

#### Example

`goputer run -e ./examples/hello_world -f gp32`

Source code: [hello_world.gpasm](https://github.com/sccreeper/goputer/blob/7a98db745066c5543e2a85dffdd575df45674b10/examples/hello_world.gpasm)

Would result in:

![hello world example](assets/hello_world_example.png "Hello World output")