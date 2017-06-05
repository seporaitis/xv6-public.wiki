> *In this lab you will implement the basic kernel facilities*
> *required to get a protected user-mode environment (i.e.,*
> *"process") running. You will enhance the JOS kernel to set up the*
> *data structures to keep track of user environments, create a*
> *single user environment, load a program image into it, and start*
> *it running. You will also make the JOS kernel capable of handling*
> *any system calls the user environment makes and handling any*
> *other exceptions it causes.*

## Exercise #1

> *Modify `mem_init()` in `kern/pmap.c` to allocate and map the*
> *`envs` array. This array consists of exactly `NENV` instances of*
> *the `Env` structure allocated much like how you allocated the pages*
> *array. Also like the pages array, the memory backing envs should*
> *also be mapped user read-only at `UENVS` (defined in*
> *`inc/memlayout.h`) so user processes can read from this array.*
>
> *You should run your code and make sure check_kern_pgdir() succeeds.*

### `mem_init`

``` c
    // ...

	//////////////////////////////////////////////////////////////////////
	// Make 'envs' point to an array of size 'NENV' of 'struct Env'.
	envs = (struct Env *) boot_alloc(sizeof(struct Env) * NENV);

    // ...

    //////////////////////////////////////////////////////////////////////
	// Map the 'envs' array read-only by the user at linear address UENVS
	// (ie. perm = PTE_U | PTE_P).
	// Permissions:
	//    - the new image at UENVS  -- kernel R, user R
	//    - envs itself -- kernel RW, user NONE
	n = ROUNDUP(NENV * sizeof(struct Env), PGSIZE);
	boot_map_region(kern_pgdir,
			UENVS,
			ROUNDUP(NENV * sizeof(struct Env), PGSIZE),
			PADDR(envs),
			PTE_U | PTE_P);

    // ...
```

`check_kern_pgdir()` succeeds.


### Exercise #2

> *In the file env.c, finish coding the following functions:*
>
> *`env_init()`*
>>   *Initialize all of the `Env` structures in the `envs` array and add them to the `env_free_list`. Also calls `env_init_percpu`, which configures the segmentation hardware with separate segments for privilege level 0 (kernel) and privilege level 3 (user).*
>
> `env_setup_vm()`
>>   *Allocate a page directory for a new environment and initialize the kernel portion of the new environment's address space.*
>
> `region_alloc()`
>>    *Allocates and maps physical memory for an environment*
>
> `load_icode()`
>>    *You will need to parse an ELF binary image, much like the boot loader already does, and load its contents into the user address space of a new environment.*
>
> `env_create()`
>>    *Allocate an environment with env_alloc and call load_icode to load an ELF binary into it.*
>
> `env_run()`
>>    *Start a given environment running in user mode.*
>
> *As you write these functions, you might find the new cprintf verb %e useful -- it prints a description corresponding to an error code. For example,*
>

``` c
	r = -E_NO_MEM;
	panic("env_alloc: %e", r);
```

> *will panic with the message `"env_alloc: out of memory"`.*


### `env_init()`

``` c
void
env_init(void)
{
    int32_t i;
    for (i = NENV - 1; i >= 0; i--) {
        envs[i].env_link = env_free_list;
        envs[i].env_status = ENV_FREE;
        envs[i].env_runs = 0;
        envs[i].env_type = ENV_TYPE_USER;
        envs[i].env_pgdir = NULL;
        env_free_list = &envs[i];
    }

    // Per-CPU part of the initialization
    env_init_percpu();
}

```


### `env_setup_vm()`

``` c
static int
env_setup_vm(struct Env *e)
{
	int i;
	struct PageInfo *p = NULL;

	if (!(p = page_alloc(ALLOC_ZERO)))
		return -E_NO_MEM;

	e->env_pgdir = page2kva(p);
	memcpy(e->env_pgdir, kern_pgdir, PGSIZE);
	p->pp_ref++;

	e->env_pgdir[PDX(UVPT)] = PADDR(e->env_pgdir) | PTE_P | PTE_U;

	return 0;
}
```


### `region_alloc()`

**NOTE:** not checking for corner cases.

