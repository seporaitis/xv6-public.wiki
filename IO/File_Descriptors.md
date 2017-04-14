# File descriptors

## What is a file descriptor?

A _file descriptor_ is a small integer representing a kernel-managed
object that a process may read from or write to.


## What is the purpose of file descriptor (interface)?

It abstracts differences between files, pipes, and device, making them
all look like streams of bytes.

## How are new file descriptors allocated?

A newly allocated file descriptor is always _the lowest-numbered unused
descriptor_ of the current process.

## How is IO redirection implemented?

Fork copies the parent's file descriptor table along with its memory,
so that the child starts with exactly the same open files as the
parent.

The system call `exec` replaces the calling process's memory but
preserves its file table.

This behavior allows the shell to implement I/O redirection by
forking, reopening chosen file descriptors, and then exec-ing the new
program.

Here is a simplified version of the code shell runs for the command
`cat < input.txt`:

``` c
char *argv[2];

argv[0] = "cat";
argv[1] = 0;

if(fork() == 0) {
  close(0);
  open("input.txt", O_RDONLY);
  exec("cat", argv);
}
```
