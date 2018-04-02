# Exercise 0: Basics of C and Make

Let's examine the source code for a basic C program.  Start by cloning the repository associated with this wiki.

```bash
git clone https://github.com/ajd98/c_tutorial.git
```

Enter the cloned repository and navigate to the `ex0` subdirectory. Enter the following example into a file named `helloworld.c`; I recommend re-typing the file rather than copying with the system clipboard, so that you get used to typing the source code.

```C# 
#include <stdio.h>

// Print "hello world!" to standard out
int
main () {
  printf("Hello, world!\n");
}
```