``` c
static void
region_alloc(struct Env *e, void *va, size_t len)
{
	void *start = ROUNDDOWN(va, PGSIZE);
	void *end = (void *)ROUNDUP((uint32_t) (start + len), PGSIZE);

	struct PageInfo *p = NULL;
	for (start; start < end; start += PGSIZE) {
		p = page_alloc(0);
		if (p == NULL)
			panic("region_alloc: could not allocate a page!");
		page_insert(e->env_pgdir, p, start, PTE_W | PTE_U | PTE_P);
	}

}
```


### `load_icode()`

**NOTE:** The `(uint8_t *)` cast is very important.

``` c
static void
load_icode(struct Env *e, uint8_t *binary)
{
	struct Elf *elf = (struct Elf *) binary;
	struct Proghdr *ph, *eph;

	if (elf->e_magic != ELF_MAGIC)
		panic("load_icode: not a valid elf file!");

	ph = (struct Proghdr *) ((uint8_t *)elf + elf->e_phoff);
	eph = ph + elf->e_phnum;

	lcr3(PADDR(e->env_pgdir));

	for (; ph < eph; ph++) {
		if (ph->p_type == ELF_PROG_LOAD) {
			if (ph->p_filesz > ph->p_memsz)
				panic("load_icode: ph->p_filesz [%d] > ph->p_memsz [%d]",
				      ph->p_filesz,
				      ph->p_memsz);

			region_alloc(e, (void *)ph->p_va, ph->p_memsz);
			memset((void *)ph->p_va, 0, ph->p_memsz);
			memcpy((void *)ph->p_va, binary + ph->p_offset, ph->p_filesz);
		}
	}

	lcr3(PADDR(kern_pgdir));

	e->env_tf.tf_eip = elf->e_entry;

	region_alloc(e, (void *) (USTACKTOP - PGSIZE), PGSIZE);
}
```


### `env_create()`

``` c
void
env_create(uint8_t *binary, enum EnvType type)
{
	struct Env *e[1];
	uint32_t err;

	err = env_alloc(e, 0);
	if (err != 0)
		panic("env_create: failed - %e", e);

	load_icode(e[0], binary);
	e[0]->env_type = type;
}
```


### `env_run()`

``` c
void
env_run(struct Env *e)
{
	if (curenv != e) {
		if (curenv && curenv->env_status == ENV_RUNNING)
			curenv->env_status = ENV_RUNNABLE;
		curenv = e;
		curenv->env_status = ENV_RUNNING;
		curenv->env_runs++;
		lcr3(PADDR(curenv->env_pgdir));
	}

	env_pop_tf(&curenv->env_tf);
}
```


## Exercise #3

> *Read Chapter 9, Exceptions and Interrupts in the 80386*
> *Programmer's Manual (or Chapter 5 of the IA-32 Developer's*
> *Manual), if you haven't already.*

Read and updated [Interrupts](CPU-Interrupts) page.


## Exercise #4

> *Edit `trapentry.S` and `trap.c` and implement the features*
> *described above. The macros `TRAPHANDLER` and `TRAPHANDLER_NOEC`*
> *in `trapentry.S` should help you, as well as the `T_*` defines in*
> *`inc/trap.h`. You will need to add an entry point in `trapentry.S`*
> *(using those macros) for each trap defined in `inc/trap.h`, and*
> *you'll have to provide `_alltraps` which the `TRAPHANDLER` macros*
> *refer to. You will also need to modify `trap_init()` to initialize*
> *the `idt` to point to each of these entry points defined in*
> *`trapentry.S`; the `SETGATE` macro will be helpful here.*

> *Your `_alltraps` should:*
>
> 1. *push values to make the stack look like a `struct Trapframe`*
> 2. *load `GD_KD` into `%ds` and `%es`*
> 3. *`pushl %esp` to pass a pointer to the `Trapframe` as an argument to `trap()`*
> 4. *`call trap` (can `trap` ever return?)*


### `kern/trapentry.S`

