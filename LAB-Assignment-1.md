# Lab Assignment #1

First two exercises are to get acquainted with assembler and what BIOS
is doing at boot time.

## Exercise #3

> *At what point does the processor start executing 32-bit code?*
> *What exactly causes the switch from 16- to 32-bit mode?*

After enabling the protected mode in CR0 (line 49):

``` assembly
  movl %cr0, %eax
  orl $CR0_PE_ON, %eax  # CR0_PE_ON = 0x1
  movl %eax, %cr0
```


a long jump is executed to identity CS address, that serializes CPU
for 32-bit mode (line 55)

``` assembly
  ljmp  $PROT_MODE_CSEG, $protcseg  # PROT_MODE_CSEG = 0x8
```

First argument of LJMP instruction is set to CS register and second -
EIP register, therefore CS is `0x00000008` and EIP points to
`0x00007c32`.


> *What is the _last_ instruction of the bootloader executed?*

(line 69)
``` assembly
  call bootmain
```


> *What is the _first_ instruction of the kernel it just loaded?*

The C function preamble (line 69):

``` assembly
  push %ebp
  mov %esp, %ebp
  push %esi
  push %ebx
```


> *Where is the first instruction of the kernel?*

CS: `0x00000008`
EIP: `0x00007d15`


> *How does the boot loader decide how many sectors it must read in*
> *order to fetch the entire kernel from disk? Where does it find this*
> *information?*

Boot loader first reads a single page (512 * 8 = 4096 = 4K Bytes) off
of disk and interprets it as `Elf` structure, tries to verify the ELF
header, and, if valid - reads full kernel process image:

``` c
#define ELFHDR    ((struct Elf *) 0x10000)

/* ... */

    struct Proghdr *ph, *eph;

    // read 1st page off disk
    readseg((uint32_t)ELFHDR, 512 * 8, 0);

    // validate ELF hader
    if (ELFHDR->e_magic != ELF_MAGIC)
        goto bad

    // point 'ph' to the first program header address.
    ph = (struct Proghdr *) ((uint8_t *) ELFHDR + ELFHDR->e_phoff);
    // point  'eph' to the address of the last program header address.
    eph = ph + ELFHDR->e_phnum;
    // increment 'ph' until last program header address is found.
    for (; ph < eph; ph++)
        // 'p_pa' is the physical load address of this segment.
        readseg(ph->p_pa, ph->p_memsz, ph->p_offset);

/* ... */
```

In terms of sectors, the boot loader rounds the number of bytes to
sector boundaries and loads them.


## Exercise #4

Read "The C Programming Language" to familiarize with pointers and
addresses. Summary can be found [here](C-Pointers).


## Exercise #5

> Trace through the first few instructions of the boot loader again
> and identify the first instruction that would "break" or otherwise
> do the wrong thing if you were to get the boot loader's link address
> wrong. Then change the link address in `boot/Makefrag` to something
> wrong, run `make clean`, recompile the lab with `make`, and trace into
> the boot loader again to see what happens. Don't forget to change
> the link address back and `make clean` again afterward!

Changed the start of `.text` segment from:

``` makefile
    $(V)$(LD) $(LDFLAGS) -N -e start -Ttext 0x7C00 -o $@.out $^
```

to `0x7c01`

``` makefile
    $(V)$(LD) $(LDFLAGS) -N -e start -Ttext 0x7C01 -o $@.out $^
```

And observed that BIOS could not start boot loader.


## Exercise #6

> Examine the 8 words of memory at 0x00100000 at the point the BIOS enters
> the boot loader, and then again at the point the boot loader enters the
> kernel. Why are they different? What is there at the second breakpoint?
> (You do not really need to use QEMU to answer this question - just think)

`0x00100000` is the extended memory, found after `0x000fffff`. At the
beginning it is all zeroes, because boot-loader operates in 16-bit
real-mode, which does not have access to memory beyond 1MBytes.

