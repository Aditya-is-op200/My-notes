# 1. Multitasking vs Multithreading

---

## Multitasking

- Also called **time-sharing**
- Multiple **processes** run on the CPU by switching between them rapidly
- Each process gets a small **time slice** of the CPU
- User feels all processes are running **simultaneously**
- Example: Running a browser, music player, and Word at the same time

---

## Multithreading

- Multiple **threads** run within a **single process**
- A thread is the smallest unit of CPU execution
- Threads of the same process **share memory and resources**
- Example: A browser where one thread loads the page, another plays video, another handles your typing — all inside the **same browser process**

---

## Key Difference Table

| Feature    | Multitasking                            | Multithreading                        |
| ---------- | --------------------------------------- | ------------------------------------- |
| Deals with | Multiple **processes**                  | Multiple **threads**                  |
| Memory     | Each process has **separate** memory    | Threads **share** same memory         |
| Switching  | Between **processes**                   | Between **threads**                   |
| Overhead   | **Higher** (process switching is heavy) | **Lower** (thread switching is light) |
| Example    | Browser + Music + Word together         | Multiple tabs inside one browser      |
| Goal       | Run multiple **apps** together          | Run multiple **tasks within one app** |

---

## Simple Way to Remember

> **Multitasking** = many apps running together **Multithreading** = many tasks inside one app running together

---

# 2. Process vs Thread

---

## Process

- A **program in execution**
- Has its **own memory space** (code, data, stack, heap)
- Heavy to create and switch between
- Processes are **independent** of each other
- If one process crashes, **others are not affected**
- Example: Chrome browser running is one process, VLC player is another

---

## Thread

- A **unit of execution within a process**
- Shares **memory and resources** of its parent process
- Light to create and switch between
- Threads are **dependent** on each other
- If one thread crashes, it can **affect the whole process**
- Example: Inside Chrome — one thread loads page, another handles typing

---

## Key Difference Table

|Feature|Process|Thread|
|---|---|---|
|Definition|Program in execution|Unit of execution within a process|
|Memory|Own **separate** memory|**Shares** memory of process|
|Creation|**Heavy** / slow|**Light** / fast|
|Communication|Difficult (inter-process communication needed)|Easy (shared memory)|
|Crash effect|Only that process affected|Can affect whole process|
|Switching|**Slower** (more overhead)|**Faster** (less overhead)|
|Dependency|Independent|Dependent on parent process|
|Example|Chrome, VLC running together|Tabs, downloads inside Chrome|

---

## Simple Way to Remember

> A **process** is like a **factory** A **thread** is like a **worker inside that factory** Multiple workers (threads) share the same factory (process) resources

![[Pasted image 20260609160155.png]]
In the image u can see that address space is shared b/w threads of the same processes but its not shared in between processes.

---

# 3. Thread vs Process Context Switching

---

## What is Context Switching?

When the CPU switches from one task to another, it **saves the current state** and **loads the next one** — this is called context switching.

---

## Process Context Switching

- Switches between two **different processes**
- Must save and restore:
    - CPU registers
    - Memory maps
    - File handles
    - **Entire memory space**
- **Very expensive / heavy** operation
- OS needs to flush the **TLB (Translation Lookaside Buffer)** — memory cache gets cleared
- Takes **more time**

---

## Thread Context Switching

- Switches between two **threads of the same process**
- Must save and restore:
    - CPU registers
    - Stack pointer
    - Program counter
- Memory space is **NOT changed** (threads share same memory)
- **Light / fast** operation
- TLB does **not need to be flushed**
- Takes **less time**

---

## Key Difference Table

|Feature|Process Context Switch|Thread Context Switch|
|---|---|---|
|Switches between|Different **processes**|Threads of **same process**|
|Memory change|**Yes** — full memory switch|**No** — shared memory|
|TLB flush|**Yes** — cache cleared|**No** — cache retained|
|Speed|**Slow**|**Fast**|
|Overhead|**High**|**Low**|
|Saves|Registers + memory + files + everything|Only registers + stack + program counter|

---

## Simple Way to Remember

> **Process switch** = shifting to a **different factory** (you pack everything, move buildings, unpack again — very slow)

> **Thread switch** = shifting to a **different worker in same factory** (just hand over the tool — very fast)


---

# 4. Multithreading on a Single CPU

## Short Answer

**Yes, there are still advantages — but limited compared to multi-core.**

---

## How it Works on Single CPU