``` assembly
.text

/*
 * Lab 3: Your code here for generating entry points for the different traps.
 */

	TRAPHANDLER_NOEC(exc_divide, T_DIVIDE)
	TRAPHANDLER_NOEC(trap_debug, T_DEBUG)
	TRAPHANDLER_NOEC(int_nmi, T_NMI)
	TRAPHANDLER_NOEC(trap_brkpt, T_BRKPT)
	TRAPHANDLER_NOEC(trap_oflow, T_OFLOW)
	TRAPHANDLER_NOEC(fault_bound, T_BOUND)
	TRAPHANDLER_NOEC(fault_illop, T_ILLOP)
	TRAPHANDLER_NOEC(fault_device, T_DEVICE)
	TRAPHANDLER(abrt_dblflt, T_DBLFLT)
	TRAPHANDLER(reserved9, 9)
	TRAPHANDLER(fault_tss, T_TSS)
	TRAPHANDLER(fault_segnp, T_SEGNP)
	TRAPHANDLER(fault_stack, T_STACK)
	TRAPHANDLER(fault_gpflt, T_GPFLT)
	TRAPHANDLER(fault_pgflt, T_PGFLT)
	TRAPHANDLER(reserved15, 15)
	TRAPHANDLER_NOEC(fault_fperr, T_FPERR)
	TRAPHANDLER(fault_align, T_ALIGN)
	TRAPHANDLER_NOEC(abrt_mchk, T_MCHK)
	TRAPHANDLER_NOEC(fault_simderr, T_SIMDERR)


/*
 * Lab 3: Your code here for _alltraps
 */

_alltraps:
	pushl %ds
	pushl %es
	pushal
	movw $GD_KD, %ax
	movw %ax, %ds
	movw %ax, %es
	pushl %esp
	call trap


.data
.globl trap_handlers
trap_handlers:
	.long exc_divide
	.long trap_debug
	.long int_nmi
	.long trap_brkpt
	.long trap_oflow
	.long fault_bound
	.long fault_illop
	.long fault_device
	.long abrt_dblflt
	.long reserved9
	.long fault_tss
	.long fault_segnp
	.long fault_gpflt
	.long fault_pgflt
	.long reserved15
	.long fault_fperr
	.long fault_align
	.long abrt_mchk
	.long fault_simderr

```


### `trap_init()`

``` c
void
trap_init(void)
{
	extern struct Segdesc gdt[];
	extern uint32_t trap_handlers[];

	uint32_t i = 0;
	for (i; i <= T_SIMDERR; ++i)
		SETGATE(idt[i], 1, GD_KT, trap_handlers[i], 0);

	SETGATE(idt[T_NMI], 0, GD_KT, trap_handlers[T_NMI], 0);

	trap_init_percpu();
}
```


> *Challenge! You probably have a lot of very similar code right now,*
> *between the lists of `TRAPHANDLER` in `trapentry.S` and their*
> *installations in `trap.c`. Clean this up. Change the macros in*
> *`trapentry.S` to automatically generate a table for `trap.c` to*
> *use. Note that you can switch between laying down code and data in*
> *the assembler by using the directives `.text` and `.data`.*

Updated macros:

``` assembly
#define TRAPHANDLER(name, num)						\
	.text;                                                          \
	.globl name;		/* define global symbol for 'name' */	\
	.type name, @function;	/* symbol type is function */		\
	.align 2;		/* align function definition */		\
	name:			/* function starts here */		\
	pushl $(num);							\
	jmp _alltraps;                                                  \
	.data;                                                          \
	.long name;

#define TRAPHANDLER_NOEC(name, num)					\
	.text;                                                          \
	.globl name;							\
	.type name, @function;						\
	.align 2;							\
	name:								\
	pushl $0;							\
	pushl $(num);							\
	jmp _alltraps;                                                  \
	.data;                                                          \
	.long name;
```

The rest of the file:

