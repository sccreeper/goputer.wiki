# Expansions <!-- omit in toc -->

API and technical details related to expansions.

- [What is an expansion?](#what-is-an-expansion)
  - [Support for expansions](#support-for-expansions)
- [Using expansions](#using-expansions)
- [Compulsory expansion methods](#compulsory-expansion-methods)
- [Expansion API](#expansion-api)
  - [Hooks](#hooks)
    - [Examples](#examples)
  - [Methods](#methods)
    - [Utils](#utils)
    - [Memory](#memory)
    - [Registers and buffers](#registers-and-buffers)
    - [Misc](#misc)

---

# What is an expansion?

An expansion in goputer is a piece of code that provides additional functionality. Think of it like a plugin or if it were a physical computer a PCIe *expansion* card. Expansions that use the default (recommended) API are written in Lua, others may use their own implementation.

## Support for expansions

All default frontends support expansions, however their implementation methods vary. The web frontend, for instance does not make use of the default Lua scripting implementation but instead provides the functionality of the default system module in pure Go. This is because of the practicalities of including Lua and a Lua runtime (written in Go) in the WASM binary in the web frontend.

# Using expansions 

The primary way to use expansions in code is to use the `emi` (expansion module interact) instruction. It accepts one argument - a register - and sends the data in `d0` to whatever expansion is at the location stored in the specified register. If there is no expansion module at that location, nothing happens, it is a no-op.

To get the location of a particular expansion module on the bus, you can interact with the system module as follows:

```
#def name "goputer.sys"

#label start

lda @name
sr d0 $1

mov $1 dl
mov $1 d0

emi r00

mov d0 r00

```

At the end of this example, r00 is now zero.

# Compulsory expansion methods

An expansion implementation must provide two methods in the form:

```go
1. func ExpansionModuleExists(location uint32) bool
2. func ExpansionInteraction(location uint32, data []byte) []byte 
```

The above two methods are used by the VM runtime when interacting with expansions.

An expansion must also provide three methods in the form:

```go
1. func Handler(data []byte) []byte
2. func SetAttribute(name string, value []byte) 
3. func GetAttribute(name string) []byte
```

These are used by the expansion implementation to interact with expansions. The handler method is called whenever an expansion is interacted with, receiving the `data` parameter that is passed to `ExpansionInteraction`. `GetAttribute` and `SetAttribute` are used to get and set attributes on the expansion. This can be simple things like strings (names) or integers (memory size, display size) or more complicated data such as lists or structs - all these values must still be able to be serialized to bytes. The examples cited in the previous sentence are part of the system module.

# Expansion API

This section covers the default Lua API. It is split into two parts - hooks and methods.

The method stubs are located [here](https://github.com/sccreeper/goputer/blob/main/pkg/expansions/lua/gp.lua).

Under the hood the Lua runtime used is Shopify's [go-lua](https://github.com/Shopify/go-lua). Some features are [missing](https://github.com/Shopify/go-lua/blob/1e37f32ad7d05bbd4bb74254669bfe6f1f916b4c/README.md#status) when compared with the standard C Lua runtime.

Everything is exposed on the global `Gp` table.

Boolean values and nil returns are used to indicate success/failure. Nil values will always be failure, boolean can also indicate success (true vs false).

## Hooks

Hooks are used to *hook* into certain VM behaviors. While they cannot modify these behaviors they can change the environment in which they occur, as they are called before the behavior in question executes.

The possible hooks are as follows:
- Cycle (`cycle`)
- Finish (`finish`)
- Start (`start`)
- Called interrupt (`called_interrupt`)
- Subscribed interrupt (`subbed_interrupt`)
- Init (`init`)

The two methods used for hooks are:

```lua
Gp.hooks.addHook(name: string, event: string, func: function) -> boolean
Gp.hooks.removeHook(name: string, event: string) -> boolean
```

The `name` and `event` parameters in both methods must be strings, the `func` parameter must be a function that accepts no arguments. The return value indicates if the operation was successful.

### Examples

To subscribe to a hook:

```lua
Gp.hooks.addHook("vm_finish", "finish", local function()
    Gp.log("VM finished")
end)
```

To remove a hook:

```lua
Gp.hooks.removeHook("vm_finish", "finish")
```

## Methods

Methods are provided for manipulating and reading VM state.

### Utils

```lua
Gp.toLittleEndian(num: integer) -> table<integer>|nil
Gp.fromLittleEndian(bytes: table<integer>) -> integer|nil
```

The integers converted are `uint32`. Will return `nil` if there is an error.

### Memory

#### Setting and retrieving values <!-- omit in toc -->

```lua
Gp.setMemoryAddress(addr: integer, val: integer) -> boolean
Gp.getMemoryAddress(addr: integer) -> integer|nil
```

#### Setting and retrieving ranges <!-- omit in toc -->

```lua
Gp.setMemoryRange(addr: integer, values: table<integer>) -> boolean
Gp.getMemoryRange(addr: integer, size: integer) -> table<integer>|nil
```

There is also an additional method for setting memory ranges to a single value:

```lua
Gp.clearMemoryRange(addr: integer, size: integer, value: integer) -> boolean
```

### Registers and buffers

#### Registers <!-- omit in toc -->

```lua
Gp.getRegister(reg: string) -> integer|nil
Gp.setRegister(reg: string, val: integer) -> boolean
```

The value of `reg` must match the string name of a register. A list of all corresponding register values can be found [here](VM-Design#complete-register-list).

#### Buffers <!-- omit in toc -->

```lua
Gp.setBuffer(buf: string, val: table<integer>, offset: integer) -> boolean
Gp.getBuffer(buf: string, offset: integer, length: integer) -> table<integer>|nil
```

- `buf` must be either `d0` or `vt`. 
- `offset` is the **zero-indexed** offset to retrieve data from.
- `buffer[offset:offset+length]`

### Misc

```lua
Gp.stop()
```

Stops the VM. Internally sets `vm.Finished` to true, any future cycles will not happen unless this property is set to false again.

---

```lua
Gp.decodeInstructionToString(addr: integer) -> string|nil
```

Retrieves 5 bytes at `addr` and decodes it as an instruction.

---

```lua
Gp.log(val: string|number)
```

Uses Go's `log.Println` function to print the string representation of `val` to the console.