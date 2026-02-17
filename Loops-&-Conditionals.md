# Conditionals
Instead of the traditional `if / else` found in other languages, Nova uses `when` to check a condition and `otherwise` to handle the alternative. These words are longer, so for ease of use, it is also valid to use `wn` for `when` and `ow` for `otherwise` instead of typing out the full length words. Make sure that when you have indentations they are **4-Space** indentations not any more or else.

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