Code Example-> Best example ->

https://github.com/hiteshchoudhary/js-hindi-youtube/blob/main/08_events/one.html

Event Propagation has 2 contexts , one is event bubbling and one is event capturing . 
In the market generally work is done by the default one that is false that is used in event bubbling .
True -> Used in Event Capturing 

# ChatGPT Theory :

In JavaScript, **events** are actions or occurrences that happen in the browser, such as:

- Clicking a button
    
- Typing in an input field
    
- Moving the mouse
    
- Pressing a key
    
- Loading a webpage
    

JavaScript can **listen** for these events and run code when they happen.

---

# Basic Syntax

```javascript
element.addEventListener("event", function() {
    // code to execute
});
```

Example:

```html
<button id="btn">Click Me</button>

<script>
const button = document.getElementById("btn");

button.addEventListener("click", function() {
    alert("Button clicked!");
});
</script>
```

---

# Common JavaScript Events

|Event|Description|
|---|---|
|`click`|User clicks an element|
|`dblclick`|Double click|
|`mouseover`|Mouse moves over element|
|`mouseout`|Mouse leaves element|
|`keydown`|Key is pressed|
|`keyup`|Key is released|
|`submit`|Form submitted|
|`change`|Input value changed|
|`input`|User types in input|
|`load`|Page fully loaded|

---

# Example: Input Event

```html
<input type="text" id="name">

<script>
document.getElementById("name").addEventListener("input", function() {
    console.log("Typing...");
});
</script>
```

---

# Event Object

When an event occurs, JavaScript provides an **event object** containing details.

Example:

```javascript
button.addEventListener("click", function(event) {
    console.log(event);
});
```

Useful properties:

```javascript
event.target     // element that triggered event
event.type       // event type
event.clientX    // mouse X position
event.clientY    // mouse Y position
```

---

# Arrow Function Example

```javascript
button.addEventListener("click", () => {
    console.log("Clicked");
});
```

---

# Removing Events

```javascript
function greet() {
    alert("Hello");
}

button.addEventListener("click", greet);

button.removeEventListener("click", greet);
```

---

# Event Bubbling

Events move from child → parent elements.

Example:

```html
<div id="parent">
    <button id="child">Click</button>
</div>
```

```javascript
document.getElementById("child").addEventListener("click", () => {
    console.log("Child clicked");
});

document.getElementById("parent").addEventListener("click", () => {
    console.log("Parent clicked");
});
```

Clicking button prints:

```text
Child clicked
Parent clicked
```

Stop bubbling:

```javascript
event.stopPropagation();
```

---

# Inline Event Example (Not Recommended)

```html
<button onclick="alert('Hello')">Click</button>
```

Better approach:

```javascript
button.addEventListener("click", handler);
```

---

# Real-World Example

```html
<button id="darkBtn">Dark Mode</button>

<script>
document.getElementById("darkBtn").addEventListener("click", () => {
    document.body.style.backgroundColor = "black";
    document.body.style.color = "white";
});
</script>
```

---

# Summary

JavaScript events allow web pages to respond to user actions.

Main concepts:

- `addEventListener()`
    
- Event types (`click`, `input`, `keydown`, etc.)
    
- Event object
    
- Event bubbling
    
- Removing listeners


# Code Explained 

