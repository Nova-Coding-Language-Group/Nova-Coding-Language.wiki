Nova includes several built-in functions to handle common tasks like timing, console management, and application control. These utilities help make your scripts more functional and user-friendly, as well as cutting down coding time and making it easier to read for other coders or you.

# Time & Date
Nova allows you to easily grab the system time for logging or displaying within your apps.

To return the current system time as a string use `current_time()`. This is perfect for creating timestamps in log files or showing the time in a GUI label.

# Console Management
The most basic way to interact with a Nova program is through the console.

`put()`

the `put()` function is used to display text, variables, or even entire arrays in the console window. It is the standard way to show information to the user.

**- Examples:**

To print hello world you just use `put("Hello, World!")`.

# Application Control
These commands can help you interact with the Nova runtime environment itself to manage how the program runs or ends.
`App.Exit()` Is used to close the app / GUI that is currently being displayed, this can be used in a button handler to close the app directly from the GUI.
