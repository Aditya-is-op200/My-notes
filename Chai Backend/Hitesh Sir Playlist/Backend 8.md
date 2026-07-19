Step 1-> Connected to Db then connected it to port by adding it to a listener and then added something to keep a check on the listener for error .

```js
import dotenv from "dotenv";
import connectDB from "./db/index.js";
import app from "./app.js";

dotenv.config({
    path: "./.env",
});

connectDB()
    .then(() => {

        // Listen for error events on the Express app
        app.on("error", (error) => {
            console.log("ERROR:", error);
            throw error;
        });

        app.listen(process.env.PORT || 8000, () => {
            console.log(
                `Server is running at port ${process.env.PORT || 8000}`
            );
        });

    })
    .catch((err) => {
        console.log("MONGODB connection failed !!!", err);
    });
```

Step 2 ->

Now install in terminal ->

`npm i cookie-parser cors`

# Note : Whenever we have to use middleware or do some system configurations we use 
`app.use`

	CookieParser -> Its use is to be able to ACCESS OR SET a user's browser cookies . Basically CRUD operations . It is a secure way by which only server can read/write on the cookies. Used in every production level code.



![[Pasted image 20260707010045.png]]


![[Pasted image 20260707010703.png]]


![[Pasted image 20260707214638.png]]

Node js gives u a error class to standardize the error . And it also standardises the codebase , hence we doing it 