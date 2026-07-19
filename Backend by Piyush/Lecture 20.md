# models:
```js
const mongoose = require("mongoose");

  
  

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

  

module.exports = User;
```


# routes
user.js

```js
const express = require("express");

  

const router = express.Router();

  
  
  

// GET ALL USERS (HTML)

  

router.post("/", async (req, res) => {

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

  

// GET, UPDATE, DELETE USER

router

  .route("/:id")

  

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

  
  
  

module.exports = router;
```


# connections.js:

```js

```
