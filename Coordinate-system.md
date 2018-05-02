The program is organized in a coordinate system, which looks like this:

                      ^ small y values
                      |
                      |
    small x values <--+--> large x values
                      |
                      |
                      v large y values

The origin is initially in the northwestern corner (the starting point of the [[IP|Control flow]]). It can be redefined to the current position of the IP with the `#` command.

# Coordinate-dependant commands

## Values

    * Push the product of the x and y coordinates
    + Push the sum of the x and y coordinates

## Functions

All functions are arranged in the coordinate system. There are two ways to call a function. See [here](https://thewastl.github.io/Reflections/field.html) how the functions are arranged.

### List of Functions

Form: `<name>(<number of items popped/args>): <description>`.
If a string is pushed, the first character will be on top of the stack.

#### I/O
* print(1): Print a character
* read(0): Read a line from STDIN
#### String
* num2str(1): Convert a number to a base-10 string
* str2num(1): Convert a digit to a number < 10. If the argument is not a digit, -1 will be pushed
* uc(1): Make a character upper case
* lc(1): Make a character lower case
#### Arithmetic
* add(2): Pop a, b; push a+b
* multiply(2): Pop a, b; push a&times;b
* subtract(2): Pop a, b; push a-b
* divide(2): Pop a, b; push &lfloor;a&div;b&rfloor;
* power(2): Pop a, e; push a<sup>e</sup>
* sqrt(1): Pop a; push x where x<sup>2</sup> &le; a < (x+1)<sup>2</sup> (x = &lfloor;&radic;a&rfloor;)
* abs(1): Pop a; push |a|
* mod(2): Pop a, b; push a modulo b
* lt(2): Pop a, b; push a<b
* eq(2): Pop a, b; push a=b
* gt(2): Pop a, b; push a>b
#### Logical
* land(2): Pop a, b; push a &and; b (a && b)
* lor(2): Pop a, b; push a &or; b (a || b)
* lxor(2): Pop a, b; push a &veebar; b (a ^^ b)
* lnot(1): Pop a; push &not; a (!a)
#### Bitwise
* band(2): Bitwise and (a & b)
* bor(2): Bitwise or (a | b)
* bxor(2): Bitwise xor (a ^ b)
* bnot(2): Pop a, b; push bitwise not of a, respecting b bits (~a & ((1 << b) - 1))
* lshift(2): Pop a, b; shift a left by b bits and push (a << b)
* rshift(2): Pop a, b; shift a right by b bits and push (a >> b)
#### Time
* time(0): Push current time in seconds since 00:00:00 1970-01-01 UTC
* process_time(2): Pop t, f; push time value f for t:
  * f = 0: all string (e.g. Sun Mar 04 2018 21:27:45 GMT+0100)
  * f = 1: year number
  * f = 2: month number (0..11)
  * f = 3: day of month (1..31)
  * f = 4: weekday number (0 = Sunday)
  * f = 5: hours (0..23)
  * f = 6: minutes (0..59)
  * f = 7: seconds (0..59)
#### Other
* quine(0): Push the program's source

### Single calls

    _ Call the function at the current position once.
      It will pop the needed number of values from the stack.

### Repeated calls

Functions can be called repeatedly without constructing a loop yourself with the `@` command. This will first pop a value of the stack. **If the function pushes anything onto the stack, the result of the first execution will be on top of the stack. Executions do not use the result of previous executions as arguments.**

#### Repetition with constant arguments

If the value on the stack is zero, another value will be popped off the stack. It determines the number of times the function is executed. Then, the arguments to the function will be taken from the stack. It will then be executed multiple times **with the same arguments**.

#### Repetition with variable arguments

If the value on the stack is non-zero, it will be parsed bit-wise. If the nth bit is 1, the nth argument is variable.  
Examples:

    Value  Variable arguments
        1  1
        2  2
        3  1, 2
        4  3
        5  1, 3
        6  2, 3
        7  1, 2, 3

All arguments that are not in the list will be taken from the stack first, and then kept for all calls. Then the function is called as long as the stack is still big enough.

# Example

This code outputs the [Fibonacci sequence](https://en.wikipedia.org/wiki/Fibonacci_number):

            \
    /*\   /# (0:0\
    * 0   \_ (0\/ :(0\
      \       v/#@/_ /
            *1)0)*
    \     (1/ : \\/
              \(1/

## Explanation:

First, we push 32 (a space) at (8|4) and push it to stack 1. Then, we push 0 (0*2) and 1 (1*1) and move these two values to stack 0. Now we are at the `v`, which starts an infinite loop:

`1):(1` copies the top value of stack 1 to the main stack (get, copy, put). This is always a space. `0):(0` does the same to stack 0 while redefining (0|0) with `#`. `_` at (3|0) converts the value to a string, and then the whole stack is printed by pushing 1 with `*` and repeatedly calling print via `@` at (1|0). `0:(0` gets both last values from stack 0 and pushes a copy of the most recent value back to stack 0. The `#` redefines (0|0) and `_` adds the two values together. Then the result is pushed to stack 0 before entering the loop again. The new value is printed in the next iteration.