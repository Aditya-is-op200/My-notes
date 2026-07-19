Basically this is the entire flow of server creation in NodeJS

```js
const http = require("http");
const fs = require("fs");
const url = require("url");

function myHandler(req, res) {
  // Ignore browser's favicon request
  if (req.url === "/favicon.ico") return res.end();

  // Log request URL and method
  const log = `${Date.now()}: ${req.method} ${req.url} New Req Received\n`;

  // Parse URL and query parameters
  const myUrl = url.parse(req.url, true);

  fs.appendFile("log.txt", log, (err) => {
    if (err) {
      res.statusCode = 500;
      return res.end("Internal Server Error");
    }

    switch (myUrl.pathname) {
      case "/":
        if (req.method === "GET") {
          res.end("HomePage");
        }
        break;

      case "/about":
        const username = myUrl.query.myName;
        res.end(`Hi, ${username}\nI am Aditya`);
        break;

      case "/contact":
        if (req.method === "GET") {
          res.end("Contact Page");
        }
        break;

      case "/search":
        const search = myUrl.query.search_query;
        res.end("Here are your results for " + search);
        break;

      case "/signup":
        if (req.method === "GET") {
          res.end("This is a Signup Form");
        } else if (req.method === "POST") {
          // DB Query
          res.end("Success");
        }
        break;

      default:
        res.statusCode = 404;
        res.end("404 Not Found");
    }
  });
}

const myServer = http.createServer(myHandler);

myServer.listen(8000, () => {
  console.log("✅ Server Started!");
});

myServer.on("error", (err) => {
  console.error("❌ Server Error:", err);
});
```

# Problems:
We keep on adding modules in the myHandler function , the more the nuanace the morethe complexity , hence we need a packaghe that can write the  myHandler for us . 
This is where express is used .

install it .

```js

const express = require("express");
const app = express();

// Home Route
app.get("/", (req, res) => {
    return res.send("Hello From Home Page");
});

// About Route
// Example: http://localhost:8000/about?name=Aditya
app.get("/about", (req, res) => {
    return res.send(`Hello ${req.query.name}`);
});

// Start the Express server
const server = app.listen(8000, () => {
    console.log("✅ Server Started!");
});

// Handle server startup/runtime errors
server.on("error", (err) => {
    console.error("❌ Server Error:", err);
});

/*
------------------ Old Way ------------------

const http = require("http");
const myServer = http.createServer(app);
myServer.listen(8000, () => {
    console.log("✅ Server Started!");
});
myServer.on("error", (err) => {
    console.error("❌ Server Error:", err);
});
*/
```
So basically , http is already inbuilt in express . Hence not using it .
Many people argue that we should use express only , not this but we should understand the core 

For eg : http://localhost:8000/about?name=piyush&age=23
![[Pasted image 20260712030055.png]]