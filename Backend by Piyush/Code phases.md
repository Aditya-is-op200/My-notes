Everything before mongodb
```js
const express = require("express");
const fs = require("fs");
const users = require("./MOCK_DATA.json");

const app = express();
const PORT = 8000;

// Middleware
// Parses x-www-form-urlencoded data sent from Postman/Form
app.use(express.urlencoded({ extended: false }));

// FOR LOGGING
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
    req.myUsername = "Aditya Singh Dev";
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
    console.log("I am in get route", req.myUsername);

    // Good Practice: Always prefix custom headers with X-
    res.setHeader("X-myName", "AdityaSINGHisKING");

    // Print request headers
    console.log(req.headers);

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

    const user = users.find((user) => user.id === id);

    if (!user) {
        return res.status(404).json({
            message: "User not found",
        });
    }

    return res.json(user);
});

// Create a new user
app.post("/api/users", (req, res) => {
    const body = req.body;

    if (
        !body ||
        !body.first_name ||
        !body.last_name ||
        !body.email ||
        !body.job_title ||
        !body.gender
    ) {
        return res.status(400).json({
            msg: "All fields are required...",
        });
    }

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

---
After MongoDB

```js
const express = require("express");

const fs = require("fs");

const mongoose = require("mongoose");

  

const app = express();

const PORT = 8000;

  

// ======================

// Connect MongoDB

// ======================

  

mongoose

  .connect("mongodb://127.0.0.1:27017/AdityaDatabase")

  .then(() => console.log("MongoDB Connected"))

  .catch((err) => console.log(err));

  

// ======================

// Schema

// ======================

  

const userSchema = new mongoose.Schema(

  {

    firstName: {

      type: String,

      required: true,

    },

    lastName: {

      type: String,

    },

    email: {

      type: String,

      required: true,

      unique: true,

    },

    jobTitle: {

      type: String,

    },

    gender: {

      type: String,

    },

  },

  { timestamps: true }

);

  

// ======================

// Model

// ======================

  

const User = mongoose.model("User", userSchema);

  

// ======================

// Middleware

// ======================

  

app.use(express.urlencoded({ extended: false }));

  

// Logging Middleware

app.use((req, res, next) => {

  fs.appendFile(

    "log.txt",

    `${Date.now()}: ${req.method}: ${req.path}\n`,

    (err) => {

      if (err) console.error(err);

      next();

    }

  );

});

  

// Middleware 1

app.use((req, res, next) => {

  console.log("Hello from middleware 1");

  req.myUsername = "Aditya Singh Dev";

  next();

});

  

// Middleware 2

app.use((req, res, next) => {

  console.log("Hello from middleware 2");

  console.log(req.myUsername);

  next();

});

  

// ======================

// GET ALL USERS (JSON)

// ======================

  

app.get("/api/users", async (req, res) => {

  const allDbUsers = await User.find({});

  return res.json(allDbUsers);

});

  

// ======================

// GET ALL USERS (HTML)

// ======================

  

app.get("/users", async (req, res) => {

  const allDbUsers = await User.find({});

  

  const html = `

    <ul>

      ${allDbUsers

        .map(

          (user) =>

            `<li>${user.firstName} - ${user.email}</li>`

        )

        .join("")}

    </ul>

  `;

  

  return res.send(html);

});

  

// ======================

// CREATE USER

// ======================

  

app.post("/api/users", async (req, res) => {

  const body = req.body;

  

  if (

    !body ||

    !body.first_name ||

    !body.last_name ||

    !body.email ||

    !body.job_title ||

    !body.gender

  ) {

    return res.status(400).json({

      msg: "All fields are required",

    });

  }

  

  const result = await User.create({

    firstName: body.first_name,

    lastName: body.last_name,

    email: body.email,

    gender: body.gender,

    jobTitle: body.job_title,

  });

  

  console.log(result);

  

  return res.status(201).json({

    status: "Success",

  });

});

  

// ======================

// GET, UPDATE, DELETE USER

// ======================

  

app

  .route("/api/users/:id")

  

  // GET USER

  .get(async (req, res) => {

    const user = await User.findById(req.params.id);

  

    if (!user) {

      return res.status(404).json({

        error: "User not found",

      });

    }

  

    return res.json(user);

  })

  

  // UPDATE USER

  .patch(async (req, res) => {

    await User.findByIdAndUpdate(req.params.id, {

      lastName: "Changed",

    });

  

    return res.json({

      status: "Success",

    });

  })

  

  // DELETE USER

  .delete(async (req, res) => {

    await User.findByIdAndDelete(req.params.id);

  

    return res.json({

      status: "Success",

    });

  });

  

// ======================

// START SERVER

// ======================

  

const server = app.listen(PORT, () => {

  console.log(`Server started listening at port: ${PORT}`);

});

  

server.on("error", (err) => {

  console.error("Server Error:", err);

});
```