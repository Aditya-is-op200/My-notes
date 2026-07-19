
![[Pasted image 20260530235845.png]]

```md
The `Computer/Mobile` can be a browser. We have to create a `server`. The server needs to respond to the requests.

We will be making it using `Express`, and we will have to `listen`.

We might have to listen at multiple places, such as:

- `/:` Home Route
- `/login:` Login Setup
- `/signup:` Signup Setup
- `/profile:` Profile Setup
- `/dashboard:` Dashboard Setup
- `/logout:` Logout Setup

We will be handling GET requests.
For eg-> typing any url in browser is a form of a get_request()
Each route listens for requests and responds accordingly.
```

# Step 2: Create an empty Node application 
 #### Step 1
 Type in terminal-> `npm init` 
 Meaning -> Node package manager se ek application ko initialize kardo .
Step 2
![[Pasted image 20260702113335.png]]
Fill the following accrdingly . This creates package.json file . 
 ![[Pasted image 20260531144628.png]]

Note-> Basic JS 101->
If u can see a file using ls , then u can run it as well by doing node filename.extension

![[Pasted image 20260702120005.png]]
 script se script commmands bana sakte hai , used more at production time , kisi bhi name se sceript bana sakte .

# Step 3 -> Now backend banate hai 

Pehle express padhna hoga . 
Express is Fast, unopinionated, minimalist *web framework* for Node.js
Fir usko apne terminal pe jaake install karnege using 
`npm install express` ye kiya naki `npm install express --save`

### The code has been copied from express website only
![[Pasted image 20260601213359.png]]




---
### Difference b/w Port and Route->

| Port                   | Route              |
| ---------------------- | ------------------ |
| Communication endpoint | URL path           |
| Example: 3000          | Example: /login    |
| Server listens on it   | Client requests it |

---

![[Pasted image 20260702141722.png]]
# Step 3 -> Make the application production ready 

Note ->
• Development me hum values hardcode kar dete hain (e.g., `const port = 3000`), lekin production me aisa nahi karna chahiye.

• Kuch information sensitive hoti hai aur public nahi dikhni chahiye:
  - Database Name
  - Database Password
  - API Keys
  - JWT Secret

• Local machine par port `3000` free ho sakta hai, lekin production server par zaruri nahi ki wahi port available ho. Hosting provider apna PORT provide karta hai.

• Isi tarah development aur production ke configurations alag hote hain.

• In sab configurations ko securely manage karne ke liye hum **dotenv** package aur **.env** file ka use karte hain.

---
## GPTed full process->
## `.env` File – Notes

### Location

- Create the `.env` file in the **root directory** of the project (same level as `package.json`).
    

```text
Project/
│── node_modules/
│── .env      ✅
│── package.json
│── index.js
```

---

### Why do we use `.env`?

- Store **environment variables** separately from the source code.
    
- Keep sensitive information secure:
    
    - Database URL/Name
        
    - Database Password
        
    - API Keys
        
    - JWT Secret
        
    - PORT
        

---

### Example

**.env**

```env
PORT=3000
DB_NAME=chai
DB_PASSWORD=12345
```

**index.js**

```js
require("dotenv").config();

const port = process.env.PORT || 3000;
```

---

### Rules

- No quotes (`" "` or `' '`).
    
- No spaces around `=`.
    
- One variable per line.
    

---

### Interview Point

**Q. Where should the `.env` file be placed?**

**Answer:**  
It should be placed in the **root directory of the project** (same level as `package.json`) so that `dotenv` can load the environment variables.

# Full Code till now ->

```js
require('dotenv').config()

//For accessing variables use process.env.___            ___ dash represnts whatever variable u have stored in the .env file

  

//The below has come from express js

const express = require('express');

/*the above line is the alternate way of writing->

import express from "express"

*/

const app = express();

/* App is a very powerful variable

Understand it like this -> Math.pie , Math.sqrt ye sab karsakte to waise hi App me bhi bohot saari functionalities aajati .

*/

  

const port = 4000;

//there are 65k ports , many of them are free , 3000 ki jagah 4000 bhi use kar sakte the

  

app.get('/', (req, res) => {

  res.send('Hello World!');

});

  

app.get('/twitter' , (req , res) =>{

  res.send('hello twitter');

});

app.get('/login' , (req , res)=>{

  res.send('<h1>Hello , Login at Chai aur code</h1>')

});

app.listen(port, () => {

  console.log(`Example app listening on port ${port}`);

});

app.listen(process.env.PORT , () => {

  console.log(`Example app listening on port in production ${process.env.PORT}`);

});
```


