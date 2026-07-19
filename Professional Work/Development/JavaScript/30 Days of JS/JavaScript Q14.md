Call and this Explaination
![[Pasted image 20260526123019.png]]

![[Pasted image 20260526124807.png]]

```text
call() is a method in JavaScript used to invoke a function immediately while explicitly specifying what `this` should refer to.

It allows one function to borrow the context (`this`) of another object or function.
```

### Short Interview Version

```text
call() executes a function immediately and lets us manually set the value of `this`.
```

### Example

```js
SetUsername.call(this, username)
```

Meaning:

```text
Execute SetUsername
and make its `this`
point to the current object.
```


# Note the difference ->

```js
function SetUsername(username){
    // complex DB calls

    this.username = username

    console.log("called");
}

function createUser(username, email, password){

    // function call ho raha hai
    // BUT ye nahi pata chal raha ki
    // SetUsername ke andar THIS kisko point kar raha hai

    SetUsername(username)

    this.email = email
    this.password = password
}

const chai = new createUser("chai", "chai@fb.com", "123")

console.log(chai);
```

### Interview Explanation

```text
Here the SetUsername function is getting executed successfully,
but the problem is that its execution context has its own `this`.

When we simply do:

SetUsername(username)

the function call happens, but we lose the reference of the current object.

So `this.username = username`
does not reliably attach the username to the object being created inside createUser.

That is why the final object does not contain the username property properly.

To explicitly bind the current object's `this`,
we use:

SetUsername.call(this, username)

This ensures that SetUsername uses the same `this`
as the createUser constructor function.
```

# In detail Explanation->

# `call()` in JavaScript — Complete Theory

## Code

```js
function SetUsername(username){

    // complex DB calls
    this.username = username

    console.log("called");
}

function createUser(username, email, password){

    SetUsername.call(this, username)

    this.email = email
    this.password = password
}

const chai = new createUser("chai", "chai@fb.com", "123")

console.log(chai);
```

---

# Main Concept

Yaha main topic hai:

# `call()`

---

# Problem Without `call()`

Suppose:

```js
function SetUsername(username){
    this.username = username
}

function createUser(username, email, password){

    SetUsername(username)

    this.email = email
    this.password = password
}
```

Tum sochoge:

> "SetUsername() call kiya hai to username bhi set ho jana chahiye"

BUT ❌ nahi hoga properly.

---

# Why?

Because:

```js
SetUsername(username)
```

normal function call hai.

To us function ka apna alag execution context banega.

Uska `this` alag hoga.

---

# Very Important Understanding

## Jab ye line chalegi:

```js
const chai = new createUser(...)
```

Then internally:

```text
this = newly created object
```

inside `createUser`.

---

But:

```js
SetUsername(username)
```

ke andar jo `this` hai,  
wo automatically `createUser` wale object ko point nahi karega.

Isliye:

```js
this.username = username
```

wrong jagah pe set ho sakta hai.

---

# Solution → `call()`

```js
SetUsername.call(this, username)
```

---

# What `call()` Does

`call()` allows us to:

# manually control `this`

---

# Syntax

```js
functionName.call(thisValue, arg1, arg2)
```

---

# Here

```js
SetUsername.call(this, username)
```

means:

```text
SetUsername execute karo
aur uske andar THIS ko
current createUser wale THIS se bind karo
```

---

# Simple Hindi Meaning

```text
"SetUsername, tu apna this mat bana.
Mera wala this use kar."
```

🔥

---

# Flow of Execution

## Step 1

```js
const chai = new createUser(...)
```

`new` keyword:

- new object create karta hai
    
- `this` ko us object pe point karta hai
    

Suppose internally:

```js
this = {}
```

---

# Step 2

Inside `createUser`

```js
SetUsername.call(this, username)
```

Now:

```text
SetUsername ka this
=
createUser ka this
```

So:

```js
this.username = username
```

actually becomes:

```js
chai.username = "chai"
```

✅ Correct object me save hua.

---

# Then

```js
this.email = email
this.password = password
```

same object me add hote jayenge.

Final object:

```js
{
   username: "chai",
   email: "chai@fb.com",
   password: "123"
}
```

---

# Output

```js
createUser {
   username: 'chai',
   email: 'chai@fb.com',
   password: '123'
}
```

---

# Why `"called"` Prints

Because:

```js
console.log("called");
```

inside `SetUsername` execute hua.

Matlab function properly invoke hua.

---

# SUPER IMPORTANT LINE ⭐

## `call()` function ko immediately execute karta hai

AND  
allows us to manually set `this`.

---

# Real Life Analogy 😄

Suppose:

```text
createUser = boss
SetUsername = helper
```

Boss bol raha:

```text
"Helper, kaam tu kar,
but mera desk use kar."
```

Desk = `this`

😂

---

# Difference Between Normal Call vs call()

## Normal

```js
SetUsername(username)
```

`this` lost ❌

---

## Using call

```js
SetUsername.call(this, username)
```

`this` preserved ✅

---

# Final Core Understanding

## `call()`

Used when:

- we want to borrow another function
    
- but keep current object's `this`
    

---

# One-Line Definition

```text
call() executes a function immediately and explicitly sets what `this` should refer to.
```