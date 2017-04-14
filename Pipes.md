# Pipes

## What is a _pipe_?

A _pipe_ is a small kernel buffer exposed to processes as a pair of
file descriptors, one for reading and one for writing.

## How `echo hello world | wc` could be implemented without pipes?

``` shell
echo hello world > /tmp/xyz.txt; wc < /tmp/xyz.txt
```

## What are the advantages of pipes over temporary files?

First, pipes automatically clean themselves up; with file redirection
shell would have to be careful to remove temporary files when done.

Second, pipes can pass arbitrarily long streams of data, while file
redirection requires enough free space on disk to store all the data.

Third, pipes allow for parallel execution of pipeline stages, while
the file approach requires the first program to finish before the
second starts.

Fourth, if you are implementing inter-process communication, pipes'
blocking reads and writes are more efficient than the non-blocking
semantics of files.


# Example pipe implementation

``` c
int p[2];
char *argv[2];

argv[0] = "wc";
argv[1] = 0;

pipe(p);
if(fork() == 0) {
  close(0);                // close stdin
  dup(p[0]);               // duplicate read end of the pipe (creating new stdin)
  close(p[0]);             // close original read end of the pipe
  close(p[1]);             // close original write end of the pipe
  exec("/bin/wc", argv);   // execute wc
} else {
  close(p[0]);                        // close read end of the pipe
  write(p[1], "hello world\n", 12);   // write to write end of the pipe
  close(p[1]);                        // close write end of the pipe
}
```
