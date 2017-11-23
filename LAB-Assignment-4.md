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

### `trap_init_percpu`

``` c
void
trap_init_percpu(void)
{
	size_t i = cpunum();
	// Setup a TSS so that we get the right stack
	// when we trap to the kernel.
	thiscpu->cpu_ts.ts_esp0 = KSTACKTOP - i * (KSTKSIZE + KSTKGAP);
	thiscpu->cpu_ts.ts_ss0 = GD_KD;
        thiscpu->cpu_ts.ts_iomb = sizeof(struct Taskstate);

	// Initialize the TSS slot of the GDT.
	gdt[(GD_TSS0 >> 3) + i] = SEG16(STS_T32A, (uint32_t) (&thiscpu->cpu_ts),
					sizeof(struct Taskstate) - 1, 0);
	gdt[(GD_TSS0 >> 3) + i].sd_s = 0;

	// Load the TSS selector (like other segment selectors, the
	// bottom three bits are special; we leave them 0)
	ltr(GD_TSS0 + i * sizeof(struct Segdesc));


	lidt(&idt_pd);
}
```


## Exercise #5

> *`kern/spinlock.h` declares the big kernel lock, namely*
> *`kernel_lock`. It also provides `lock_kernel()` and*
> *`unlock_kernel()`, shortcuts to acquire and release the lock. You*
> *should apply the big kernel lock at four locations:*

> - *In `i386_init()`, acquire the lock before the BSP wakes up the*
>   *other CPUs.*
> - *In `mp_main()`, acquire the lock after initializing the AP,*
>   *and then call `sched_yield()` to start running environments on*
>   *this AP.*
> - *In `trap()`, acquire the lock when trapped from user mode. To*
>   *determine whether a trap happened in user mode or in kernel*
>   *mode, check the low bits of the `tf_cs`.*
> - *In `env_run()`, release the lock right before switching to*
>   *user mode. Do not do that too early or too late, otherwise*
>   *you will experience races or deadlocks.*

> *Apply the big kernel lock as described above, by calling*
> *`lock_kernel()` and `unlock_kernel()` at the proper locations.*


### `i386_init()`

``` c
// ...
	// Lab 4 multitasking initialization functions
	pic_init();

	// Acquire the big kernel lock before waking up APs
	lock_kernel();

	// Starting non-boot CPUs
	boot_aps();
// ...
```

### `mp_main()`

``` c
// ...
    // Now that we have finished some basic setup, call sched_yield()
	// to start running processes on this CPU.  But make sure that
	// only one CPU can enter the scheduler at a time!
	//
	lock_kernel();
	sched_yield();
// ...
```


### `trap()`

``` c
// ...
	if ((tf->tf_cs & 3) == 3) {
		// Trapped from user mode.
		// Acquire the big kernel lock before doing any
		// serious kernel work.
		lock_kernel();
		assert(curenv);
// ...
```


### `env_run()`

``` c
// ...
	unlock_kernel();
	env_pop_tf(&curenv->env_tf);
// ...
```


> *It seems that using the big kernel lock guarantees that only one*
> *CPU can run the kernel code at a time. Why do we still need*
> *separate kernel stacks for each CPU? Describe a scenario in which*
> *using a shared kernel stack will go wrong, even with the*
> *protection of the big kernel lock.*

The big kernel lock is used for locking shared resources. If the
processors share the same stack and two processors happen to execute a
syscall at the same time - the kernel stack would get intermixed
pushes from the two processors, causing chaos.


## Exercise #6

> *Implement round-robin scheduling in `sched_yield()` as described*
> *above. Don't forget to modify `syscall()` to dispatch*
> *`sys_yield()`.*
>
> *Make sure to invoke `sched_yield()` in `mp_main`.*
>
> *Modify `kern/init.c` to create three (or more!) environments that*
> *all run the program `user/yield.c`.*


### `sched_yield()`

``` c
void
sched_yield(void)
{
	int i, envidx;
	int curidx = curenv ? ENVX(curenv->env_id) : 0;
	for (i = 0; i < NENV; i++) {
		envidx = ENVX(curidx + i);
		if (envs[envidx].env_status == ENV_RUNNABLE) {
			env_run(&envs[envidx]);
		}
	}
	if (curenv && curenv->env_status == ENV_RUNNING) {
		env_run(curenv);
	}

	// sched_halt never returns
	sched_halt();
}
```

