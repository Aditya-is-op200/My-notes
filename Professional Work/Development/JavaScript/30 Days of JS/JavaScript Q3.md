# Arrow Functions in JavaScript

Arrow functions are a shorter and cleaner way to write functions in JavaScript.

---

# 1. Basic Arrow Function Syntax

```
const f = (a, b) => {
    const sum = a + b;
    return sum;
};

console.log(f(3,4)); // 7
```

Normal version:

```
function f(a,b)
{
   return a+b;
}
```

Both do the same thing.

# 2. Single Line Arrow Function (Implicit Return)
The **implicit return** shortcut only works when the arrow function has a **single expression**.

```
const f = (a,b) => a + b;

console.log(f(3,4)); // 7

```

# 3. Major Differences Between Arrow and Normal Functions

---

# Difference 1 — Shorter Syntax

Normal:

```
function add(a,b){   return a+b;}
```

Arrow:

```
const add = (a,b) => a+b;
```

Arrow functions are cleaner and smaller.

# Difference 2 — No Hoisting

## Normal Function

```
hello();

function hello(){
   console.log("Hi");
}
```

Works because normal functions are hoisted.

---

## Arrow Function

```
hello();

const hello = () => {
   console.log("Hi");
}
```

This gives error: Cannot access before initialization.

-------------------------------------------------------------------------
# Difference 3 — No Own `this`

This is advanced but important.

Normal functions create their own:

- `this`
- `arguments`

Arrow functions do not.

They inherit from surrounding scope.

```
const obj = {
   name: "Aditya",

   normal: function() {
      console.log(this.name);
   },

   arrow: () => {
      console.log(this.name);
   }
};

obj.normal();
obj.arrow();
```

# Output

```
Aditya
undefined
```

Why?

Because arrow functions don't get their own `this`.

-------------------------------------------------------------------------

### OUT OF CONTEXT DOUBT->

  #### Immediately Invoked Arrow Function (IIFE)

You can directly execute it:

```
console.log(((a,b) => {
      return a+b;
         })(3,4));
```
Similarly we can do it for Normal Functions as well.
```
console.log(
   (function(a,b){
      return a+b;
   })(3,4)
);
```