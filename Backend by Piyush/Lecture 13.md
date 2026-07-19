# Building REST API's using Node and Express.js

### Tasks

```
REST API (JSON)

GET    /api/users         → List all users

GET    /api/users/1       → Get the user with ID 1
GET    /api/users/2       → Get the user with ID 2

POST   /api/users         → Create a new user

PATCH  /api/users/1       → Update/Edit the user with ID 1

DELETE /api/users/1       → Delete the user with ID 1
```

## Dynamic Path Parameters

```text
GET /api/users/:id
```

- `:id` → **Route parameter (variable)**.
    
- It represents the **ID** of the resource.
    

### Examples

```text
GET /api/users/1    → Get user with ID 1
GET /api/users/25   → Get user with ID 25
GET /api/users/100  → Get user with ID 100
```

### In Express

```js
app.get("/api/users/:id", (req, res) => {
    const id = req.params.id;

    return res.send(`User ID: ${id}`);
});
```

### Short Note

> `:id` is a **dynamic path (route) parameter** that acts as a variable in the URL and is accessed using `req.params.id`.

---

# Code 