### `syscall()`

``` c
// ...
  	case SYS_yield:
	sys_yield();
	return 0;
// ...
```

### `i386_init()`

``` c
// ...
#if defined(TEST)
	// Don't touch -- used by grading script!
	ENV_CREATE(TEST, ENV_TYPE_USER);
#else
	// Touch all you want.
	ENV_CREATE(user_yield, ENV_TYPE_USER);
	ENV_CREATE(user_yield, ENV_TYPE_USER);
	ENV_CREATE(user_yield, ENV_TYPE_USER);
#endif // TEST*
// ...
```


> *In your implementation of `env_run()` you should have called*
> *`lcr3()`. Before and after the call to `lcr3()`, your code makes*
> *references (at least it should) to the variable `e`, the argument*
> *to `env_run`. Upon loading the `%cr3` register, the addressing*
> *context used by the MMU is instantly changed. But a virtual*
> *address (namely `e`) has meaning relative to a given address*
> *context--the address context specifies the physical address to*
> *which the virtual address maps. Why can the pointer `e` be*
> *dereferenced both before and after the addressing switch?*

Because `e` points to an element in `envs`, which was allocated using
`boot_alloc` and later mapped in `mem_init` to be part of
`kern_pgdir`. `kern_pgdir` is copied over to each environment
`env_pgdir` by `env_setup_vm()` call, thus making sure that virtual
address `e` points to the same place inside an environment and inside
the kernel.

> *Whenever the kernel switches from one environment to another, it*
> *must ensure the old environment's registers are saved so they can*
> *be restored properly later. Why? Where does this happen?*

The environments should not be aware of the context switch. CPU saves
`%eip`, kernel saves the state of the rest of the registers in
`trapentry.S` with `pushal` instruction in `_alltraps`. `env_pop_tf`
uses `popal` to restore them to previous state.


## Exercise #7

> *Implement the system calls described above in*
> *`kern/syscall.c`. You will need to use various functions in*
> *`kern/pmap.c` and `kern/env.c`, particularly `envid2env()`. For*
> *now, whenever you call `envid2env()`, pass `1` in the `checkperm`*
> *parameter. Be sure you check for any invalid system call*
> *arguments, returning `-E_INVAL` in that case. Test your JOS kernel*
> *with `user/dumbfork` and make sure it works before proceeding.*


### `sys_exofork()`

``` c
static envid_t
sys_exofork(void)
{
    struct Env *env;
    int result = env_alloc(&env, curenv ? curenv->env_id : 0);
    if (result < 0) {
        return result;
    }

    env->env_status = ENV_NOT_RUNNABLE;
    env->env_tf = curenv->env_tf;
    env->env_tf.tf_regs.reg_eax = 0;

    return env->env_id;
}
```

### `sys_env_set_status()`

``` c
static int
sys_env_set_status(envid_t envid, int status)
{
    if (status != ENV_RUNNABLE && status != ENV_NOT_RUNNABLE) {
        return -E_INVAL;
    }

    struct Env *env;
    if (envid2env(envid, &env, 1) != 0) {
        return -E_BAD_ENV;
    }
    env->env_status = status;

    return 0;
}
```

### `sys_page_alloc()`

``` c
static int
sys_page_alloc(envid_t envid, void *va, int perm)
{
    struct Env *env;
    if (envid2env(envid, &env, 1) != 0) {
        return -E_BAD_ENV;
    }

    if ((uint32_t)va >= UTOP) {
        return -E_INVAL;
    }

    if (ROUNDUP(va, PGSIZE) != va) {
        return -E_INVAL;
    }

    if ((perm & (PTE_U | PTE_P)) != (PTE_U | PTE_P) || (perm & (~PTE_SYSCALL))) {
        return -E_INVAL;
    }

    struct PageInfo *pi = page_alloc(ALLOC_ZERO);
    if (pi == NULL) {
        return -E_NO_MEM;
    }
    pi->pp_ref++;

    if (page_insert(env->env_pgdir, pi, va, perm) != 0) {
        page_free(pi);
        return -E_NO_MEM;
    }

    return 0;
}
```

### `sys_page_map()`

