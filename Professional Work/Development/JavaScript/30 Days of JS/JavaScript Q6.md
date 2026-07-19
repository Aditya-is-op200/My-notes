# Equality & Inequality Operators 
```
const PI = "3.14";

console.log("==  :", PI == 3.14);
console.log("=== :", PI === 3.14);

console.log("!=  :", PI != 3.14);
console.log("!== :", PI !== 3.14);
```

---

# Output

```
==  : true
=== : false
!=  : false
!== : true
```
![[Pasted image 20260520235351.png]]

---

# ERROR HANDLING 

```javascript
// Error = An object that is created to represent a problem that occurs
//          Often with user input or establishing a connection

// try { } = Encloses code that might potentially cause an error
// catch { } = Catches and handles any thrown errors from try { }
// finally { } = (optional) Always executes.
//               Used mostly for clean up
//               ex. close files, close connections, release resources

try {

    console.log("Hello");

    // NETWORK ERRORS
    // PROMISE REJECTION
    // SECURITY ERRORS

}
catch(error){

    // console.error() → Shows error in RED with stack trace
    console.error(error);

    // console.log() → Prints normal message/output
    console.log(error);

}
finally{

    // CLOSE FILES
    // CLOSE CONNECTIONS
    // RELEASE RESOURCES

    console.log("This always executes");

}

console.log("You have reached the end!");
```

### Output (No Error Case)

```bash
Hello
This always executes
You have reached the end!
```

---

### Example With Error

```javascript
try {

    console.log(x); // x is not defined

}
catch(error){

    // Error message shown in red
    console.error(error);

    // Same error shown as normal log
    console.log(error);

}
finally{

    console.log("This always executes");

}
```

### Output

```bash
ReferenceError: x is not defined   // from console.error()
ReferenceError: x is not defined   // from console.log()
This always executes
```

```javascript
// Difference:
// console.error() -> Displays errors in red and treated as an error
// console.log()   -> Displays normal output/message
```


---
# `throw new Error()`

```javascript
throw new Error("message");
```

---

# Definition

### `Error`

- A built-in JavaScript object used to create an error.
    

### `new Error()`

- Creates a custom error object with a message.
    

### `throw`

- Manually stops the normal flow of the program.
    
- Sends the error to the nearest `catch` block.
    

---

# What happens when `throw new Error()` executes?

If `throw new Error()` runs inside a `try` block:

1. The current code immediately stops.
    
2. Control jumps directly to the `catch(error)` block.
    
3. Remaining code inside `try` will NOT execute.
    
4. After `catch`, the program continues normally.
    

---

# Full Code

```javascript
try{

    const dividend = Number(window.prompt("Enter a dividend: "));
    const divisor = Number(window.prompt("Enter a divisor: "));

    // Check division by zero
    if(divisor == 0){

        throw new Error("You can't divide by zero!");

    }

    // Check if input is not a number
    if(isNaN(dividend) || isNaN(divisor)){

        throw new Error("Values must be a number");

    }

    const result = dividend / divisor;

    console.log(result);

}
catch(error){

    // Displays error in red
    console.error(error);

    // Displays same error as normal text
    console.log(error);

}

console.log("You have reached the end!");
```

---

## Importance of throw new error message ->
```javascript
function withdraw(balance, amount) {
    if (amount > balance) {
        throw new Error("Insufficient balance");
    }
}

try {
    withdraw(1000, 2000);
} catch (error) {
    console.log(error.message);
}
```

### Output

```bash
Insufficient balance
```

**Why write the message?**

Without it:

```javascript
throw new Error();
```

Output:

```bash
Error
```

With it:

```javascript
throw new Error("Insufficient balance");
```

Output:

```bash
Insufficient balance
```

The message tells **what went wrong**. Without it, the error is much less useful.
Like if no message will be printed in the console.log(error) ,
It is because it is not a predefined error statement that is there in js hence useful here .

---

# Example 1 → Valid Input

## Input

```bash
Dividend = 10
Divisor = 2
```

## Output

```bash
5
You have reached the end!
```

---

# Example 2 → Division By Zero

## Input

```bash
Dividend = 10
Divisor = 0
```

## Output

```bash
Error: You can't divide by zero!
Error: You can't divide by zero!

You have reached the end!
```

---

# Example 3 → Invalid Input

## Input

```bash
Dividend = abc
Divisor = 5
```

## Output

```bash
Error: Values must be a number
Error: Values must be a number

You have reached the end!
```

---

# Important Flow

```javascript
if(divisor == 0){

    throw new Error("You can't divide by zero!");

    console.log("Hello"); // ❌ This will NEVER execute

}
```

---

# Why?

Because once `throw` runs:

- The `try` block stops immediately.
    
- JavaScript jumps directly to `catch(error)`.
    

---

# Why Is The Error Printing 2 Times?

Because YOU printed the same error TWO TIMES manually.

These 2 lines are both executing inside `catch(error)`:

```javascript
console.error(error);
console.log(error);
```

So when this runs:

```javascript
throw new Error("Values must be a number");
```

JavaScript jumps to:

```javascript
catch(error){

    console.error(error); // 1st print
    console.log(error);   // 2nd print

}
```

---

# What Each One Prints

## 1️⃣ `console.error(error)`

```bash
Error: Values must be a number
```

- Printed as an actual error
    
- Usually shown in RED
    
- Includes stack trace/location
    

---

## 2️⃣ `console.log(error)`

```bash
Error: Values must be a number
```

- Printed as normal text
    
- Not treated as an actual error
    

---

# So BOTH Are Executing

```javascript
catch(error){

    console.error(error); // Executes
    console.log(error);   // Executes

}
```

That is why the message appears 2 times.

---

# If You Want Only ONE Error Message

Use only one of them:

```javascript
catch(error){

    console.error(error);

}
```

OR

```javascript
catch(error){

    console.log(error);

}
```

---

# `"You can't divide by zero!"` IS Printing

Notice this line:

```javascript
throw new Error("You can't divide by zero!");
```

`throw new Error()` does NOT print only the message.

It creates a full Error object like this:

```bash
Error: You can't divide by zero!
```

So this part:

```bash
Error:
```

is automatically added by JavaScript because it is an Error object.

---

# What Actually Happens

```javascript
throw new Error("You can't divide by zero!");
```

creates:

```javascript
Error {
   message: "You can't divide by zero!"
}
```

Then this executes:

```javascript
console.error(error);
```

which prints the ENTIRE error object:

```bash
Error: You can't divide by zero!
```

---

# If You Want ONLY The Message

Use:

```javascript
console.log(error.message);
```

OR

```javascript
console.error(error.message);
```

---

# Example

```javascript
catch(error){

    console.log(error.message);

}
```

## Output

```bash
You can't divide by zero!
```

---

# Difference Between `error` and `error.message`

## 1️⃣ `console.log(error)`

```javascript
console.log(error);
```

### Output

```bash
Error: You can't divide by zero!
```

Because it prints the whole Error object.

---

## 2️⃣ `console.log(error.message)`

```javascript
console.log(error.message);
```

### Output

```bash
You can't divide by zero!
```

Because it prints only the message inside the Error object.