---

# Step 4 -> Finally Deployment 

Deployment ke liye multiple websites hai , but hum digital ocean ka use karre . 
ssh keys setup karo incase naa ho ,
fir git init karo , fir git add.readme se pehle ruko apne system pe jaake ek .gitignore wali file banao jisse aisi cheezein jo recreate karsakte hai to unhe daalne ki jarurat nhi also those jo private ho wo bhi , ab jaise node_modules hai useey npm install se wapas laa hi sakte hai to kyu hi daale koi point nhi ![[Pasted image 20260702142553.png]]



---
# Extra Step , read at last.
### Best Practice

- Never upload the `.env` file to GitHub.
    
- Add `.env` to `.gitignore` because it contains sensitive credentials.

# ⭐ Interview Questions

### Q1. Difference between `app.listen()` and `app.get()`?

**Answer:**

- `app.listen()` starts the Express server and listens on a port.
- `app.get()` defines how the server responds to a GET request for a specific route.

---

### Q2. Why doesn't Node.js reflect changes automatically?

**Answer:**  
Node.js loads the application into memory only once when the server starts. It does not watch source files for changes. Therefore, after modifying the code, the server must be restarted. Tools like **Nodemon** automatically detect changes and restart the Node process.

---

### Q3. What is Hot Module Replacement (HMR)?

**Answer:**  
Hot Module Replacement is a feature provided by Vite (or similar bundlers) that detects file changes and replaces only the updated module without restarting the development server.

---

### Q4. What is Nodemon?

**Answer:**  
Nodemon is a development tool that watches project files and automatically restarts the Node.js server whenever a file changes.

---

# One-Line Revision

- **Express** → Web framework for Node.js.
- **app** → Main Express application object.
- **Port** → Door through which clients connect (e.g., 3000).
- **Route** → URL path (e.g., `/login`).
- **app.listen()** → Starts the server.
- **app.get()** → Handles GET requests.
- **req** → Client request.
- **res** → Server response.
- **res.send()** → Sends response to client.
- **React HMR** → Replaces changed module, no restart.
- **Node** → Loads code once into memory.
- **Nodemon** → Watches files and automatically restarts the Node server.
# Doubt ->
Bahut achhe questions hain. Dono ka answer alag concept hai.

---

# Question 1

> **Agar 3000 available nahi hai aur 4000 bhi available nahi hai to kya hoga?**

**Important correction:**

Ye line

```js
const port = process.env.PORT || 4000;
```

**3000 unavailable hone par automatically 4000 try nahi karti.**

Bahut log ye galat samajhte hain.

`||` **port available hai ya nahi** check nahi karta.

Ye sirf check karta hai:

> **`process.env.PORT` ki value hai ya nahi.**

### Example 1

```env
PORT=3000
```

To

```js
const port = process.env.PORT || 4000;
```

ban jayega

```js
const port = 3000;
```

Ab agar **3000 already kisi aur application ne use kar rakha hai**, to Node error dega:

```text
Error: listen EADDRINUSE: address already in use :::3000
```

Ye **4000 par automatically switch nahi karega.**

---

### Kab 4000 use hoga?

Sirf tab jab

```env
PORT
```

exist hi na kare.

Jaise:

```env
DB_NAME=chai
```

To

```js
const port = process.env.PORT || 4000;
```

banega

```js
const port = 4000;
```

---

# Question 2

> **Mujhe pata hai fallback 4000 hai, to kya main direct localhost:4000 open kar sakta hu?**

**Answer: Depends on kis port par server actually chal raha hai.**

### Case 1

Agar `.env` me hai

```env
PORT=3000
```

to server sun raha hai:

```text
localhost:3000
```

Isliye

```text
localhost:4000
```

nahi chalega.

---

### Case 2