``` c
static int
sys_page_map(envid_t srcenvid, void *srcva,
    envid_t dstenvid, void *dstva, int perm)
{

    struct Env *srcenv;
    if (envid2env(srcenvid, &srcenv, 1) != 0) {
        return -E_BAD_ENV;
    }

    struct Env *dstenv;
    if (envid2env(dstenvid, &dstenv, 1) != 0) {
        return -E_BAD_ENV;
    }

    if ((uint32_t)srcva >= UTOP) {
        return -E_INVAL;
    }

    if (ROUNDUP(srcva, PGSIZE) != srcva) {
        return -E_INVAL;
    }

    if ((uint32_t)dstva >= UTOP) {
        return -E_INVAL;
    }

    if (ROUNDUP(dstva, PGSIZE) != dstva) {
        return -E_INVAL;
    }

    if ((perm & (PTE_U | PTE_P)) != (PTE_U | PTE_P) || (perm & (~PTE_SYSCALL))) {
        return -E_INVAL;
    }

    pte_t *srcpte;
    struct PageInfo *srcpi = page_lookup(srcenv->env_pgdir, srcva, &srcpte);
    if (srcpi == NULL) {
        return -E_INVAL;
    }

    if (((*srcpte) & PTE_W) == 0 && ((perm & PTE_W) == PTE_W)) {
        return -E_INVAL;
    }

    int result = page_insert(dstenv->env_pgdir, srcpi, dstva, perm);
    if (result != 0) {
        return result;
    }

    return 0;
}
```

### `sys_page_unmap()`

``` c
static int
sys_page_unmap(envid_t envid, void *va)
{
    struct Env *env;
    if (envid2env(envid, &env, 1) != 0) {
        return -E_BAD_ENV;
    }

    if ((uint32_t)va >= UTOP) {
        return -E_INVAL;
    }

    if (ROUNDUP(va, PGSIZE) != va) {
        return -E_INVAL;
    }

    page_remove(env->env_pgdir, va);

    return 0;
}
```


## Exercise #8

> *Implement the `sys_env_set_pgfault_upcall` system call. Be sure to*
> *enable permission checking when looking up the environment ID of*
> *the target environment, since this is a "dangerous" system call.*


### `sys_env_set_pgfault_upcall()`

``` c
static int
sys_env_set_pgfault_upcall(envid_t envid, void *func)
{
	struct Env *env;
	if (envid2env(envid, &env, 1) != 0) {
		return -E_BAD_ENV;
	}

	env->env_pgfault_upcall = func;

	return 0;
}
```


## Exercise #9

> *Implement the code in `page_fault_handler` in `kern/trap.c`*
> *required to dispatch page faults to the user-mode handler. Be sure*
> *to take appropriate precautions when writing into the exception*
> *stack. (What happens if the user environment runs out of space on*
> *the exception stack?)*

``` c
void
page_fault_handler(struct Trapframe *tf)
{
	uint32_t fault_va;

	// Read processor's CR2 register to find the faulting address
	fault_va = rcr2();

	// Handle kernel-mode page faults.

	if (tf->tf_cs == GD_KT) {
		print_trapframe(tf);
		panic("kernel fault va %08x\n", fault_va);
	}

	if (curenv->env_pgfault_upcall) {
		uintptr_t stacktop;
		if (tf->tf_esp >= UXSTACKTOP - PGSIZE && tf->tf_esp < UXSTACKTOP)
			stacktop = tf->tf_esp - 4;
		else
			stacktop = UXSTACKTOP;

		struct UTrapframe *utf = (struct UTrapframe *)stacktop - sizeof(struct UTrapframe);

		user_mem_assert(curenv, utf, sizeof(struct UTrapframe), PTE_U | PTE_W);

		utf->utf_fault_va = fault_va;
		utf->utf_err = tf->tf_err;
		utf->utf_regs = tf->tf_regs;
		utf->utf_eflags = tf->tf_eflags;
		utf->utf_esp = tf->tf_esp;
		tf->tf_esp = (uintptr_t)utf;
		tf->tf_eip = (uintptr_t)curenv->env_pgfault_upcall;

		env_run(curenv);
	}

	cprintf("[%08x] user fault va %08x ip %08x\n",
		curenv->env_id, fault_va, tf->tf_eip);
	print_trapframe(tf);
	env_destroy(curenv);
}

```
