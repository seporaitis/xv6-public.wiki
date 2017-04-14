# Registers

## What are Control Registers (CRx)?

_Ref: (Vol. 3A - 2.5, Intel Software Developer's Manual)_

Control registers (CR0, CR1, CR2, CR3, and CR4) determine operating
mode of the processor and the characteristics of the currently
executing task. The MOV CRn instructions are used to manipulate the
register bits. Operand-size prefixes for these instructions are
ignored. The following is also true:

- The control registers can be read and loaded (or modified) using the
  move-to-or-from-control-registers forms of the MOV instruction. In
  protected mode, the MOV instructions allow the control registers to
  be read or loaded (at privilege level 0 only). This means that
  application programs or operating-system procedures (running at
  privilege levels 1, 2, or 3) are prevented from reading or loading
  the control registers.
- Bits 63:32 of CR0 and CR4 are reserved and must be written with
  zeros. Writing a nonzero value to any of the upper 32 bits results
  in a general-protection exception, #GP(0).
- All 64 bits of CR2 are writable by software.
- Bits 51:40 of CR3 are reserved and must be 0.
- The MOV CRn instructions do not check that addresses written to CR2
  and CR3 are within the linear-address or physical-address
  limitations of the implementation.

Control register summaries:

- **[CR0](CPU-Registers-CR0)** - contains system control flags that control operating mode
  and states of the processor.
- **CR1** - reserved.
- **[CR2](CPU-Registers-CR2)** - contains the page-fault linear-address (the linear address
  that caused a page fault).
- **[CR3](CPU-Registers-CR3)** - contains the physical address of the paging-structure
  hierarchy and two flags (PCD and PWT). Only the most-significant
  bits (less the lower 12 bits) of the base address are specified; the
  lower 12 bits of the address are assumed to be 0. The first paging
  structure must thus be aligned to a page (4-KByte) boundary.
- **[CR4](CPU-Registers-CR4)** - contains a group of flags that enable several architectural
  extensions, and indicate operating system or executive support for
  specific processor capabilities.
