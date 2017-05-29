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
