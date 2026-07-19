Note 1->
![[Pasted image 20260706111404.png]]
because hum chahte hai ki humare jitne bhi environment variables hai wo har jagah present rhe for use toh isko sabse upar constants.js file me likh liya karo .
#### Please use the UPDATED version this doesn't work anymore.
---
Note 2-> Whenever we have to use middleware or do some system configurations we use 
`app.use`

---
Note 3 -> Why app.on before app.listen?

Because if server throws an error while starting

we already have a listener.

---
Note 4->
# Why app.js exists separately?

Instead of writing everything inside index.js

We separate concerns.

Think

```
index.js  only starts server
```

while

```
app.js     configures express
```

Much cleaner.

---

![[Pasted image 20260714224258.png]]

![[Pasted image 20260714224309.png]]