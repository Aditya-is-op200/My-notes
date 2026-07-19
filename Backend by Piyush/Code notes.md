| Feature     |      `req`      |                           `res`                           |
| ----------- | :-------------: | :-------------------------------------------------------: |
| Headers     | ✅ `req.headers` | ✅ Response headers (`res.setHeader()`, `res.getHeader()`) |
| Body        |  ✅ `req.body`   |    ✅ `res.send()`, `res.json()` send the response body    |
| Status Code |        ❌        |                    ✅ `res.status(200)`                    |