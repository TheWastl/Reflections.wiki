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

All functions are arranged in the coordinate system. See [here](https://thewastl.github.io/Reflections/field.html) for an up-to-date map. There are two ways to call a function.

### Single calls

    _ Call the function at the current position once.
      It will pop the needed number of values from the stack.

### Repeated calls

Functions can be called repeatedly without constructing a loop yourself with the `@` command. This will first pop a value of the stack. If the function pushes anything onto the stack, the result of the first execution will be on top of the stack.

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