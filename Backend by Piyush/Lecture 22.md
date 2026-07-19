# Server Side Rendering with EJS and Node.JS

Building front end for our url shortener


# Server-Side Rendering (SSR)

**Server-Side Rendering (SSR)** is a technique where the **server generates the complete HTML page** and sends it to the browser. The browser simply displays the page instead of building it with JavaScript.

## Traditional Flow (SSR)

```
User
   │
   │ Request (GET /)
   ▼
Server (Node.js/Express)
   │
   │ Creates HTML
   ▼
Browser
   │
   │ Receives complete HTML
   ▼
Displays Page
```

# EXAMPLE of rendering : 
```javascript
app.get("/test", async (req, res) => {
    const allUrls = await URL.find({});

    return res.end(`
        <html>
            <head>
                <title>All URLs</title>
            </head>
            <body>
                <ol>
                    ${allUrls
                        .map(
                            (url) =>
                                `<li>${url.shortId} - ${url.redirectURL} - ${url.visitHistory.length}</li>`
                        )
                        .join("")}
                </ol>
            </body>
        </html>
    `);
});
```

Then install 
`npm i ejs`

All code in github commit history 3