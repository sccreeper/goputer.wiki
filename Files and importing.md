# Files and importing <!-- omit in toc -->

- [File naming](#file-naming)
- [File sizes](#file-sizes)
- [Importing](#importing)

## File naming

It is recommended that files are named using the `snake_case` naming convention and end in the extension `.gpasm`. Executables have the extension `.gp`, and images should have the extension `.gpimg` for clarity, however they are flat binary formats with little semantic information.

## File sizes

When including a binary file, such as with a statement like `#def my_file file:"file.bin"`, remember that the maximum size is limited to goputer's usable memory size (65kb). Ideally it should be less than that to account for program code. 

## Importing

Some of this is as detailed in [Syntax](/Syntax.md#import). This section details the technical information of importing.

As a reminder other source files can be imported using the following syntax:

```
#import "other_file.gpasm"
```

This will import any definitions, labels, and instructions from the other file. Imports are not namespaced so names must be unique across all imported files.

Any instructions are imported "in-place", which is to say they are placed wherever the import statement is. For example:

**draw_square.gpasm**

```
#def red 0xFF0000FF

#label draw_square

pop vx0
pop vy0

pop r00

add r00 vx0
mov a0 vx1
add r00 vy0
mov a0 vy1

lda @red
mov d0 vc

int va

ret
```

**main.gpasm**

```
#import "draw_square.gpasm"

#def size 40

#label start

lda @size
mov d0 r01

push r01
push r01
push r01

call @draw_square
```

At the parsing stage of compilation this would effectively become:

```diff
+ #def red 0xFF0000FF
+ 
+ #label draw_square
+ 
+ pop vx0
+ pop vy0
+ 
+ pop r00
+ 
+ add r00 vx0
+ mov a0 vx1
+ add r00 vy0
+ mov a0 vy1
+ 
+ lda @red
+ mov d0 vc
+ 
+ int va
+ 
+ ret

#def size 40

#label start

lda @size
mov d0 r01

push r01
push r01
push r01

call @draw_square
```
