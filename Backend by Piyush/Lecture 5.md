# File Handling in NodeJS

For working with files we need a package called `fs` 
We cant interact with files in normal javaScript , but here NodeJS provides us fs package .

```js
const fs = require("fs");

// Sync
// fs.writeFileSync("./test.txt", "Hello World");

// Async
// fs.writeFile("./test.txt", "Hello World Async", (err) => {
//     if (err) {
//         console.log(err);
//     }
// });

/*
The only syntax difference is that async methods take a callback function,
while sync methods don't because they wait until the operation finishes.

"utf-8" tells Node.js to decode the file's bytes into a human-readable text
string instead of returning a Buffer.
*/

// Synchronous methods return the result directly.
const result = fs.readFileSync("./contacts.txt", "utf-8");
console.log(result);

// Asynchronous methods provide the result through a callback.
fs.readFile("./contacts.txt", "utf-8", (err, result) => {
    if (err) {
        console.log("Error", err);
    } else {
        console.log(result);
    }
});

/*
Asynchronous methods cannot store the result directly in a variable because
they return immediately. The result becomes available later through the callback.
The reason behind this will be understood after learning Node.js architecture.
*/

// Appends text to the end of the file (creates the file if it doesn't exist).
fs.appendFileSync("./contacts.txt", `${Date.now()} Hey There\n`);

// Copies contacts.txt to a new file named copy.txt.
fs.cpSync("./contacts.txt", "./copy.txt");

// Deletes the specified file permanently.
fs.unlinkSync("./copy.txt");

// Returns metadata (information) about the file such as size, timestamps, and type.
console.log(fs.statSync("./contacts.txt"));

const stats = fs.statSync("./contacts.txt");

console.log(stats.size);          // Size of the file in bytes
console.log(stats.isFile());      // true if it is a file
console.log(stats.isDirectory()); // true if it is a directory

// Creates the directory. 'recursive: true' creates all missing parent folders automatically.
fs.mkdirSync("my-docss/a/b", { recursive: true });
```