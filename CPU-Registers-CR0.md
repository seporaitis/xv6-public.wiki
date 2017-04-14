# CR0 Register

## What is the structure of CR0 register?

```

              31 30 29 28                         19 18 17 16 15 14 13 12 11 10  9  8  7  6  5  4  3  2  1  0
             -------------------------------------------------------------------------------------------------
             |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
             |P |C |N |0 |0 |0 |0 |0 |0 |0 |0 |0 |0 |A |0 |W |0 |0 |0 |0 |0 |0 |0 |0 |0 |0 |N |E |T |E |M |P |
             |G |D |W |  |  |  |  |  |  |  |  |  |  |M |  |P |  |  |  |  |  |  |  |  |  |  |E |T |S |M |P |E |
             |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
             -------------------------------------------------------------------------------------------------
              ^  ^  ^                                ^     ^                                ^  ^  ^  ^  ^  ^
  Paging______|  |  |                                |     |                                |  |  |  |  |  |
  Cache Disable__|  |                                |     |                                |  |  |  |  |  |
  Not Write-through_|                                |     |                                |  |  |  |  |  |
                                                     |     |                                |  |  |  |  |  |
  Alignment Mask_____________________________________|     |                                |  |  |  |  |  |
                                                           |                                |  |  |  |  |  |
  Write Protect____________________________________________|                                |  |  |  |  |  |
                                                                                            |  |  |  |  |  |
  Numeric Error_____________________________________________________________________________|  |  |  |  |  |
  Extension Type_______________________________________________________________________________|  |  |  |  |
  Task Switched___________________________________________________________________________________|  |  |  |
  Emulation__________________________________________________________________________________________|  |  |
  Monitor Coprocessor___________________________________________________________________________________|  |
  Protection Enable________________________________________________________________________________________|

```


- **PG (bit 31) - Paging Flag** - enables paging when set; disables
  paging when clear. When paging is disabled, all linear addresses are
  treated as physical addresses. The PG flag has no effect if the PE
  flag (bit 0) is not also set; setting the PG flag when PE flag is
  clear causes a general-protection exception (#GP).
- **CD (bit 30) - Cache Disable** - when the CD and NW flags are clear,
  caching of memory locations for the whole of physical memory in the
  processor's internal (and external) caches is enabled.
- **NW (bit 29) - Not Write-through** - when the NW and CD flags are
  clear, write-back or write-through is enabled for writes that hit
  the cache and invalidation cycles are enabled.
- **AM (bit 18) - Alignment Mask** - enables automatic alignment
  checking when set; disables alignment checking when clear. Alignment
  checking is performed only when the AM flag is set, the AC flag in
  the EFLAGS register is set, CPL is 3, and the processor is operating
  in either protected or virtual-8086 mode.
- **WP (bit 16) - Write Protect** - when set, inhibits supervisor-level
  procedures from writing into read-only pages; when clear, allows
  supervisor-level procedures to write into read-only pages
  (regardless of the U/S bit setting). This flag facilitates
  implementation of copy-on-write method of creating a new process
  (forking) used by operating systems such as UNIX.
- **NE (bit 5) - Numeric Error** - enables the native (internal)
  mechanism for reporting x87 FPU errors when set; enables PC-style
  x87 FPU error reporting mechanism when clear.
- **ET (bit 4) - Extension Type** - reserved in the Pentium 4, Intel
  Xeon, P6 family, and Pentium processors. In the Pentium 4, Intel
  Xeon, and P6 family processors, this flag is hardcoded to 1. In the
  Intel386 and Intel486 processors, this flag indicates support of
  Intel 387 DX math coprocessor instructions when set.
- **TS (bit 3) - Task Switched** - allows the saving of the x87
  FPU/MMX/SSE/SSE2/SSE3/SSSE3/SSE4 context on a task switch to be
  delayed until an x87 FPU/MMX/SSE/SSE2/SSE3/SSSE3/SSE4 instruction is
  actually executed by the new task.
- **EM (bit 2) - Emulation** - indicates that the processor does not
  have an internal or external x87 FPU when set; indicates an x87 FPU
  is present when clear. This flag also affects the execution of
  FPU/MMX/SSE/SSE2/SSE3/SSSE3/SSE4 instructions.
- **MP (bit 1) - Monitor Coprocessor** - controls the interaction of
  WAIT (or FWAIT) instruction with the TS flag (bit 3).
- **PE (bit 0) - Protection Enable** - enables protected mode when set;
  enables real-address mode when clear. This flag does not enable
  paging directly. It only enables segment-level protection. To enable
  paging, both PE and PG flags must be set.
