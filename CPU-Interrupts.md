# Interrupts and Exceptions

## What is an interrupt and exception?

_Ref: (5.1, Intel 64 and IA-32 Architectures Software Developer's Manual)_

Interrupts and exceptions are events that indicate that a condition
exists somewhere in the system, the processor, or within the currently
executing program or task that requires the attention of a processor.

## When is interrupt handler invoked?

_Ref: (5.1, Intel 64 and IA-32 Architectures Software Developer's Manual)_

Interrupts and exceptions typically result in a forced transfer of
execution from the currently running program or task to a special
software routine or task called an interrupt handler.

## What does 'handling the interrupt or exception' mean?

_Ref: (5.1, Intel 64 and IA-32 Architectures Software Developer's Manual)_

The action taken by a processor in response to an interrupt or
exception is referred to as servicing or handling the interrupt or
exception.

## What can generate interrupts?

_Ref: (5.1, Intel 64 and IA-32 Architectures Software Developer's Manual)_

System hardware uses interrupts to handle events external to the
processor, such as requests to service peripheral devices.

Software can also generate interrupts by executing `INT n`
instruction.

## When do exceptions occur?

_Ref: (5.1, Intel 64 and IA-32 Architectures Software Developer's Manual)_

Exceptions occur when the processor detects an error condition while
executing an instruction, such as division by zero. The processor
detects a variety of error conditions including protection violations,
page faults, and internal machine faults.

## What are exception and interrupt vectors?

_Ref: (5.2, Intel 64 and IA-32 Architectures Software Developer's Manual)_

A unique identification number assigned to each interrupt and
exception condition to aid in handling them.

## What is the allowable range of vector numbers?

_Ref: (5.2, Intel 64 and IA-32 Architectures Software Developer's Manual)_

The allowable range for vector numbers is `0-255`.

Vectors in the range `0-31` are reserved by the Intel 64 and IA-32
architectures for architecture-defined exceptions and interrupts.

Vectors in the range `32-255` are designated as user-defined
interrupts and are not reserved by the Intel 64 and IA-32
architecture. These interrupts are generally assigned to external I/O
devices to enable those devices to send interrupts to the processor
through one of the external hardware interrupt mechanisms.

## What are the sources of interrupts?

1. External (hardware generated) interrupts
2. Software-generated interrupts.

# Interrupt Descriptor Table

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
