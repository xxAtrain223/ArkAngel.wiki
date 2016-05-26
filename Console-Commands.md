The console uses [AngelScript](http://www.angelcode.com/angelscript/), a c++ style scripting language.

These are the available console commands.

| Command                  | Parameters                           | Return Type   | Description                                                                                  |
| ------------------------ | ------------------------------------ | ------------- | -------------------------------------------------------------------------------------------- |
| **Engine Functions**     |                                      |               |                                                                                              |
| `print`                  | `bool b`                             | `void`        | Prints `0` for false, `1` for true.                                                          |
| `print`                  | `int i`                              | `void`        | Prints the integer.                                                                          |
| `print`                  | `double d`                           | `void`        | Prints the decimal number.                                                                   |
| `print`                  | `string s`                           | `void`        | Prints the string.                                                                           |
| `ShowFPS`                | `bool show`                          | `void`        | Show the Frames Per Second in the window titlebar.                                           |
| `ShowFPS`                | `bool show, string function`         | `void`        | Show the Frames Per Second using the function specified                                      |
|                          |                                      |               | Available functions: `titlebar`                                                              |
| `addvar`                 | `string varStr`                      | `void`        | Adds a global variable. Syntax: `"{type} {name} [= {val}]"`                                  |
| `isKeyDown`              | `string key`                         | `bool`        | True if the key is down this frame.                                                          |
| `isKeyUp`                | `string key`                         | `bool`        | True if the key is up this frame.                                                            |
| `wasKeyPressed`          | `string key`                         | `bool`        | True if the key was up last frame and down this frame.                                       |
| `wasKeyReleased`         | `string key`                         | `bool`        | True if the key was down last frame and up this frame.                                       |
|                          |                                      |               | The Keys are from [SFML](http://www.sfml-dev.org/documentation/2.3/classsf_1_1Keyboard.php#acb4cacd7cc5802dec45724cf3314a142). |
| `isMouseButtonDown`      | `string btn`                         | `bool`        | True if the btn (MouseButton) is down this frame.                                             |
| `isMouseButtonUp`        | `string btn`                         | `bool`        | True if the btn is up this frame.                                                             |
| `wasMouseButtonPressed`  | `string btn`                         | `bool`        | True if the btn was up last frame and down this frame.                                        |
| `wasMouseButtonReleased` | `string btn`                         | `bool`        | True if the btn was down last frame and up this frame.                                        |
|                          |                                      |               | The MouseButtons are from [SFML](http://www.sfml-dev.org/documentation/2.3/classsf_1_1Mouse.php#a4fb128be433f9aafe66bc0c605daaa90). |
| **Script Sandbox**       |                                      |               |                                                                                              |
| `executeScript`          | `string filename`                    | `void`        | Execute the script in the console module.                                                    |
| `executeScript`          | `string filename, string moduleName` | `void`        | Execute the script in the module given.                                                      |
| `startNewModule`         | `string moduleName`                  | `void`        | Start a new module for script sections to be added to.                                       |
| `addSection`             | `string filename`                    | `void`        | Add a script to the current module as a section.                                             |
| `buildModule`            | ``                                   | `void`        | Build the current module.                                                                    |
| `defineWord`             | `string word`                        | `void`        | Define a preproccessor word.                                                                 |
| `removeModule`           | `string moduleName`                  | `void`        | Remove the module from the engine.                                                           |
| `addScriptAsModule`      | `string filename`                    | `string`      | Starts a new module, adds the script, builds the module, and returns the module name. Module name is based off of the filename, i.e. `scripts/ModuleTest.as` becomes `ModuleTest`. |