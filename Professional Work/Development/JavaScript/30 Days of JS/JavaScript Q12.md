# Object Literals in JavaScript (Notes)

## What is an Object Literal?

An **object literal** is the basic way of creating objects in JavaScript using `{}`.

Objects are used to store related data and functions together.

```js
const user = {
    username: "Aditya",
    loginCount: 8,
    signedIn: true
}
```

Here, `user` is an object.

---

# Properties and Methods

## Properties

Properties are variables/data stored inside an object.

```js
username: "Aditya"
loginCount: 8
signedIn: true
```

These are called **properties** of the object.

### Example

```js
const user = {
    username: "Aditya",
    age: 21
}
```

- `username` → property
    
- `age` → property
    

---

## Methods

A function inside an object is called a **method**.

```js
getUserDetails: function() {
    console.log("Got details from database")
}
```

`getUserDetails` is a method of the `user` object.

---

# Full Example

```js
const user = {
    username: "Aditya",
    loginCount: 8,
    signedIn: true,

    getUserDetails: function() {
        console.log("Got details from database")
        console.log(`Username: ${this.username}`)
        console.log(this)
    }
}
```

---

# Accessing Object Values

## Accessing Properties

```js
console.log(user.username)
```

Output:

```js
Aditya
```

---

## Accessing Methods

```js
console.log(user.getUserDetails)
```

This only gives the function reference.

To execute/call the function:

```js
console.log(user.getUserDetails())
```

---

# Understanding `this` Keyword

## What is `this`?

`this` refers to the **current context**.

In simple words:

> `this` means "the object which is currently calling the method."

---

## Example

```js
console.log(`Username: ${this.username}`)
```

Inside `getUserDetails`, `this.username` means:

```js
user.username
```

because the method is being called by the `user` object.

---

# Easy Real-Life Understanding of `this`

Think of many students in a class.

All students have:

- name
    
- roll number
    
- marks
    

But when we say:

> "this student's marks"

we are talking about the current student only.

Similarly in JavaScript:

```js
this.username
```

means:

> "username of THIS current object"

---

# `console.log(this)` Inside an Object Method

```js
console.log(this)
```

Inside an object method, it prints the entire current object.

Output:

```js
{
  username: 'Aditya',
  loginCount: 8,
  signedIn: true,
  getUserDetails: [Function]
}
```

---

# Global Context and `this`

## In Browser

```js
console.log(this)
```

In browser global context, `this` refers to the:

```js
Window Object
```

---

## In Node.js

```js
console.log(this)
```

In Node.js, global `this` gives:

```js
{}
```

because Node uses module scope.

So your statement was mostly correct, just needed clarification.

---

# Important Notes

## JavaScript and Classes

JavaScript originally is a **prototype-based language**.

Classes were introduced in **ES6 (ECMAScript 2015)**.

But JavaScript classes are mainly:

> **syntactic sugar** over prototypes.

Meaning:

- classes make code easier to write and understand
    
- internally JavaScript still uses prototypes
    

---

# Object Literal = JavaScript Basic Building Block

Objects are one of the most important parts of JavaScript because almost everything in JS is related to objects.

Examples:

- arrays
    
- functions
    
- dates
    
- promises
    

all are internally objects.

---

# Final Key Points

- `{}` creates an object literal
    
- Data inside object = properties
    
- Functions inside object = methods
    
- `this` refers to current context/object
    
- `this.username` means current object's username
    
- `console.log(this)` inside method prints current object
    
- Global `this` behaves differently in browser and Node.js
    
- JavaScript classes are built on prototypes internally

---
---

# Constructor Functions in JavaScript

## Reference Code

```js
// Constructor function examples

// const promiseOne = new Promise()
// const date = new Date()

// Here, Promise and Date are constructor functions.
// The "new" keyword creates a new object using them.



function User(username, loginCount, isLoggedIn){

    // Left side -> property inside object
    // Right side -> value passed into function

    this.username = username;
    this.loginCount = loginCount;
    this.isLoggedIn = isLoggedIn;

    // return this
    // Usually we do not write this manually.
    // When using "new", JavaScript automatically returns the object.
}



// ---------------- WITHOUT NEW ----------------

const userOne = User("hitesh", 12, true)
const userTwo = User("chai aur code", 13, false)

console.log(userOne) // undefined if return this not written
console.log(userTwo) // defined with overriden values if return this written



// ---------------- WITH NEW ----------------

const userThree = new User("hitesh", 12, true)
const userFour = new User("chai aur code", 13, false)

console.log(userThree)
console.log(userFour)
```

