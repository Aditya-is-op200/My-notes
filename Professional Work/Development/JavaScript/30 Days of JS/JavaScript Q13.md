
# Complete Code at the bottom

![[Pasted image 20260526003326.png]]


This showcases prototypal inheritance.

Since everything eventually inherits from Object, object ki properties aur methods ko arrays, strings, etc. bhi access kar sakte hain through the prototype chain.
![[Pasted image 20260526003418.png]]

---

# JavaScript Q13 — Prototype & Prototypal Inheritance Notes

## 1. Important Mindset

JavaScript has **prototypal behavior**.

Matlab JS haar nahi maanta 😄  
Agar kisi object me koi property/function nahi milta, to JS **upar prototype chain me dhundhta hai layer by layer** until it finds it.

Because of prototypes only we got:

- `this`
    
- `new`
    
- prototypal inheritance
    
- classes (classes internally prototype pe hi based hain)
    

---

# 2. Functions in JavaScript

Function sirf function nahi hota.

Function:

- function bhi hai ✅
    
- object bhi hai ✅
    

That means:

```js
function chai(){}

chai.power = 2
```

Possible hai because functions are objects too.

---

# 3. Prototype Basics

## Code

```js
let myHeros = ["thor", "spiderman"]

let heroPower = {
    thor: "hammer",
    spiderman: "sling",

    getSpiderPower: function(){
        console.log(`Spidy power is ${this.spiderman}`);
    }
}
```

---

# 4. Injecting Property into Object Prototype

## Code

```js
Object.prototype.hitesh = function(){
    console.log(`hitesh is present in all objects`);
}
```

## Explanation

Ye kya karta hai?

Humne directly top-level hierarchy me ek method inject kar diya.

Since almost everything in JS eventually object se hi inherit karta hai:

- arrays
    
- strings
    
- functions
    
- objects
    

sabko ye method mil jayega.

---

## Usage

```js
heroPower.hitesh()
myHeros.hitesh()
```

Both work ✅

---

# 5. Why Array Can Access It?

Because:

```text
Array -> Object -> null
```

Array end of the day object hi hai.

So object ke prototype me jo bhi method add karoge, arrays bhi use kar sakte hain.

---

# 6. Adding Method Only for Arrays

## Code

```js
Array.prototype.heyHitesh = function(){
    console.log(`Hitesh says hello`);
}
```

---

## Usage

```js
myHeros.heyHitesh()
```

Works ✅

---

## But:

```js
heroPower.heyHitesh()
```

Does NOT work ❌

---

# Why?

Because:

```text
heroPower -> Object
```

It is NOT an array.

`heyHitesh()` sirf arrays ke prototype me add hua tha.

---

# 7. Prototype Hierarchy Diagram

![[Pasted image 20260526120939.png]]

```text
Array --------> Object --------> null
String -------/
Function -----/
```

Sab ultimately object ko point karte hain.

And object finally points to `null`.

---

# 8. Important Understanding

## If property not found:

JavaScript does this:

```text
Current Object
   ↓
Prototype
   ↓
Parent Prototype
   ↓
Object Prototype
   ↓
null
```

This is called:

# Prototype Chain

---

# 9. Inheritance

## Problem

Default object properties sabke paas hoti hain.

But agar kisi custom object ki properties dusre object ko deni ho to?

➡️ Use inheritance.

---

# 10. Objects for Inheritance

## Code

```js
const User = {
    name: "chai",
    email: "chai@google.com"
}

const Teacher = {
    makeVideo: true
}

const TeachingSupport = {
    isAvailable: false
}

const TASupport = {
    makeAssignment: 'JS assignment',
    fullTime: true,
    __proto__: TeachingSupport
}
```

---

# 11. Old Syntax Inheritance

## Code

```js
Teacher.__proto__ = User
```

## Meaning

Teacher can now access User properties.

Example:

```js
console.log(Teacher.name)
```

Output:

```js
chai
```

Even though `name` Teacher ke andar directly nahi hai.

JS prototype chain me upar jaake dhund lega.

---

# 12. Modern Syntax / Prototypal Inheritance 

## Code

```js
Object.setPrototypeOf(TeachingSupport, Teacher)
```

## Meaning

TeachingSupport ab Teacher ki properties inherit karega.

---

# Flow

