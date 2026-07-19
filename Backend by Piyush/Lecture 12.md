Your notes are mostly correct, but there are a few misconceptions. Here's a cleaned-up, accurate version in the same short-note style.

---
HTML rendering is faster as data is rendered as soon as it comes , it is following SSR(Server side rendering)
JSON rendering is slower as CSR(client side rendering)
# What is REST API?

REST (Representational State Transfer) is an **architectural style** for designing APIs over HTTP.

**API** = **Application Programming Interface**
## 1) Client-Server Architecture

- Client and Server should be **independent** of each other.
    
- The server only provides data/resources.
    
- The client decides **how to display (render)** the data.
    

### Example

Suppose a client requests blogs.

### Option 1: Send HTML (SSR)

- Server fetches data from DB.
    
- Server renders HTML.
    
- Client directly displays the HTML.
    

✅ Best when the client is **only a web browser**.

### Option 2: Send Raw Data (REST API)

- Server sends data as **JSON** (or XML in older systems).
    
- Client renders the UI using the JSON.
    

✅ Best for **multiple clients** (Web, Android, iOS, Alexa, etc.).

> **JSON** → Modern standard  
> **XML** → Older format

### Which one should you use?

- **Only Browser/Web App → Send HTML (SSR)**
    
- **Cross-platform (Web + Mobile + Others) → Send JSON**
    

> **Note:** SSR is **not** used to "solve" dependency. It's simply another way of rendering pages. REST APIs avoid tying the server to one presentation format by returning data instead of HTML.

---

## 2) Respect HTTP Methods

Use the correct HTTP method for the correct operation.

|Method|Purpose|Example|
|---|---|---|
|GET|Read data|`GET /users`|
|POST|Create data|`POST /users`|
|PUT|Replace entire resource|`PUT /users/:id`|
|PATCH|Update part of a resource|`PATCH /users/:id`|
|DELETE|Delete resource|`DELETE /users/:id`|

### ❌ Bad

```text
POST /createUser
POST /updateUser
GET /getUser
```

Action is written inside the URL.

### ✅ RESTful

```text
GET    /users
POST   /users
PUT    /users/:id
PATCH  /users/:id
DELETE /users/:id
```

The **HTTP method** tells the action, and the **URL** identifies the resource.

---

## Express Responses

### Send JSON

```js
res.json(data);
```

Returns a JSON response.

### Send Plain Text / HTML

```js
res.send("Hello");
```

or

```js
res.send("<h1>Hello</h1>");
```

### Render a Template (EJS, Pug, Handlebars, etc.)

```js
res.render("home");
```

Renders a server-side view/template.

---

## Quick Revision

- REST = Architectural style for HTTP APIs.
    
- Client and Server are independent.
    
- Server exposes **resources**, not actions.
    
- Use **JSON** for cross-platform clients.
    
- Use **HTML (SSR)** when serving only web pages.
    
- Respect HTTP methods:
    
    - `GET` → Read
        
    - `POST` → Create
        
    - `PUT` → Replace
        
    - `PATCH` → Partial Update
        
    - `DELETE` → Delete
        
- Express:
    
    - `res.json()` → JSON
        
    - `res.send()` → Text/HTML
        
    - `res.render()` → Server-side template rendering