Agar `.env` me PORT hi nahi hai

```env
DB_NAME=chai
```

to

```js
const port = process.env.PORT || 4000;
```

4000 use karega.

Ab

```text
localhost:4000
```

chalega.

---

# Ek analogy

Socho tumne bola:

> Agar mummy ghar pe hongi to unse baat karunga, warna papa se.

```js
const person = mummy || papa;
```

Agar mummy ghar pe hain,

to papa ke paas **jaoge hi nahi**.

Waise hi

```js
const port = process.env.PORT || 4000;
```

Agar `process.env.PORT` ki value mil gayi,

to `4000` ko dekha bhi nahi jayega.

---

# Interview Point

`process.env.PORT || 4000` **does not check whether port 3000 is free or occupied.** It only checks whether the environment variable `PORT` has a value. If the specified port is already in use, Node.js throws an `EADDRINUSE` error. The fallback (`4000`) is used **only when `process.env.PORT` is undefined or empty**, not when the chosen port is unavailable.

This distinction is very important and is a common point of confusion when learning Express.

---

Absolutely. Here are **concise but complete notes** covering everything you learned in this backend deployment module. These are designed for **quick revision before interviews or future projects**.

---

# 📒 Backend Deployment Notes (Summary)

# 1. Express.js

- Express.js is a minimal and popular framework built on top of Node.js.
    
- It helps create web servers and APIs easily.
    

```js
const express = require("express");
const app = express();
```

`app` is the Express application object and provides methods like:

- `app.get()`
    
- `app.post()`
    
- `app.put()`
    
- `app.delete()`
    
- `app.listen()`
    

---

# 2. Creating Routes

Routes define what should happen when a user visits a URL.

```js
app.get("/", (req, res) => {
    res.send("Hello World");
});
```

Example routes:

```
/
```

```
/twitter
```

```
/login
```

```
/github
```

---

# 3. app.get()

Syntax

```js
app.get(path, callback)
```

Example

```js
app.get("/login", (req, res) => {
    res.send("Login Page");
});
```

- Handles **GET requests**
    
- Callback executes whenever the route is visited.
    

---

# 4. app.listen()

Starts the server and makes it listen for incoming requests.

```js
app.listen(port, () => {
    console.log("Server Running");
});
```

Without `app.listen()`, the server never starts.

---

# 5. app.get() vs app.listen()

|app.get()|app.listen()|
|---|---|
|Creates a route|Starts the server|
|Executes when a request comes|Executes once while starting|
|Multiple allowed|Only one required|

---

# 6. res.send()

Sends data back to the client.

Example

```js
res.send("Hello");
```

Can send

- Text
    
- HTML
    
- JSON
    
- Buffers
    

Example

```js
res.send("<h1>Hello</h1>");
```

---

# 7. res.json()

Used to send JSON responses.

Example

```js
res.json({
    name: "Aditya",
    age: 21
});
```

Automatically converts JavaScript objects into JSON.

---

# 8. JSON

JSON = JavaScript Object Notation

Used for communication between frontend and backend.

Example

```json
{
    "name":"Aditya",
    "age":21
}
```

---

# 9. Development vs Production

Development

- Local machine
    
- Debugging
    
- Frequent changes
    

Production

- Live server
    
- Used by users
    
- Secure
    
- Optimized
    

---

# 10. Why .env?

Never hardcode

- Database Password
    
- API Keys
    
- JWT Secret
    
- Port Number
    

Instead use

```
.env
```

Example

```env
PORT=3000
DB_NAME=mydatabase
DB_PASSWORD=12345
JWT_SECRET=abcdef
```

---

# 11. dotenv

Loads variables from `.env` into Node.

Install

```bash
npm install dotenv
```

Use

```js
require("dotenv").config();
```

Access

```js
process.env.PORT
```

---

# 12. process.env

Stores environment variables.

Example

```js
process.env.DB_NAME
```

Example

```js
process.env.PORT
```

---

# 13. Fallback Port

```js
const port = process.env.PORT || 4000;
```

Meaning

- Use `.env` port if available.
    
- Otherwise use `4000`.
    

If both ports are busy →

Server throws

```
EADDRINUSE
```

---

# 14. Why not hardcode ports?

