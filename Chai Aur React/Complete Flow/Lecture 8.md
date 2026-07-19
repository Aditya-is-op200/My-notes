React Interview Qn on SetState

![[Screenshot 2026-06-28 182132.png]]

Yes, this is a **very common React interview question**. Your understanding is correct. Here are clean, interview-ready notes.

---

# React State Updates (Interview Question)

## Question

**What happens if we call `setCounter(counter + 1)` multiple times in the same function?**

### Example

```jsx
const addValue = () => {
  setCounter(counter + 1)
  setCounter(counter + 1)
  setCounter(counter + 1)
  setCounter(counter + 1)
}
```

### Output

If `counter = 15`

Final value = **16**, **not 19**

---

## Why?

All four `setCounter(counter + 1)` calls use the **same value of `counter`** from the current render.

React batches these updates together, so each line effectively becomes

```jsx
setCounter(16)
setCounter(16)
setCounter(16)
setCounter(16)
```

Since every update is trying to set the state to the same value (**16**), React updates it **only once**.

---

# How to Update Multiple Times Correctly

Instead of passing the value directly, pass a **callback function**.

```jsx
const addValue = () => {
  setCounter(prevCounter => prevCounter + 1)
  setCounter(prevCounter => prevCounter + 1)
  setCounter(prevCounter => prevCounter + 1)
  setCounter(prevCounter => prevCounter + 1)
}
```

---

## Output

If `counter = 15`

```
15 → 16
16 → 17
17 → 18
18 → 19
```

Final value = **19**

---

# Why Does This Work?

Each callback receives the **latest updated state**, not the old one.

```
First callback  : 15 → 16
Second callback : 16 → 17
Third callback  : 17 → 18
Fourth callback : 18 → 19
```

Every callback runs after the previous update has been processed.

---

# Why Does React Behave Like This?

React **batches state updates** for better performance.

Instead of re-rendering after every `setState`, React groups multiple updates together and performs a single re-render.

This reduces unnecessary renders and improves application performance.

---

# Interview Answer (Short)

**Q. Why does `setCounter(counter + 1)` repeated four times increase the counter only once?**

**Answer:**

Because React batches state updates. Every `setCounter(counter + 1)` uses the same `counter` value from the current render, so React receives four identical updates and applies only one.

To perform multiple sequential updates, use the functional updater:

```jsx
setCounter(prevCounter => prevCounter + 1)
```

This ensures every update receives the latest state.

---

# Quick Takeaways

- `setCounter(counter + 1)` → Uses the **current render's state**.
    
- Multiple identical updates are **batched**.
    
- Final value increases **only once**.
    
- `setCounter(prev => prev + 1)` → Uses the **latest updated state**.
    
- Functional updates should be used whenever the next state depends on the previous state.
    
- React batches updates to **avoid unnecessary re-renders** and improve performance.
    

This is the concise theory most interviewers expect when they ask about repeated `setState`/`useState` updates.