---

# What is a Constructor Function?

A constructor function is a normal JavaScript function used to create multiple objects having the same structure.

It is generally used with the `new` keyword.

---

# Examples of Constructor Functions

```js
const promiseOne = new Promise()
const date = new Date()
```

Here:

- `Promise()` is a constructor function
    
- `Date()` is a constructor function
    

The `new` keyword creates a fresh new object.

---

# Understanding the Function

```js
function User(username, loginCount, isLoggedIn){

    this.username = username;
    this.loginCount = loginCount;
    this.isLoggedIn = isLoggedIn;
}
```

This function is used to create user objects.

---

# Understanding `this`

```js
this.username = username;
```

Left side:

```js
this.username
```

= property inside the object

Right side:

```js
username
```

= value passed into the function

---

# Simple Understanding

If we do:

```js
new User("Aditya", 8, true)
```

Internally it becomes something like:

```js
this.username = "Aditya"
this.loginCount = 8
this.isLoggedIn = true
```

So the object becomes:

```js
{
   username: "Aditya",
   loginCount: 8,
   isLoggedIn: true
}
```

---

# Problem Without `new`

```js
const userOne = User("hitesh", 12, true)
const userTwo = User("chai aur code", 13, false)
```

This is NOT the correct way for constructor functions.

---

# What Does `console.log(userOne)` Give?

```js
console.log(userOne)
```

Output:

```js
undefined
```

---

# Why?

Because the function does not explicitly return anything.

Functions without a `return` statement automatically return:

```js
undefined
```

Also, since we did NOT use the `new` keyword, JavaScript does not automatically return the created object.

And because we also did NOT write:

```js
return this
```

the object is not returned to `userOne`.

So:

```js
const userOne = User("hitesh", 12, true)
```

stores:

```js
undefined
```

inside `userOne`.

---

# Then Where Did the Object Go?

When `new` is NOT used:

```js
this.username = username
```

does not create a separate object for `userOne`.

Instead, in non-strict mode, `this` points to the global object.

So values are stored globally.

---

# Is `userOne` Overwritten by `userTwo`?

Not exactly `userOne` itself.

Correct understanding:

- `userOne` already contains `undefined`
    
- But the global values assigned using `this` get overwritten
    

Example:

```js
const userOne = User("hitesh", 12, true)
const userTwo = User("chai aur code", 13, false)
```

First call sets:

```js
this.username = "hitesh"
```

Second call changes it to:

```js
this.username = "chai aur code"
```

So the previous global value gets overwritten.

That is why using `new` is important.

---

# Using `new`

```js
const userThree = new User("hitesh", 12, true)
const userFour = new User("chai aur code", 13, false)
```

Now JavaScript creates separate independent objects.

So:

- `userThree` is separate
    
- `userFour` is separate
    
- One object does NOT affect the other
    

---

# Output of `console.log(userThree)`

```js
console.log(userThree)
```

Output:

```js
User {
  username: 'hitesh',
  loginCount: 12,
  isLoggedIn: true
}
```

---

# Why Extra Weird Things Do Not Show Now

You mentioned:

> useless extra things are not showing now

Reason:

With `new`, JavaScript creates a clean object instance.

Without `new`, values go into the global object which can create confusing behavior.

---

# About `return this`

You wrote:

```js
// return this
```

Your understanding was close.

Correct explanation:

```js
return this
```

returns the current object.

But when using `new`, JavaScript automatically does this internally.

So this:

```js
function User(username){
   this.username = username
}
```

works almost like:

```js
function User(username){
   this.username = username

   return this
}
```

So normally we do NOT manually write:

```js
return this
```

inside constructor functions.

---

# What Happens Internally When `new` is Used?

When you do:

```js
const user = new User("Aditya", 8, true)
```

JavaScript performs 4 steps internally.

---

# 1. A New Empty Object is Created

```js
{}
```

A fresh empty object is made.

---

