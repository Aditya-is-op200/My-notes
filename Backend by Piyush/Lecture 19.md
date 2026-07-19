Install mongoose , download mongodb , connect to db using mongoose , do the 3 steps . then the future code :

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