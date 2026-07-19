# Returning values in forEach 

```javascript
const coding = ["js", "ruby", "java", "python", "cpp"]

const values = coding.forEach((item) => {
    return item
})

console.log(values);
```

### Concise Explanation

- `forEach()` is used to **iterate (loop through)** an array.
    
- Even if you write `return item` inside `forEach()`, it **does not return anything to the outside variable**.
    
==- `forEach()` **always returns `undefined`**.==
    
- Therefore, `values` becomes `undefined`.
    

### Output

```javascript
undefined
```

### Why?

The `return item` only returns from the callback function, not from `forEach()` itself.

```javascript
coding.forEach((item) => {
    return item;   // returns to callback only
});
```

Think of it like:

```javascript
function forEach() {
    // loops through items
    return undefined;
}
```

Exactly. Hitesh is showing one of the most important differences in arrow functions.

### ✅ Filter

```javascript
const newNums = myNums.filter((num) => num > 4)
```

Because there are **no curly braces `{}`**.

JavaScript does an **implicit return**:

```javascript
(num) => num > 4
```

is treated as:

```javascript
(num) => {
    return num > 4
}
```

---

### ✅ This also works

```javascript
const newNums = myNums.filter((num) => {
    return num > 4
})
```

Because when you open a scope with `{ }`, JavaScript expects you to explicitly tell it what to return.

---

### ❌ This fails

```javascript
const newNums = myNums.filter((num) => {
    num > 4
})
```

Output:

```javascript
[]
```

Why?

For every element:
returns:

```javascript
undefined
```

because there is no `return`.

Result:

```javascript
[]
```

---

## Rule to Remember

```javascript
// No braces => automatic return

(num) => num > 4


// Braces opened => write return

(num) => {
    return num > 4
}
```

### One-liner for notes

```javascript
// Arrow function:
// () => expression      => implicit return
// () => { expression }  => explicit return required
```

This is not specific to `filter()`. The same rule applies to `map()`, `reduce()`, `find()`, and any arrow function.

----
# Using forEach without using Filter

```js
const newNums = []

myNums.forEach((num) => {
    if (num > 4) {
        newNums.push(num)
    }
})

console.log(newNums)
```
---
# Practise on Filter 

```js
const books = [
    {
        title: 'Book One',
        genre: 'Fiction',
        publish: 1981,
        edition: 2004
    },
    {
        title: 'Book Two',
        genre: 'Non-Fiction',
        publish: 1992,
        edition: 2008
    },
    {
        title: 'Book Three',
        genre: 'History',
        publish: 1999,
        edition: 2007
    },
    {
        title: 'Book Four',
        genre: 'Non-Fiction',
        publish: 1989,
        edition: 2010
    },
    {
        title: 'Book Five',
        genre: 'Science',
        publish: 2009,
        edition: 2014
    },
    {
        title: 'Book Six',
        genre: 'Fiction',
        publish: 1987,
        edition: 2010
    },
    {
        title: 'Book Seven',
        genre: 'History',
        publish: 1986,
        edition: 1996
    },
    {
        title: 'Book Eight',
        genre: 'Science',
        publish: 2011,
        edition: 2016
    },
    {
        title: 'Book Nine',
        genre: 'Non-Fiction',
        publish: 1981,
        edition: 1989
    }
]
```

```js
let userBooks = books.filter(
    (bk) => bk.genre === "History"
)

userBooks = books.filter((bk) => {
    return bk.publish >= 1995 &&
           bk.genre === "History"
})

console.log(userBooks)
```

---

# `map()` Theory (JavaScript)

## What is `map()`?

`map()` is an array method that:

- Iterates through every element of an array.
- Performs some operation on each element.
- Returns a **new array** containing the transformed values.
- Does **not modify** the original array.

```JS
const newNums = myNums
    .map((num) => num * 10)
    .map((num) => {
        return num + 1
    })
    .filter((num) => num >= 40)

console.log(newNums)
```

### Scenario
```js
let nums = [1, 2, 3, 4, 5]

nums.map((num) => num * 10)

console.log(nums)
```

Output:

```
[1, 2, 3, 4, 5]
```

### Why?

`map()` does **not modify** the original array.

It creates a **new array** and returns it.

Internally:

```
nums.map((num) => num * 10)
```

creates:

```
[10, 20, 30, 40, 50]
```

but since you didn't store it anywhere, that new array is discarded.

**Rule to remember:**

- `forEach()` → perform actions (printing, updating, API calls, etc.)
    
