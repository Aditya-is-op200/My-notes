# How did useEffect work without any dependency constraint .  

You asked:

> **"How did `useEffect` work when there was no dependency?"**

Actually, **there was a dependency**.

You wrote:

```jsx
useEffect(() => {
  axios.get("/api/jokes")
    .then((response) => {
      setJokes(response.data);
    });
}, []);
```

Notice this:

```jsx
[]
```

This **empty array** is called the **dependency array**.

---

## There are 3 cases

### 1. No dependency array

```jsx
useEffect(() => {
  console.log("Running...");
});
```

**Runs after every render.**

Example:

```text
Page loads
↓
Runs

setState()
↓
Component re-renders
↓
Runs again

setState()
↓
Runs again
```

It runs **every single time** the component renders.

---

### 2. Empty dependency array

```jsx
useEffect(() => {
  console.log("Running...");
}, []);
```

Runs **only once**, when the component is first mounted.

Think of it like:

```text
Component appears on screen
↓
Run effect once
↓
Never run again
```

This is why we fetch data here:

```jsx
useEffect(() => {
  axios.get("/api/jokes")
    .then((response) => {
      setJokes(response.data);
    });
}, []);
```

We don't want to fetch jokes every time React re-renders.

---

### 3. Dependency array with values

```jsx
useEffect(() => {
  console.log("Running...");
}, [count]);
```

Runs:

- ✅ First render
    
- ✅ Whenever `count` changes
    

Example:

```jsx
const [count, setCount] = useState(0);

useEffect(() => {
  console.log("Count changed");
}, [count]);
```

If:

```text
count = 0
```

Runs.

Then:

```text
setCount(1)
```

Runs again.

Then:

```text
setCount(2)
```

Runs again.

---

# Why do we use `[]` with Axios?

Imagine there was **no dependency array**:

```jsx
useEffect(() => {
  axios.get("/api/jokes")
    .then((response) => {
      setJokes(response.data);
    });
});
```

What happens?

```
Page loads
↓

API Call

↓

setJokes()

↓

Component re-renders

↓

useEffect runs again

↓

API Call

↓

setJokes()

↓

Component re-renders

↓

API Call...

Forever!
```

This creates an **infinite loop** of API requests.

---

# So why does `[]` stop it?

An empty dependency array tells React:

> "Run this effect only the first time the component is mounted."

After that, even if `setJokes()` causes a re-render, React sees that the dependencies haven't changed (there aren't any), so it **doesn't run the effect again**.

---

## Quick summary

|Code|When does it run?|
|---|---|
|`useEffect(() => {})`|After **every render**|
|`useEffect(() => {}, [])`|**Only once** (on mount)|
|`useEffect(() => {}, [count])`|On mount **and whenever `count` changes**|

### One interview question for you:

What would happen if you wrote:

```jsx
useEffect(() => {
  axios.get("/api/jokes")
    .then((response) => setJokes(response.data));
});
```

**without** the `[]` dependency array?