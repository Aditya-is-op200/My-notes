# JavaScript Loops Short Notes

---

# 1. `for...in`

### Purpose

Used to iterate over **keys/properties**.

### Syntax

```javascript
for (const key in object) {
    
}
```

### Object Example

```javascript
const user = {
    name: "Aditya",
    age: 21
}

for (const key in user) {
    console.log(key);
}
```

Output

```javascript
name
age
```

### Array Example

```javascript
const arr = ["js", "java", "python"]

for (const key in arr) {
    console.log(key);
}
```

Output

```javascript
0
1
2
```

### Remember

```javascript
// for...in => keys/indexes
```

---

# 2. `for...of`

### Purpose

Used to iterate over **values**.

### Syntax

```javascript
for (const value of iterable) {

}
```

### Array Example

```javascript
const arr = ["js", "java", "python"]

for (const value of arr) {
    console.log(value);
}
```

Output

```javascript
js
java
python
```

### String Example

```javascript
for (const ch of "hello") {
    console.log(ch);
}
```

Output

```javascript
h
e
l
l
o
```

### Remember

```javascript
// for...of => values
```

---

# 3. `forEach()`

### Purpose

Runs a callback for every array element.

### Syntax

```javascript
array.forEach(function(item){

})
```

Arrow Function

```javascript
array.forEach((item) => {

})
```

### Example

```javascript
const coding = ["js", "ruby", "java"]

coding.forEach((item) => {
    console.log(item);
})
```

Output

```javascript
js
ruby
java
```

### Parameters

```javascript
coding.forEach((item, index, arr) => {

})
```

|Parameter|Meaning|
|---|---|
|item|Current value|
|index|Current index|
|arr|Full array|

Example

```javascript
coding.forEach((item, index, arr) => {
    console.log(item, index, arr);
})
```

### Callback Reference

Function:

```javascript
function printMe(item) {
    console.log(item);
}
```

Correct

```javascript
coding.forEach(printMe)
```

Wrong

```javascript
coding.forEach(printMe())
```

### Remember

```javascript
// Pass callback reference, don't call it
```

---

# 4. `forEach()` with Array of Objects

### Example

```javascript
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

```javascript
myCoding.forEach((item) => {
    console.log(item.languageName);
})
```

Output

```javascript
javascript
java
python
```

### Remember

```javascript
// Use dot notation to access object properties
```

---

# Complete Comparison Table

|Loop|Works On|Gives|Most Used For|
|---|---|---|---|
|`for`|Everything|index control|General looping|
|`while`|Everything|manual control|Unknown iterations|
|`do...while`|Everything|runs once minimum|Menu systems|
|`for...in`|Objects, Arrays|keys/indexes|Object properties|
|`for...of`|Arrays, Strings, Maps|values|Iterating values|
|`forEach()`|Arrays only|values + index + array|Array processing|

---

# Interview Difference

### `for...in`

```javascript
for (const key in arr)
```

Gives

```javascript
0
1
2
```

(indexes)

---

### `for...of`

```javascript
for (const value of arr)
```

Gives

```javascript
js
java
python
```

(values)

---

### `forEach`

```javascript
arr.forEach((item) => {})
```

Gives access to

```javascript
item
index
array
```

---

# 5-Second Revision

```javascript
// Object => for...in

// Array => for...of

// Array => forEach()

// for...in => keys/indexes

// for...of => values

// forEach => callback on every element

// item = value
// index = position
// arr = full array

// Pass callback reference, don't call it
// forEach(printMe) ✅
// forEach(printMe()) ❌
```

This is the complete revision sheet for everything covered in the "High Order Array Loops" lecture.