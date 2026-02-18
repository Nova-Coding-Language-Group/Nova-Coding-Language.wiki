# Conditionals
Instead of the traditional `if / else` found in other languages, Nova uses `when` to check a condition and `otherwise` to handle the alternative. These words are longer, so for ease of use, it is also valid to use `wn` for `when` and `ow` for `otherwise` instead of typing out the full length words. Make sure that when you have indentations they are **4-Space** indentations not any more or else. Elifs (else and if in the same statement) aren't apart of Nova yet, probably wont be until a few updates later, but when they do get added it will be a simple `whenwise`, or `ww` for short.

**- Syntax:**

` when (condition) {`

`    // code to run if true`

`} otherwise {`

`    // code to run if false`

` } `

**- Example:**

`have timer = 0`

`when (timer == 0) {`

`    put("Sequence complete.")`

`} otherwise {`

`    put("Sequence interrupted.")`

`}`

# Loops
Loops in nova use `while`, it acts as a normal loop like in any other language, repeating a block of code as long as a specific condition remains true. This is useful for countdowns, processing lists, or waiting for specific states.

**- Syntax:**

`while (condition) {`

`    // code to repeat`

`}`

**- Example**:

`have timer = 5`

`while (timer > 0) {`

`    put("T-minus: " + timer)`

`    timer = timer -1`

`}`

# Comparison Operators

When writing conditions for `when` or `while`, you can use the following operators:

- `==`: Equal to
- `>`: Greater than
- `<`: Less than
- `>=`: Greater than or equal to
- `<=`: Less than or equal to