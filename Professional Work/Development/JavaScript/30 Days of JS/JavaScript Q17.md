### `const` Short Note

`const` means the **variable cannot be reassigned** to a new value/object after initialization.

- For **primitive values** (`number`, `string`, `boolean`), changing the value requires reassignment, so it is **not allowed**.
    
- For **objects** (`Array`, `Map`, `Object`, `Set`), the variable must keep pointing to the same object, but the **contents of that object can be modified**.
    

### Array Example

```javascript
const arr = [1, 2, 3];

arr.push(4);      // ✅ Allowed
arr[0] = 100;     // ✅ Allowed

arr = [5, 6, 7];  // ❌ Not Allowed (reassignment)
```

### Map Example

```javascript
const map1 = new Map();

map1.set('a', 1);     // ✅ Allowed
map1.delete('a');     // ✅ Allowed

map1 = new Map();     // ❌ Not Allowed (reassignment)
```

### Primitive Example

```javascript
const x = 5;

x = 3;    // ❌ Not Allowed (reassignment)
```

### One-Line Rule

**`const` prevents reassignment, not modification of an object's contents.** 🚀

---
# For of 
```javascript
// for of

// ["", "", ""]
// [{}, {}, {}]
```

```javascript
const arr = [1, 2, 3, 4, 5]

for (const num of arr) {
    console.log(num);
}
```

Output:

```javascript
1 2 3 4 5
```

---

```javascript
const greetings = "Hello world!"

for (const greet of greetings) {
    console.log(`Each char is ${greet}`)
}
```

Output:

```javascript
Each char is H
Each char is e
Each char is l
Each char is l
Each char is o
Each char is  
Each char is w
Each char is o
Each char is r
Each char is l
Each char is d
Each char is !
```

---
## Map in JavaScript

### Theory

A **Map** is a collection of **key-value pairs**.

- Stores data as `key => value`
- Keys are **unique**
- Maintains **insertion order**
- Any datatype can be used as a key (`string`, `number`, `object`, etc.)

```javascript
const map1 = new Map();

map1.set('a', 1);
map1.set('b', 2);
map1.set('c', 3);

console.log(map1.get('a'));
// Expected output: 1

map1.set('a', 97);

console.log(map1.get('a'));
// Expected output: 97

console.log(map1.size);
// Expected output: 3

map1.delete('b');

console.log(map1.size);
// Expected output: 2
```

# Doubt in MAP

Can we write the below thing->

```javascript
map1['a'] = 10;
```

but that's **not using the Map**. You're adding a normal object property to the Map object itself.

Example:

```javascript
const map1 = new Map();

map1['a'] = 10;

console.log(map1['a']);      // 10
console.log(map1.get('a'));  // undefined
```

Output:

```javascript
10
undefined
```

Why?

Because:

```javascript
map1['a'] = 10;
```

is treated like:

```javascript
map1.a = 10;
```

It creates a regular property on the Map object, not a Map entry.

To store data inside the Map, use:

```javascript
map1.set('a', 10);
```

Then:

```javascript
console.log(map1.get('a'));
```

Output:

```javascript
10
```

### Quick Rule

```javascript
map1.set('a', 10);   // ✅ Correct Map entry
map1['a'] = 10;      // ⚠️ Object property, not Map entry
```

In interviews and real projects, always use **`set()`**, **`get()`**, **`has()`**, and **`delete()`** with a `Map`.

# For of ->
// Map stores unique keys only.
// Duplicate keys are ignored/updated.

```js
const map = new Map()

map.set('IN', 'India')
map.set('USA', 'United States of America')
map.set('Fr', 'France')
map.set('IN', 'India')
```
### Output
```js
Map(3) {
  'IN' => 'India',
  'USA' => 'United States of America',
  'Fr' => 'France'
}
```

### Iterate Map (Key + Value)
// DE structuring
// key gets the key
// value gets the value

```js
for (const [key, value] of map) 
{    
	console.log(key, ':-', value);
}
```

### Output

```js
IN :- India
USA :- United States of America
Fr :- France
```

### Iterate Map (Without Destructuring)

```js
for (const key of map)
 {    
 console.log(key);
 }
```

### Output

```js
['IN', 'India']
['USA', 'United States of America']
['Fr', 'France']
```

### Note

```
// Each iteration returns an array
// [key, value]
```
# Object Example

```js
const myObject = {
    game1: 'NFS',
    game2: 'Spiderman'
}
```

---

### Wrong Way

```js
for (const [key, value] of myObject) {
    console.log(key, ':-', value);
}
```

### Output

```js
TypeError: myObject is not iterable
```

### Note

```
// Objects are NOT iterable
// for...of does not work on objects
```

## `for...in` Loop (Objects)

### Object

```js
const myObject = {
    js: 'javascript',
    cpp: 'C++',
    rb: 'ruby',
    swift: 'swift by apple'
}
```

---

### Loop Through Object

```js
for (const key in myObject) {
    console.log(`${key} shortcut is for ${myObject[key]}`);
}
```

### Output

```js
js shortcut is for javascript
cpp shortcut is for C++
rb shortcut is for ruby
swift shortcut is for swift by apple
```

---
### Notes

```
// for...in is used to iterate over object keys

// key contains property names
// js, cpp, rb, swift

// object[key] gives the value of that key

// myObject.js
// myObject["js"]

// for...in works with objects
```

## `for...in` with Array

// for...in on arrays gives INDEXES (keys)

```js
const programming = ["js", "rb", "py", "java", "cpp"]

for (const key in programming) {
    console.log(key);
}
```

