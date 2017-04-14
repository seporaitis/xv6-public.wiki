# EFLAGS Register

## What is EFLAGS register?

_Ref (3.4, Intel Software Developer's Manual)_

EFLAGS (program status and control) register. The 32-bit EFLAGS
register contains a group of status flags, a control flag, and a group
of system flags. Following the initialization of the processor (either
by asserting the RESET pin or the INIT pin), the state of the EFLAGS
register is 00000002h. Bits 1, 3, 5, 15, and 22 through 31 of this
register are reserved. Software should not use or depend on the stats
of any of these bits.

Some of the flags in the EFLAGS register can be modified directly,
using special-purpose instructions. There are no instructions that
allow the whole register to be examined or modified directly.

The following instructions can be used to move groups of flags to and
from the procedure stack or the EAX register: LAHF, SAHF, PUSHF,
PUSHFD, POPF, and POPFD. After the contents of the EFLAGS register
have been transfered to the procedure stack or EAX register, the flags
can be examined and modified using the processor's bit manipulation
instructions (BT, BTS, BTR, and BTC).

When suspending a task (using the processor's multitasking
facilities), the processor automatically saves the state of the EFLAGS
register in the Task State Segment (TSS) for the task being
suspended. When binding itself to a new task, the processor loads the
EFLAGS register with data from the new task's TSS.

```
  31 30 29 28 27 26 25 24 23 22 21 20 19 18 17 16 15 14 13 12 11 10  9  8  7  6  5  4  3  2  1  0
 -------------------------------------------------------------------------------------------------
 |  |  |  |  |  |  |  |  |  |  |  |V |V |  |  |  |  |  |  I  |  |  |  |  |  |  |  |  |  |  |  |  |
 |0 |0 |0 |0 |0 |0 |0 |0 |0 |0 |I |I |I |A |V |R |0 |N |  O  |O |D |I |T |S |Z |0 |A |0 |P |1 |C |
 |  |  |  |  |  |  |  |  |  |  |D |P |F |C |M |F |  |T |  P  |F |F |F |F |F |F |  |F |  |F |  |F |
 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  L  |  |  |  |  |  |  |  |  |  |  |  |  |
 -------------------------------------------------------------------------------------------------
                                ^  ^  ^  ^  ^  ^     ^    ^   ^  ^  ^  ^  ^  ^     ^     ^     ^
 X ID Flag _____________________|  |  |  |  |  |     |    |   |  |  |  |  |  |     |     |     |
 X Virtual Interrupt Pending ______|  |  |  |  |     |    |   |  |  |  |  |  |     |     |     |
 X Virtual Interrupt Flag ____________|  |  |  |     |    |   |  |  |  |  |  |     |     |     |
 X Alignment Check / Access Control _____|  |  |     |    |   |  |  |  |  |  |     |     |     |
 X Virtual-8086 Mode _______________________|  |     |    |   |  |  |  |  |  |     |     |     |
 X Resume Flag ________________________________|     |    |   |  |  |  |  |  |     |     |     |
 X Nested Task ______________________________________|    |   |  |  |  |  |  |     |     |     |
 X I/O Privilege Level ___________________________________|   |  |  |  |  |  |     |     |     |
 S Overflow Flag _____________________________________________|  |  |  |  |  |     |     |     |
 C Direction Flag _______________________________________________|  |  |  |  |     |     |     |
 X Interrupt Enable Flag ___________________________________________|  |  |  |     |     |     |
 X Trap Flag __________________________________________________________|  |  |     |     |     |
 S Sign Flag _____________________________________________________________|  |     |     |     |
 S Zero Flag ________________________________________________________________|     |     |     |
 S Auxiliary Carry Flag (AF) ______________________________________________________|     |     |
 S Parity Flag __________________________________________________________________________|     |
 S Carry Flag _________________________________________________________________________________|

 - S: Status Flag
 - C: Control Flag
 - X: System Flag

```

- **DF Flag** - controls string instructions MOVS,CMPS, SCAS, LODS, and
  STOS. Setting the DF flag causes the string instructions to
  auto-decrement (to process strings from high-addresses to
  low-addresses). Clearing the DF flag causes the string instructions
  to auto-increment (process strings from low addresses to high
  addresses).

**System Flags and IOPL Field**

- **TF (bit 8) - Trap Flag** - set to enable single-step mode for
  debugging; clear to disable single-step mode.
- **IF (bit 9) - Interrupt enable Flag** - controls the response of the
  processor to maskable interrupt requests. Set to respond to maskable
  interrupts; cleared to inhibit maskable interrupts.
- **IOPL (bits 12 and 13) - I/O privilege level field** - indicates the
  I/O privilege level of the currently running program or task. The
  current privilege level (CPL) of the currently running program or
  task must be less than or equal to the I/O privilege level to access
  the I/O address space. The POPF and IRET instructions can modify
  this field only when operating at CPL of 0.
- **NT (bit 14) - Nested task Flag** - controls the chaining of
  interrupted and called tasks. Set when the current task is linked to
  the previously executed task; cleared when the current task is not
  linked to another task.
- **RF (bit 16) - Resume flag** - controls the processor's response to
  debug exceptions.
- **VM (bit 17) - Virtual-8086 mode flag** - set to enable virtual-8086
  mode; clear to return to protected mode without virtual-8086
  semantics.
- **AC (bit 18) - Alignment check (or access control) flag** - if the AM
  bit is set in CR0 register, alignment checking of user-mode data
  accesses is enabled if and only if this flag is set to 1.
- **VIF (bit 19) - Virtual Interrupt Flag** - virtual image of IF
