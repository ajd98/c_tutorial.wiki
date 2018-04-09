# Exercise 1: C variables and functions

Like many programming languages, C enables the programmer to include variables, which can represent arbitrary values, and functions, which encapsulate some specific task. The C programming language is specific about the _data type_ of each variable including the return type of a function and the types of a function's arguments. The data type of a variable must be declared before using the variable. Optionally, the value of the variable may be set when the variable is declared.  For example, both of the following are valid C:

```c
int a;
a = 5;
```

```c
int a = 5;
```

If desired, multiple variables may be declared on a single line:

```c
int a, b, c;
```

Just as the type of a variable must be declared, so must the type of the return value and parameters of a function be declared:

```c
int
my_func(int a, int b, int c) 
{
  return a + b*c;
}
```

## Data types

C includes a number of built-in data types. The _exact_ definition of each data type may depend on the architecture of the computer and implementation of the compiler; feel free to read [the ISO/IEC C standards](http://www.open-std.org/jtc1/sc22/wg14/www/docs/n1256.pdf) if you are curious.  Take care when choosing a data type that it will behave as you expect. With this caveat in mind, the following table gives some rough rules for common data types:

| Data type | description |
| ---------- | ----------- |
| int | Signed 16-bit integer (or greater), which can hold values between -2<sup>15</sup>+1 and 2<sup>15</sup>-1 (-32767 and 32767) |
| char | An integer type that can contain the basic character set; typically 8 bits or larger |
| float | A floating point number. Typically 32 bits. |
| double | A floating point number, able to represent at least as many value as float. Typically 64 bits. |
| void | An "empty" data type |

A variable of one data type may be converted to another data type by casting, for example as follows:

```c
int a = 1;
float b;
b = (float) a;
```
## Loops and Conditionals
C enables the programmer to include multiple types of loops, including the _for-loop_, the _while-loop_, and the _do...while-loop_.

### for-loop
_For-loops_ may be used to iterate over a series of values. The for-loop has the following syntax:
```c
for (initialization; condition; increment) {
   statements;
}
```

Here, `initialization`, `condition`, and `increment` should be replaced with relevant values.  For example, we could compute the sum of the first 100 integers:

```c
int i;
int n = 100; // The number of times to go through the loop
int sum = 0;
for (i=0;i<n;i++)
{
  sum += i;
}
printf("%d\n", sum);
```

## while-loop
The _while-loop_ continues to run as long as a specified condition is true. In contrast to the for-loop, it is more commonly used when the number of iterations is not known in advance. The while-loop has the following syntax:

```c
while (condition)
{
  statements;
}
```

For example, we could use a while loop to compute the first power of two that is greater than 1000:

```c
#include <math.h>
#include <stdio.h>

int
main (void)
{
  int exponent = 0;
  while (pow(2,exponent) <= 1000)
  {
    exponent++;
  }
  printf("%d\n", exponent);
}
```

## do...while-loop
The _do...while-loop_ is a variation on the while-loop in which the code inside the loop is always executed at least once. The syntax for a do...while-loop is as follows:

```c
do 
{
  statements;
} while (condition);
```

To understand the difference between the do...while and while-loop, consider the following code:`

```c
int i = 0;
int j = 0;
do
{
  j = 1;
} while (i > 0);
printf("%d\n", j);
```

```c
int i = 0;
int j = 0;
while (i > 0)
{
  j = 1;
}
printf("%d\n", j);
```
Whereas the first example will print `1`, the second example will print `0`, since the code inside the while-loop will not be executed.

### If-statement
To execute code only when some condition is satisfied, use the _if-statement_. The if-statement has the following syntax:

```c
if (condition)
{
  statements;
}
```

Optionally, the if-statement may be extended by including `elif` and `else` statements:

```c
if (condition_0)
{
  statements0;
} elif (condition_1) {
  statements1;
} else {
  statements2;
}
```

Here, `statements0` will be executed if condition_0 is true. If `condition_0` is not true and `condition_1` is true, then `statements1` will be executed. If both `condition_0` and `condition_1` are false, then `statements2` will be executed.

## An example program

Consider the following the program, which calculates 1/n! for a specified value of n, and prints the value to standard output.

```c
#include <stdio.h>

// Calculate the factorial of an integer.
int
factorial (int n)
{
  int result = 1;
  int i;
  for (i=n;i>=1;i--)
  {
    result *= i;
  }
  return result;
}

// Test the factorial function
int
main (void)
{
  // test a small value
  int test_val = 5;
  printf("%d\n", factorial(test_val));

  // test a larger value
  test_val = 17
  printf("%d\n", factorial(test_val));
}