- A single CPU can only execute **one thread at a time**
- But it switches between threads so **fast** that it feels simultaneous
- This is called **concurrency** (not true parallelism)

---

## Advantages Still Present

### 1. Responsiveness

- If one thread is **waiting** (e.g. loading a file), CPU switches to another thread
- Program **doesn't freeze**
- Example: Browser still lets you type while a page loads

### 2. Resource Sharing

- Threads share memory — **no extra memory** needed per thread
- More efficient than creating multiple processes

### 3. Economy

- Creating a thread is **cheaper** than creating a new process
- Context switching between threads is **faster**

### 4. Better CPU Utilization

- When one thread is doing **I/O** (waiting for disk/network), CPU is free
- Another thread can use the CPU during that wait time
- CPU stays **busy instead of idle**

---

## What You DON'T Get on Single CPU

- **True parallelism** — two threads cannot literally run at the exact same time
- That only happens on **multi-core CPUs**

---

## Simple Way to Remember

|Situation|Single CPU + Multithreading|
|---|---|
|One thread waiting for I/O|✅ Other thread runs|
|Program responsiveness|✅ Doesn't freeze|
|True parallel execution|❌ Not possible|
|Faster than multiprocessing|✅ Yes, lighter switching|

---

## One Line Answer for Exam

> On a single CPU, multithreading improves **responsiveness and CPU utilization** by switching between threads during wait times, but does **not achieve true parallelism.**

---

# 5. Critical Section Problem – 3 Conditions to Solve them

---

## What is a Critical Section?

A part of code where a process **accesses shared resources** (like shared memory or files). Only **one process should enter at a time.**

---

## The 3 Conditions

### 1. Mutual Exclusion

- If one process is executing in its critical section, **no other process can enter** their critical section
- Only **one process at a time**
- This is the **most basic rule**

---

### 2. Progress

- If **no process is currently in** the critical section and some processes want to enter
- The decision of **who enters next** must be made in **finite time**
- A process that is **not in its critical section** should not block others from entering
- System should **not postpone indefinitely**

---

### 3. Bounded Waiting

- There must be a **limit on how many times** other processes can enter the critical section **after a process has requested entry**
- No process should **wait forever** to enter — no **starvation**
- Every process must get a **fair chance**

---

## Simple Table

|Condition|Meaning|Prevents|
|---|---|---|
|Mutual Exclusion|Only one process in critical section at a time|**Race condition**|
|Progress|Decision made in finite time|**Deadlock**|
|Bounded Waiting|Limit on waiting time|**Starvation**|

---

## Simple Way to Remember

**"MPB"** — **M**utual exclusion, **P**rogress, **B**ounded waiting

> **M** — Only **one** at a time **P** — Decision in **finite time** **B** — No one waits **forever**

![[Pasted image 20260609163600.png]]

Note-> Progress ka matlab ye bhi hai ki koi fix order me threads ka jana jaruri nhi hai wo kisi bhi order me jaa sakti and there should be no stopage if the critical section is free

---

# 6. Single Flag (Single Boolean) Solution and it's Problem

---

## The Idea

Use **one shared variable** `turn` that tells **whose turn** it is to enter the critical section.

```
turn = 0   // means Process P0 can enter
turn = 1   // means Process P1 can enter
```

---

## Code

### Process P0

```
while (turn != 0);   // wait until its my turn
  // critical section
turn = 1;            // give turn to P1
  // remainder section
```

### Process P1

```
while (turn != 1);   // wait until its my turn
  // critical section
turn = 0;            // give turn to P0
  // remainder section
```

---

## What it Satisfies

- ✅ **Mutual Exclusion** — only one process enters at a time

---

## Why it is Still Wrong

### ❌ Fails Progress

- Suppose **P0 finishes** its critical section and sets `turn = 1`
- Now P1 enters, finishes, sets `turn = 0`
- But **P1 wants to enter again** — it **cannot** because turn = 0 (P0's turn)
- Even if **P0 is not interested**, P1 is **stuck waiting**
- Critical section is **free but P1 cannot enter** — this violates Progress

### ❌ Fails Bounded Waiting (in some cases)

- Processes must enter in **strict alternating order** — P0, P1, P0, P1...
- One process **cannot enter twice in a row**
- If P0 is slow or not interested, P1 **waits forever**

---

## One Line Summary for Exam

> Single flag solution satisfies **mutual exclusion** but fails **progress** because it forces a **strict alternating order**, meaning a process may have to wait even when the critical section is **completely free.**

---

