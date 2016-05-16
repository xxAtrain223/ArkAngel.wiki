The console uses [AngelScript](http://www.angelcode.com/angelscript/), a c++ style scripting language.

These are the available console commands.

| Command                  | Parameters     | Return Type | Description                                                 |
| ---------                | -------------- | ----------- | ----------------------------------------------------------- |
| `print`                  | `bool`         | void        | Prints `0` for false, `1` for true.                         |
| `print`                  | `int`          | void        | Prints the integer.                                         |
| `print`                  | `double`       | void        | Prints the decimal number.                                  |
| `print`                  | `string`       | void        | Prints the string.                                          |
| `ShowFPS`                | `bool`         | void        | Show the Frames Per Second in the window titlebar.          |
| `ShowFPS`                | `bool, string` | void        | Show the Frames Per Second using the function specified     |
|                          |                |             | Available functions: `titlebar`                             |
| `addvar`                 | `string`       | void        | Adds a global variable. Syntax: `"{type} {name} [= {val}]"` |
| `isKeyDown`              | `string`       | bool        | True if the key is down this frame.                         |
| `isKeyUp`                | `string`       | bool        | True if the key is up this frame.                           |
| `wasKeyPressed`          | `string`       | bool        | True if the key was up last frame and down this frame.      |
| `wasKeyReleased`         | `string`       | bool        | True if the key was down last frame and up this frame.      |
|                          |                |             | The Keys are from [SFML](http://www.sfml-dev.org/documentation/2.3/classsf_1_1Keyboard.php#acb4cacd7cc5802dec45724cf3314a142). |
| `isMouseButtonDown`      | `string`       | bool        | True if the MB (MouseButton) is down this frame.            |
| `isMouseButtonUp`        | `string`       | bool        | True if the MB is up this frame.                            |
| `wasMouseButtonPressed`  | `string`       | bool        | True if the MB was up last frame and down this frame.       |
| `wasMouseButtonReleased` | `string`       | bool        | True if the MB was down last frame and up this frame.       |
|                          |                |             | The MouseButtons are from [SFML](http://www.sfml-dev.org/documentation/2.3/classsf_1_1Mouse.php#a4fb128be433f9aafe66bc0c605daaa90). |