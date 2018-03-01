This is a complete list of all commands in Reflections.

* [`|`,`/`,`-`,`\` Mirrors][mirror]
* [`^`,`>`,`v`,`<` More complex mirrors][mirror]
* [`X` End program][mirror]
* [`:` Double the top value][mainstack]
* [`;` Pop the top value][mainstack]
* [`~` Push the size of the main stack][mainstack]
* [`<n>` Swap main stack and nth secondary stack](Stacks#swap)
* [`=<n>` Copy nth secondary stack to main stack](Stacks#copy)
* [`(<n>` Move a value from the main stack to the nth secondary stack][movevalue]
* [`<n>)` Move a value from the nth secondary stack to the main stack][movevalue]
* [`#` Redefine the origin of the coordinate system](The-coordinate-system)
* [`*` Push the product of x and y coordinates][values]
* [`+` Push the sum of x and y coordinates][values]
* [`_` Call a function once](The-coordinate-system#single-calls)
* [`@` Repeatedly call a function](The-coordinate-system#repeated-calls)

Anything else is ignored. You can use it for comments.

[mirror]: Control-flow
[mainstack]: Stacks#main-stack
[movevalue]: Stacks#single-values
[values]: The-coordinate-system#values