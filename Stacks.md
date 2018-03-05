In Reflections, we have 11 stacks: a main stack, on which all operations are performed, and ten secondary stacks called `0`-`9`. Every stack contains a certain number of integers.

# Operations on the stacks

## Main stack

There are only three instructions to modify the main stack, while ignoring the values:

    : Double the top value
    ; Pop the top value
    ~ Push the size of the main stack

#### Example

This code empties the main stack:

    \ / --> Leave here when done
    >~<
    \;/

## Interaction

### Whole stacks

#### Swap
If the IP encounters a digit (`0123456789`), the main stack will be swapped with the corresponding secondary stack. This example will swap the main stack and the secondary stack 3:

    IN -->  3  --> OUT

#### Copy
To copy a whole secondary stack onto the main stack, deleting the original main stack's content, use `=n`, where `n` is the number of the secondary stack. Both characters have to be in the executed line, so both the below examples will copy stack 3 on the main stack:

    IN -->  =3  --> OUT

    IN

     |
     V

     =
     3

     |
     V

    OUT

But this will give an error:

    IN

     |
     V

     =3

     |
     V

    OUT

#### Example

So, assuming that stack 0 is empty, we can also empty the main stack with the following:

    =0 --> Leave here when done

### Single values

    n)  Move a value from the nth secondary stack to the main stack
     (n Move a value from the main stack to the nth secondary stack

Here, the bracket `()` has to be in the executed line, but the number does always have to be left/right of the bracket:

    Move a value from stack 0 to the main stack:

    IN -->  0)  --> OUT

    Move a value from the main stack to stack 1:

    IN

     |
     V

     (1

     |
     V

    OUT

#### Example

The following code reverses the main stack (assuming stack 0 is empty):

    \  /0 --> Leave here when done
    >~ <
    \(0/