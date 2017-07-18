> *In this lab you will implement preemptive multitasking among*
> *multiple simultaneously active user-mode environments.*

## Exercise #1

> *Implement `mmio_map_region` in `kern/pmap.c`. To see how this is*
> *used, look at the beginning of `lapic_init` in*
> *`kern/lapic.c`. You'll have to do the next exercise, too, before*
> *the tests for `mmio_map_region` will run.*

``` c
void *
mmio_map_region(physaddr_t pa, size_t size)
{
	static uintptr_t base = MMIOBASE;

	uintptr_t rsize = ROUNDUP(size, PGSIZE);
	void *result = base;

	if ((result + rsize) > MMIOLIM)
		panic("mmio_map_region tried to map region beyond limit.");

	boot_map_region(kern_pgdir, base, rsize, pa, PTE_PCD | PTE_PWT | PTE_W);

	base = result + rsize;

	return result;
}
```


## Exercise #2

> *Read `boot_aps()` and `mp_main()` in `kern/init.c`, and the*
> *assembly code in `kern/mpentry.S`. Make sure you understand the*
> *control flow transfer during the bootstrap of APs. Then modify*
> *your implementation of `page_init()` in `kern/pmap.c` to avoid*
> *adding the page at `MPENTRY_PADDR` to the free list, so that we*
> *can safely copy and run AP bootstrap code at that physical*
> *address. Your code should pass the updated*
> *`check_page_free_list()` test (but might fail the updated*
> *`check_kern_pgdir()` test, which we will fix soon).*

First, `boot_aps()` copies data between `mpentry_start` and
`mpentry_end` (marking start of code and end of code in
`kern/mpentry.S`) to `MPENTRY_PADDR` (`0x7000`).

``` c
	code = KADDR(MPENTRY_PADDR);
	memmove(code, mpentry_start, mpentry_end - mpentry_start);
```

Then each cpu is bootstrapped inside a loop, except for BSP, Boot
strap processor, which is skipped:

``` c
		if (c == cpus + cpunum())  // We've started already.
			continue;
```

First, kernel stack pointer `mpentry_kstack` is set, so that
`kern/mpentry.S` code knows what stack to use. Then `lapic_startap` is
invoked pointing to the physical address where `kern/mpentry.S` code
is copied.

`lapic_startap` executes "universal startup algorithm" (**NOTE:**
couldn't find any reference in Intel manual) by invoking INIT SIPI
SIPI Inter-processor Interrupt sequence, which triggers APs to start
executing `kern/mpentry.S` code.

`kern/mpentry.S` code does pretty much the same thing as normal
bootstrap code: puts the AP into protected mode, sets up initial page
table, sets up percpu stack (`mpentry_kstack`), and invokes `mp_main`
function.

`mp_main` now runs per-AP and sets kernel page table, initializes
Local APIC, environment, traps and sets cpu status to `CPU_STARTED`:

``` c
	xchg(&thiscpu->cpu_status, CPU_STARTED); // tell boot_aps() we're up
```

`boot_aps` meanwhile is waiting on BPS processor for this signal to
continue with the initialization of other AP CPUs:

``` c
		while(c->cpu_status != CPU_STARTED)
			;
```

`page_init()` updated to exclude `MPENTRY_PADDR`:


``` c
void
page_init(void)
{
	uint32_t kernend = (((uint32_t) boot_alloc(0)) - KERNBASE) >> PGSHIFT;
	size_t i;
	for (i = 0; i < npages; i++) {
		// include [1; mpentry_paddr)
		// include [mpentry_paddr + 1; npages_basemem)
		// include [kernend; ...)
		if ((i > 0 && i < npages_basemem && i != (MPENTRY_PADDR >> PGSHIFT)) || i > kernend) {
			pages[i].pp_ref = 0;
			pages[i].pp_link = page_free_list;
			page_free_list = &pages[i];
		}
	}
}
```

`check_page()` now succeeds.

> *1. Compare `kern/mpentry.S` side by side with*
> *`boot/boot.S`. Bearing in mind that `kern/mpentry.S` is compiled*
> *and linked to run above `KERNBASE` just like everything else in*
> *the kernel, what is the purpose of macro `MPBOOTPHYS`? Why is it*
> *necessary in `kern/mpentry.S` but not in `boot/boot.S`? In other*
> *words, what could go wrong if it were omitted in `kern/mpentry.S`?*
> *Hint: recall the differences between the link address and the*
> *load address that we have discussed in Lab 1.*

`kern/mpentry.S` does not need to enable A20 (**NOTE:** don't know
why, but guess is that once enabled it's enabled for all CPUs).

It also uses `MPBOOTPHYS` to calculate absolute addresses of its
symbols, rather than relying on the linker to fill them. The reason
for this is that link and load addresses are virtual addresses,
whereas the code in `boot_aps` copies the `kern/mpentry.S` code
directly to physical address `MPENTRY_PADDR`. The AP CPUs are still in
real mode and do not use page tables to address the memory, therefore
they would not be able to find and execute the code as it could end up
anywhere in physical memory, if it weren't for `boot_aps`.


## Exercise #3

> *Modify `mem_init_mp()` (in `kern/pmap.c`) to map per-CPU stacks*
> *starting at `KSTACKTOP`, as shown in `inc/memlayout.h`. The size*
> *of each stack is `KSTKSIZE` bytes plus `KSTKGAP` bytes of unmapped*
> *guard pages. Your code should pass the new check in*
> *`check_kern_pgdir()`.*

### `mem_init_mp`

``` c
static void
mem_init_mp(void)
{
	size_t i;
	uint32_t top;

	for (i = 0; i < NCPU; i++) {
		top = KSTACKTOP - i * (KSTKSIZE + KSTKGAP);
		boot_map_region(kern_pgdir,
				top - KSTKSIZE,
				ROUNDUP(KSTKSIZE, PGSIZE),
				PADDR(percpu_kstacks[i]),
				PTE_W | PTE_P);
	}

}
```

`check_kern_pgdir()` now succeeds.


## Exercise #4

> *The code in `trap_init_percpu()` (`kern/trap.c`) initializes the*
> *TSS and TSS descriptor for the BSP. It worked in Lab 3, but is*
> *incorrect when running on other CPUs. Change the code so that it*
> *can work on all CPUs. (Note: your new code should not use the*
> *global ts variable any more.)*
