  
 Your notes are good. Just clean up a few concepts and grammar like this:

---
https://github.com/hiteshchoudhary/js-hindi-youtube/blob/main/09_advance_one/promises.js
# Promises

A **Promise** represents the eventual completion or failure of an asynchronous operation.

It is like a placeholder for a value that will arrive in the future.

States of a Promise:

- **Pending** → initial state
    
- **Resolved/Fulfilled** → operation successful
    
- **Rejected** → operation failed
    

Promises are mainly used for:

- DB calls
    
- Network requests
    
- File handling
    
- Cryptography
    
- APIs
    

---

## Important Concept

`resolve()` → sends success result  
`reject()` → sends error/failure result

`.then()` handles resolved value  
`.catch()` handles rejected value  
`.finally()` runs no matter what happens

---

## Promise Chaining

```js
promiseFour
.then((user) => {
    console.log(user);
    return user.username;
})
.then((username) => {
    console.log(username);
})
```

Value returned from one `.then()` goes to the next `.then()`.

---

## Async/Await

`await` pauses execution until the promise settles.

async/await replaces the **consumption syntax** (`then`, `catch`, `finally`), but the underlying Promise still exists.

```js
const response = await promiseFive
```

`async/await` does not automatically handle errors gracefully, so we generally use `try...catch`.

```js
try {
   const response = await promiseFive
} catch(error) {
   console.log(error)
}
```

---

## Fetch API

`fetch()` itself returns a Promise.

```js
const response = await fetch(url)
```

`response.json()` also returns a Promise because converting response data into JSON takes time.

So this is required:

```js
const data = await response.json()
```

Without `await`, parsing may not finish before the next line executes.

---

## Key Understanding

Promises help JavaScript handle long tasks without blocking execution.
	
Instead of waiting and freezing the program:

- JS continues other work
    
- Promise completes later
    
- Then result is handled using `.then()` or `await`

```js
// Promise creation

const promiseOne = new Promise((resolve, reject) => {
    setTimeout(() => {
        console.log("Async task complete");
        resolve();
    }, 1000);
});

promiseOne.then(() => console.log("Promise consumed"));




// Direct promise handling

new Promise((resolve, reject) => {
    setTimeout(() => {
        console.log("Async task 2");
        resolve();
    }, 1000);
}).then(() => console.log("Async 2 resolved"));




// Passing data

const promiseThree = new Promise((resolve, reject) => {
    setTimeout(() => {
        resolve({ username: "Chai", email: "chai@example.com" });
    }, 1000);
});

promiseThree.then((user) => console.log(user));




// Chaining + catch + finally

const promiseFour = new Promise((resolve, reject) => {
    setTimeout(() => {

        let error = true;

        if (!error) {
            resolve({ username: "hitesh", password: "123" });
        } else {
            reject("ERROR: Something went wrong");
        }

    }, 1000);
});

promiseFour
.then((user) => {
    console.log(user);
    return user.username;
})
.then((username) => console.log(username))
.catch((error) => console.log(error))
.finally(() => console.log("Promise settled"));




// Async / Await

const promiseFive = new Promise((resolve, reject) => {
    setTimeout(() => {

        let error = true;

        if (!error) {
            resolve({ username: "javascript", password: "123" });
        } else {
            reject("ERROR: JS went wrong");
        }

    }, 1000);
});

async function consumePromiseFive() {

    try {
        const response = await promiseFive;
        console.log(response);
    } catch (error) {
        console.log(error);
    }

}

consumePromiseFive();

// Promise Version of the same thing given above->

const promiseFive = new Promise((resolve, reject) => {
    // async work
});

promiseFive
    .then((response) => {
        console.log(response);
    })
    .catch((error) => {
        console.log(error);
    })
    .finally(() => {
        console.log("Promise settled");
    });


// Fetch with async/await

// async function getAllUsers() {

//     try {

//         const response = await fetch(
//             "https://jsonplaceholder.typicode.com/users"
//         );

//         const data = await response.json();

//         console.log(data);

//     } catch (error) {

//         console.log(error);

//     }

// }

// getAllUsers();




// Fetch with then/catch

fetch("https://api.github.com/users/hiteshchoudhary")

.then((response) => response.json()) //being returned implicitly. Returns a promise

.then((data) => console.log(data))

.catch((error) => console.log(error));




// Promise.all()
// Used to handle multiple promises together
```


# Extra Cases

Yes, **as long as no error occurs**, all the `.then()` blocks keep running one after another and `.catch()` will not execute.

Example:

```js
Promise.resolve("Start")
.then((msg) => {
    console.log(msg);
    return "Step 1";
})
.then((msg) => {
    console.log(msg);
    return "Step 2";
})
.then((msg) => {
    console.log(msg);
    return "Step 3";
})
.catch((err) => {
    console.log("Error:", err);
});
```

Output:

```js
Start
Step 1
Step 2
Step 3
```

The `.catch()` never runs because nothing was rejected and no error was thrown.

