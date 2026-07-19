# Lexical Scoping

**Lexical Scoping** means that a function can access variables based on **where it is written (defined)** in the code, not where it is called.

```javascript
function outer() {
    let username = "hitesh";
    console.log("OUTER", secret);

    function inner() {
        let secret = "my123";
        console.log("inner", username);
    }

    function innerTwo() {
        console.log("innerTwo", username);
        console.log(secret);
    }

    inner();
    innerTwo();
}

outer();
```

### Concept Shown

- `inner()` can access `username` from `outer()` because of **lexical scoping**.
    
- `outer()` cannot access `secret` because `secret` is declared inside `inner()`.
    
- `innerTwo()` also cannot access `secret` because sibling functions cannot access each other's local variables.
    

This code will throw:

```javascript
ReferenceError: secret is not defined
```

at:

```javascript
console.log("OUTER", secret);
```

because `secret` exists only inside `inner()`.

---
# Where can outer and inner functions be called .
### 1. Can `outer()` be called outside?

✅ **Yes**, if it is defined in the global scope.

```javascript
function outer() {
    console.log("Outer");
}

outer(); // Works
```

---

### 2. Can `inner()` be called outside `outer()`?

❌ **No**, because `inner()` exists only inside `outer()`.

```javascript
function outer() {
    function inner() {
        console.log("Inner");
    }
}

inner(); // Error
```

Output:

```javascript
ReferenceError: inner is not defined
```

---

### 3. Can `inner()` be called from inside `outer()`?

✅ Yes.

```javascript
function outer() {
    function inner() {
        console.log("Inner");
    }

    inner();
}

outer();
```

Output:

```javascript
Inner
```

---

### 4. What if `outer()` returns `inner()`? (Closure)

```javascript
function outer() {
    function inner() {
        console.log("Inner");
    }

    return inner;
}

const fn = outer();
fn(); // Works
```

Output:

```javascript
Inner
```

Here `inner()` can still be called outside because a reference to it was returned.

### Quick Rule for Viva

- **Outer function** can be called anywhere it is in scope.
    
- **Inner function** cannot be called directly outside its parent function's scope.
    
- **Exception:** If the inner function is returned or assigned somewhere accessible, it can be called later (this is the basis of **closures**).


---
# Closure in JavaScript

## Definition

A **closure** is a feature in JavaScript where an inner function remembers and can access variables from its outer function even after the outer function has finished executing.

In simple words:

> A closure allows a function to “remember” the environment in which it was created.
> ==Jab aap function hi return kardete ho to sirf function return nhi hota to sirf function nhi pura ka pura lexical scope return hota hai . 
 

```js
function createAdder(a) {
    function f(b) {
        const sum = a + b;
        return sum;
    }
    return f;
}

const f = createAdder(3);

console.log(f(4)); // 7
```
## Real World Example->
![[Pasted image 20260602001322.png]]
Yes, this is a classic **closure** example.

### Code from the image

```javascript
function clickHandler(color) {

    return function() {
        document.body.style.backgroundColor = color;
    }
}

document.getElementById('orange').onclick = clickHandler("orange");
document.getElementById('green').onclick = clickHandler("green");
```

---

## Why not write it directly?

You might think:

```javascript
document.getElementById('orange').onclick = clickHandler("orange");
```

calls `clickHandler` immediately. It does!

But `clickHandler("orange")` **returns another function**, and that returned function becomes the click event handler.

So:

```javascript
clickHandler("orange")
```

returns:

```javascript
function() {
    document.body.style.backgroundColor = "orange";
}
```

which is assigned to `.onclick`.

---

## Where is the Closure?

When `clickHandler` finishes executing, normally its local variable `color` should disappear.

But the returned function still needs `color`.

JavaScript creates a **closure**:

```javascript
function clickHandler(color) {
    return function() {
        document.body.style.backgroundColor = color;
    }
}
```

The inner function "remembers" the value of `color` even after `clickHandler` has completed.

---

## What happens step by step?

### For Orange Button

```javascript
clickHandler("orange")
```

1. `color = "orange"`
    
2. Returns inner function
    
3. Inner function remembers `color`
    
4. Assigned to orange button's `onclick`
    

Equivalent to:

```javascript
orangeButton.onclick = function() {
    document.body.style.backgroundColor = "orange";
}
```

---

### For Green Button

```javascript
clickHandler("green")
```

Returns:

```javascript
function() {
    document.body.style.backgroundColor = "green";
}
```

and remembers `"green"`.

---

## Lexical Scoping + Closure

```javascript
function outer() {
    let username = "hitesh";

    return function inner() {
        console.log(username);
    }
}
```

- `inner()` uses variable from parent scope.
    
- Parent function ends.
    
- Variable is still remembered.
    

This remembering behavior is called **Closure**.

---

### Viva Answer

**Closure is a feature in JavaScript where an inner function remembers and can access variables from its outer function even after the outer function has finished executing.**

In your example, the returned click handler remembers the value of `color` (`"orange"` or `"green"`), so clicking the button later still changes the background to the correct color.
# Applications of Closures

## 1. Data Privacy / Private Variables

Closures help protect variables from direct access.

```js
function counter() {    
let count = 0;
return function() {
        count++;
        return count;  
          }
        }
    const c = counter();
    console.log(c()); // 1console.log(c()); // 2
```

Here `count` cannot be accessed directly from outside.

## 2. React Hooks

React internally uses closures in:

- `useState`
- `useEffect`
- event handlers

## 3. Callbacks and Event Handlers

Closures are heavily used in:

- button clicks
- timers
- async functions
- APIs

Example:

```js
function greet(name) {
    return function() {
        console.log("Hello " + name);
    }
}

const msg = greet("Aditya");

msg(); // Hello Aditya
```

