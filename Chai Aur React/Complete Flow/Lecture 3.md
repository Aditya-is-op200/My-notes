Remember , JS khudse html se jaake connect nhi hoti karna padta hai although uska ek exception hai given below .

# How project is running in create-react-app flow->

`node_modules` npm install karne se ye package install hota hai aapke folder me .

`.gitignore` is a file where what u want to push or what u dont is all mentioned there . 

`package-lock.json` ye hai ki isme apki saari dependencies lock ho jaati hai ki aapka program isi version pe chalega .

```html
<noscript> You need to enable js to run this <noscript>
This tag is used to give message if the js is not enabled
```


React creates its own DOM that is known as virtual DOM and then it compares it with the main DOM and only chnages elements that are different . 

JSX power => Javascript ke through apne html elements ko render kar sakte ho . Aur jo jsx hai wo almost html jaisa hi dikhega 

![[Pasted image 20260627160203.png]]

Jo ye strict mode hai ye development in safe mode ke liye use hota hai. 
Ab ye app hai kya cheeze? Ye neeche diya hua hai , so basically its a function that returns a h1 tag aur last me function ko export karadiya .

So, Its a very intresting syntax jisme , app ek function lo , function ke andar html return karo Aur react us html ko render karwa dega as seen above . 
SO WE ARE ABLE TO WRITE HTML USING JS . 
Iske Advantages -> 
We got programming cababilites in html . 
![[Pasted image 20260627160332.png]]
Notice-> Even though humne Javascript html file me load nhi kari firbhi index.js render hogyi . This is done by the react-scripts present in the package.json folder .
![[Pasted image 20260627161654.png]]
Jab hum Create app se react scripts banate hai to json folder me ye hota hai , jo automatically embed kardeta hai index.html me index.js load kardeti .
Proof of it->
Pg source check kare toh usme wo highlighted line humne add nhi ki phir bhi added hai . 

![[Pasted image 20260627162046.png]]
![[Pasted image 20260627162314.png]]


# How react app is running in the vite way and it's flow -> 

![[Pasted image 20260627162747.png]] 


![[Pasted image 20260627165201.png]]


Here's a short explanation you can add to your notes:

> **`main.jsx`** is the entry point of the React application. It imports the **`App`** component and renders it inside the `<div id="root">` in `index.html`. **`App.jsx`** acts as the root component of your application and can import other components, such as **`Chai.jsx`**. In this way, the rendering flow is:
> 
> **`index.html` → `main.jsx` → `App.jsx` → `Chai.jsx`**

Or even shorter:

```text
index.html
     ↓
main.jsx (Entry point)
     ↓
App.jsx (Root component)
     ↓
Chai.jsx (Child component)
```

This is the basic component hierarchy in a React application.


## Why do we use `<> </>`?

A React component **must return only one parent element**.

❌ This is **not allowed** because there are three separate elements:

```js
return (
  <Chai />
  <h1>Chai aur React</h1>
  <p>Test para</p>
)
```

React doesn't know which one is the single root element.

---

### Option 1: Wrap everything in a `<div>`

```js
return (
  <div>
    <Chai />
    <h1>Chai aur React</h1>
    <p>Test para</p>
  </div>
)
```

Here, `<div>` becomes the **single parent element**, so React is happy.

---

### Option 2: Wrap everything in a Fragment (`<> </>`) ✅

```js
return (
  <>
    <Chai />
    <h1>Chai aur React</h1>
    <p>Test para</p>
  </>
)
```

A Fragment also acts as a **single parent**, **but it does not create an extra HTML element** in the browser.

---

# Note and important learnings ->

Jab bhi aap components banate hai , chai in this case is a component unka name Capitalised rakho.
Even files jo create karo unka name bhi capitalized rakho.

Also many libraries will force u to return jsx not js . for eg vite in this case . 
Vite me by default hi lena hota hai 
Infact create-react app me bhi jo component banaya usey bhi jsx bana sakte the .


Yes, both things are related but are different aspects. A Single Page Application (SPA) is a type of web app where the entire site loads within a single HTML page. When the user navigates, the page doesn’t reload entirely—only the content changes. The benefit is that the site feels faster, provides a smoother user experience, and makes it easier to create dynamic interfaces.

Now, about components: In React, we break the UI into small, reusable components. You create a component once and import it wherever you need it. This is helpful in an SPA because when parts of the page need to change, you reuse those components instead of duplicating code, making it easier to maintain.