# Handling URL's in NodeJS

URL -> Uniform Resource Locator
![[ChatGPT Image Jul 12, 2026, 12_01_14 AM.png]]

# URL Query Parameters

**Example URL:**

```
https://adityasingh.dev/about?userId=1&a=2
```
### What is `?`

- `?` marks the **start of query parameters**.
- Everything **after `?`** is sent to the server as **extra information**.
- Query parameters are written as **key=value** pairs.

### What is `&`?

- `&` is used to separate multiple query parameters.

Example:

```
?userId=1&a=2
```

means

```
userId = 1
a = 2
```
# What the Frontend Sends

Suppose the frontend requests:

```
https://adityasingh.dev/about?userId=1&a=2
```

The frontend is telling the server:

- The user opening the `/about` page has **userId = 1**
- Another parameter **a = 2** is also being sent

These are simply **extra pieces of information** attached to the request.
# Common Examples

```
/search?query=nodejs

/product?id=25

/profile?userId=18

/login?redirect=dashboard
```


// The http module doesnt parse query parameters , it directly write down whatever is after /
So we need an external package 
So we can download url package from npm 
`npm i url`
It parses the url and gives everything present in it 


```JS
const http = require("http");

const fs = require("fs");

const url = require("url");

  

const myServer = http.createServer((req, res) => {

  // req.url contains the URL/path requested by the client (e.g. "/", "/about")

  if (req.url === "/favicon.ico") return res.end();

  

  const log = `${Date.now()} : ${req.url} New Request Received\n`;

  // const myUrl = url.parse(req.url);

  const myUrl = url.parse(req.url, true);

  //this line is used to parse query parameters

  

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

        res.end("Home Page");

        break;

  

      case "/about":

        res.end(`Hi, ${username}\nI am Aditya`);

        break;

  

      case "/contact":

        res.end("Contact Page");

        break;

  

      default:

        res.statusCode = 404;

        res.end("404: SORRY Page Not Found");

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


| Feature                   | Previous Code            | New Code                         |
| ------------------------- | ------------------------ | -------------------------------- |
| URL Parsing               | ❌ Not used               | ✅ `url.parse(req.url, true)`     |
| Query Parameters          | ❌ Cannot access          | ✅ Can access using `myUrl.query` |
| Pathname                  | Uses `req.url`           | Uses `myUrl.pathname`            |
| Routing with Query Params | ❌ `/about?x=1` gives 404 | ✅ `/about?x=1` works             |
| Personalized Response     | ❌ Static                 | ✅ Dynamic using query parameters |
| Favicon Handling          | ❌ Logs favicon requests  | ✅ Ignores `/favicon.ico`         |
| URL Module                | ❌ Not imported           | ✅ `const url = require("url")`   |


![[Pasted image 20260712011404.png]]

when i did 

`const myUrl = url.parse(req.url, true);`
//this line is used to parse query parameters

![[Pasted image 20260712011734.png]]