``` assembly
.data
.globl trap_handlers
trap_handlers:

/*
 * Lab 3: Your code here for generating entry points for the different traps.
 */

	TRAPHANDLER_NOEC(exc_divide, T_DIVIDE)
	TRAPHANDLER_NOEC(trap_debug, T_DEBUG)
	TRAPHANDLER_NOEC(int_nmi, T_NMI)
	TRAPHANDLER_NOEC(trap_brkpt, T_BRKPT)
	TRAPHANDLER_NOEC(trap_oflow, T_OFLOW)
	TRAPHANDLER_NOEC(fault_bound, T_BOUND)
	TRAPHANDLER_NOEC(fault_illop, T_ILLOP)
	TRAPHANDLER_NOEC(fault_device, T_DEVICE)
	TRAPHANDLER(abrt_dblflt, T_DBLFLT)
	TRAPHANDLER_NOEC(reserved9, 9)
	TRAPHANDLER(fault_tss, T_TSS)
	TRAPHANDLER(fault_segnp, T_SEGNP)
	TRAPHANDLER(fault_stack, T_STACK)
	TRAPHANDLER(fault_gpflt, T_GPFLT)
	TRAPHANDLER(fault_pgflt, T_PGFLT)
	TRAPHANDLER_NOEC(reserved15, 15)
	TRAPHANDLER_NOEC(fault_fperr, T_FPERR)
	TRAPHANDLER(fault_align, T_ALIGN)
	TRAPHANDLER_NOEC(abrt_mchk, T_MCHK)
	TRAPHANDLER_NOEC(fault_simderr, T_SIMDERR)

/*
 * Lab 3: Your code here for _alltraps
*/

.text

_alltraps:
	pushl %ds
	pushl %es
	pushal
	movw $GD_KD, %ax
	movw %ax, %ds
	movw %ax, %es
	pushl %esp
	call trap
```


> *What is the purpose of having an individual handler function for*
> *each exception/interrupt? (i.e., if all exceptions/interrupts were*
> *delivered to the same handler, what feature that exists in the*
> *current implementation could not be provided?)*

Permission protection mechanism could not be provided by the processor.

> Did you have to do anything to make the `user/softint` program
> behave correctly? The grade script expects it to produce a general
> protection fault (trap `13`), but softint's code says `int $14`. Why
> should this produce interrupt vector 13?

In fact for whatever reason it did actually raise page fault trap, it
stopped doing that after simplifying `trapentry.S` file as per above
task. It then started raising General Protection fault, which is
intended, because Page Fault trap is set to be callable only from
kernel code. Because `user/softint` tries to `int 14` - CPU faults and
raises General Protection fault (vec `13`) instead.

> What happens if the kernel actually allows softint's `int $14`
> instruction to invoke the kernel's page fault handler (which is
> interrupt vector 14)?

Easy to check by putting below after the loop in `trap_init()`:

``` c
    SETGATE(idt[T_PGFLT], 0, GD_KT, trap_handlers[T_PGFLT], 3);
```

It successfully raises a page fault:

```
Incoming TRAP frame at 0xefffffc0
[00001000] user fault va 00000000 ip 0000001b
TRAP frame at 0xefffffc0
  edi  0x00000000
  esi  0x00000000
  ebp  0xeebfdfd0
  oesp 0xefffffe0
  ebx  0x00000000
  edx  0x00000000
  ecx  0x00000000
  eax  0x00000000
  es   0x----0023
  ds   0x----0023
  trap 0x0000000e Page Fault
  cr2  0x00000000
  err  0x00800038 [kernel, read, not-present]
  eip  0x0000001b
  cs   0x----0046
  flag 0xeebfdfd0
  esp  0x00000023
  ss   0x----ff53
```


## Exercise #5

> *Modify `trap_dispatch()` to dispatch page fault exceptions to*
> *`page_fault_handler()`. You should now be able to get `make grade`*
> *to succeed on the `faultread`, `faultreadkernel`, `faultwrite`, and*
> *`faultwritekernel` tests. If any of them don't work, figure out why*
> *and fix them.*

### `trap_dispatch()`

``` c
static void
trap_dispatch(struct Trapframe *tf)
{
	if (tf->tf_trapno == T_PGFLT) {
		page_fault_handler(tf);
		return;
	}

	print_trapframe(tf);
	if (tf->tf_cs == GD_KT)
		panic("unhandled trap in kernel");
	else {
		env_destroy(curenv);
		return;
	}
}
```

## Exercise #6

> Modify `trap_dispatch()` to make breakpoint exceptions invoke the
> kernel monitor. You should now be able to get `make grade` to
> succeed on the `breakpoint` test.


### `trap_init()`

``` c
    // ...

    SETGATE(idt[T_BRKPT], 0, GD_KT, trap_handlers[T_BRKPT], 3);

    // ...
```


### `trap_dispatch()`

