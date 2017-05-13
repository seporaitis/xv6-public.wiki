# Descriptor Tables

## What is a descriptor table?

_Ref (Chapter 5.1, Intel 80386 Programmer's Reference Manual)_

A descriptor table is a memory array of 8-byte entries that contain
descriptors. A descriptor table is variable in length and may contain
up to 8192 (`2^13`) descriptors. The first entry of the GDT (INDEX=0)
is not used by the processor.


## Where segment descriptors are stored?

__Ref (Chapter 5.1, Intel 80386 Programmer's Reference Manual)_

Segment descriptors are stored in either of two kinds of descriptor
table:

* The Global Descriptor Table (GDT)
* A Local Descriptor Table (LDT).


## How does processor locate GDT and LDT?

__Ref (Chapter 5.1, Intel 80386 Programmer's Reference Manual)_

The processor locates the GDT and the current LDT in memory by means
of GDTR and LDTR registers. These registers store the base addresses
of the tables in the linear address space and store the segment limits.

# Selectors

## What does selector do?

__Ref (Chapter 5.1, Intel 80386 Programmer's Reference Manual)_

The selector portion of _logical address_ by specifying a descriptor
table and indexing a descriptor within that table.

## What is the structure of selector?

```
             15                        4  3 2   0
             +----------------------------------+
             |                          |  |    |
             |            Index         |TI| RPL|
             |                          |  |    |
             ------------------------------------
                                         ^     ^
 Table Indicator ________________________|     |
 Requestor's Privilege Level ____________ _____|
```

- **Index** - selects one of 8192 descriptors in a descriptor
  table. The processor simply multiplies this index value by 8 (the
  length of the descriptor), and adds the result to the base address
  of the descriptor table in order to access the appropriate segment
  descriptor in the table.
- **TI - Table Indicator** - specifies to which descriptor table the
  selector refers. A zero indicates the GDT; a one indicates the
  current LDT.
- **RPL - Requestor's Privilege Level** - Used by the protection
  mechanism.
