# Building HTTP/API Web Server in NodeJS

Node js has a built-in module called `http`
It can be used to create our server .

# Now small assignment -> Whenever a request comes we will make a log . Also added a switch case 

```js
const http = require("http");

const fs = require("fs");

  

const myServer = http.createServer((req, res) => {

    // req.url contains the URL/path requested by the client (e.g. "/", "/about")

    const log = `${Date.now()} : ${req.url} New Request Received\n`;

  

    fs.appendFile("log.txt", log, (err) => {

        if (err) {

            console.error("Error writing to log file:", err);

  

            res.statusCode = 500;

            return res.end("Internal Server Error");

        }

  

        switch (req.url) {

            case "/":

                res.end("Home Page");

                break;

  

            case "/about":

                res.end("I am Aditya");

                break;

  

            case "/contact":

                res.end("Contact Page");

                break;

  

            default:

                res.statusCode = 404;

                res.end("404 Not Found");

        }

    });

});

  

myServer.listen(8000, () => {

    console.log("✅ Server Started");

});

  

// Handles server startup/runtime errors

myServer.on("error", (err) => {

    console.error("❌ Server Error:", err);

    process.exit(1);

});
```


```txt
1783793389104 : New Request Received
1783793389151 : New Request Received
1783793409466 : New Request Received
1783793409501 : New Request Received
1783793625522 : New Request Received
1783793625550 : New Request Received
1783793643845 : / New Request Received
1783793643877 : /favicon.ico New Request Received
1783793687807 : /about New Request Received
1783793695121 : /aboutids New Request Received

```