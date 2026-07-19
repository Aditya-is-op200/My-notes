All code present in my github cospace.

Used Github codespaces for this video .
Directly opened Express Environment .
Then installed mongoose in the terminal using `npm i mongoose`
Then created a folder called models , i will be storing multiple models of different items .
Created a todo folder 
Did `.models` in each filename as part of the naming convention , not mandatory though .
- sub_todo.models.js
- todo.models.js
- user.models.js -> Used to define the type of data being used .



![[Pasted image 20260703140412.png]]

This is one of the most important files in a backend project. Let's go through it line by line.

---

## 1. Import Mongoose

```js
import mongoose from "mongoose";
```

This imports the Mongoose library.

**Mongoose** acts as a bridge between your Node.js application and MongoDB.

It allows you to:

- Define the structure of documents
    
- Validate data
    
- Query MongoDB easily
    
- Create models
    

---

## 2. Create a Schema

```js
const userSchema = new mongoose.Schema({});
```

A **Schema** is simply a blueprint.

Think of it like a class in C++.

It defines:

- What fields exist
    
- Their data types
    
- Validation rules
    
- Default values
    

Example:

```js
const userSchema = new mongoose.Schema({
    username: String,
    email: String,
    age: Number
});
```

Now every User document should look like

```js
{
    username: "Aditya",
    email: "abc@gmail.com",
    age: 21
}
```

The schema does **not** store data.

It only defines the structure.

---

## 3. Your Comment

```js
/* Used to create a schema.
The schema needs to be exported.
Unless exported the schema won't be made.
The schema will be made inside mongodb.
*/
```

This comment is **not quite correct**.

The correct understanding is:

- A schema exists only inside your Node.js application.
    
- MongoDB never stores schemas.
    
- MongoDB is schema-less.
    

What actually gets stored is **documents**, not the schema.

---

## 4. Create the Model

```js
export const User = mongoose.model("User", userSchema);
```

This is the most important line.

`mongoose.model()` takes two arguments.

### Argument 1

```js
"User"
```

The model name.

### Argument 2

```js
userSchema
```

The blueprint.

So you're telling Mongoose:

> "Create a model named User using this schema."

---

## What is a Model?

Think of it like this:

```
Schema
   ↓
Blueprint

Model
   ↓
Factory that creates documents
```

The model is what you'll actually use in your code.

Example:

```js
const user = await User.create({
    username: "Aditya",
    email: "abc@gmail.com"
});
```

Notice we use **User**, not **userSchema**.

The schema only defines the structure.

The model performs database operations.

---

## Why Export the Model?

```js
export const User = ...
```

Now you can use it anywhere.

Example:

```js
import { User } from "./models/user.model.js";

const users = await User.find();
```

Without exporting it, other files can't access the model.

---

# Interview Question ⭐

```js
mongoose.model("User", userSchema)
```

Many interviewers ask:

> Why is the collection called **users** instead of **User**?

Answer:

Mongoose automatically converts the model name to:

- lowercase
    
- plural
    

Examples:

|Model Name|Collection Name|
|---|---|
|User|users|
|Todo|todos|
|Student|students|
|Employee|employees|

So

```js
mongoose.model("User", userSchema)
```

creates

```
users
```

inside MongoDB.

---

## Can We Change It?

Yes.

```js
mongoose.model("User", userSchema, "myUsers");
```

Third argument specifies the collection name.

Now MongoDB creates

```
myUsers
```

instead of

```
users
```

---

# Flow of Everything

```
Create Schema
       ↓
userSchema
       ↓
Create Model
       ↓
User
       ↓
Use User.create()
User.find()
User.findById()
User.deleteOne()
       ↓
MongoDB Collection
(users)
       ↓
Documents
```

---

## Small Mistake in Your Code

You wrote:

```js
const userScheme = new mongoose.Schema({});
```

but later:

```js
export const User = mongoose.model("User", userSchema);
```

Here the variable names don't match.

You declared:

```js
userScheme
```

but used:

```js
userSchema
```

It should be:

```js
import mongoose from "mongoose";

const userSchema = new mongoose.Schema({
    // fields go here
});

export const User = mongoose.model("User", userSchema);
```

This naming consistency is important, otherwise you'll get a `ReferenceError` because `userSchema` would be undefined.