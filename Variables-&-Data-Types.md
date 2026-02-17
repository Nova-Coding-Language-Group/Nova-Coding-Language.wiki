# Variables

Variables in Nova are declared using the `have` keyword. You don't need to specify a type (like int or string) manually, Nova infers the type based on the assigned value.

- Syntax: `have <variableName> = <value>`
- Example: 

`have appName = "Nova Showcase"`

`have version = 1.2`

`have clickCount = 0`

---

# Data Types

Nova supports several core data types that can allow you to handle text, numbers, and collections of data.

**1. Strings**
Strings are used for text and are wrapped in double quotes. You can combine strings and variables using the `+` operator.
- Example: `put("Initializing " + appName)`