---

### When does `.catch()` run?

#### Case 1: `reject()`

```js
Promise.reject("Something went wrong")
.then((data) => {
    console.log(data);
})
.catch((err) => {
    console.log(err);
});
```

Output:

```js
Something went wrong
```

The `.then()` is skipped.

---

#### Case 2: Error inside a `.then()`

```js
Promise.resolve("Start")
.then((msg) => {
    console.log(msg);
    throw new Error("Oops!");
})
.then(() => {
    console.log("This won't run");
})
.catch((err) => {
    console.log(err.message);
});
```

Output:

```js
Start
Oops!
```

After the error is thrown:

- Current `.then()` stops
    
- All subsequent `.then()` blocks are skipped
    
- Control jumps directly to `.catch()`
    

---

Think of it like a train:

```text
Promise
   ↓
then
   ↓
then
   ↓
then
   ↓
catch
```

- If everything succeeds → train passes through all the `then`s and never stops at `catch`.
    
- If any `then` throws an error or a promise gets rejected → train immediately jumps to `catch`.

# A few more cases->
### Use of then chaining ->

Eg1->

```js
Promise.resolve(10)
.then((num) => {
    return num * 2;   // 20
})
.then((result) => {
    return result + 5; // 25
})
.then((final) => {
    console.log(final);
});
```

Eg2-> Real Life Application->

### What's the point of `return` inside `.then()`?

Without `return`:

```js
Promise.resolve({    username: "hitesh",    password: "123"}).then((user) => {    console.log(user);}).then((username) => {    console.log(username);});
```

Output:

```js
{ username: 'hitesh', password: '123' }undefined
```

Why?

Because the first `.then()` didn't return anything, so JavaScript implicitly returns:

```js
return undefined;
```

The next `.then()` receives `undefined`.

---

### With `return`

```js
Promise.resolve({
    username: "hitesh",
    password: "123"
    })
.then((user) => {    
		return user.username;
		})
		.then((username) => {
		    console.log(username);
		    });
```

Output:

```
hitesh
```

Now the second `.then()` receives `"hitesh"`.

---

### Real-world example

Imagine fetching user data:

```
getUser().then((user) => {    return user.id;}).then((id) => {    return getOrders(id);}).then((orders) => {    console.log(orders);}).catch((err) => {    console.log(err);});
```

Flow:

```
getUser()    ↓user object    ↓user.id    ↓orders of that user    ↓display orders
```

Each step depends on the previous step's result.

---

### Why not do everything in one `.then()`?

You could:

```
getUser().then((user) => {    const id = user.id;    const orders = getOrders(id);    console.log(orders);});
```

But when there are many async operations, nesting becomes messy.

Promise chaining:

```
getUser().then(user => user.id).then(id => getOrders(id)).then(orders => console.log(orders))
```

is cleaner and easier to read.

### Rule to remember

Inside `.then()`:

```
return value;
```

➡️ passes `value` to the next `.then()`.

```
return anotherPromise;
```

➡️ waits for that promise to finish, then passes its resolved value to the next `.then()`.

That's the main reason Promise chaining exists. It lets you build a sequence of asynchronous steps where each step receives the output of the previous one.

--- 
# Complete Fetch Explaination 

Let's first understand **`fetch()`**, because everything in that code revolves around it.

# 1. What is `fetch()`?

`fetch()` is a built-in JavaScript function used to make HTTP requests to servers/APIs.

Example:

```js
fetch("https://api.github.com/users/hiteshchoudhary")
```

This sends a **GET request** to GitHub asking:

> "Give me information about the user hiteshchoudhary."

---

# 2. What does fetch return?

It **does NOT return the data immediately**.

It returns a **Promise**.

```js
const response = fetch("https://api.github.com/users/hiteshchoudhary");

console.log(response);
```

Output:

```js
Promise { <pending> }
```

Why?

Because contacting a server takes time.

```text
Your JS code
      ↓
Send request to GitHub
      ↓
Wait for internet
      ↓
GitHub sends response
      ↓
Promise resolves
```

---

# 3. Using fetch with async/await

This is the commented code in your screenshot:

```js
async function getAllUsers() {

    const response = await fetch(
        "https://jsonplaceholder.typicode.com/users"
    );

    console.log(response);
}
```

### What happens?

Step 1:

```js
fetch(...)
```

returns a Promise.

Step 2:

```js
await fetch(...)
```

waits until the Promise resolves.

Step 3:

```js
response
```

contains a Response object.

Something like:

```js
Response {
   status: 200,
   ok: true,
   ...
}
```

---

# 4. Why do we need `.json()`?

The server sends data as JSON text.

To convert it into a JavaScript object:

```js
const data = await response.json();
```

Now:

```js
console.log(data);
```

prints:

```js
[
  {
    id: 1,
    name: "Leanne Graham"
  },
  ...
]
```

---

# Complete Async/Await Flow

