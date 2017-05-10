> *In this lab, you will write the memory management code for your*
> *operating system. Memory management has two components.*

> *The first component is a physical memory allocator for the kernel,*
> *so that the kernel can allocate memory and later free it. Your*
> *allocator will operate in units of 4096 bytes, called pages. Your*
> *task will be to maintain data structures that record which physical*
> *pages are free and which are allocated, and how many processes are*
> *sharing each allocated page. You will also write the routines to*
> *allocate and free pages of memory.*

> *The second component of memory management is virtual memory, which*
> *maps the virtual addresses used by kernel and user software to*
> *addresses in physical memory. The x86 hardware's memory management*
> *unit (MMU) performs the mapping when instructions use memory,*
> *consulting a set of page tables. You will modify JOS to set up the*
> *MMU's page tables according to a specification we provide.*

## Exercise #1

> *In the file `kern/pmap.c`, you must implement code for the*
> *following functions (probably in the order given).*
>
> * `boot_alloc()`
> * `mem_init()` (only up to the call to check_page_free_list(1))
> * `page_init()`
> * `page_alloc()`
> * `page_free()`

> *`check_page_free_list()` and `check_page_alloc()` test your*
> *physical page allocator. You should boot JOS and see whether*
> *`check_page_alloc()` reports success. Fix your code so that it*
> *passes. You may find it helpful to add your own `assert()`s to*
> *verify that your assumptions are correct.*
