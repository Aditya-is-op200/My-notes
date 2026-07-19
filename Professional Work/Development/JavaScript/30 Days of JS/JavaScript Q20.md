If you mean **IIFE (Immediately Invoked Function Expression)** in JavaScript, the syntax looks like this:
;(function)();

```js
(function () {
  console.log("Hello");
})();
```

or using an arrow function:

```js
(() => {
  console.log("Hello");
})();
```

### Why do some people write `;` before it?

You'll often see:

```js
;(() => {
  console.log("Hello");
})();
```

The **leading semicolon** is a safety measure because JavaScript automatically inserts semicolons (ASI). If the previous line didn't end with a semicolon, the parser might incorrectly treat the IIFE as part of the previous expression.

Example:

```js
const x = 10
(() => {
  console.log("Hello");
})();
```

JavaScript may interpret this like:

```js
const x = 10(() => {})();
```

which causes an error.

Writing:

```js
const x = 10
;(() => {
  console.log("Hello");
})();
```

ensures the IIFE starts as a new statement.

### The `()()` breakdown

```js
(function () {
  console.log("Hi");
})();
```

- First `()` → wraps the function so it's treated as an **expression**.
    
- Second `()` → **immediately calls** that function.
    

So:

```js
(function () {
  // function body
})(); // invoke immediately
```

This pattern is commonly used to create a private scope and avoid polluting the global namespace.