``` c
static void
trap_dispatch(struct Trapframe *tf)
{
	// Handle processor exceptions.
	if (tf->tf_trapno == T_PGFLT) {
		page_fault_handler(tf);
		return;
	}

	if (tf->tf_trapno == T_BRKPT) {
		monitor(tf);
		return;
	}

	// Unexpected trap: The user process or the kernel has a bug.
	print_trapframe(tf);
	if (tf->tf_cs == GD_KT)
		panic("unhandled trap in kernel");
	else {
		env_destroy(curenv);
		return;
	}
}
```


> *Challenge! Modify the JOS kernel monitor so that you can*
> *`'continue'` execution from the current location (e.g., after the*
> *`int3`, if the kernel monitor was invoked via the `breakpoint`*
> *exception), and so that you can single-step one instruction at a*
> *time. You will need to understand certain bits of the `EFLAGS`*
> *register in order to implement single-stepping.*


### `mon_continue()`

Set resume flag (`FL_RF`), which controls the processor's response to
debug exceptions, and clear trap flag (`FL_TF`).


``` c
int
mon_continue(int argc, char **argv, struct Trapframe *tf)
{
	if (!tf) {
		cprintf("mon_continue: not inside a trap.\n");
		return 0;
	}

	tf->tf_eflags |= FL_RF;
	tf->tf_eflags &= ~FL_TF;

	return -1;
}
```


### `mon_next()`

Set trap flag (`FL_TF`), which enables single-step mode for debugging.

``` c
int
mon_next(int argc, char **argv, struct Trapframe *tf)
{
	if (!tf) {
		cprintf("mon_next: not inside a trap.\n");
		return 0;
	}

	tf->tf_eflags |= FL_TF;

	return -1;
}
```


> *The break point test case will either generate a break point*
> *exception or a general protection fault depending on how you*
> *initialized the break point entry in the IDT (i.e., your call to*
> *`SETGATE` from `trap_init`). Why? How do you need to set it up in*
> *order to get the breakpoint exception to work as specified above*
> *and what incorrect setup would cause it to trigger a general*
> *protection fault?*

General protection fault would be raised if `T_BRKPT` gate would be
set up with DPL `0` - kernel only, setting it to `3` allows calling
the interrupt from userland:

``` c
    // ...

    SETGATE(idt[T_BRKPT], 0, GD_KT, trap_handlers[T_BRKPT], 3);

    // ...
```

> *What do you think is the point of these mechanisms, particularly*
> *in light of what the `user/softint` test program does?*

Increased security, by preventing potentially malicious userland
applications to invoke potentially dangerous kernel code.


## Exercise #7

> *Add a handler in the kernel for interrupt vector `T_SYSCALL`. You*
> *will have to edit `kern/trapentry.S` and `kern/trap.c`'s*
> *`trap_init()`. You also need to change `trap_dispatch()` to handle*
> *the system call interrupt by calling `syscall()` (defined in*
> *`kern/syscall.c`) with the appropriate arguments, and then*
> *arranging for the return value to be passed back to the user*
> *process in `%eax`. Finally, you need to implement `syscall()` in*
> *`kern/syscall.c`. Make sure `syscall()` returns `-E_INVAL` if the*
> *system call number is invalid. You should read and understand*
> *`lib/syscall.c` (especially the inline assembly routine) in order*
> *to confirm your understanding of the system call interface. Handle*
> *all the system calls listed in `inc/syscall.h` by invoking the*
> *corresponding kernel function for each call.*


### `trapentry.S`

``` assembly
    TRAPHANDLER_NOEC(trap_syscall, T_SYSCALL)
```


### `trap_init()`

``` c
    // ...

    SETGATE(idt[T_SYSCALL], 0, GD_KT, trap_handlers[T_SYSCALL], 3);

    // ...
```


### `trap_dispatch()`

``` c
    // ...

    if (tf->tf_trapno == T_SYSCALL) {
		uint32_t result = syscall(tf->tf_regs.reg_eax, tf->tf_regs.reg_edx, tf->tf_regs.reg_ecx, tf->tf_regs.reg_ebx, tf->tf_regs.reg_edi, tf->tf_regs.reg_esi);
		tf->tf_regs.reg_eax = result;
		return;
	}

    // ...
```


### `syscall()`