Code Example-> Best example ->
[https://github.com/hiteshchoudhary/js-hindi-youtube/blob/main/08_events/one.html](CODE EXAMPLE)

Your code is a very good example of how JavaScript events work in real DOM applications.  
I'll explain it section by section.

---

# 1. HTML Structure

```html
<ul id="images">
```

This is an unordered list containing images.

Each image is inside an `<li>`.

Example:

```html
<li>
   <img width="200px" id="owl" src="..." alt="">
</li>
```

### Important Parts

|Part|Meaning|
|---|---|
|`id="owl"`|Unique identifier|
|`src=""`|Image URL|
|`width="200px"`|Image width|
|`<li>`|List item|

---

# 2. Script Placement

```html
<script>
```

The script is written at the bottom of `<body>`.

Why?

Because the HTML loads first, so JavaScript can access elements safely.

Otherwise:

```javascript
document.getElementById(...)
```

might return `null`.

---

# 3. Old Event Method

```javascript
document.getElementById('owl').onclick = function(){
    alert("owl clicked")
}
```

This is the older way to attach events.

### Problems

- Only one click handler possible
    
- Less flexible
    

Modern approach:

```javascript
addEventListener()
```

---

# 4. addEventListener()

Syntax:

```javascript
element.addEventListener(event, callback, useCapture)
```

Your example:

```javascript
document.getElementById('owl').addEventListener('click', function(e){
    console.log("owl clicked");
}, false)
```

---

## Parameters

|Parameter|Meaning|
|---|---|
|`'click'`|Event type|
|`function(e)`|Callback function|
|`false`|Bubbling mode|

---

# 5. Event Object (`e`)

```javascript
function(e)
```

`e` is the event object automatically passed by JavaScript.

It contains information about the event.

Example:

```javascript
console.log(e)
```

You’ll see:

- mouse position
    
- clicked element
    
- keyboard keys
    
- timestamps
    
- etc.
    

---

# 6. Event Properties Mentioned

---

## type

```javascript
e.type
```

Returns event type.

Example:

```javascript
click
```

---

## timestamp

```javascript
e.timeStamp
```

Time when event occurred.

---

## defaultPrevented

Checks whether default action was prevented.

---

## target

MOST IMPORTANT.

```javascript
e.target
```

Returns the actual clicked element.

If you click image:

```javascript
e.target === <img>
```

---

## currentTarget

Element where listener is attached.

---

## clientX / clientY

Mouse position inside browser window.

---

## screenX / screenY

Mouse position relative to full screen.

---

## altKey / ctrlKey / shiftKey

Checks if modifier keys were pressed.

---

# 7. Event Bubbling

Your code:

```javascript
document.getElementById('images').addEventListener('click', function(e){
    console.log("clicked inside the ul");
}, false)

document.getElementById('owl').addEventListener('click', function(e){
    console.log("owl clicked");
}, false)
```

---

## What Happens?

If owl image clicked:

```text
owl clicked
clicked inside the ul
```

Why?

Because events bubble upward.

Flow:

```text
IMG → LI → UL → BODY → HTML → DOCUMENT
```

---

# 8. stopPropagation()

```javascript
e.stopPropagation()
```

Stops event from moving upward.

So:

```javascript
document.getElementById('owl').addEventListener('click', function(e){
    console.log("owl clicked");
    e.stopPropagation()
}, false)
```

Now only:

```text
owl clicked
```

---

# 9. preventDefault()

```javascript
e.preventDefault()
```

Stops default browser behavior.

Example:

```javascript
<a href="https://google.com">
```

Normally clicking opens Google.

But:

```javascript
e.preventDefault()
```

prevents navigation.

---

# 10. Main Working Code

This is the MOST important part.

---

## Event Delegation

```javascript
document.querySelector('#images').addEventListener('click', function(e)
```

Listener attached to parent (`ul`) instead of every image.

This technique is called:

# EVENT DELEGATION

Very efficient.

Instead of:

```javascript
img1.addEventListener(...)
img2.addEventListener(...)
img3.addEventListener(...)
```

One listener handles all.

---

# 11. querySelector()

```javascript
document.querySelector('#images')
```

Selects element using CSS selector.

Equivalent to:

```javascript
document.getElementById('images')
```

---

# 12. e.target.tagName

```javascript
console.log(e.target.tagName);
```

Returns clicked element tag name.

Example:

```text
IMG
```

or

```text
LI
```

Important:

HTML tag names are uppercase.

So:

```javascript
'IMG'
```

NOT:

```javascript
'img'
```

---

# 13. Safety Check

```javascript
if (e.target.tagName === 'IMG')
```

Why needed?

Because clicking `<ul>` or `<li>` should not remove them.

Only images should be removed.

---

# 14. parentNode

```javascript
let removeIt = e.target.parentNode
```

Suppose clicked:

```html
<li>
   <img id="owl">
</li>
```

Then:

```javascript
e.target
```

is:

```html
<img>
```

and:

```javascript
parentNode
```

becomes:

```html
<li>
```

---

# 15. remove()

```javascript
removeIt.remove()
```

Removes the `<li>` from DOM.

So clicked image disappears.

---

# 16. Alternative Remove Method

```javascript
removeIt.parentNode.removeChild(removeIt)
```

Old way of removing elements.

Equivalent to:

```javascript
remove()
```

---

# 17. Full Flow of Your Program

When image clicked:

---

### Step 1

Click occurs on image.

---

### Step 2

Event bubbles to `<ul id="images">`.

---

### Step 3

Listener runs.

---

### Step 4

```javascript
e.target
```

finds clicked image.

---

### Step 5

Checks:

```javascript
if(tagName === 'IMG')
```

---

### Step 6

Gets parent `<li>`.

---

### Step 7

Removes `<li>`.

---

# 18. Why Event Delegation is Powerful

Suppose 1000 images exist.

BAD:

```javascript
1000 event listeners
```

GOOD:

```javascript
1 listener on parent
```

Efficient + scalable.

---

# Final Important Concepts Used

| Concept          | Used? |
| ---------------- | ----- |
| DOM Selection    | ✅     |
| Event Listener   | ✅     |
| Event Object     | ✅     |
| Event Bubbling   | ✅     |
| stopPropagation  | ✅     |
| preventDefault   | ✅     |
| Event Delegation | ✅     |
| DOM Removal      | ✅     |
| parentNode       | ✅     |
| querySelector    | ✅     |

---
# Doubts 

Using your code, if you click the owl image:

```html
<img width="200px" id="owl" src="...">
```

then here's exactly what happens.

---

# 1. `e.target`

```javascript
console.log(e.target);
```

This gives the actual element that was clicked.

So output is roughly:

```html
<img id="owl">
```

(Actually it's a DOM object representing that image.)

---

# 2. `e.target.tagName`

```javascript
console.log(e.target.tagName);
```

`tagName` asks:

> "What type of HTML element is this?"

Since owl is an `<img>` tag:

```text
IMG
```

gets printed.

---

# So:

|Expression|Output|
|---|---|
|`e.target`|`<img id="owl">`|
|`e.target.tagName`|`"IMG"`|
|`e.target.id`|`"owl"`|

---

# Difference Between `e.target` and `e.currentTarget`

This is VERY important.

---

## `e.target`

👉 The element that ACTUALLY triggered the event.

If you click owl:

```javascript
e.target
```

is:

```html
<img id="owl">
```

---

## `e.currentTarget`

👉 The element whose event listener is currently running.

Your listener is attached to:

```javascript
document.querySelector('#images').addEventListener(...)
```

which means the listener belongs to:

```html
<ul id="images">
```

So:

```javascript
e.currentTarget
```

is:

```html
<ul id="images">
```

---

# In Your Exact Example

```javascript
document.querySelector('#images').addEventListener('click', function(e){

    console.log(e.target);
    console.log(e.currentTarget);

})
```

Click owl image.

Output:

```text
target → <img id="owl">
currentTarget → <ul id="images">
```

---

# Simple Memory Trick

## `target`

👉 "Who was clicked?"

## `currentTarget`

👉 "Whose listener is running?"

---

# Visual Understanding

```html
<ul id="images">        ← currentTarget
   <li>
      <img id="owl">    ← target
   </li>
</ul>
```

---

# Another Important Point

If you attached the listener directly to owl:

```javascript
document.getElementById('owl').addEventListener(...)
```

then BOTH become same:

```text
e.target = <img id="owl">
e.currentTarget = <img id="owl">
```

because:

- clicked element = owl
    
- listener element = owl
    

same thing.