# General syntax <!-- omit in toc -->

This page documents the basic syntax for assembly language & statements that are evaluated at compile time.

**Contents**

- [Compile time statements](#compile-time-statements)
  - [def](#def)
  - [intsub](#intsub)
  - [import](#import)
- [General syntax](#general-syntax)
  - [Comments](#comments)
  - [General instruction format](#general-instruction-format)
  - [Labels](#labels)

----

### Compile time statements

Compile time statements like `def` and `intsub`

#### def

- Define statement, used for defining constants/variables<sup>1</sup> at the beginnnig of the assembly file.
- It can also be used for embedding binary files.
- These will be loaded into the data block at compile time.
- Definitions can't share names with:
  - Registers
  - Interrupts
  - Jump blocks
  - Instructions
  - Existing definitions
- Only chars that can be used in names are: a-z, A-Z, 0-9
- Supported data types are:
  - Integers (`uint32` or `int32`)
  - Floats (`float32`)
  - Strings
  - Bytes (it is recommended you use this for [defining colours](VM%20Design#Video)).
- Definitions can be referenced in instructions with the `@definition_name` syntax.
- You can also embed files using `file:"file_path"`.
- Regions in memory can be defined using `region:<region_size>`. This will increase the file size.


```
#def integer32 -100
#def unsigned_integer_32 100
#def float 0.5
#def string "Hello World"
#def byte 0xFF
#def bytes 0xFF00FFAA
#def file file:"data.bin"
#def region region:1024
```

<sup>1</sup>The memory allocated by the compiler for each instruction is fixed, e.g. you can't move a string with length 8 bytes to a location previously occupied by a uint32, 4 bytes. 

---

#### intsub

- Used for subscribing to interrupts.
- Will be added to the jump table at compile time.
- Must be after the jump block has been defined.

```

#label keyboard_down
// Handle keyboard down
iret

#intsub kd keyboard_down

```

#### import

- Used for importing symbols from other files.
- It can't be used to import:
  - Interrupt subscriptions
  - Instructions that aren't in instruction blocks.

**Example:**

##### colours.gpasm <!-- omit in toc -->
```
#def white 0xFFFFFFFF
#def black 0x00000000
```
##### main.gpasm <!-- omit in toc -->

```
#import "colours.gpasm"

#label start

lda @white
mov d0 vc

int vc
```

---

### General syntax

The general syntax for the assembly language.

#### Comments

Comments can't share a line with an instruction and start with `//`

```
// This is a comment

mov r00 r01 //This comment will cause an error because it shares a line with an instruction.
```

#### General instruction format

Instructions will begin with the instruction itself, being followed by 0 - 2 arguments depending on the instruction. 

Most instructions require two arguements.

```
<instruction> <arg 0> <arg 1>
```
or
```
<instruction> <arg0>
```

**Example:**

```
// Typical two argument instruction
mov r00 r01

// Typical one argument instruction
lda @definition

// Typical zero argument instruction

iret
```

#### Labels

Labels are used to denote places in code where you can jump/call to. You can jump/call anywhere in memory, to do this pass a register in as the arguement instead of a label. When you are expecting a label to be called by an interrupt it is good to put a `iret` instruction at the end of the block of instructions. Without this the runtime will keep marching on into memory.

```
#label write_text
mov r00 vt
int vt
iret

#intsub mm write_text
```