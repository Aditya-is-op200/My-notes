# First time the component is mounted meaning

This is one of the most important React terms.

## What does **"component is mounted"** mean?

It means:

> **The component is created for the first time and displayed on the screen.**

For example:

```jsx
function App() {
  return <h1>Hello</h1>;
}
```

When you run:

```bash
npm run dev
```

and open:

```text
http://localhost:5173
```

React does this:

```text
Creates App component
        ↓
Adds it to the browser screen (DOM)
        ↓
App is now "mounted"
```

So **mounted = appeared on the screen for the first time**.

---

## Timeline in your project

Your code:

```jsx
function App() {
  const [jokes, setJokes] = useState([]);

  useEffect(() => {
    axios.get("/api/jokes")
      .then((response) => {
        setJokes(response.data);
      });
  }, []);

  return (...);
}
```

React does this:

```text
1. App component is created
            ↓
2. UI is shown
   Jokes: 0
            ↓
3. Component is mounted ✅
            ↓
4. useEffect runs (because [])
            ↓
5. API request sent
            ↓
6. Response received
            ↓
7. setJokes(...)
            ↓
8. React re-renders
            ↓
9. Jokes: 5
```

Notice something important:

> **The component mounts only once.**

Even though it re-renders later, it is **not mounted again**.

---

## Mount vs Re-render

### Mount

```text
App starts

↓

Component appears for the FIRST TIME
```

Happens **once**.

---

### Re-render

```text
Component already exists

↓

State changes

↓

React updates the UI
```

Can happen **many times**.

---

## Real-life analogy

Imagine opening YouTube.

### Mount

```text
Open YouTube app

↓

Home page appears

↓

Mounted
```

This happens only once.

---

### Re-render

Now you:

- Like a video 👍
    
- Search something 🔍
    
- Subscribe 📺
    

The page updates.

That's a **re-render**.

The app wasn't opened again—it was already running.

---

### Easy rule to remember

- **Mount = First time the component appears on the screen.**
    
- **Re-render = Component is already on the screen; React updates it because state or props changed.**
    

That's why:

```jsx
useEffect(() => {
  console.log("Runs once");
}, []);
```

runs only after the **first mount**, not after every re-render.