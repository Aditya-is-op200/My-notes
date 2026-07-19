# Theoretical Lecture 

![[Pasted image 20260628104858.png]]
The createRoot creates its own virtual DOM and compares it to the brower DOM and rebuilds only those items that are different , the rebuilding is of the Virtual DOM .
The whole Browser DOM is being repainted or rebuilt , that is what the loading screen shows .

https://github.com/acdlite/react-fiber-architecture
# React Virtual DOM, Reconciliation & Fiber

## Virtual DOM

### How React Updates the UI

- `createRoot()` creates React's own **Virtual DOM** (a tree representation of the UI in memory).
    
- Whenever the state changes (`useState`, previously `setState`), React creates a **new Virtual DOM tree**.
    
- React compares (**diffs**) the new Virtual DOM with the previous Virtual DOM.
    
- Only the parts that have changed are updated in the **Browser DOM**.
    

> **Important:** React does **not** rebuild the entire Browser DOM. Only the changed elements are updated.

---

## Browser DOM vs Virtual DOM

### Traditional Browser DOM

- Traditionally, when a page reloads, the browser removes the old DOM and recreates the entire DOM.
    
- This complete rebuilding of the page is what we commonly see as a **page reload**.
    

### Virtual DOM

- The Virtual DOM is a lightweight copy of the Browser DOM stored in memory as a tree.
    
- Instead of rebuilding everything, React compares the old and new Virtual DOM trees and updates **only the changed nodes**.
    
- This reduces unnecessary DOM operations and improves performance.
    

---

# Reconciliation

## Definition (Interview)

**Reconciliation is the algorithm React uses to compare one tree with another to determine which parts need to be changed.**

or

**The algorithm React uses to difference one tree with another to determine which parts need to be changed.**

---

## Update

**Update**

A change in the data used to render a React application.

Earlier this was usually caused by **`setState()`** (Class Components).

In modern React, updates usually happen using **`useState()`**.

An update eventually results in a **re-render**.

---

## How Reconciliation Works

When a React application is rendered:

1. React creates a tree describing the UI.
    
2. This tree is stored in memory (Virtual DOM).
    
3. React renders it to the Browser DOM using `createRoot().render()`.
    
4. Whenever state changes (`useState()`), React creates a **new Virtual DOM tree**.
    
5. React compares the new tree with the previous tree.
    
6. Only the necessary DOM operations are performed to update the Browser DOM.
    

**This comparison process is called Reconciliation.**

---

## Key Points

1. React creates its own Virtual DOM using `createRoot()`.
    
2. React compares the new Virtual DOM with the previous Virtual DOM.
    
3. Only the changed elements are updated in the Browser DOM.
    
4. The algorithm responsible for this comparison is called **Reconciliation**.
    
5. Reconciliation is the algorithm behind what is popularly known as the **Virtual DOM**.
    
6. In a UI, it is **not necessary** for every update to be applied immediately.
    
7. Different updates have different priorities.
    

---

## Why Every Update Shouldn't Happen Immediately

Sometimes multiple updates occur one after another.

Example:

```
A → B → C
```

If React already knows the final state is **C**, updating the UI first to **B** and then immediately to **C** would waste work.

Instead, React can skip unnecessary intermediate updates and directly render the latest state.

This improves performance.

---

## Hydration (Short Explanation)

Hydration is the process where React attaches JavaScript behavior to HTML that has already been rendered.

Initially, the webpage may appear on the screen, but buttons and other interactive elements do not work because JavaScript has not loaded yet.

Once JavaScript is loaded and React attaches event handlers, the page becomes fully interactive.

This process is called **Hydration**.

---

## Why are Keys Important?

Interview Question

**Why do we use keys in React lists?**

When rendering lists, React compares the previous list with the new list during reconciliation.

Keys help React uniquely identify each element.

Because of stable and unique keys, React knows:

- which item changed,
    
- which item was added,
    
- which item was removed,
    
- which item stayed the same.
    

Without keys, React has to do more unnecessary comparisons and may update more elements than required.

**Keys should always be:**

- Stable
    
- Predictable
    
- Unique
    

---

## React's Assumptions During Diffing

- Different component types are assumed to generate completely different trees.
    
- React replaces the old tree instead of comparing them.
    
- Lists are compared using **Keys**.
    

---

# React Fiber Architecture

## Definition

React Fiber is the implementation of React's core rendering algorithm.

Its main goal is to improve rendering performance by making rendering **incremental**.

Instead of completing all rendering work at once, React can divide it into smaller units and process them over multiple frames.

---

## What is a Fiber?

