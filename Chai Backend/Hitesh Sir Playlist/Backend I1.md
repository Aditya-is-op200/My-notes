Based on what you've studied, here are the **most important interview questions** and concise answers you should know. This summary is grounded in the material you shared.

## Interview Questions List

1. What is Express.js?
    
2. What is an API?
    
3. What is REST API?
    
4. What is JSON?
    
5. Difference between `res.send()` and `res.json()`.
    
6. What is Axios?
    
7. Why use Axios instead of Fetch?
    
8. What is CORS?
    
9. Why does CORS exist?
    
10. What is a Proxy?
    
11. Why do we use Vite Proxy?
    
12. Explain the complete flow from React to Express.
    
13. What is `useEffect()`?
    
14. What is the dependency array in `useEffect()`?
    
15. Difference between `useEffect()`, `useEffect([], [])`, and `useEffect([dependency])`.
    
16. What happens if `useEffect` has no dependency array?
    
17. What is component mounting?
    
18. Difference between Mount and Re-render.
    
19. What is `setState()` (`setJokes`)?
    
20. Why does `setState()` cause a re-render?
    
21. What is `map()`?
    
22. Why does `map()` return a new array?
    
23. What do `item` and `index` in `map((item, index) => {})` mean?
    
24. Why do we use `key` in React lists?
    
25. Difference between `map()` and `forEach()`.
    
26. What is a Port?
    
27. What is an IP Address?
    
28. Difference between IP Address and Port.
    
29. What is a Source Port?
    
30. What is a Destination Port?
    
31. Why can multiple Google tabs work simultaneously?
    
32. What identifies a TCP connection?
    
33. Why can Chrome and Firefox both connect to Google at the same time?
    
34. Why can Google handle millions of users on port 443?
    
35. What are Ephemeral (Dynamic) Ports?
    

---

# Answers

### 1. What is Express?

Express is a Node.js framework used to build web servers and APIs.

---

### 2. What is an API?

An API is a way for two applications to communicate by sending requests and receiving responses.

---

### 3. What is a REST API?

A REST API follows REST principles and uses HTTP methods like GET, POST, PUT, and DELETE.

---

### 4. What is JSON?

JSON (JavaScript Object Notation) is a lightweight format used to exchange data between client and server.

---

### 5. `res.send()` vs `res.json()`

`res.send()` can send text, HTML, objects, arrays, etc.

`res.json()` is specifically used to send JSON.

Objects and arrays passed to `res.send()` are automatically converted to JSON.

---

### 6. What is Axios?

Axios is a JavaScript library used to make HTTP requests.

---

### 7. Why Axios?

- Automatic JSON parsing
    
- Better error handling
    
- Cleaner syntax
    
- Supports interceptors
    

---

### 8. What is CORS?

CORS (Cross-Origin Resource Sharing) is a browser security feature that controls requests between different origins.

---

### 9. Why does CORS exist?

To prevent malicious websites from making unauthorized requests to another website using your login credentials.

---

### 10. What is a Proxy?

A proxy forwards requests from one server to another.

---

### 11. Why use Vite Proxy?

During development, it forwards `/api` requests to the backend, avoiding CORS issues.

---

### 12. Complete Flow

```text
Browser
   ↓
React
   ↓
Axios
   ↓
Vite Proxy
   ↓
Express
   ↓
JSON Response
   ↓
React setState()
   ↓
Re-render
   ↓
Browser displays data
```

---

### 13. What is `useEffect()`?

It runs side effects such as API calls, timers, or subscriptions.

---

### 14. Dependency Array

It tells React when the effect should run.

---

### 15. Three Cases

```jsx
useEffect(() => {})
```

Runs after every render.

```jsx
useEffect(() => {}, [])
```

Runs only once after the first mount.

```jsx
useEffect(() => {}, [count])
```

Runs on the first mount and whenever `count` changes.

---

### 16. No Dependency Array

It runs after every render.

If it contains `setState()`, it may cause an infinite loop.

---

### 17. Component Mount

The component is created and displayed on the screen for the first time.

---

### 18. Mount vs Re-render

Mount → First appearance on the screen.

Re-render → UI updates because state or props changed.

---

### 19. What is `setState()`?

It updates the component's state.

---

### 20. Why does `setState()` re-render?

Because React needs to update the UI to reflect the new state.

---

### 21. What is `map()`?

It iterates through an array, transforms each element, and returns a new array.

---

### 22. Why a New Array?

`map()` is non-mutating. The original array remains unchanged.

---

### 23. `item` and `index`

```js
array.map((item, index) => {})
```

`item` → Current element.

`index` → Position of that element.

---

### 24. Why `key`?

React uses `key` to uniquely identify list items so it can efficiently update only the changed elements.

---

### 25. `map()` vs `forEach()`

`map()` returns a new array.

`forEach()` performs actions and returns `undefined`.

---

### 26. What is a Port?

A logical number managed by the operating system that identifies a service or application on a computer.

---

### 27. What is an IP Address?

An IP address identifies a device on a network.

---

### 28. IP vs Port

IP → Which computer?

Port → Which application on that computer?

---

### 29. Source Port

A temporary port chosen by your operating system for an outgoing connection.

Example:

```text
192.168.1.10:52001
```

---

### 30. Destination Port

The port where the server is listening.

Example:

```text
google.com:443
```

---

### 31. Why Multiple Google Tabs Work

Each tab gets a different source port.

Example:

```text
Tab 1
52001 → google:443

Tab 2
52002 → google:443
```

---

### 32. What Identifies a TCP Connection?

A TCP connection is uniquely identified by the **4-tuple**:

```text
(Source IP,
 Source Port,
 Destination IP,
 Destination Port)
```

---

### 33. Chrome and Firefox

Yes, both can connect to Google at the same time.

They use different source ports, even if the destination is the same.

---

### 34. Why Millions of Users on Port 443?

Port 443 identifies the HTTPS service.

Google runs many servers and each client has a unique TCP connection identified by the 4-tuple.

---

### 35. Ephemeral Ports

Temporary source ports automatically assigned by the operating system for outgoing connections.

Usually chosen from a high-numbered range (commonly around 49152–65535, depending on the operating system).

---

## Final Interview Tip

If an interviewer asks **"Explain how your React app fetches data from your Express backend,"** you can confidently answer:

> "When the React component mounts, `useEffect` runs once and Axios sends a GET request. During development, Vite Proxy forwards `/api` requests to the Express server. Express processes the request and returns JSON. Axios receives the response, `setState` updates the state, React re-renders the component, and the browser displays the updated data."