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
    // Map the 'envs' array read-only by the user at linear address UENVS
    // (ie. perm = PTE_U | PTE_P).
    // Permissions:
    //    - the new image at UENVS  -- kernel R, user R
    //    - envs itself -- kernel RW, user NONE
    struct PageInfo *pp;
    n = ROUNDUP(NENV * sizeof(struct Env), PGSIZE);
    for (i = 0; i < n; i += PGSIZE) {
        pp = page_alloc(ALLOC_ZERO);
        if (envs == NULL)
            envs = page2kva(pp);
        boot_map_region(
            kern_pgdir,
            UENVS + i ,
            PGSIZE,
            PADDR(envs) + i,
            PTE_U | PTE_P);
        boot_map_region(
            kern_pgdir,
            KERNBASE + i,
            PGSIZE,
            i,
            PTE_P);
    }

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


### `env_init`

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