```text
TeachingSupport
      ↓
Teacher
      ↓
User
      ↓
Object
      ↓
null
```

---

# Example

```js
console.log(TeachingSupport.makeVideo)
```

Output:

```js
true
```

Because:

- `makeVideo` Teacher me hai
    
- TeachingSupport usse inherit kar raha hai
    

---

# 13. Real Understanding of `new`

## Example

```js
const chai = new createUser("chai", 25)
```

`new` keyword internally:

### Step 1

Ek naya empty object banata hai.

### Step 2

Us object ka prototype constructor function se link karta hai.

### Step 3

`this` ko us object pe point karta hai.

### Step 4

Object return karta hai automatically.

---

# 14. Why Without `new` It Fails

Without `new`:

```js
const chai = createUser("chai", 25)
```

Then:

- no new object created
    
- `this` properly bind nahi hota
    
- mostly `undefined` ya global object issues aate hain
    

Isliye:

```js
chai.printMe()
```

fail karega.

---

# 15. Prototype Methods

## Example

```js
createUser.prototype.printMe = function(){
    console.log(`price is ${this.score}`);
}
```

Ab jitne bhi objects `new createUser()` se banenge,  
sabko ye method milega.

---

# 16. Why This Works Directly

```js
chai.printMe()
```

Works because JS internally:

```text
chai object
   ↓
prototype
   ↓
printMe found
```

So:

```js
chai.prototype.printMe()
```

aisa likhne ki zarurat nahi.

---

# 17. String Prototype Example

## Code

```js
let anotherUsername = "ChaiAurCode     "
```

---

## Goal

Hum chahte hain:

```js
anotherUsername.trueLength()
```

Extra spaces ignore karke actual length de.

---

# 18. Custom Prototype Method

## Code

```js
String.prototype.trueLength = function(){
    console.log(`${this}`);
    console.log(`True length is: ${this.trim().length}`);
}
```

---

# Explanation

## `this`

Yaha `this` current string ko refer karta hai.

Example:

```js
"hitesh".trueLength()
```

To `this` becomes:

```js
"hitesh"
```

---

## `trim()`

Removes extra spaces from:

- start
    
- end
    

---

## Final Length

```js
this.trim().length
```

Gives actual clean length.

---

# 19. Usage

```js
anotherUsername.trueLength()
"hitesh".trueLength()
"iceTea".trueLength()
```

---

# Outputs

```js
ChaiAurCode
True length is: 11

hitesh
True length is: 6

iceTea
True length is: 6
```

---

# 20. Super Important Summary

## Object Prototype

```js
Object.prototype
```

Sab objects ke liye available.

---

## Array Prototype

```js
Array.prototype
```

Sirf arrays ke liye.

---

## String Prototype

```js
String.prototype
```

Sirf strings ke liye.

---

# 21. Golden Line ⭐

JavaScript me:

> "If JS cannot find something directly, it walks up the prototype chain until it finds it or reaches null."

---

# 22. Full Mental Model

```text
myHeros
   ↓
Array.prototype
   ↓
Object.prototype
   ↓
null
```

```text
String
   ↓
String.prototype
   ↓
Object.prototype
   ↓
null
```

---

# 23. Final Takeaway

Prototype is the backbone of JavaScript.

Because of prototypes:

- inheritance works
    
- classes work
    
- methods sharing works
    
- `this` works
    
- `new` works
    
- arrays/string methods work
    

Everything in JS revolves around prototypes internally.