### Output

```
0 1 2 3 4
```

### To Get Values

```JS
const programming = ["js", "rb", "py", "java", "cpp"]

for (const key in programming) {
    console.log(programming[key]);
}
```

### Output

```
js rb py java cpp
```

## `for...in` with Map ❌

```JS
const map = new Map()

map.set('IN', 'India')
map.set('USA', 'United States of America')
map.set('Fr', 'France')
map.set('IN', 'India')

for (const key in map) {
    console.log(key);
}
```

### Output

```
// No Output
```
### Note

```
// for...in does NOT work with Map
// Map has no enumerable keys for for...in
// Therefore nothing is printed
```

|Data Structure|for...in|for...of|
|---|---|---|
|Object|✅ Keys|❌ Error|
|Array|✅ Indexes|✅ Values|
|String|❌|✅ Characters|
|Map|❌ No Output|✅ Key-Value Pairs|
### Remember

```
// Object -> for...in
// Array -> for...of
// String -> for...of
// Map -> for...of
```

```
// Map + for...in = No Output
// Map + for...of = Works
```

## `forEach()` Callback Parameters
In this we use callbacks so we don't pass the functions by name , so remember no name
![[Pasted image 20260603055051.png]]
**Output for both loops->**
```js
js ruby java python cpp
```
### Code

```JS
const coding = ["js", "ruby", "java", "python", "cpp"]

coding.forEach((item, index, arr) => {
    console.log(item, index, arr);
})
```

### Output

```JS
js 0 ['js', 'ruby', 'java', 'python', 'cpp']
ruby 1 ['js', 'ruby', 'java', 'python', 'cpp']
java 2 ['js', 'ruby', 'java', 'python', 'cpp']
python 3 ['js', 'ruby', 'java', 'python', 'cpp']
cpp 4 ['js', 'ruby', 'java', 'python', 'cpp']
```

#### Note
```
// item  -> current value
// index -> current index
// arr   -> complete array
```
## Callback Function Reference

### Code

```js
function printMe(item) {
    console.log(item);
}

coding.forEach(printMe);
```

### Output

```js
js ruby java python cpp
```

### Notes

```js
// Pass function reference

coding.forEach(printMe);   // ✅

coding.forEach(printMe()); // ❌
```

```
// Don't call the function
// Give only its reference
```

---

# Array of Objects

### Code

```js
const myCoding = [
    {
        languageName: "javascript",
        languageFileName: "js"
    },
    {
        languageName: "java",
        languageFileName: "java"
    },
    {
        languageName: "python",
        languageFileName: "py"
    }
]
```
### Access Object Properties with forEach

```js
myCoding.forEach((item) => {

    console.log(item.languageName);

})
```

### Output

```js
javascript
java
python
```


---

# Summary Notes ->

READ THIS FOR GIST [[loops summary]]
---
---
READ AFTER READING THE GIST
# Quick Comparison

### `for...of`

```javascript
for (const value of arr) {}
```

```javascript
// for...of -> Arrays, Strings, Maps
// Gives values
```

### `for...in`

```javascript
for (const key in myObject) {}
```

```javascript
// for...in -> Objects
// Gives keys
```

---

# Remember

```javascript
// for...of => values
// for...in => keys
```

```javascript
// Object -> for...in
// Array/String/Map -> for...of
```

---

# Quick Revision

## Object + for...in

```javascript
for (const key in myObject) {}
```

```javascript
// Gives keys
```

---

## Array + for...in

```javascript
for (const key in programming) {}
```

```javascript
// Gives indexes
```

Example:

```javascript
const programming = ["js", "ruby", "java"];

for (const key in programming) {
    console.log(key);
}
```

Output:

```javascript
0
1
2
```

---

## Array + for...of

```javascript
for (const value of programming) {}
```

```javascript
// Gives values
```

Example:

```javascript
const programming = ["js", "ruby", "java"];

for (const value of programming) {
    console.log(value);
}
```

Output:

```javascript
js
ruby
java
```

---

# Remember

```javascript
// for...in => keys/indexes
// for...of => values
```

---

# Object Iteration Example

```javascript
const myObject = {
    js: "javascript",
    cpp: "C++",
    rb: "ruby",
    swift: "swift by apple"
}
```

### Print Keys

```javascript
for (const key in myObject) {
    console.log(key);
}
```

Output:

```javascript
js
cpp
rb
swift
```

---

### Print Values

```javascript
for (const key in myObject) {
    console.log(myObject[key]);
}
```

Output:

```javascript
javascript
C++
ruby
swift by apple
```

---

### Print Key + Value

```javascript
for (const key in myObject) {
    console.log(`${key} shortcut is for ${myObject[key]}`);
}
```

Output:

```javascript
js shortcut is for javascript
cpp shortcut is for C++
rb shortcut is for ruby
swift shortcut is for swift by apple
```

---

# One-Liners

```javascript
// forEach executes callback for every element
```

```javascript
// item = value, index = position, arr = full array
```

```javascript
// Pass callback reference, don't call it
```

```javascript
// Use dot notation to access object properties
```

```javascript
// Array of objects + forEach is very common in React and APIs
```

---

# Ultimate Exam Revision (2 Lines)

```javascript
// for...in  -> keys / indexes
// for...of  -> values
```

```javascript
// Objects -> for...in
// Arrays, Strings, Maps -> for...of
```

```javascript
// Array + for...in  => indexes
// Array + for...of  => values
```

```javascript
// Object + for...in => keys
```

