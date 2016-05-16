The console uses [AngelScript](http://www.angelcode.com/angelscript/), a c++ style scripting language.

These are the available console commands.

| Command   | Parameters     | Description                                                 |
| --------- | -------------- | ----------------------------------------------------------- |
| `print`   | `bool`         | Prints `0` for false, `1` for true.                         |
| `print`   | `int`          | Prints the integer.                                         |
| `print`   | `double`       | Prints the decimal number.                                  |
| `print`   | `string`       | Prints the string.                                          |
| `ShowFPS` | `bool`         | Show the Frames Per Second in the window titlebar.          |
| `ShowFPS` | `bool, string` | Show the Frames Per Second using the function specified     |
|           |                | Available functions: `titlebar`                             |
| `addvar`  | `string`       | Adds a global variable. Syntax: `"{type} {name} [= {val}]"` |