``` c
int32_t
syscall(uint32_t syscallno, uint32_t a1, uint32_t a2, uint32_t a3, uint32_t a4, uint32_t a5)
{
	switch (syscallno) {
	case SYS_cputs:
		sys_cputs((char *)a1, a2);
		return 0;
	case SYS_cgetc:
		return sys_cgetc();
	case SYS_getenvid:
		return sys_getenvid();
	case SYS_env_destroy:
		return sys_env_destroy(a1);
	default:
		return -E_INVAL;
	}
}
```

## Exercise #8

> *Add the required code to the user library, then boot your*
> *kernel. You should see `user/hello` print `"hello, world"` and*
> *then print `"i am environment 00001000"`. `user/hello` then*
> *attempts to `"exit"` by calling `sys_env_destroy()` (see*
> *`lib/libmain.c` and `lib/exit.c`). Since the kernel currently only*
> *supports one user environment, it should report that it has*
> *destroyed the only environment and then drop into the kernel*
> *monitor. You should be able to get `make grade` to succeed on the*
> *`hello` test.*


### `lib/libmain.c`

``` c
    // ...

    thisenv = (struct Env *)envs + ENVX(sys_getenvid());

    // ...
```


## Exercise #9

> *Change `kern/trap.c` to panic if a page fault happens in kernel*
> *mode.*

> *Read `user_mem_assert` in `kern/pmap.c` and implement*
> *`user_mem_check` in that same file.*

> *Change `kern/syscall.c` to sanity check arguments to system calls.*


### `page_fault_handler()`

``` c
    // ...

	if (tf->tf_cs == GD_KT) {
		print_trapframe(tf);
		panic("kernel fault va %08x\n", fault_va);
	}

    // ...
```


### `user_mem_check()`

``` c
int
user_mem_check(struct Env *env, const void *va, size_t len, int perm)
{
	uintptr_t ptr = (uintptr_t) ROUNDDOWN(va, PGSIZE);
	uintptr_t ptrend = (uintptr_t) ROUNDUP(va + len + 1, PGSIZE);
	pte_t *pte;
	for (; ptr < ptrend; ptr += PGSIZE) {
		if (ptr >= ULIM) {
			user_mem_check_addr = ptr;
			return -E_FAULT;
		}
		pte = pgdir_walk(env->env_pgdir, (void *)ptr, 0);
		if (!pte) {
			user_mem_check_addr = ptr < (uintptr_t)va ? (uintptr_t)va : ptr;
			return -E_FAULT;
		}
		if (((*pte) & perm) != perm) {
			user_mem_check_addr = ptr < (uintptr_t)va ? (uintptr_t)va : ptr;
			return -E_FAULT;
		}

	}

	return 0;
}
```


### `sys_cputs()`

``` c
    // ...

    user_mem_assert(curenv, (void *)s, len, PTE_U);

    // ...
```


> *Boot your kernel, running `user/buggyhello`. The environment should*
> *be destroyed, and the kernel should not panic.*

Output:

```
6828 decimal is 15254 octal!
Physical memory: 131072K available, base = 640K, extended = 130432K
check_page_alloc() succeeded!
check_page() succeeded!
check_kern_pgdir() succeeded!
check_page_installed_pgdir() succeeded!
[00000000] new env 00001000
Incoming TRAP frame at 0xefffffbc
Incoming TRAP frame at 0xefffffbc
[00001000] user_mem_check assertion failure for va 00000001
[00001000] free env 00001000
Destroyed the only environment - nothing more to do!
Welcome to the JOS kernel monitor!
Type 'help' for a list of commands.
K>
```

## Exercise #10

> *Boot your kernel, running `user/evilhello`. The environment should*
> *be destroyed, and the kernel should not panic. You should see:*

```
	[00000000] new env 00001000
	...
	[00001000] user_mem_check assertion failure for va f010000c
	[00001000] free env 00001000
```

Actual output:

```
6828 decimal is 15254 octal!
Physical memory: 131072K available, base = 640K, extended = 130432K
check_page_alloc() succeeded!
check_page() succeeded!
check_kern_pgdir() succeeded!
check_page_installed_pgdir() succeeded!
[00000000] new env 00001000
Incoming TRAP frame at 0xefffffbc
Incoming TRAP frame at 0xefffffbc
[00001000] user_mem_check assertion failure for va f0100000
[00001000] free env 00001000
Destroyed the only environment - nothing more to do!
Welcome to the JOS kernel monitor!
Type 'help' for a list of commands.
K>
```
