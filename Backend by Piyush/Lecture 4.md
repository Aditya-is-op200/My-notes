Breaking down a big codebase into smaller modules is known as modular programming .

Extra Points Sir ,briefly touched upon:

| Path                 | Meaning                               | Example                          |
| -------------------- | ------------------------------------- | -------------------------------- |
| `./`                 | Current directory                     | `require("./math")`              |
| `../`                | One folder up                         | `require("../config")`           |
| `../../`             | Two folders up                        | `require("../../app")`           |
| `./folder/file`      | File inside current folder            | `require("./utils/helper")`      |
| `.`                  | Current directory                     | `cd .`                           |
| `..`                 | Parent directory                      | `cd ..`                          |
| `__dirname`          | Absolute path of current directory    | `C:\Users\Aditya\project`        |
| `__filename`         | Absolute path of current file         | `C:\Users\Aditya\project\app.js` |
| `require("fs")`      | Built-in module                       | File System module               |
| `require("express")` | Installed package from `node_modules` | Express framework                |
| `require("./math")`  | Local file                            | `math.js` in the same folder     |

If u give a name inside require function it searcehes in the inbuilt libratruty ,ifu do ./ it will do in the current directyotuy