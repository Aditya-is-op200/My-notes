These are called **Array Methods**. They are functions available on JavaScript arrays.

Here are the most commonly used ones you'll encounter in Node.js, React, and interviews.

|Method|Returns|Purpose|
|---|---|---|
|`.find()`|First matching element|Find one item|
|`.filter()`|Array|Find all matching items|
|`.map()`|Array|Transform each element|
|`.forEach()`|`undefined`|Loop through elements|
|`.reduce()`|Single value|Reduce array to one value|
|`.some()`|Boolean|At least one matches?|
|`.every()`|Boolean|Do all match?|
|`.includes()`|Boolean|Contains a value?|
|`.findIndex()`|Number|Index of first match|
|`.sort()`|Array|Sort elements|
|`.slice()`|Array|Copy a portion|
|`.splice()`|Array|Add/remove elements (modifies original)|
|`.push()`|Number|Add to end|
|`.pop()`|Removed element|Remove from end|
|`.shift()`|Removed element|Remove from beginning|
|`.unshift()`|Number|Add to beginning|
|`.join()`|String|Join array into a string|
|`.concat()`|Array|Merge arrays|
|`.flat()`|Array|Flatten nested arrays|

---

## 1. `.find()`

Returns the **first matching element**.

```
const nums = [1, 2, 3, 4];

const result = nums.find((n) => n > 2);

console.log(result);
```

Output

```
3
```

---

## 2. `.filter()`

Returns **all matching elements**.

```
const nums = [1, 2, 3, 4];

const result = nums.filter((n) => n > 2);

console.log(result);
```

Output

```
[3, 4]
```

---

## 3. `.map()`

Transforms every element.

```
const nums = [1, 2, 3];

const result = nums.map((n) => n * 2);

console.log(result);
```

Output

```
[2, 4, 6]
```

---

## 4. `.forEach()`

Loops over each element.

```
const nums = [1, 2, 3];

nums.forEach((n) => {
    console.log(n);
});
```

Output

```
1
2
3
```

---

## 5. `.reduce()`

Combines everything into one value.

```
const nums = [1, 2, 3, 4];

const sum = nums.reduce((acc, curr) => acc + curr, 0);

console.log(sum);
```

Output

```
10
```

---

## 6. `.some()`

Checks if **at least one** element satisfies the condition.

```
const nums = [1, 2, 3];

console.log(nums.some((n) => n > 2));
```

Output

```
true
```

---

## 7. `.every()`

Checks if **all** elements satisfy the condition.

```
const nums = [2, 4, 6];

console.log(nums.every((n) => n % 2 === 0));
```

Output

```
true
```

---

## 8. `.includes()`

Checks if a value exists.

```
const fruits = ["Apple", "Mango"];

console.log(fruits.includes("Apple"));
```

Output

```
true
```

---

## 9. `.findIndex()`

Returns the index of the first match.

```
const nums = [10, 20, 30];

console.log(nums.findIndex((n) => n === 20));
```

Output

```
1
```

---

## 10. `.sort()`

Sorts an array.

```
const nums = [5, 2, 1];

nums.sort((a, b) => a - b);

console.log(nums);
```

Output

```
[1, 2, 5]
```

---

## 11. `.slice()`

Returns a copy of part of the array.

```
const arr = [1, 2, 3, 4];

console.log(arr.slice(1, 3));
```

Output

```
[2, 3]
```

---

## 12. `.splice()`

Adds/removes elements (changes the original array).

```
const arr = [1, 2, 3];

arr.splice(1, 1);

console.log(arr);
```

Output

```
[1, 3]
```

---

## 13. `.push()`

Adds to the end.

```
const arr = [1, 2];

arr.push(3);
```

Result

```
[1, 2, 3]
```

---

## 14. `.pop()`

Removes the last element.

```
const arr = [1, 2, 3];

arr.pop();
```

Result

```
[1, 2]
```

---

## 15. `.shift()`

Removes the first element.

```
const arr = [1, 2, 3];

arr.shift();
```

Result

```
[2, 3]
```

---

## 16. `.unshift()`

Adds to the beginning.

```
const arr = [2, 3];

arr.unshift(1);
```

Result

```
[1, 2, 3]
```

---

## 17. `.join()`

Joins elements into one string.

```
const arr = ["A", "B", "C"];

console.log(arr.join("-"));
```

Output

```
A-B-C
```

---

## 18. `.concat()`

Merges arrays.

```
const a = [1, 2];
const b = [3, 4];

console.log(a.concat(b));
```

Output

```
[1, 2, 3, 4]
```

---

## 19. `.flat()`

Flattens nested arrays.

```
const arr = [1, [2, 3], [4]];

console.log(arr.flat());
```

Output

```
[1, 2, 3, 4]
```

---

# ⭐ Most Important for MERN/Node.js

If you're following Piyush Garg's Node.js course, prioritize these:

1. `.map()`
2. `.filter()`
3. `.find()`
4. `.forEach()`
5. `.reduce()`
6. `.some()`
7. `.every()`
8. `.findIndex()`
9. `.sort()`
10. `.join()`

These are the array methods you'll use most often in Express, React, MongoDB result processing, and coding interviews.

---

# The function's return value discussion:

The **callback's return value is not stored in the variable**. Instead, it is used by the **method** (`find`, `map`, `filter`, etc.), and **that method's return value** is stored in the variable.

Let's break it down.

---

## Your code

```js
const user = users.find((user) => {
    return user.id === id;
});
```

Think of it like this:

```text
users.find(
    callback
)
      │
      ▼
callback returns true/false for each element
      │
      ▼
.find() decides what to return
      │
      ▼
That return value is stored in `user`
```

---

## Example

```js
const numbers = [10, 20, 30];

const result = numbers.find((num) => {
    return num > 15;
});
```

### Iteration 1

```js
num = 10

return 10 > 15
```

↓

```text
false
```

`.find()` says:

> "Not this one."

---

### Iteration 2

```js
num = 20

return 20 > 15
```

↓

```text
true
```

`.find()` says:

> "Found it!"

It returns:

```js
20
```

So finally:

```js
result = 20;
```

Notice:

The callback returned **`true`**, **not `20`**.

`.find()` converted that `true` into returning the **element** (`20`).

---

# Another example with `.map()`

```js
const nums = [1, 2, 3];

const ans = nums.map((num) => {
    return num * 2;
});
```

The callback returns:

```text
2
4
6
```

`.map()` collects those values into an array:

```js
[2, 4, 6]
```

So

```js
ans
```

becomes

```js
[2, 4, 6]
```

---

# Another example with `.filter()`

```js
const nums = [1, 2, 3, 4];

const ans = nums.filter((num) => {
    return num % 2 === 0;
});
```

Callback returns

```text
false
true
false
true
```

`.filter()` keeps only the elements where the callback returned `true`.

Result:

```js
[2, 4]
```

---

# General Rule

The **callback's `return` is consumed by the array method**, and **the array method decides what to return**.

|Method|Callback should return|Method returns|
|---|---|---|
|`.find()`|`true` / `false`|First matching element|
|`.filter()`|`true` / `false`|Array of matching elements|
|`.map()`|New value|New transformed array|
|`.some()`|`true` / `false`|Boolean|
|`.every()`|`true` / `false`|Boolean|
|`.reduce()`|Updated accumulator|Single final value|

### Key takeaway

> The variable stores the **return value of the method** (`find`, `map`, `filter`, etc.), **not** the return value of the callback directly. The callback's return value tells the method what to do for each element.