# 2. `this` is Connected to That Object

Now `this` points to the new object.

So:

```js
this.username = "Aditya"
```

becomes:

```js
{
   username: "Aditya"
}
```

---

# 3. Prototype Linking Happens

The object gets connected to the constructor's prototype.

This allows inheritance and shared methods.

(You will study prototypes later.)

---

# 4. Object Gets Returned Automatically

Even if you do NOT write:

```js
return this
```

JavaScript automatically returns the new object.

---

# Real-Life Analogy

Constructor function is like a:

> "Machine that creates objects"

Every time you do:

```js
new User()
```

a fresh separate user object is created.

Like a factory making new products every time.

---

# Final Key Points

- Constructor functions create objects
    
- They are generally used with `new`
    
- `this` refers to the current object being created
    
- Without `new`, values can go to global object
    
- Without return, normal functions return `undefined`
    
- `new` automatically returns the object
    
- `userOne` itself is not overwritten, global values are overwritten
    
- `new` creates separate independent object instances
    
- `Promise` and `Date` are built-in constructor functions in JavaScript

---

# Updated Reference Code

```js
function User(username, loginCount, isLoggedIn){

    this.username = username;
    this.loginCount = loginCount;
    this.isLoggedIn = isLoggedIn;

    this.greeting = function(){
        console.log(`Welcome ${this.username}`);
    }

    // return this
    // Not needed when using "new"
}



// ---------------- WITHOUT NEW ----------------

// const userOne = User("hitesh", 12, true)
// const userTwo = User("chai aur code", 13, false)

// console.log(userOne)
// console.log(userTwo)



// ---------------- WITH NEW ----------------

const userThree = new User("hitesh", 12, true)
const userFour = new User("ChaiAurCode", 11, false)

console.log(userThree)
console.log(userFour)

userThree.greeting()
userFour.greeting()
```

---

# Output

```js
User {
  username: 'hitesh',
  loginCount: 12,
  isLoggedIn: true,
  greeting: [Function (anonymous)]
}

User {
  username: 'ChaiAurCode',
  loginCount: 11,
  isLoggedIn: false,
  greeting: [Function (anonymous)]
}
```

---

# Why Does It Show `[Function (anonymous)]`?

Very important concept.

You wrote:

```js
this.greeting = function(){
    console.log(`Welcome ${this.username}`);
}
```

Here the function has NO NAME.

This:

```js
function(){
}
```

is called an:

> Anonymous Function

because it is a function without a name.

---

# Named Function Example

```js
function sayHello(){
    console.log("Hello")
}
```

Here:

```js
sayHello
```

is the function name.

So this is a named function.

---

# Anonymous Function Example

```js
function(){
    console.log("Hello")
}
```

No function name is written.

So JavaScript prints:

```js
[Function (anonymous)]
```

---

# Then Why Can We Still Use `greeting()`?

Because:

```js
this.greeting
```

stores the anonymous function inside the `greeting` property.

Meaning:

```js
greeting ---> function(){...}
```

So now we can do:

```js
userThree.greeting()
```

---

# Easy Real-Life Analogy

Think like this:

```js
const box = function(){}
```

The function itself has no name.

But the variable `box` is storing it.

Similarly:

```js
this.greeting = function(){}
```

The function has no personal name,  
but it is stored inside `greeting`.

---

# How to Avoid `[Function (anonymous)]`

You can give the function a name.

```js
this.greeting = function greeting(){
    console.log(`Welcome ${this.username}`);
}
```

Now console may show:

```js
[Function: greeting]
```

---

# Important Note

Most developers still write:

```js
this.greeting = function(){}
```

because the property name already explains the function.

So anonymous functions inside objects are very common in JavaScript.

---

# Extra Important Understanding

This:

```js
userThree.greeting()
```

works because:

- `userThree` is an object
    
- `greeting` property stores a function
    
- calling `()` executes that function
    

So methods are basically:

> object properties storing functions

---

# Final Key Points

- `function(){}` = anonymous function
    
- Anonymous means function without name
    
- `greeting` property stores that function
    
- `[Function (anonymous)]` is normal
    
- `userThree.greeting()` works because greeting stores a function
    
- Methods in objects are just function-valued properties
    
- Using `new` creates separate independent objects each time