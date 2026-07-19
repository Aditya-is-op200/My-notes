# Hello World

Create a folder, create a `hello.js` file in it, then write:

```javascript
console.log("Hello, World!");
```

Open the terminal, make sure you are in the **same folder** as the one you created, then run:

```bash
node hello.js
```

It gives:

```text
Hello, World!
```

Even if you run:

```bash
node hello
```

it still works because **Node.js automatically looks for the `.js` extension** if it is omitted.

---

```javascript
console.log("Hello, World!");

console.log(window)
console.log(alert("Hey there!"))
```

Both don't execute in the terminal but do in the browser console.

So actually what happened is that **Chrome's V8 engine wasn't directly embedded with C++ alone**. All the **DOM** or **`window`** related objects are **provided by the browser environment**, which is why they work in the browser console but not in a **Node.js terminal**.

In **Node.js**, there is **no `window` or `alert` object** because it is a **server-side environment** and does not have access to the **DOM** or **browser-specific APIs**. Only the **core functionality of JavaScript** is present.

This is why when you run the code in a **Node.js terminal**, you get an error saying that **`window`** or **`alert`** is **not defined**.

---

# `npm init`

Whenever we start a project, we do:

```bash
npm init
```

Every time we make a new project, it asks for multiple details like:

- Package name
- Version
- Description
- Entry point *(generally keep it as `hello.js`)*
- Test command
- Git repository
- Keywords
- Author
- License

After filling them, it creates a **`package.json`** file, which is a **configuration file**.

It contains all the **metadata** about the project, including:

- Dependencies
- Scripts
- Version
- Entry point
- Project information
- Other configurations

This file is **essential** for managing the project and its dependencies.

> **We can make it manually too, but doing `npm init` is the easier and standard way.**

---

# Scripts in `package.json`

For example:

```json
{
  "scripts": {
    "start": "node Hello.js"
  }
}
```

So if you do:

```bash
npm start
```

in the terminal, it will run the files written inside the **`start`** script.