  
function customRender(reactElement, container){ /* const domElement = document.createElement(reactElement.type) domElement.innerHTML = reactElement.children domElement.setAttribute('href', reactElement.props.href) domElement.setAttribute('target', reactElement.props.target) container.appendChild(domElement) */ const domElement = document.createElement(reactElement.type) domElement.innerHTML = reactElement.children for (const prop in reactElement.props) { if (prop === 'children') continue; domElement.setAttribute(prop, reactElement.props[prop]) } container.appendChild(domElement) } const reactElement = { type: 'a', props: { href: 'https://google.com', target: '_blank' }, children: 'Click me to visit google' } const mainContainer = document.querySelector('#root') customRender(reactElement, mainContainer) <!DOCTYPE html> <html lang="en"> <head> <meta charset="UTF-8"> <meta name="viewport" content="width=device-width, initial-scale=1.0"> <title>Custom React App</title> </head> <body> <div id="root"></div> <script src="./customreact.js"></script> </body> </html>

  

Your code is **correct**. It creates a custom renderer that mimics how React converts a JavaScript object into a real DOM element.

### Step-by-step execution

#### 1. `reactElement` object

```
const reactElement = {    type: 'a',    props: {        href: 'https://google.com',        target: '_blank'    },    children: 'Click me to visit google'}
```

This is just a JavaScript object representing

```
<a href="https://google.com" target="_blank">    Click me to visit google</a>
```

---

#### 2. Selecting the root

```
const mainContainer = document.querySelector('#root')
```

This selects

```
<div id="root"></div>
```

from your HTML.

---

#### 3. Calling

```
customRender(reactElement, mainContainer)
```

Now execution enters

```
function customRender(reactElement, container)
```

where

- `reactElement` = your object
    
- `container` = `<div id="root"></div>`
    

---

#### 4. Create DOM element

```
const domElement = document.createElement(reactElement.type)
```

Since

```
reactElement.type = "a"
```

this becomes

```
const domElement = document.createElement("a")
```

which creates

```
<a></a>
```

---

#### 5. Add text

```
domElement.innerHTML = reactElement.children
```

becomes

```
domElement.innerHTML = "Click me to visit google"
```

Now

```
<a>Click me to visit google</a>
```

---

#### 6. Loop through props

```
for (const prop in reactElement.props)
```

The loop runs twice because `props` contains

```
{    href: "https://google.com",    target: "_blank"}
```

### First iteration

```
prop = "href"
```

```
domElement.setAttribute(prop, reactElement.props[prop])
```

becomes

```
domElement.setAttribute("href", "https://google.com")
```

Now

```
<a href="https://google.com">    Click me to visit google</a>
```

---

### Second iteration

```
prop = "target"
```

becomes

```
domElement.setAttribute("target", "_blank")
```

Now

```
<a href="https://google.com" target="_blank">    Click me to visit google</a>
```

---

### 7. Append to root

```
container.appendChild(domElement)
```

becomes

```
document.querySelector("#root").appendChild(domElement)
```

So your HTML changes from

```
<div id="root"></div>
```

to

```
<div id="root">    <a href="https://google.com" target="_blank">        Click me to visit google    </a></div>
```

---

## Why this loop is better

Instead of writing

```
domElement.setAttribute('href', reactElement.props.href)domElement.setAttribute('target', reactElement.props.target)
```

you wrote

```
for (const prop in reactElement.props) {    domElement.setAttribute(prop, reactElement.props[prop])}
```

This makes your renderer generic.

For example, if tomorrow you write

```
const reactElement = {    type: "button",    props: {        id: "btn",        class: "red",        title: "Click Button",        disabled: true    },    children: "Submit"}
```

The same renderer automatically produces

```
<button    id="btn"    class="red"    title="Click Button"    disabled="true">    Submit</button>
```

without changing the `customRender` function.

---

## About this line

```
if (prop === 'children') continue;
```

In **your current object**, `children` is **not inside `props`**, so this condition never becomes true.

Your object is

```
{    type: 'a',    props: {        href: 'https://google.com',        target: '_blank'    },    children: 'Click me to visit google'}
```

Here,

- `type` → outside `props`
    
- `props` → contains only `href` and `target`
    
- `children` → outside `props`
    

So the loop only iterates over

```
hreftarget
```

The `continue` is there because React's internal element representation often stores `children` inside `props`, like this:

```
props: {    href: "https://google.com",    target: "_blank",    children: "Click me"}
```

If `children` were inside `props`, calling

```
domElement.setAttribute("children", "Click me")
```

would create an unwanted HTML attribute:

```
<a children="Click me"></a>
```

So skipping it is a good habit and makes your renderer closer to how React handles props.