# Types of Functions Seen Before the Closure Part

Based on all the examples we discussed, here are the function types and concepts you encountered.

---

# Highlighted -> Higher-Order Functions

A function that:

- accepts another function  
    OR
- returns another function

is called a:

# Higher-Order Function

---

# 1. Normal Function

A regular named function.

```javascript
function add(a, b) {
    return a + b;
}

console.log(add(3,4));
```

### Features

- Has a name
    
- Can be called directly
    
- Reusable
    

---

# 2. Function Returning a Function

A function can return another function.

```javascript
function createFunction() {
    function f(a, b) {
        return a + b;
    }

    return f;
}

const f = createFunction();

console.log(f(3,4));
```

### Concept

JavaScript treats functions as values.

Functions can:

- be stored in variables
    
- be passed as arguments
    
- be returned from functions
    

This is called a:

# Higher-Order Function

because it returns another function.

---

# 3. Inner Function / Nested Function

A function inside another function.

```javascript
function outer() {

    function inner() {
        console.log("Hello");
    }

    inner();
}
```

### Features

- Exists inside another function
    
- Usually used for organization or closures
    

---

# 4. Function Stored in a Variable

Functions can be assigned to variables.

```javascript
const greet = function() {
    console.log("Hello");
}
```

### Features

- Function behaves like data
    
- Can be passed around
    

This is called a:

# Function Expression

---

# 5. Anonymous Function

A function without a name.

```javascript
function() {
   console.log("Hello");
}
```

Usually stored in variables or passed directly.

Example:

```javascript
const x = function() {
   console.log("Hello");
}
```

---

# 6. Closure Function

A function that remembers variables from its outer scope.

```javascript
function createAdder(a) {

    return function(b) {
        return a + b;
    }
}

const add3 = createAdder(3);

console.log(add3(4));
```

### Features

- Remembers outer variables
    
- Preserves memory
    
- Used for private variables and callbacks
    

---

# 7. Function Factory

A function that creates customized functions.

Example:

```javascript
function multiplyBy(x) {

    return function(y) {
        return x * y;
    }
}

const double = multiplyBy(2);

console.log(double(5));
```

Output:

```text
10
```

### Why Factory?

Because it “manufactures” functions.

---

# 8. Immediate Function Call on Returned Function

Calling a returned function instantly.

```javascript
console.log(createFunction()(3,4));
```

### Flow

```text
createFunction()
      ↓
returns function
      ↓
(3,4) immediately calls it
```

---

# Summary Table

|Type|Example|Main Idea|
|---|---|---|
|Normal Function|`function add(){}`|Regular reusable function|
|Nested Function|Function inside function|Inner helper function|
|Higher-Order Function|Returns function|Functions treated as values|
|Function Expression|`const x = function(){}`|Function stored in variable|
|Anonymous Function|`function(){}`|Function without name|
|Closure|Remembers outer variables|Preserves lexical scope|
|Function Factory|Creates specialized functions|Generates functions dynamically|
|Immediate Invocation of Returned Function|`f()()`|Instantly calls returned function|

---

# Most Important Concepts You Learned

```text
1. Functions are values in JavaScript
2. Functions can return functions
3. Inner functions can access outer variables
4. Closures preserve memory
5. JavaScript supports higher-order programming
```