The methods are the types of requests .
No, `LISTEN` is not an HTTP method. [[1](https://www.geeksforgeeks.org/node-js/express-js-app-listen-vs-server-listen/)]

Standard HTTP methods (like [GET](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/GET), [POST](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/POST), [PUT](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/PUT), and [DELETE](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/DELETE)) dictate the _action_ a client wants a server to perform on a resource .


| Method     | Purpose                                                                 | CRUD Operation | Example                                     |
| ---------- | ----------------------------------------------------------------------- | -------------- | ------------------------------------------- |
| **GET**    | Retrieve data from the server                                           | **Read**       | Get all users                               |
| **POST**   | Create new data basically u want to send and mutate some data in server | **Create**     | Register a new user , feedback form filling |
| **PUT**    | Replace an entire resource                                              | **Update**     | Replace a user's profile completely         |
| **PATCH**  | Update only specific fields                                             | **Update**     | Change only the user's email                |
| **DELETE** | Remove data                                                             | **Delete**     | Delete a user account                       |

` const log = `${Date.now()} : ${req.url} , ${req.method} New Request Received\n`;`
the req.method is for finding the type of method

```js
const http = require("http");
const fs = require("fs");
const url = require("url");

const myServer = http.createServer((req, res) => {
  // Ignore browser's automatic favicon request
  if (req.url === "/favicon.ico") return res.end();

  // Log URL and HTTP method
  const log = `${Date.now()} : ${req.url}, ${req.method} New Request Received\n`;

  // Parse URL and query parameters
  const myUrl = url.parse(req.url, true);

  console.log(myUrl);

  fs.appendFile("log.txt", log, (err) => {
    if (err) {
      console.error("Error writing to log file:", err);
      res.statusCode = 500;
      return res.end("Internal Server Error");
    }

    const username = myUrl.query.myName;

    switch (myUrl.pathname) {
      case "/":
        // GET /
        if (req.method === "GET") {
          res.end("Home Page");
        } else {
          res.statusCode = 405;
          res.end("Method Not Allowed");
        }
        break;

      case "/about":
        // GET /about?myName=Aditya
        if (req.method === "GET") {
          res.end(`Hi, ${username}\nI am Aditya`);
        } else {
          res.statusCode = 405;
          res.end("Method Not Allowed");
        }
        break;

      case "/contact":
        // GET /contact
        if (req.method === "GET") {
          res.end("Contact Page");
        } else {
          res.statusCode = 405;
          res.end("Method Not Allowed");
        }
        break;

      case "/signup":
        if (req.method === "GET") {
          // Show signup page/form
          res.end("This is a Signup Form");
        } else if (req.method === "POST") {
          // Simulate saving user data to database
          // DB Query
          res.end("Signup Successful");
        } else {
          res.statusCode = 405;
          res.end("Method Not Allowed");
        }
        break;

      default:
        res.statusCode = 404;
        res.end("404: Sorry, Page Not Found");
    }
  });
});

myServer.listen(8000, () => {
  console.log("✅ Server Started on Port 8000");
});

// Handles server startup/runtime errors
myServer.on("error", (err) => {
  console.error("❌ Server Error:", err);
  process.exit(1);
});
```

![[Pasted image 20260712021104.png]]
Whenever we do a browser search , a get request goes . Eg above.
![[Pasted image 20260712021435.png]]
