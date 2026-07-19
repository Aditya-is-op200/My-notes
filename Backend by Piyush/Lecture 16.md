List of inbuilt headers :
https://flaviocopes.com/http-request-headers/

![[Pasted image 20260712183827.png]]

![[Pasted image 20260712183846.png]]
![[Pasted image 20260712184058.png]]

![[Pasted image 20260712184938.png]]

Also can see in POSTMAN
![[Pasted image 20260712185046.png]]

```js
const express = require("express");

const fs = require("fs");

const users = require("./MOCK_DATA.json");

  

const app = express();

const PORT = 8000;

  

// Middleware

// Parses x-www-form-urlencoded data sent from Postman/Form

app.use(express.urlencoded({ extended: false }));

  

//FOR LOGGING

app.use((req, res, next) => {

    fs.appendFile(

        "log.txt",

        `${Date.now()}: ${req.method}: ${req.path}\n`,

        (err) => {

            if (err) {

                console.error(err);

            }

            next();

        }

    );

});

  

// Middleware 1

app.use((req, res, next) => {

    console.log("Hello from middleware 1");

    req.myUsername = "Aditya Singh Dev"

    console.log(req.myUsername);

    next();

});

  

// Middleware 2

app.use((req, res, next) => {

    console.log("Hello from middleware 2");

    console.log(req.myUsername);

    next();

});

  

// Returns all users as JSON (REST API)

app.get("/api/users", (req, res) => {

    // Good Practise : Always add X to custom headers

    res.setHeader("X-myName" , "AdityaSINGHisKING") //Setting a header in response

    console.log(req.headers) // Setting a header in request in Postman and checking it here

    return res.json(users);

});

  

// Returns an HTML page with a list of user names

app.get("/users", (req, res) => {

    const html = `

    <ul>

        ${users

            .map((user) => `<li>${user.first_name}</li>`)

            .join("")}

    </ul>

    `;

  

    return res.send(html);

});

  

// Dynamic Route Parameter - Get user by ID

app.get("/api/users/:id", (req, res) => {

    const id = Number(req.params.id);

  

    const user = users.find((user) => {

        return user.id === id;

    });

  

    if (!user) {

        return res.status(404).json({

            message: "User not found",

        });

    }

  

    return res.json(user);

});

  

// Create a new user

app.post("/api/users", (req, res) => {

    // Data sent from Postman/Form

    const body = req.body;

  

    // Add new user to the array

    users.push({

        ...body,

        id: users.length + 1,

    });

  

    // Save updated array back to MOCK_DATA.json

    fs.writeFile(

        "./MOCK_DATA.json",

        JSON.stringify(users, null, 2),

        (err) => {

            if (err) {

                return res.status(500).json({

                    message: "Failed to save user",

                });

            }

  

            return res.status(201).json({

                status: "success",

                message: "User created successfully",

            });

        }

    );

});

  

// Update an existing user

app.patch("/api/users/:id", (req, res) => {

    // TODO: Update user with given ID

    return res.json({ status: "pending" });

});

  

// Delete a user

app.delete("/api/users/:id", (req, res) => {

    // TODO: Delete user with given ID

    return res.json({ status: "pending" });

});

  

/*

Alternative Cleaner Syntax using app.route()

  

app.route("/api/users")

    .get((req, res) => {

        return res.json(users);

    })

    .post((req, res) => {

        const body = req.body;

  

        users.push({

            ...body,

            id: users.length + 1,

        });

  

        fs.writeFile(

            "./MOCK_DATA.json",

            JSON.stringify(users, null, 2),

            (err) => {

                if (err) {

                    return res.status(500).json({

                        message: "Failed to save user",

                    });

                }

  

                return res.status(201).json({

                    status: "success",

                    message: "User created successfully",

                });

            }

        );

    });

  

app.route("/api/users/:id")

    .get((req, res) => {

        const id = Number(req.params.id);

  

        const user = users.find((user) => user.id === id);

  

        if (!user) {

            return res.status(404).json({

                message: "User not found",

            });

        }

  

        return res.json(user);

    })

    .patch((req, res) => {

        // TODO: Update user with given ID

        return res.json({ status: "pending" });

    })

    .delete((req, res) => {

        // TODO: Delete user with given ID

        return res.json({ status: "pending" });

    });

*/

  

const server = app.listen(PORT, () => {

    console.log(`Server started listening at port: ${PORT}`);

});

  

server.on("error", (err) => {

    console.error("❌ Server Error:", err);

});
```

This is the response headers at the bottom and what we fed the request header at the top which then we asked to print  :

![[Pasted image 20260712190452.png]]



![[Pasted image 20260712190404.png]]

---
# Good Practises :

Always add X to custom headers .