Your PC

```
3000
```

Production Server

```
Maybe 3000 unavailable
```

Hence

```js
process.env.PORT
```

---

# 15. .env.example

Never upload

```
.env
```

Instead upload

```
.env.example
```

Example

```env
PORT=3000
DB_NAME=your_database_name
DB_PASSWORD=your_database_password
JWT_SECRET=your_jwt_secret
```

Purpose

Lets other developers know which variables are required.

---

# 16. .gitignore

Prevents files from being uploaded.

Example

```
node_modules/

.env
```

---

# 17. package.json

Contains

- Project metadata
    
- Scripts
    
- Dependencies
    
- DevDependencies
    

---

# 18. Dependencies

Installed using

```bash
npm install express
```

Stored inside

```json
dependencies
```

Needed in production.

---

# 19. Dev Dependencies

Install

```bash
npm install --save-dev nodemon
```

Stored inside

```json
devDependencies
```

Only needed while developing.

---

# 20. npm install

Reads

```
package.json
```

Installs every dependency automatically.

No need to upload

```
node_modules
```

---

# 21. Nodemon

Automatically restarts the server whenever a file changes.

Install

```bash
npm install --save-dev nodemon
```

Script

```json
"dev":"nodemon index.js"
```

Run

```bash
npm run dev
```

---

# 22. Node vs Nodemon

Node

```
Save
↓

Nothing happens

↓

Restart manually
```

Nodemon

```
Save

↓

Automatically restarts server

↓

Changes visible instantly
```

Still need to **save** (`Ctrl + S`).

---

# 23. Scripts

Example

```json
"scripts": {
    "start":"node index.js",
    "dev":"nodemon index.js",
    "shuru":"node index.js"
}
```

Run

```bash
npm start
```

or

```bash
npm run dev
```

---

# 24. Git Workflow

Check changes

```bash
git status
```

Stage

```bash
git add .
```

Commit

```bash
git commit -m "message"
```

Push

```bash
git push origin main
```

---

# 25. README.md

Purpose

Explains

- Project
    
- Installation
    
- Routes
    
- Screenshots
    
- Technologies
    
- Setup
    

GitHub automatically renders it.

---

# 26. Assets Folder

Stores screenshots.

Example

```
assets/
```

Used in README

```md
![Home](./assets/home-route.png)
```

or

```html
<img src="./assets/home-route.png" width="900">
```

---

# 27. Project Structure

```
Project
│
├── assets/
├── node_modules/
├── .env
├── .env.example
├── .gitignore
├── README.md
├── index.js
├── package.json
└── package-lock.json
```

---

# 28. Production Workflow

```
Create Project

↓

Install Packages

↓

Create Routes

↓

Use dotenv

↓

Configure .gitignore

↓

Create .env.example

↓

Configure Nodemon

↓

Write README

↓

Push to GitHub

↓

Deploy
```

---

# ⭐ Interview Revision (Must Remember)

- Express is a framework built on Node.js.
    
- `app.get()` creates routes.
    
- `app.listen()` starts the server.
    
- `res.send()` sends text/HTML.
    
- `res.json()` sends JSON.
    
- `.env` stores secrets and configuration.
    
- `dotenv` loads `.env` into `process.env`.
    
- Use `process.env.PORT || 4000` for portability.
    
- Never push `.env` to GitHub.
    
- Push `.env.example` instead.
    
- `node_modules` should never be pushed.
    
- `package.json` manages dependencies and scripts.
    
- Nodemon automatically restarts the server after saving changes.
    
- `README.md` documents the project.
    
- Git workflow:
    
    - `git status`
        
    - `git add .`
        
    - `git commit`
        
    - `git push`
        

---

# 🧠 One-line Concept Map

```
Node.js
   ↓
Express
   ↓
Routes (app.get)
   ↓
Responses (res.send / res.json)
   ↓
Server (app.listen)
   ↓
Environment Variables (.env + dotenv)
   ↓
Development (Nodemon)
   ↓
Git (.gitignore)
   ↓
GitHub (README + assets)
   ↓
Production Deployment
```

These notes summarize the complete module you just finished and should be enough for quick revision before interviews or when you revisit backend development.