```js
async function getAllUsers() {

    try {

        const response = await fetch(
            "https://jsonplaceholder.typicode.com/users"
        );

        const data = await response.json();

        console.log(data);

    } catch (error) {

        console.log(error);

    }

}

getAllUsers();
```

---

# Now the Promise Version

Your code:

```js
fetch("https://api.github.com/users/hiteshchoudhary")

.then((response) => response.json())

.then((data) => console.log(data))

.catch((error) => console.log(error));
```

Let's break it down.

---

## Step 1

```js
fetch("https://api.github.com/users/hiteshchoudhary")
```

Returns a Promise.

---

## Step 2

```js
.then((response) => response.json())
```

When fetch succeeds:

```js
response
```

contains:

```js
Response {
   status: 200,
   ...
}
```

Then:

```js
response.json()
```

is called.

Important:

```js
response.json()
```

ALSO RETURNS A PROMISE.

Many beginners miss this.

---

## Why another Promise?

Converting the response body to JavaScript objects also takes time.

So:

```js
response.json()
```

returns:

```js
Promise
```

---

## Step 3

```js
.then((data) => console.log(data))
```

This waits for:

```js
response.json()
```

to finish.

Then:

```js
data
```

contains:

```js
{
   login: "hiteshchoudhary",
   id: ...
}
```

and prints it.

---

## Step 4

```js
.catch((error) => console.log(error))
```

Runs if any Promise fails.

---

# Visual Flow

```text
fetch(url)
    ↓
Promise<Response>
    ↓
.then(response => response.json())
    ↓
Promise<Data>
    ↓
.then(data => console.log(data))
    ↓
Actual User Data
```

---

# Async/Await Equivalent

The Promise code:

```js
fetch(url)
.then((response) => response.json())
.then((data) => console.log(data))
.catch((error) => console.log(error))
```

is exactly equivalent to:

```js
try {

    const response = await fetch(url);

    const data = await response.json();

    console.log(data);

} catch(error) {

    console.log(error);

}
```

Notice there are **two awaits**:

```js
await fetch(url);
await response.json();
```

because both operations return Promises.

This is one of the most important concepts in modern JavaScript interviews: **`fetch()` returns a Promise, and `response.json()` also returns a Promise.**


# Promise.all

`Promise.all()` is used when you have **multiple promises** and you want to wait until **all of them finish successfully**.

---

### Without Promise.all()

Suppose you have 3 API calls:

```js
const p1 = fetch("/users");
const p2 = fetch("/posts");
const p3 = fetch("/comments");
```

You could do:

```js
p1.then(...)
p2.then(...)
p3.then(...)
```

But they finish independently.

---

### With Promise.all()

```js
Promise.all([p1, p2, p3])
.then((results) => {
    console.log(results);
})
.catch((error) => {
    console.log(error);
});
```

`Promise.all()` waits for **all 3 promises**.

```text
p1 ✓
p2 ✓
p3 ✓
↓
then() runs
```

---

## Simple Example

```js
const p1 = Promise.resolve("A");
const p2 = Promise.resolve("B");
const p3 = Promise.resolve("C");

Promise.all([p1, p2, p3])
.then((values) => {
    console.log(values);
});
```

Output:

```js
["A", "B", "C"]
```

Notice:

```js
values[0] -> "A"
values[1] -> "B"
values[2] -> "C"
```

The results come back in the **same order** as the array.

---

## Different Timings

```js
const p1 = new Promise(resolve =>
    setTimeout(() => resolve("First"), 3000)
);

const p2 = new Promise(resolve =>
    setTimeout(() => resolve("Second"), 1000)
);

Promise.all([p1, p2])
.then((data) => {
    console.log(data);
});
```

Output after **3 seconds**:

```js
["First", "Second"]
```

Even though `p2` finished first, `Promise.all()` waited for **both**.

---

## What if one Promise fails?

```js
const p1 = Promise.resolve("A");
const p2 = Promise.reject("Error");
const p3 = Promise.resolve("C");

Promise.all([p1, p2, p3])
.then((data) => {
    console.log(data);
})
.catch((err) => {
    console.log(err);
});
```

Output:

```js
Error
```

As soon as **one promise rejects**, the entire `Promise.all()` rejects.

```text
p1 ✓
p2 ✗
p3 (doesn't matter)
↓
catch()
```

---

## Async/Await Version

```js
async function getData() {
    try {
        const results = await Promise.all([
            fetch("/users"),
            fetch("/posts"),
            fetch("/comments")
        ]);

        console.log(results);
    } catch (error) {
        console.log(error);
    }
}
```

---

### Interview Definition

> `Promise.all()` takes an array of promises and returns a new promise that resolves when all input promises resolve, or rejects immediately if any one of them rejects.

### Memory Trick

```text
Promise.all()

ALL succeed  → then()
ONE fails    → catch()
```

There are also related methods:

```js
Promise.all()
Promise.race()
Promise.any()
Promise.allSettled()
```

and interviewers often ask the difference between these four.