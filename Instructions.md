# Instructions <!-- omit in toc -->

This file contains documentation for all the instructions that are handled by goputer.

For compile time specific statements like `intsub` and `def` refer to [Syntax](Syntax).

---

**Contents**
- [Instruction table](#instruction-table)
- [Instruction encoding](#instruction-encoding)
- [Basic instructions](#basic-instructions)
  - [mov (move)](#mov-move)
  - [lda \& sta (load/store address)](#lda--sta-loadstore-address)
  - [push \& pop](#push--pop)
  - [jmp (jump)](#jmp-jump)
  - [call](#call)
- [Arithmetic instructions](#arithmetic-instructions)
  - [add, mul, div, and sub (add, multiply, divide, and subtract)](#add-mul-div-and-sub-add-multiply-divide-and-subtract)
  - [incr \& decr (increment and decrement)](#incr--decr-increment-and-decrement)
  - [sqrt (square root)](#sqrt-square-root)
  - [pow (power)](#pow-power)
  - [mod (modulo)](#mod-modulo)
- [Logical instructions](#logical-instructions)
  - [cndjmp (conditional jump)](#cndjmp-conditional-jump)
  - [cndcall (conditional call)](#cndcall-conditional-call)
  - [or, xor \& and](#or-xor--and)
  - [inv (invert)](#inv-invert)
  - [sl \& sr (shift left and shift right)](#sl--sr-shift-left-and-shift-right)
  - [eq \& neq (equals and not equals)](#eq--neq-equals-and-not-equals)
  - [gt \& lt (greater than and less than)](#gt--lt-greater-than-and-less-than)
  - [gteq \& lteq (greater/less than or equal to)](#gteq--lteq-greaterless-than-or-equal-to)
- [Return instructions](#return-instructions)
- [Miscellaneous instructions](#miscellaneous-instructions)
  - [hlt (halt)](#hlt-halt)
  - [int (call interrupt)](#int-call-interrupt)
  - [clr (clear)](#clr-clear)
  - [emi (expansion module interact)](#emi-expansion-module-interact)
  - [pri \& eni (prevent and enable interrupts)](#pri--eni-prevent-and-enable-interrupts)

---

### Instruction table

| Instruction                                                  | Description                                             | Result?            | Supports immediates? | Arguments |
| ------------------------------------------------------------ | ------------------------------------------------------- | ------------------ | -------------------- | --------- |
| [mov](#mov-move)                                             | Copies value from one register to another               | No                 | Yes, first argument  | 2         |
| [lda](#lda--sta-loadstore-address)                           | Loads a value into d0                                   | `d0`               | Yes, both arguments  | 1-2       |
| [sta](#lda--sta-loadstore-address)                           | Stores a value from d0                                  | `d0`               | Yes both arguments   | 1-2       |
| [push](#push--pop)                                           | Pushes a value onto the stack                           | No                 | Yes                  | 1         |
| [pop](#push--pop)                                            | Pops a value from the stack                             | Register specified | No                   | 1         |
| [jmp](#jmp-jump)                                             | Jumps to the specified address                          | No                 | Yes                  | 1         |
| [call](#call)                                                | Calls the specified address                             | No                 | Yes                  | 1         |
| [add](#add-mul-div-and-sub-add-multiply-divide-and-subtract) | Adds the values in registers                            | `a0`               | Yes, second argument | 1         |
| [mul](#add-mul-div-and-sub-add-multiply-divide-and-subtract) | Multiply values in registers                            | `a0`               | Yes, second argument | 1         |
| [div](#add-mul-div-and-sub-add-multiply-divide-and-subtract) | Divide values in registers                              | `a0`               | Yes, both arguments  | 2         |
| [sub](#add-mul-div-and-sub-add-multiply-divide-and-subtract) | Subtract values in registers                            | `a0`               | Yes, both arguments  | 2         |
| [incr](#incr--decr-increment-and-decrement)                  | Increments a register by one                            | Register specified | No                   | 1         |
| [decr](#incr--decr-increment-and-decrement)                  | Decrements a register by one                            | Register specified | No                   | 1         |
| [sqrt](#sqrt-square-root)                                    | Square root                                             | `a0`               | Yes                  | 1         |
| [pow](#pow-power)                                            | Raises a register to another                            | `a0`               | Yes, both arguments  | 2         |
| [mod](#mod-modulo)                                           | Performs the modulo operation on two registers          | `a0`               | Yes, both arguments  | 2         |
| [cndjmp](#cndjmp-conditional-jump)                           | Conditionally jumps if `a0` is >1                       | No                 | Yes                  | 1         |
| [cndcall](#cndcall-conditional-call)                         | Conditionally calls if `a0` is >1                       | No                 | Yes                  | 1         |
| [or](#or-xor--and)                                           | Bitwise OR                                              | `a0`               | Yes, second argument | 2         |
| [xor](#or-xor--and)                                          | Bitwise XOR                                             | `a0`               | Yes, second argument | 2         |
| [and](#or-xor--and)                                          | Bitwise AND                                             | `a0`               | Yes, second argument | 2         |
| [inv](#inv-invert)                                           | Bitwise NOT                                             | `a0`               | No                   | 1         |
| [sl](#sl--sr-shift-left-and-shift-right)                     | Bit-shift left                                          | `a0`               | Yes, second argument | 2         |
| [sr](#sl--sr-shift-left-and-shift-right)                     | Bit-shift right                                         | `a0`               | Yes, second argument | 2         |
| [eq](#eq--neq-equals-and-not-equals)                         | Equals                                                  | `a0`               | Yes, second argument | 2         |
| [neq](#eq--neq-equals-and-not-equals)                        | Not equals                                              | `a0`               | Yes, second argument | 2         |
| [ret](#return-instructions)                                  | Return from a call                                      | No                 | No                   | 0         |
| [iret](#return-instructions)                                 | Returns from a interrupt call                           | No                 | No                   | 0         |
| [hlt](#hlt-halt)                                             | Halts CPU for specified number of milliseconds          | No                 | Yes                  | 1         |
| [clr](#clr-clear)                                            | Clears a register or buffer, setting it's value to zero | Register specified | No                   | 1         |
| [emi](#emi-expansion-module-interact)                        | Send data to the specified expansion module             | Usually `d0`       | Yes                  | 1         |
| [lt](#gt--lt-greater-than-and-less-than)                     | Less than                                               | `a0`               | Yes, both arguments  | 2         |
| [gt](#gt--lt-greater-than-and-less-than)                     | Greater than                                            | `a0`               | Yes, both arguments  | 2         |
| [lteq](#gteq--lteq-greaterless-than-or-equal-to)             | Less than or equal to                                   | `a0`               | Yes, both arguments  | 2         |
| [gteq](#gteq--lteq-greaterless-than-or-equal-to)             | Greater than or equal to                                | `a0`               | Yes, both arguments  | 2         |
| [pri](#pri--eni-prevent-and-enable-interrupts)               | Prevent interrupts                                      | No                 | No                   | 0         |
| [eni](#pri--eni-prevent-and-enable-interrupts)               | Enable interrupts                                       | No                 | No                   | 0         |

### Instruction encoding

For information on how instructions are encoded see [VM Design](Executable-format#instruction-format).

### Basic instructions


#### mov (move)

Copies the value of one register to another:

```
mov r00 r1
```

When used with a buffer such as `v0` or `d0`, the first 4 bytes of the buffer are copied into the register as a `uint32`. When copying from a register to a buffer the value of `dl` is used to determine how many bytes are copied. In this case `dl` can be 1-4. A value of zero in `dl` will result in 4 bytes being copied, same with a value greater than 4.

#### lda & sta (load/store address)

- `lda` - loads a value of a memory address into `d0`.
- `sta` - copies the value of `d0` into the specified memory address.

If a register is passed as a arg, it will use that register value as the number of bytes to read from the memory address, and the value in `dp` as the number of bytes to read from that memory address.

**Usage:**

```
#def byte_length 32
#def addr 4096

#label start

//Load the value of byte_length into d0
lda @addr
mov d0 r00

lda @byte_length
mov d0 r01

//Load 32 bytes from address 4096 into d0
lda r00 r01

```

#### push & pop

Push and pop values from the stack.

```
//Push r00 to the stack
push r00
//Pop from the stack to r00
pop r00
```

#### jmp (jump)

Jumps to specified instruction block **irreversibly**.

Jumps should be used for situations like loops.

```
#label test
//Do something

jmp @test
```
#### call

Calls specified instruction block **reversibly**.

Calls should be used for situations where you are returning from the code executed, **not** for loops.

```
#label test
//Do something
ret

call @test

// Code executed after call has ended.
```

---

### Arithmetic instructions

Any results from arithmetic operations are sent to the accumulator `a0`

#### add, mul, div, and sub (add, multiply, divide, and subtract)

Perform their respective operation on two registers.

```
//Add r00 and r1
add r00 r1

//Multiply r00 and r1
mul r00 r1

//Divide r00 by r1
div r00 r1

//Subtract r1 from r00
sub r00 r1
```

The divide instruction will floor the decimal instead of rounding it.

#### incr & decr (increment and decrement)

- Increment or decrement value in register by 1.
- The result from this won't be passed to the accumulator, instead being applied directly to register.

```
#def x 100

lda @x
mov d0 r00

//Increments or decrements the value in r00 by 1.

//r00 is now equal to 101
incr r00

//r00 is now equal to 100
decr r00

```

#### sqrt (square root)

Square roots the value in a register.

```
#def x 64

lda @x
mov d0 r00

sqrt r00

//Value of a0 is now 8
```

#### pow (power)

Raises a register to the power of another register.

```
#def base 2
#def power 5

lda @base
mov d0 r00
lda @power
mov d0 r01

pow r00 r01

// a0 = 32
```

#### mod (modulo)

Performs the modulo operation on two registers.

```
#def x 10
#def y 5

lda @x
mov d0 r00

lda @y
mov d0 r01

mod r01 r00
```

The accumulator, `a0`, will now equal 5 as 5/10 = 0.5

---

### Logical instructions

For all logical instructions, their outputs go to `a0`.

#### cndjmp (conditional jump)

Jumps if the value in the accumulator (`a0`) is != to 0.

```
cndjmp test
```

#### cndcall (conditional call)

Calls if the value in the accumulator (`a0`) is != to 0.

```
cndcall test
```

#### or, xor & and

Bitwise logic operators

```
//Perform a non-exclusive or on r00 and r1
or r00 r1

//Perform an exclusive or on r00 and r1
xor r00 r1

//Perform a bitwise and on r00 and r1
and r00 r1
```

#### inv (invert)

Performs a bitwise NOT on the specified register/value.

```
//r00 = 0xFF FF FF FF
inv r00
//r00 = 0x00 00 00 00 
```

#### sl & sr (shift left and shift right)

Shift register x bits left or right, leave result in accumulator.

```
#def x 4
#def y 8
#def z 16

lda @x
mov d0 r14

lda @y
mov d0 r15

lda @z
mov d0 r00

//Shifts the value in r00 left by 4 bits.
sl r00 r14


//Shifts the value in r00 right by 8 bits.
sr r00 r15

```

The values in buffers can also be shifted. Instead of shifting on a bit level, buffers are shifted on a byte level. This can be useful for manipulating text data in the `vt` buffer for example. Notably, you cannot shift a register by a buffer value, only a buffer by a register/immediate value.

```
#def world "World"
#def hello "Hello "

lda @world
mov d0 vt

sr d0 dl
lda @hello
mov d0 vt

```

At the end of the above example, `vt` is equal to `Hello World`. Without shifting "World" would have been overwritten.


#### eq & neq (equals and not equals)

Compare the value of two registers, set `a0` to max `uint32` if condition is met.

```
//Is r00 equal to r01
eq r00 r01
//Is r00 not equal to r01
neq r00 r01
```

#### gt & lt (greater than and less than)

Greater than and less than

```
//Is r00 greater than r01
gt r00 r01
//Is r00 less than r01
lt r00 r01
```

#### gteq & lteq (greater/less than or equal to)

Performs the operation `>=` or `<=`.

```
mov $2 r00
mov $0 r01
// True
gteq r00 r01
```

### Return instructions

There are two instructions for "returning" from a call. These are `ret` (return) and `iret` (interrupt return).

`iret` (interrupt return) is used for returning from an interrupt, doing this allows more interrupts to be handled - an internal in interrupt flag is disabled.

`ret` (standard return) is used for returning from any other instruction section that was entered using [`call`](#call) or [`cndcall`](#cndcall).

These will result in unexpected behaivour if used in not used with a call instruction, for example:

```

// Incorrect usage of ret.

#label do_stuff
ret
end

jmp @do_stuff

```

Because no value is pushed onto the call stack when jump is used, the return will either point to another address or in the case when the call stack is empty, point to a null (or rather zero) address.

It is important to note that the above code will still compile, however it will result in undefined behaivour.

---

### Miscellaneous instructions

Miscellaneous CPU specific instructions

#### hlt (halt)

Halt the CPU for a specified number of milliseconds.

```
def second 1000

lda @second

mov d0 r00

hlt r00
```

#### int (call interrupt)

Call an interrupt from the [supported interrupts](Interrupts).

```
//Flush the IO registers to the IO
int iof
```

#### clr (clear)

Clears a register or buffer to 0. When clearing a buffer all bytes will be set to zero.

```

clr vt

// All of vt is now null chars (0)

clr r00

// r00 = 0
```

#### emi (expansion module interact)

Sends data to the expansion module located at the bus location passed to it. I.e. in this example, it sends the byte `0xFF` to the module located at position 1 on the bus.

e.g.

```
#def command 0xFF

lda @command
mov $1 r00
emi r00
```

Will send all the data in d0 to the expansion module located at r00. The default expansion module located at location `0x00` is the system module. The result will be sent to `d0`, nothing will happen if the length of the return value is zero. More information on expansions can be found [here](Expansions).

#### pri & eni (prevent and enable interrupts)

These instructions are used to set/unset the interrupt disabled bit in the control register. 

If `pri` is called and the bit is already set, then nothing will happen. If `eni` is called and the bit is already unset, then nothing will happen.

They should be used when accessing shared data, that is data shared between main code and interrupt code. This can prevent race conditions from occurring.