Nova features a built-in system for creating GUI's. Instead of just running in a console, you can create windows with labels, buttons, and interactive elements.

# Creating a Window
The `ui_window` block is the foundation of any Nova GUI app. It defines the title and dimensions of the window. Although you MUST use, `use novaui` to make sure that the ui library is used. In Python, it is similar to doing, `import tkinter`

**- Syntax:**

`ui_window("Window Title", width, height) {`

`    // Any GUI or window elements go here`

`}`

# GUI Elements
Inside the `ui_window` block, you can add various controls:

**Labels**
Labels are used to display static text within a window.
- Syntax: `label("Text", x, y, width, height)`. You can also use `set_label` to change a label, and also use `named_label` to refer to a label by a string.

**Buttons**
Buttons allow users to interact with your application.
- Syntax: `button("Button Text", x, y) { . . . }`
You can also use `on_button()` to detect when a button was clicked.

**Button Grids**
You can add a grid of buttons to shorten code, using the `button_grid` piece of code. Example:

`button_grid(VARIABLE, VARIABLE, VARIABLE, Size, Size, "")`

# Window Customization
You can also customize the appearance of your windows.

`icon()` Sets the icon for the application window. Icons must be .ico's for it to work, if not, Nova will revert to a default icon rather than using your one. Renaming the file from something like `Icon.png` to `Icon.ico` will NOT work, you must use a proper tool for this.
- Example: `icon("App5/Icon.ico")`


`popup()` Creates a standard popup alert box with a message for the user.
- Example: `popup("This is an alert!")`

`label()` / `set_label()` do basically the same thing, they make labels and edit labels, `label()` just makes one, `set_label()` edits the made label.