```js
// ===============================================
// PROTOTYPES & PROTOTYPAL INHERITANCE IN JAVASCRIPT
// ===============================================


// JavaScript has prototypal behavior
// Matlab JS haar nahi maanta 😄
// Agar kisi object me kuch nahi milta,
// to JS prototype chain me upar jaata rehta hai
// until it finds it or reaches null.

// Because of prototype only we got:
// - this
// - new keyword
// - prototypal inheritance
// - classes


// ===============================================
// FUNCTIONS ARE ALSO OBJECTS
// ===============================================

// Function function bhi hai
// aur object bhi hai

function multiplyBy5(num){
    return num * 5
}

// Function ke andar properties add kar sakte hain
multiplyBy5.power = 2

console.log(multiplyBy5(5))      // 25
console.log(multiplyBy5.power)   // 2
console.log(multiplyBy5.prototype)


// ===============================================
// BASIC OBJECTS & ARRAYS
// ===============================================

let myHeros = ["thor", "spiderman"]

let heroPower = {
    thor: "hammer",
    spiderman: "sling",

    getSpiderPower: function(){
        console.log(`Spidy power is ${this.spiderman}`);
    }
}


// ===============================================
// INJECTING METHOD INTO OBJECT PROTOTYPE
// ===============================================

// Ye directly top-level hierarchy me method inject karta hai

Object.prototype.hitesh = function(){
    console.log(`hitesh is present in all objects`);
}


// Since sab eventually object se inherit karte hain,
// arrays bhi use kar paayenge

heroPower.hitesh()
myHeros.hitesh()


// ===============================================
// ARRAY SPECIFIC PROTOTYPE
// ===============================================

// Ye method sirf arrays ke liye hoga

Array.prototype.heyHitesh = function(){
    console.log(`Hitesh says hello`);
}

myHeros.heyHitesh()

// heroPower.heyHitesh()
// ERROR because heroPower array nahi hai


// ===============================================
// PROTOTYPE CHAIN
// ===============================================

/*

Array --------> Object --------> null
String -------/
Function -----/

Agar JS ko current object me property nahi milti,
to wo prototype chain me upar dhundhta hai.

*/


// ===============================================
// INHERITANCE
// ===============================================

const User = {
    name: "chai",
    email: "chai@google.com"
}

const Teacher = {
    makeVideo: true
}

const TeachingSupport = {
    isAvailable: false
}

const TASupport = {
    makeAssignment: 'JS assignment',
    fullTime: true,

    // old syntax inheritance
    __proto__: TeachingSupport
}


// ===============================================
// OLD SYNTAX
// ===============================================

// Teacher now inherits User properties

Teacher.__proto__ = User

console.log(Teacher.name)
// chai


// ===============================================
// MODERN SYNTAX
// ===============================================

// TeachingSupport now inherits Teacher properties

Object.setPrototypeOf(TeachingSupport, Teacher)

console.log(TeachingSupport.makeVideo)
// true


// ===============================================
// CONSTRUCTOR FUNCTION
// ===============================================

function createUser(username, score){
    this.username = username
    this.score = score
}


// ===============================================
// PROTOTYPE METHODS
// ===============================================

// Ye globally inject nahi hua
// Sirf un objects ke liye hai jo
// new createUser() se banenge

createUser.prototype.increment = function(){
    this.score++
}

createUser.prototype.printMe = function(){
    console.log(`price is ${this.score}`);
}


// ===============================================
// USING NEW KEYWORD
// ===============================================

// new keyword internally:
// 1. new object create karta hai
// 2. prototype link karta hai
// 3. this bind karta hai
// 4. object return karta hai

const chai = new createUser("chai", 25)
const tea = new createUser("tea", 250)

chai.printMe()
tea.printMe()

chai.increment()

console.log(chai.score)


// ===============================================
// WHY WITHOUT NEW IT FAILS
// ===============================================

// const coffee = createUser("coffee", 20)

// Yaha properly object create nahi hoga
// this bind nahi hoga properly
// mostly undefined issues aayenge

// coffee.printMe()
// ERROR


// ===============================================
// STRING PROTOTYPE EXAMPLE
// ===============================================

let anotherUsername = "ChaiAurCode     "


// Hum custom method bana rahe hain
// for all strings

String.prototype.trueLength = function(){

    // this current string ko refer karta hai

    console.log(`${this}`);

    // trim() removes extra spaces
    console.log(`True length is: ${this.trim().length}`);
}


anotherUsername.trueLength()

"hitesh".trueLength()

"iceTea".trueLength()


// ===============================================
// IMPORTANT FINAL NOTES
// ===============================================

/*

1. Object.prototype
   -> sabko available

2. Array.prototype
   -> sirf arrays ko

3. String.prototype
   -> sirf strings ko

4. FunctionName.prototype
   -> sirf us constructor function se bane objects ko

Example:

createUser.prototype.printMe

Sirf:
new createUser()

wale objects ke liye available hoga.

Ye:
Object.prototype.printMe

jaisa global injection nahi hai.


Prototype Chain:

object
  ↓
prototype
  ↓
parent prototype
  ↓
Object.prototype
  ↓
null

*/
```