After switching to 32-bit protected-mode boot loader loads the kernel
into this extended memory:

```
0x000000:    0x1badb002    0x00000000    0xe4524ffe    0x7205c766
0x100010:    0x34000004    0x0000b812    0x220f0011    0xc0200fd8
```


This can be verified by cross-referencing with `obj/kern/kernel.asm`:

``` assembly
entry:
        movw    $0x1234,0x472        # warm boot
f0100000:    02 b0 ad 1b 00 00        add    0x1bad(%eax),%dh
f0100006:    00 00                    add    %al,(%eax)
f0100008:    fe 4f 52                 decb   0x52(%edi)
f010000b:    e4                       .byte 0xe4

f010000c <entry>:
f010000c:    66 c7 05 72 04 00 00     movw   $0x1234,0x472
f0100013:    34 12
        # sufficient until we set up our real page table in mem_init
        # in lab 2.

        # Load the physical address of entry_pgdir into cr3.  entry_pgdir
        # is defined in entrypgdir.c.
        movl    $(RELOC(entry_pgdir)), %eax
f0100015:    b8 00 00 11 00           mov    $0x110000,%eax
        movl    %eax, %cr3
f010001a:    0f 22 d8                 mov    %eax,%cr3
```

As visible the `0x1badb002` from debugger output matches the first
instructions of the kernel disassembly `02 b0 ad 1b`.


## Exercise #7

> Use QEMU and GDB to trace into the JOS kernel and stop at the `movl
> %eax, %cr0`. Examine memory at `0x00100000` and at
> `0xf0100000`. Now, single step over that instruction using the
> `stepi` GDB command. Again, examine memory at `0x00100000` and at
> `0xf0100000`. Make sure you understand what just happened.

Before `movl %eax, %cr0`:

```
(gdb) x/4x 0x00100000
0x100000:    0x1badb002    0x00000000    0xe4524ffe    0x7205c766

(gdb) x/4x 0xf0100000
0xf0100000 <_start+4026531828>: 0x00000000    0x00000000    0x00000000    0x00000000
```

Before the instruction `0x00100000` and `0xf0100000` both are physical
addresses and the kernel is loaded at `0x00100000`, whereas there's
nothing at `0xf0100000`.

After `movl %eax, %cr0`:

```
(gdb) x/4x 0x00100000
0x100000:    0x1badb002    0x00000000    0xe4524ffe    0x7205c766

(gdb) x/4x 0xf0100000
0xf0100000 <_start+4026531828>:	0x1badb002    0x00000000    0xe4524ffe    0x7205c766
```

Paging table is set up to map virtual addresses `[KERNBASE; KERNBASE +
4MB)` to physical address `[0; 4MB)`. That results in `0xf0100000`
being mapped to `0x00100000`.


> What is the first instruction after the new mapping is established
> that would fail to work properly if the mapping weren't in place?
> Comment out the `movl %eax, %cr0` in `kern/entry.S`, trace into it,
> and see if you were right.

The first instruction that would not work after new mapping is the
`mov $relocated, %eax`, because `$relocated` points to address that
has 0's in it - no kernel mapped there.

``` assembly
        mov        $relocated, %eax
f0100028:    b8 2f 00 10 f0            mov    $0xf010002f,%eax
        jmp        *%eax
f010002d:    ff e0                     jmp    *%eax

f010002f <relocated>:
relocated:
```

Commented the `movl %eax, %cr0` instruction and QEMU failed:

> qemu: fatal: Trying to execute code outside RAM or ROM at 0xf010002c

`0xf010002c` is the address of `relocated` in updated code:

``` assembly
        mov         $relocated, %eax
f0100025:    b8 2c 00 10 f0            mov    $0xf010002c,%eax
        jmp    *%eax
f010002a:    ff e0                     jmp    *%eax

f010002c <relocated>:
relocated:
```
