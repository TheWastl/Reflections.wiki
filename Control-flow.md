The instruction pointer (IP) can move in four directions: north, east, south, and west. Initially, it's in the northwestern (i.e. top left) corner of the program, and it moves east. There are a few commands to change its direction, and similar commands, called traps, are used to end the program. The following table shows what these commands do, depending on the original IP direction. `T` means trap (end the program). A question mark `?` indicates that the top value of the stack is popped: If it's zero, the IP will turn left, else right.

    Before: N E S W
    Cmd: |  N W S E
         /  E N W S
         -  S E N W
         \  W S E N
         ^  T N ? N
         >  E T E ?
         v  ? S T S
         <  W ? W T
         X  T T T T

In addition, there is the `?` command, which will randomly change the IP direction. It will never reverse the direction, so there are three possible directions afterwards.

If the instruction pointer leaves the program field, the program will end.

# Example

The following code will result in an infinite loop:

    v\
    \/

Although I think this is quite self-explanatory, I'll explain it here:

* `v` reflects the IP downwards
* `\` reflects the IP right
* `/` reflects the IP up
* `\` reflects the IP left
* `v` reflects the IP down
* ...

The IP takes the following way:

	→v←\
	 ↓ ↑
	 \→/