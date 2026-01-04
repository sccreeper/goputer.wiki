# goputer Design <!-- omit in toc -->

The design of some of the hardware and software elements of goputer.

**Contents:**
- [Hardware \& Architecture](#hardware--architecture)
- [Software design](#software-design)
- [Jumping \& Calling](#jumping--calling)
- [Memory](#memory)
- [Stack](#stack)
- [Registers](#registers)
- [Important registers](#important-registers)
  - [Control register](#control-register)
- [I/O](#io)
- [Video](#video)
  - [Polygon format](#polygon-format)
- [Sound](#sound)
- [Interrupts](#interrupts)
- [Expansion modules](#expansion-modules)
- [Complete register list](#complete-register-list)
  - [General purpose registers](#general-purpose-registers)
  - [Video \& Sound registers](#video--sound-registers)
  - [Keyboard \& mouse registers](#keyboard--mouse-registers)
  - [IO registers](#io-registers)
- [Buffers](#buffers)
- [Keyboard mappings](#keyboard-mappings)

### Hardware & Architecture

The architecture of goputer (registers, interrupts etc.) should be unchanged from this documentation.

However the specifications of things like video, sound & memory can be changed to arbitrary values, although it is recommended you stick with values **above** those in the documentation or have it so to running programs everything appears unchanged.

### Software design

Executables are compiled from a custom assembly language and are then executed in the virtual machine.

More information on the executable format and the assembly language can be found [here](Syntax) and [here](Executable-format) respectively.

### Jumping & Calling

- In goputer there are two ways of changing the program flow, jump and call.
- A jump is a **irreversible** change in program flow.
- A call however is a **reversible** change in program flow.
- I.E. you are expected to return from a call but not from a jump, if a jump ends without calling or jumping somewhere else, the VM will continue executing the following memory as if it were instruction data. This behaivour is useful when writing branches but not for anything else.

Both have similar instructions:
- Normal
  - `jmp <addr>` & `call <addr>`
- Conditonal
  - `cndjmp <addr>` & `cndcall <addr>`

### Memory

The memory layout is as follows:

| Video buffer                  | Data stack        | Call stack       | Executable      |
| ----------------------------- | ----------------- | ---------------- | --------------- |
| $320\times240\times3=230,400$ | $4\times256=1024$ | $4\times128=512$ | Variable length |


- goputer has 65536 (2<sup>16</sup>, 65.5kb) bytes of memory, with the first 1536 bytes reserved (default stack size). 
- This leaves the program with 64512bytes of usable memory. The video buffer can also be addressed but it is recommended to only use this for drawing, and not for storing data.

### Stack

By default the stack is 1536 bytes.
This consists of 1024 bytes for the data stack (256 uint32) and 512 bytes for the return address/call stack (128 uint32).

### Registers

- All registers are 32 bits wide, except where specified otherwise.
- There are 15 general purpose registers, labelled `r00` - `r15`
- There are 15 [IO registers](#io), labelled `io00` - `io15`
- There is an accumulator, labelled `a0`
- `lda` and `sta` instructions store and load into the `d0` register.
- There are also registers used for input from the keyboard, mouse movement, sound & video. These are documented in the [complete register table](#complete-register-list).

### Important registers

| Register                | Symbol | Description                                                                                                                                                                                        |
| ----------------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Program counter         | `prc`  | The program counter register. Keeps track of current instruction address.                                                                                                                          |
| Accumulator             | `a0`   | Stores results of all arithmetic operations.                                                                                                                                                       |
| Data[^1]                | `d0`   | `lda` and `sta` instructions store and read from here. 1024 (128 bytes) wide also.                                                                                                                 |
| Stack pointer           | `stk`  | Pointer to last item in stack.                                                                                                                                                                     |
| Stack zero pointer      | `stz`  | The 'zero' position of the stack.                                                                                                                                                                  |
| Call stack pointer      | `cstk` | Pointer to last item in call stack.                                                                                                                                                                |
| Call stack zero pointer | `cstz` | Pointer to the 'zero' position of the call stack in memory.                                                                                                                                        |
| Data length             | `dl`   | Size of the data that was last loaded by `lda`. Set to the length of the program on init.                                                                                                          |
| Data pointer            | `dp`   | The the address of the last item loaded by lda or sta, or can be used by lda and sta to load x bytes from memory. Set to the offset of the start of the program binary on init.                    |
| Control                 | `ctrl` | Control register, stores information about current execution state as flags.                                                                                                                       |
| Time stamp counter      | `tsc`  | Measures time in $ms$ since program start. Can be read or written to like any other register, but value is modified at most every cycle, as single cycles may take less than 1 ms, thus no change. |

[^1]: See [Buffers](#buffers).

#### Control register

The control register is used for information about current VM state. You should not manipulate the control register directly, especially the prevent interrupt bit. The control bit-flags are as follows:

| Bit | Meaning if set                       |
| --- | ------------------------------------ |
| 31  | Subscribable interrupts are disabled |
| 30  | Divide by zero error                 |
| 29  | Data stack overflow error            |
| 28  | Call stack overflow error            |
| 27  | Any fatal error                      |

The error bits cannot be manipulated atomically, however if you want to set the interrupt bit, then use the `pri` and `eni` [instructions](Instructions#pri--eni-prevent-and-enable-interrupts).

### I/O
IO is only simple on/off. A value >0 would be on, 0 would be off.

IO registers `i00` - `io07` are output only.
IO registers `i08` - `io15` are input & read only.

The output registers are flushed with the `iof` callable interrupt.
They can be cleared with the `ioc` interrupt.

The input registers can be subscribed to using:
```
sub io08 jmp_here
```

### Video

The display resolution by default is 320 x 240. The frame buffer size is $320\times240\times3=230,400$ bytes.

Colours are stored as RGBA uint32.

**e.g.**
```
0xRRGGBBAA
0xFF00FF01
```

When you call the `vt` (video text interrupt), the values in `vx0` and `vy0` are used as coordinates for drawing the text.

All rendering takes place in software, the framebuffer output is then shown by the frontend.

#### Polygon format

When using the `vp` (video polygon) interrupt, polygon data can be specified as follows:

| Size | Vertex 1 | Vertex 2 | Vertex 3 | ... |
| ---- | -------- | -------- | -------- | --- |
| 3    | 0,0      | 64,0     | 32,32    | ... |

In practice this would be encoded as:

```
#def poly 0x03_0000_4000_2020
```

Polygons are limited to 63 vertices as all data must be stored in the data buffer at the time of rendering.

### Sound

The sound can be controlled by three values.

- The sound frequency (`st`, sound tone)
- The sound volume (`sv`, sound volume), 0-255
- Sound wave type (`sw`, 0 square wave, 1 sine wave)

The frequency of the sound is produced as a sine/square wave at the specified volume.

### Interrupts

There are two types of interrupts in goputer.

- Callable interrupts: Used for triggering certain functionality in goputer.
- Subscribable interrupts: Used for subscribing to certain events.

More information on interrupts can be found [here](Interrupts).

### Expansion modules

Goputer supports expansion modules which can provide extensibility to the VM. Frontends can utilise the default expansion module implementation (recommended) or use their own - for more information see the expansion section in [Frontends](Frontends#frontends-and-expansion-modules).

For more information on expansion modules see [expansions](Expansions).

**Table of support for expansion modules**
| Frontend        | Native support | Non-native support |
| --------------- | -------------- | ------------------ |
| gp32            | ✔️              | 🚧                  |
| goputerpy       | ❌              | 🚧                  |
| web<sup>1</sup> | ❌              | ❌                  |

##### <sup>1</sup>The web frontend has it's own implementation of the system module. See [expansions_wasm.go](https://github.com/sccreeper/goputer/blob/main/pkg/expansions/expansions_wasm.go). <!-- omit in toc -->

Basic expansion module interaction can be done with the following code.

```
#def expansion_data <some bytes here>

lda @expansion_data

clr r00
emi r00


```

This code will:

1. Load the expansion arguemnents. (`lda`)
2. Clear `r00` make sure the register is set to the location of the system module. (`clr`)
3. Send the data to the module at location `r00`. (`emi`)
4. Once the expansion module has processed that information, it will return the result of the instruction to `d0`.

### Complete register list

**Note:** This table doesn't contain registers already listed in [important registers](#important-registers).

#### General purpose registers
| Register    | Symbol | Description               |
| ----------- | ------ | ------------------------- |
| Register 0  | `r00`  | General purpose register. |
| Register 1  | `r01`  | General purpose register. |
| Register 2  | `r02`  | General purpose register. |
| Register 3  | `r03`  | General purpose register. |
| Register 4  | `r04`  | General purpose register. |
| Register 5  | `r05`  | General purpose register. |
| Register 6  | `r06`  | General purpose register. |
| Register 7  | `r07`  | General purpose register. |
| Register 8  | `r08`  | General purpose register. |
| Register 9  | `r09`  | General purpose register. |
| Register 10 | `r10`  | General purpose register. |
| Register 11 | `r11`  | General purpose register. |
| Register 12 | `r12`  | General purpose register. |
| Register 13 | `r13`  | General purpose register. |
| Register 14 | `r14`  | General purpose register. |
| Register 15 | `r15`  | General purpose register. |

#### Video & Sound registers
| Register         | Symbol | Description                           |
| ---------------- | ------ | ------------------------------------- |
| Video X 0        | `vx0`  | First video X position                |
| Video Y 0        | `vy0`  | First video Y position                |
| Video X 1        | `vx1`  | Second video X position               |
| Video Y 1        | `vy1`  | Second video Y position               |
| Video colour     | `vc`   | EGA colour palette                    |
| Video brightness | `vb`   | Video brightness, 0-255               |
| Video text[^2]   | `vt`   | Video text 1024 bits (128 bytes wide) |
| Sound tone       | `st`   | Tone in hertz of the sound            |
| Sound volume     | `sv`   | 0-255 volume                          |
| Sound wave       | `sw`   | `0` Square wave `1` Sine wave         |

[^2]: See [Buffers](#buffers).


#### Keyboard & mouse registers
| Register         | Symbol | Description                        |
| ---------------- | ------ | ---------------------------------- |
| Keyboard current | `kc`   | Last key down                      |
| Keyboard pressed | `kp`   | Last key up                        |
| Mouse X          | `mx`   | Mouse X position                   |
| Mouse Y          | `my`   | Mouse Y position                   |
| Mouse button     | `mb`   | Current mouse button being pressed |

Another helpful section is [keyboard mappings](#keyboard-mappings)

#### IO registers

The output registers are read & write.
The input registers are read-only.

| IO    | Symbol | Description |
| ----- | ------ | ----------- |
| IO 0  | `io00` | Output      |
| IO 1  | `io01` | Output      |
| IO 2  | `io02` | Output      |
| IO 3  | `io03` | Output      |
| IO 4  | `io04` | Output      |
| IO 5  | `io05` | Output      |
| IO 6  | `io06` | Output      |
| IO 7  | `io07` | Output      |
| IO 8  | `io08` | Input       |
| IO 9  | `io09` | Input       |
| IO 10 | `io10` | Input       |
| IO 11 | `io11` | Input       |
| IO 12 | `io12` | Input       |
| IO 13 | `io13` | Input       |
| IO 14 | `io14` | Input       |
| IO 15 | `io15` | Input       |

### Buffers

Buffers are slightly different to regular registers, with respect that instead of being 4 bytes wide, they are instead 128 bytes wide. This is because they are intended for storing large amounts of data and have special purposes. All regular operations should be completed using regular registers. The circumstances in which you should use a buffer instead of a register are as follows:

- Loading data from memory (`d0` only).
- Storing data to memory (`d0` only).
- Rendering text.

The values in buffers can be manipulated using the [shifting](Instructions#sl--sr-shift-left-and-shift-right) instructions as well as the [move](Instructions#mov-move) instruction. 

### Keyboard mappings

goputer has it's own keyboard mappings, modelled after the keys on a standard 104 key ANSI keyboard. This is to ensure compatibility between multiple frontends/platforms. Zero is reserved for an unknown key, i.e. it doesn't exist in the standard keycode mappings. Frontends are expected to map their platform specific keycodes to this table.

The keys and their respective mappings are listed below (taken from [goputer/pkg/constants/keycodes.go](https://github.com/sccreeper/goputer/blob/main/pkg/constants/keycodes.go)):

| Key Name        | Key Code | Character |
| --------------- | -------- | --------- |
| KeyA            | 1        | A         |
| KeyB            | 2        | B         |
| KeyC            | 3        | C         |
| KeyD            | 4        | D         |
| KeyE            | 5        | E         |
| KeyF            | 6        | F         |
| KeyG            | 7        | G         |
| KeyH            | 8        | H         |
| KeyI            | 9        | I         |
| KeyJ            | 10       | J         |
| KeyK            | 11       | K         |
| KeyL            | 12       | L         |
| KeyM            | 13       | M         |
| KeyN            | 14       | N         |
| KeyO            | 15       | O         |
| KeyP            | 16       | P         |
| KeyQ            | 17       | Q         |
| KeyR            | 18       | R         |
| KeyS            | 19       | S         |
| KeyT            | 20       | T         |
| KeyU            | 21       | U         |
| KeyV            | 22       | V         |
| KeyW            | 23       | W         |
| KeyX            | 24       | X         |
| KeyY            | 25       | Y         |
| KeyZ            | 26       | Z         |
| KeySpace        | 27       | (space)   |
| KeyDigit1       | 28       | 1         |
| KeyDigit2       | 29       | 2         |
| KeyDigit3       | 30       | 3         |
| KeyDigit4       | 31       | 4         |
| KeyDigit5       | 32       | 5         |
| KeyDigit6       | 33       | 6         |
| KeyDigit7       | 34       | 7         |
| KeyDigit8       | 35       | 8         |
| KeyDigit9       | 36       | 9         |
| KeyDigit0       | 37       | 0         |
| KeyMinus        | 38       | -         |
| KeyEquals       | 39       | =         |
| KeyBracketLeft  | 40       | [         |
| KeyBracketRight | 41       | ]         |
| KeySemicolon    | 42       | ;         |
| KeyQuote        | 43       | '         |
| KeyComma        | 44       | ,         |
| KeyPeriod       | 45       | .         |
| KeySlash        | 46       | /         |
| KeyBackslash    | 47       | \         |
| KeyLeftCtrl     | 48       |           |
| KeyRightCtrl    | 49       |           |
| KeyLeftAlt      | 50       |           |
| KeyRightAlt     | 51       |           |
| KeyLeftShift    | 52       |           |
| KeyRightShift   | 53       |           |
| KeyCapsLock     | 54       |           |
| KeyTab          | 55       | ⇥         |
| KeyEscape       | 56       | Esc       |
| KeyBackquote    | 57       | `         |
| KeyBackspace    | 58       | ⌫         |
| KeyReturn       | 59       | ↵         |
| KeySuperLeft    | 60       |           |
| KeySuperRight   | 61       |           |
| KeyMenu         | 62       |           |
| KeyPrintScreen  | 63       |           |
| KeyScrollLock   | 64       |           |
| KeyPauseBreak   | 65       |           |
| KeyInsert       | 66       |           |
| KeyHome         | 67       |           |
| KeyDelete       | 68       | ⌦         |
| KeyEnd          | 69       |           |
| KeyPageUp       | 70       |           |
| KeyPageDown     | 71       |           |
| KeyArrowUp      | 72       | ↑         |
| KeyArrowRight   | 73       | →         |
| KeyArrowDown    | 74       | ↓         |
| KeyArrowLeft    | 75       | ←         |
| KeyNumLock      | 76       |           |
| KeyNPDivide     | 77       | /         |
| KeyNPMultiply   | 78       | *         |
| KeyNPMinus      | 79       | -         |
| KeyNPPlus       | 80       | +         |
| KeyNPReturn     | 81       | ↵         |
| KeyNP1          | 82       | 1         |
| KeyNP2          | 83       | 2         |
| KeyNP3          | 84       | 3         |
| KeyNP4          | 85       | 4         |
| KeyNP5          | 86       | 5         |
| KeyNP6          | 87       | 6         |
| KeyNP7          | 88       | 7         |
| KeyNP8          | 89       | 8         |
| KeyNP9          | 90       | 9         |
| KeyNP0          | 91       | 0         |
| KeyNPDecimal    | 92       | .         |
| KeyF1           | 93       |           |
| KeyF2           | 94       |           |
| KeyF3           | 95       |           |
| KeyF4           | 96       |           |
| KeyF5           | 97       |           |
| KeyF6           | 98       |           |
| KeyF7           | 99       |           |
| KeyF8           | 100      |           |
| KeyF9           | 101      |           |
| KeyF10          | 102      |           |
| KeyF11          | 103      |           |
| KeyF12          | 104      |           |