**Definition**

A **Fiber** represents a **unit of work**.

---

## Why Fiber Was Introduced

React Fiber allows React to:

- Pause work.
    
- Resume work later.
    
- Assign priorities to different updates.
    
- Reuse completed work.
    
- Abort work that is no longer needed.
    

This makes React more efficient, especially for animations, layouts, gestures, and large applications.

---

## Interview Definition

**React Fiber is the implementation of React's core rendering algorithm.**

A **Fiber** represents a **unit of work**, allowing React to pause, prioritize, resume, reuse, or cancel rendering work to improve performance.

---

# Final Takeaways

1. `createRoot()` creates React's Virtual DOM.
    
2. React compares the old and new Virtual DOM using **Reconciliation**.
    
3. Only changed elements are updated in the Browser DOM.
    
4. Reconciliation is the algorithm behind the Virtual DOM.
    
5. Updates usually occur because of `useState()` (earlier `setState()`).
    
6. Not every UI update needs to happen immediately.
    
7. Keys help React efficiently compare lists during reconciliation.
    
8. Hydration makes a server-rendered page interactive after JavaScript loads.
    
9. React Fiber is the implementation of React's rendering algorithm.
    
10. A Fiber represents a **unit of work**, allowing React to schedule rendering efficiently.
---
# Out of bound no need to study , but can have a look for peace of mind

This is probably the **most common React interview question**, and once you understand it, you'll never forget why keys exist.

---

# Why do we need Keys?

Imagine we have a list.

### Initial List

```jsx
const fruits = [
  "Apple",
  "Banana",
  "Orange"
]
```

React renders

```text
Apple
Banana
Orange
```

---

Now suppose the user inserts **Mango** at the beginning.

```jsx
const fruits = [
  "Mango",
  "Apple",
  "Banana",
  "Orange"
]
```

The new UI becomes

```text
Mango
Apple
Banana
Orange
```

---

# Case 1 : Without Keys ❌

Suppose React only compares items by **position**.

Old list

```text
1. Apple
2. Banana
3. Orange
```

New list

```text
1. Mango
2. Apple
3. Banana
4. Orange
```

React thinks

```text
Apple  → Mango   (Changed)
Banana → Apple   (Changed)
Orange → Banana  (Changed)
        → Orange (New)
```

So React unnecessarily updates almost every item.

Lots of unnecessary work.

---

# Case 2 : With Keys ✅

Now suppose every fruit has a unique key.

```jsx
const fruits = [
  { id: 1, name: "Apple" },
  { id: 2, name: "Banana" },
  { id: 3, name: "Orange" }
]
```

Render

```jsx
{fruits.map((fruit) => (
    <li key={fruit.id}>
        {fruit.name}
    </li>
))}
```

Later

```jsx
const fruits = [
  { id: 4, name: "Mango" },
  { id: 1, name: "Apple" },
  { id: 2, name: "Banana" },
  { id: 3, name: "Orange" }
]
```

Now React compares the **keys**, not the positions.

React immediately knows

```text
Key 4 → New item
Key 1 → Same Apple
Key 2 → Same Banana
Key 3 → Same Orange
```

So React only creates

```text
Mango
```

Everything else is simply moved.

Much faster.

---

# Why "stable, predictable and unique"?

Suppose you do this

```jsx
<li key={Math.random()}>
```

Every render

```text
Old key : 0.25
New key : 0.81
```

React thinks

```text
Old item deleted
New item created
```

every single render.

No optimization.

---

Suppose you do

```jsx
key={index}
```

Initial

```text
0 Apple
1 Banana
2 Orange
```

Insert Mango at front

```text
0 Mango
1 Apple
2 Banana
3 Orange
```

Now every index changes.

React again thinks everything changed.

That's why **index is discouraged** when items can be inserted, removed, or reordered.

---

# Best Practice

Always use a unique ID from your data.

```jsx
users.map(user => (
    <UserCard key={user.id} user={user} />
))
```

Not

```jsx
key={index}
```

unless the list is completely static.

---

# Interview Answer (2–3 lines)

> **Keys are used by React during reconciliation to uniquely identify elements in a list. They help React determine which items were added, removed, or updated, so it only updates the necessary DOM elements instead of re-rendering the entire list. Keys should always be stable, predictable, and unique.**

---

### One-line intuition

Think of keys like **roll numbers in a classroom**.

- Without roll numbers, if a new student sits in the first row, the teacher has to check every student again.
    
- With roll numbers, the teacher instantly knows **who is new and who simply changed seats**.
    

That's exactly how React uses **keys** during reconciliation.