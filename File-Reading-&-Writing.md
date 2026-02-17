Nova provides simple and straightforward commands for interacting with the file system. Whether you want to save data or read it back later, Nova makes it easy to manage.

# Writing
Use the `write_file` function to write text to a file. If the file does not exist, Nova will create it automatically. If it already exists, the content will be overwritten.

**- Syntax:**

`write_file("filename.txt", "text to write goes here")`

**- Example:**

`write_file("fruits.txt" "apple,banana,cherry")`

This example creates or overwrites a file named `fruits.txt` with the text `apple,banana,cherry`.