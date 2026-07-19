# How NodeJS Works?

## Architecture 

![[Pasted image 20260710005608.png]]

The flow starts with the client , the client requests to the server , which is working on the nodejs . 
All requests are added to the event queue on the FIFO(first in first out) principal , which is being watched by the event loop constantly waiting for events and picking up requests from the queue one by one . 
It can pickup 2 types of requests ->
1) Blocking operations {Synchronous tasks}
2) Non Blocking operations {Asynchronous tasks}

If the event is a non blocking tasks it picks up the request , executes it and sends back the response . 

Incase of Blocking operations it goes to the thread pool , which is a pool of threads and asks it for a worker/thread and then if available a thread is assigned to it , then they do the task and the thread comes back to the thread pool and returns the result.
![[Pasted image 20260710005851.png]]
![[Pasted image 20260710005925.png]] 

#### Note -> It's generally better to write Non blocking operations , WHY ?
because suppose you have 5 threads and each of them gets occupied one by one and now none of them are free and then at that time a 6th request comes , then it needs to wait for a thread to become free and then suppose a 7th request comes and so on ... So because of this your server will start taking a lot of time , hence the above statement is true.

# Blocking (Synchronous)

```js
const fs = require("fs");

console.log("1");

// Blocking...
const result = fs.readFileSync("contacts.txt", "utf-8");
console.log(result);

console.log("2");
```

### Output

```
1
<contents of contacts.txt>
2
```

### How it works

- `console.log("1")` executes first.
    
- `fs.readFileSync()` starts reading the file.
    
- JavaScript **waits** until the entire file is read.
    
- The file content is stored in `result`.
    
- `console.log(result)` prints the file content.
    
- Finally, `console.log("2")` executes.
    

> `readFileSync()` is **blocking** because the program cannot execute the next line until the file has been completely read.

---

# Non-Blocking (Asynchronous)

```js
const fs = require("fs");

console.log("1");

// Non-Blocking...
fs.readFile("contacts.txt", "utf-8", (err, result) => {
    console.log(result);
});

console.log("2");
```

### Output

```
1
2
<contents of contacts.txt>
```

### How it works

- `console.log("1")` executes.
    
- `fs.readFile()` **starts** reading the file in the background.
    
- It **does not wait** for the file to finish reading.
    
- JavaScript immediately moves to the next line.
    
- `console.log("2")` executes.
    
- When the file reading is complete, the callback function runs and prints the file contents.
    

> `readFile()` is **non-blocking** because JavaScript continues executing the remaining code while the file is being read.

---
```js
const os = require("os");

// Returns an array containing information about each logical CPU core.
console.log(os.cpus().length);
```

### Example Output

```text
8
```

If your computer has 8 logical CPU cores, it prints:

```text
8
```

---

## Thread Pool (libuv)

```js
// Default libuv Thread Pool Size = 4
// Used for async tasks like File System, DNS, Crypto, Compression, etc.

// Maximum Thread Pool Size = 1024 (can be changed using UV_THREADPOOL_SIZE)

// Check the number of logical CPU cores:
const os = require("os");
console.log(os.cpus().length);
```
   
- Recommended thread pool size → **8** (or leave default unless your workload benefits from more threads).
  

> **Note:** Increasing the thread pool doesn't always improve performance. It's mainly useful for workloads heavy on asynchronous file system, crypto, DNS, or compression operations. CPU-intensive JavaScript itself still runs on the main thread unless you use Worker Threads.

---
# Extra content : Common Doubts of the Lecture 
# What is `err`?

```js
fs.readFile("contacts.txt", "utf-8", (err, result) => {
    // ...
});
```

`err` stands for **Error**.

If something goes wrong while reading the file (for example, the file doesn't exist), Node.js passes the error into `err`.

Example:

```js
fs.readFile("abc.txt", "utf-8", (err, result) => {
    console.log(err);
});
```

Output (simplified):

```
Error: ENOENT: no such file or directory, open 'abc.txt'
```

If everything goes well:

```js
console.log(err);
```

Output:

```
null
```

So:

- Success → `err = null`
    
- Failure → `err` contains an Error object
    

---

# What is `result`?

`result` contains the **data read from the file**.

Suppose `contacts.txt` contains:

```
John
Alice
Bob
```

Then:

```js
console.log(result);
```

prints

```
John
Alice
Bob
```

---

# Why are there two parameters (`err`, `result`)?

Node.js follows the **Error-First Callback Pattern**.

The callback signature is always:

```js
(error, data)
```

So:

```js
(err, result) => {
    if (err) {
        console.log(err);
        return;
    }

    console.log(result);
}
```

This is the standard pattern used by many asynchronous Node.js APIs.

---

# Is `err` compulsory?

No. The **name** isn't compulsory, but the **first parameter** is reserved for the error.

These are equivalent:

```js
(err, result) => {}
```

```js
(error, data) => {}
```

```js
(e, res) => {}
```

The names can be anything, but by convention developers use `err` and `result` (or `data`) because they're easy to understand.

---

# Is it `req`?

No. It's **not `req`** in `fs.readFile()`.

The callback parameters are:

```js
(err, result)
```

or

```js
(error, data)
```

`req` is used in **Express.js**, where it stands for the **HTTP request object**:

```js
app.get("/", (req, res) => {
    res.send("Hello");
});
```

Here:

- `req` → Request sent by the client.
    
- `res` → Response sent back by the server.
    

So don't confuse them:

- `fs.readFile()` → `(err, result)`
    
- `Express` → `(req, res)`
    

---

## Quick Comparison

| `readFileSync()`                 | `readFile()`                   |
| -------------------------------- | ------------------------------ |
|  Synchronous                     | Asynchronous                   |
| Blocking                         | Non-blocking                   |
| Waits for file to finish reading | Continues executing other code |
| Returns data directly            | Returns data via callback      |
| No callback                      | Uses callback `(err, result)`  |
| Output: `1 → file content → 2`   | Output: `1 → 2 → file content` |