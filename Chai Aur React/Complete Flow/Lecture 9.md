![[Screenshot (5195).png]]
![[Pasted image 20260628213158.png]]
The just above picture shows if u remove that whole btntxt thing from App.jsx the default will be printed .
Although it can be done in one more way->

![[Pasted image 20260628213319.png]]

---

When u use a single component multiple times and need the values changed but the same component , we use props 
![[Pasted image 20260628212939.png]]
	See, like u used Card twice , and u wanted 2 usernames , and u wanted different names in them , then u made username and created 2 names , anything in b/w " " is considered a string (not talking about the h1 , react understands it , just talking about the jsx part) , if u dont want it to be considered a string , write it inside {}, Props is considered an object hence we did props.username 
	![[Pasted image 20260628191332.png]]

Also one way to write the above thing was this 
![[Pasted image 20260628191439.png]]
This is also a way to do it . 


# Doubts 
![[Screenshot (5194).png]]

Why can't we do this as shown 

This is one of the most important JSX concepts in React. Your mentor assumed everyone knew basic JSX syntax, but it's worth understanding properly.

---

# Part 1: Why does `someObje=myObj` give an error?

Suppose you have

```jsx
let myObj = {
  username: "hitesh",
  age: 21
}
```

Now imagine writing

```jsx
<Card someObje=myObj />
```

### React sees this as

```jsx
<Card someObje="myObj" />
```

It thinks **myObj is plain text**, not a JavaScript variable.

JSX attributes without `{}` are treated as **strings**.

Just like HTML:

```html
<input type="text">
```

Here

```
type = "text"
```

is a string.

Similarly,

```jsx
<Card channel="chaiaurcode" />
```

means

```jsx
channel = "chaiaurcode"
```

which is perfectly fine because you actually want to send a string.

---

# But what if you want to send a variable?

React provides a special syntax.

Anything inside

```jsx
{}
```

is treated as **JavaScript**.

So

```jsx
<Card someObje={myObj} />
```

means

> Evaluate the JavaScript variable `myObj` and send its value.

It is exactly like writing

```javascript
someObje = myObj
```

instead of

```javascript
someObje = "myObj"
```

Huge difference.

---

# Example

```jsx
let age = 21
```

### Without braces

```jsx
<Card age="age" />
```

Card receives

```javascript
props.age = "age"
```

which is literally the word

```
age
```

---

### With braces

```jsx
<Card age={age} />
```

Now React evaluates

```
age
```

and sends

```javascript
props.age = 21
```

---

# Same for arrays

```jsx
let arr = [1,2,3]
```

Wrong

```jsx
<Card arr="arr" />
```

Card receives

```
"arr"
```

Correct

```jsx
<Card arr={arr} />
```

Card receives

```
[1,2,3]
```

---

# Same for objects

```jsx
let obj = {
   username:"hitesh"
}
```

Wrong

```jsx
<Card obj="obj" />
```

Receives

```
"obj"
```

Correct

```jsx
<Card obj={obj} />
```

Receives

```javascript
{
 username:"hitesh"
}
```

---

# Same for functions

```jsx
function hello(){
}
```

Correct

```jsx
<Card func={hello} />
```

because you're passing the function itself.

---

# Rule to remember

### Without `{}`

React thinks

> This is plain text (string).

```jsx
name="Aditya"
```

↓

```
"Aditya"
```

---

### With `{}`

React thinks

> Execute JavaScript.

```jsx
name={variable}
```

↓

```
variable's value
```

---

# Part 2: Then why doesn't `className` need `{}`?

Excellent question.

Look carefully.

```jsx
<h1 className="bg-green-400 text-black">
```

There are **quotes**.

So React treats this as a string.

Exactly like HTML.

```
className

↓

"bg-green-400 text-black"
```

A string.

That's what React expects.

---

React internally does something like

```javascript
element.className = "bg-green-400 text-black"
```

No JavaScript evaluation is required.

---

# What if I want to use a variable?

Now braces are required.

```jsx
let styles = "bg-green-400 text-black"
```

Then

```jsx
<h1 className={styles}>
```

because

```
styles
```

is a JavaScript variable.

---

# Compare both

## Direct string

```jsx
<h1 className="text-red-500">
```

No braces needed.

---

## Variable

```jsx
let color = "text-red-500"

<h1 className={color}>
```

Braces required.

---

# Another example

## Number

Wrong

```jsx
<Card age="21" />
```

Receives

```
"21"
```

(string)

---

Correct

```jsx
<Card age={21} />
```

Receives

```
21
```

(number)

---

# Boolean

Wrong

```jsx
<Card isAdmin="true" />
```

Receives

```
"true"
```

(string)

---

Correct

```jsx
<Card isAdmin={true} />
```

Receives

```
true
```

(boolean)

---

# Expression

You can even do calculations.

```jsx
<Card age={20 + 1} />
```

Receives

```
21
```

---

Or

```jsx
<Card total={price * quantity} />
```

React first evaluates

```
price * quantity
```

and then passes the answer.

---

# The JSX Rule (Very Important)

**Outside `{}` → JSX / HTML syntax**

```jsx
<div>
```

**Inside `{}` → JavaScript syntax**

```jsx
{myObj}
{counter}
{price * quantity}
{user.name}
{arr[0]}
{isLoggedIn ? "Logout" : "Login"}
```

Think of `{}` as saying to React:

> **"Stop reading HTML for a moment. Execute this as JavaScript, then insert the result here."**

---

## Interview Tip

A common interview question is:

> **Why do we use `{}` in JSX?**

A concise answer:

> **JSX treats everything outside `{}` as HTML-like syntax. Curly braces `{}` allow us to embed JavaScript expressions inside JSX. Without `{}`, values are treated as plain strings, whereas with `{}` React evaluates the JavaScript expression and uses its resulting value.**