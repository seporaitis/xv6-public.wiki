# Memory Protection

## What is the purpose of memory protection?

_Ref (Chapter 6.1, Intel 80386 Programmer's Reference Manual)_

The purpose of memory protection features of the 80386 is to help
detect and identify bugs.

## What protection mechanisms does 80386 have?

_Ref (Chapter 6.2, Intel 80386 Programmer's Reference Manual)_

1. Type checking
2. Limit checking
3. Restriction of addressable domain
4. Restriction of procedure entry points
5. Restriction of instruction set


## What is the concept of "privilege"?

_Ref (Chapter 6.2, Intel 80386 Programmer's Reference Manual)_

Applied to procedures, privilege is the degree to which the procedure
can be trusted not to make a mistake that might affect other
procedures or data. Applied to data, privilege is the degree of
protection that a data structure should have from less trusted
procedures.

## What kind of protection are related to pages?

_Ref (Chapter 6.4, Intel 80386 Programmer's Reference Manual)_

1. Restriction of addressable domain
2. Type checking


## How restriction of addressable domain is set?

_Ref (Chapter 6.4.1.1, Intel 80386 Programmer's Reference Manual)_

The concept of privilege for pages is implemented by assigning each
page to one of two levels:

1. Supervisor level (`U/S=0`) - for the operating system and other
   systems software and related data.
2. User level (`U/S=1`) - for applications procedures and data.


## How privilege level is determined?

_Ref (Chapter 6.4.1.1, Intel 80386 Programmer's Reference Manual)_

The current level (U or S) is related to Current Privilege Level
(CPL). If CPL is 0, 1, or 2, the processor is executing at Supervisor
level. If CPL is 3, the processor is executing at User level.

When the processor is executing at Supervisor level, all pages are
addressable, but, when the processor is executing at User level, only
pages that belong to the User level are addressable.


# How type checking is set?

_Ref (Chapter 6.4.1.2, Intel 80386 Programmer's Reference Manual)_

At the level of page addressing, two types are defined:

1. Read-only access (`R/W=0`)
2. Read-write access (`R/W=1`)

When the processor is executing at supervisor level, all pages are
both readable and writable. When the processor is executing at user
level, only pages that belong to user level and are marked for
read/write access are writable; pages that belong to supervisor level
are neither readable nor writable from user level.
