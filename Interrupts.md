# System interrupts <!-- omit in toc -->

**Contents:**
- [Basic explanation](#basic-explanation)
- [List of interrupts](#list-of-interrupts)
- [Fatal error](#fatal-error)
  - [Differences to standard subscribable interrupts](#differences-to-standard-subscribable-interrupts)

### Basic explanation

Interrupts are events that can be called or subscribed to.

Interrupts are called using the `int` instruction and subscribed to using the `intsub` statement.

**Example**

```
#label mouse_move
// Render a square on the screen at the mouse coordinates

add vx0 $10
mov a0 vx1

add vy0 $10
mov a0 vy1

int va

iret

//Subscribe to the mouse move interrupt and call mouse_move when the mouse is moved.

#intsub mm mouse_move
```

When code is stopped for an interrupt, the disable interrupt flag on the control register is enabled which blocks the handling of further interrupts until the `iret` instruction is used. If any other interrupts are registered during this period they are placed on a first-in-first-out queue.

### List of interrupts

| Name          | Symbol      | Subscribable | Description                                                                |
| ------------- | ----------- | ------------ | -------------------------------------------------------------------------- |
| Stop sound    | `ss`        | ❌            | Stops any sound                                                            |
| Sound flush   | `sf`        | ❌            | Makes changes in sound registers take effect                               |
| Video area    | `va`        | ❌            | Draw a rectangle from `vx0,vy0 ➡️ vx1,vy1`                                  |
| Video polygon | `vp`        | ❌            | Renders a polygon with the vertex information stored in `d0`.              |
| Video text    | `vt`        | ❌            | Makes changes to the text register take effect. Draws text at `vx0`,`vy0`. |
| Video clear   | `vc`        | ❌            | Clears the video with the colour in the video colour (`vc`) register.      |
| Video line    | `vl`        | ❌            | Draw a line from `vx0,vy0` ➡️ `vx1,vy1`                                     |
| Video image   | `vi`        | ❌            | Draw an image at the address stored in the data buffer `d0`.               |
| IO Flush      | `iof`       | ❌            | Flush the IO registers to the IO.                                          |
| IO clear      | `ioc`       | ❌            | Sets all the IO to off (`0x00`), no calls to `vf` required.                |
| Mouse move    | `mm`        | ✔️            | Fires whenever the mouse is moved on the screen                            |
| Mouse down    | `md`        | ✔️            | Fires whenever a mouse button is pressed down.                             |
| Mouse up      | `mu`        | ✔️            | Fires whenever a mouse button is pressed down.                             |
| IO inputs     | `io08-io15` | ✔️            | Fires whenever the state (on/off, 0x01/0x00) of IO 08-15 changes.          |
| Keyboard up   | `ku`        | ✔️            | Fires whenever a key goes up                                               |
| Keyboard down | `kd`        | ✔️            | Fires whenever a key goes down                                             |
| Fatal error   | `err`       | ✔️            | Fires when a fatal error occurs                                            |

### Fatal error

The fatal error interrupt (`err`) fires whenever a fatal error occurs. This is an error which should not occur in ordinary execution and will cause unexpected behavior. The list of distinct fatal errors is as follows:

- Divide by zero
- Data stack overflow
- Call stack overflow

When an error occurs the fatal error bit is set, as well as the bit for the respective fatal error. This can be used for recovery from certain situations.

#### Differences to standard subscribable interrupts

Crucially, unlike other subscribable interrupts which are added to the tail of the interrupt queue, a fatal error interrupt is added to the head of the queue.

However, the interrupt will not be called if the prevent interrupt bit is set. This prevents a continuous stream of recoveries being called if the interrupt does not recover properly.
 