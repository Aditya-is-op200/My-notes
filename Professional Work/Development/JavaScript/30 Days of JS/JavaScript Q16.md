![[Pasted image 20260523032246.png]]

fetch tasks are given priority uski alag se ek priority queue banti , when two settimes are of same interval then it is given priority , obvioulsy agar wait hi 5 sec hai fetch wale part me aur ussey pehle normal task queue me task ho ja ra to use prefer karte . 

![[Pasted image 20260523032504.png]]

fetch api is divided into two parts , ek webbrowsser handle karta aur dusra jo left me diya hai , wo saare fields private hai jinko hum access nhi karsakte , so as per network req agar pass hota to onfulfilled[] me as a function jaata nhi to onRejection[] me jaata , also if HTTP error 404 or something like that is coming so it basically goes to onFulfilled[] bcoz wo complete hora result usi liye to usme aara . And then both these fields data goes inside Data thing which is initially undefined  given there that is then sent to the response in global memory 

# IMP
![[Pasted image 20260523032851.png]]

# Note ->

Fetch request ke sath agar aur data bhejna hua jaise for eg some password and email , toh documentation me tareeke diye hai mdn wale.
So ways to do it given below {although error likha hai vha i didnt get jab padhna dhang se to pata chalega .}
![[Pasted image 20260523033104.png]]

---

# Callbacks

```js
// callback = a function passed as an argument
// to another function

// Used for:
// 1. Reading a file
// 2. Network requests
// 3. Interacting with databases

// "Hey, when you're done, call this next."
```

---

```js
hello(wait);

function hello(callback){

    console.log("Hello!");

    callback();

}

function wait(){

    console.log("Wait!");

}

function leave(){

    console.log("Leave!");

}

function goodbye(){

    console.log("Goodbye!");

}
```

### Output

```js
Hello!
Wait!
```

---

```js
sum(displayConsole, 1, 2);

function sum(callback, x, y){

    let result = x + y;

    callback(result);

}

function displayConsole(result){

    console.log(result);

}
```

### Output

```js
3
```

---

```html
<!DOCTYPE html>

<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>My website</title>

    <link rel="stylesheet" href="style.css">

</head>

<body>

    <h1 id="myH1"></h1>

    <script src="index.js"></script>

</body>

</html>
```

---

```js
sum(displayPage, 1, 2);

function sum(callback, x, y){

    let result = x + y;

    callback(result);

}

function displayConsole(result){

    console.log(result);

}

function displayPage(result){

    document.getElementById("myH1").textContent = result;

}
```

### Output on webpage

```js
3{bold like h1}
```

