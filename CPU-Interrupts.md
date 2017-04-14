# Interrupts

## What is Interrupt Descriptor Table

Interrupt number is an index into IDT.

_Ref: (20.1.4, Intel Software Developer's Manual)_

The entry in the IDT provides a pointer to an
interrupt-or-exception-handler procedure. (The pointer consists of a
segment selector for a code segment and a 16-bit offset into the
segment.) The processor performs the following actions to make an
implicit call to the selected handler:

1. Pushes the current values of the CS and EIP registers onto the
   stack. (Only the 16-least-significant bits of the EIP register are
   pushed.)
2. Pushes the low-order 16 bits of the EFLAGS register onto the stack.
3. Clears the IF flag in the EFLAGS register to disable interrupts.
4. Clears TF, RF, and AC flag, in the EFLAGS register.
5. Transfers program control to the location specified in the IDT.

An IRET instruction at the end of the handler procedure reverses these
steps to return program control to the interrupted program.

Interrupt Descriptor Table is an array of 4-byte entries. Each entry
consists of a far pointer to a handler procedure.

```
                              __________________________
                             |        Entry 255         |
                             |__________________________| 1020
                             |           ...            |
                             |__________________________| ...
                             |         Entry 2          |
                             |__________________________| 8
                             |         Entry 1          |
                          __ |__________________________| 4
 Interrupt Vector 0 ---> |   |____ Segment Selector ____| 2
                         |__ |_________ Offset _________| 0  <--
                             15                         0      |
                                                             IDTR

```
