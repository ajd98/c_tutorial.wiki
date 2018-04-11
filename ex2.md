# Exercise 2: Memory and Arrays

In contrast to some languages (e.g., Python) that allow the programmer to code with little concern for how memory is used, C programming affords relatively direct control over how memory is used and accessed.  Therefore, if you are coming from a language such as Python, understanding memory usage in C may take some effort. 

## An introduction to memory

Memory--often random access memory (RAM) at the hardware level--enables you to store variables and functions. Whenever you declare a variable, the program requests memory for that variable. For example, on my machine the `int` is 32 bits, so writing `int my_variable;` will generate a request for 4 bytes (1 byte = 8 bits) of memory at run time. 

We can think of memory being laid out as a very large array of ones and zeros, each of which is called a _bit_. Typically this array is divided into blocks of 8, each of which is called a _byte_.  Associated with each byte is a numerical address.  Here is a visualization of memory organization:

```
 address    |-byte-|
       0    00000000
       1    00000000
       2    00000000
       3    00000000
       4    00000000   
     ...
 8729315    00000000
 8729316    00000000
     ...    00000000
```

## The stack and the heap