- `map()` → create and return a new array.

---

---
# REDUCE()

```javascript
const array1 = [1, 2, 3, 4];

// 0 + 1 + 2 + 3 + 4

const initialValue = 0;

const sumWithInitial = array1.reduce(
    (accumulator, currentValue) =>
        accumulator + currentValue,
    initialValue
);

console.log(sumWithInitial);

// Output: 10
```


## `reduce()` Theory

`reduce()` is an array method used to **reduce an entire array into a single value**.

That single value can be:

- Sum
    
- Product
    
- Maximum
    
- Minimum
    
- Object
    
- Array
    
- String
    

## Syntax

```javascript
array.reduce((accumulator, currentValue) => {
    return updatedAccumulator;
}, initialValue);
```

## Parameters

```javascript
(accumulator, currentValue)
```

### accumulator (acc)

Stores the running result.

### currentValue

Current element being processed.

### initialValue

Starting value of accumulator.

## Example 1: Sum of Array

```javascript
const nums = [1, 2, 3, 4];

const total = nums.reduce(
    (acc, curr) => acc + curr,
    0
);

console.log(total);
```

Output:

```javascript
10
```
## Dry Run

Array:

```javascript
[1,2,3,4]
```

Initial Value:

```javascript
acc = 0
```

### Iteration 1

```javascript
acc = 0 + 1 = 1
```

### Iteration 2

```javascript
acc = 1 + 2 = 3
```

### Iteration 3

```javascript
acc = 3 + 3 = 6
```

### Iteration 4

```javascript
acc = 6 + 4 = 10
```

Final:

```javascript
10
```

## Visualization

```javascript
[1,2,3,4]

acc = 0

0 + 1 = 1
1 + 2 = 3
3 + 3 = 6
6 + 4 = 10

Result = 10
```

## Example 2: Product

```javascript
const nums = [1,2,3,4];

const product = nums.reduce(
    (acc, curr) => acc * curr,
    1
);

console.log(product);
```

Output:

```javascript
24
```

## Example 3: Largest Number

```javascript
const nums = [10,5,20,8];

const largest = nums.reduce(
    (acc, curr) => {
        return curr > acc ? curr : acc;
    },
    nums[0]
);

console.log(largest);
```

Output:

```javascript
20
```

## Example 4: Shopping Cart

```javascript
const cart = [
    { item: "Book", price: 100 },
    { item: "Pen", price: 20 },
    { item: "Bag", price: 500 }
];

const totalPrice = cart.reduce(
    (acc, item) => acc + item.price,
    0
);

console.log(totalPrice);
```

Output:

```javascript
620
```

## Why is it called Reduce?

Because it takes:

```javascript
[1,2,3,4]
```

and reduces it into:

```javascript
10
```

Many values → One value

## map vs filter vs reduce

|Method|Returns|
|---|---|
|map()|New transformed array|
|filter()|New filtered array|
|reduce()|Single value|


### map()

```javascript
[1,2,3].map(num => num * 10)
```

Output:

```javascript
[10,20,30]
```

### filter()

```javascript
[1,2,3,4].filter(num => num > 2)
```

Output:

```javascript
[3,4]
```

### reduce()

```javascript
[1,2,3,4].reduce((acc,curr)=>acc+curr,0)
```

Output:

```javascript
10
```

## Important Notes

### With Initial Value

```javascript
const total = nums.reduce(
    (acc,curr)=>acc+curr,
    0
);
```

Recommended.

### Without Initial Value

```javascript
const total = nums.reduce(
    (acc,curr)=>acc+curr
);
```

JavaScript uses first element as accumulator.

For:

```javascript
[1,2,3,4]
```

It starts as:

```javascript
acc = 1
curr = 2
```

Not recommended for beginners.

## One-Liners for Notes

```javascript
// reduce() converts an array into a single value
```

```javascript
// accumulator stores running result
```

```javascript
// currentValue is current element
```

```javascript
// initialValue is accumulator's starting value
```

```javascript
// reduce() is commonly used for sums and totals
```

```javascript
// Always prefer providing an initial value
```

---

## Memory Trick

```javascript
map    -> Modify
filter -> Select
reduce -> Combine
```

```javascript
map    => Array -> Array
filter => Array -> Array
reduce => Array -> Single Value
```

### Shortcut Formula

```javascript
reduce(
    (acc, curr) => updatedAcc,
    initialValue
)
```

Think:

```javascript
acc = running answer
curr = current item
```

This mindset makes almost every `reduce()` problem easier to understand.
