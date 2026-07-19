# 1. Illustrate the Usage and Implementation of Semaphore for Process Synchronization

### Semaphore

A semaphore is a synchronization tool used to solve various synchronization problems and can be implemented efficiently. A semaphore **S** is an integer variable that is accessed only through two standard atomic operations: **wait()** and **signal()**. The wait() operation was originally termed **P()** and signal() was called **V()**.

### Definition of wait() and signal()

```c
wait(S) {
    while (S <= 0);
    S--;
}

signal(S) {
    S++;
}
```

All modifications to the integer value of the semaphore in the wait() and signal() operations must be executed indivisibly. That is, when one process modifies the semaphore value, no other process can simultaneously modify that same semaphore value.

---

## Usage of Semaphore

### 1. Binary Semaphore

- The value of a binary semaphore can range only between **0 and 1**.
    
- Binary semaphores are known as **mutex locks**, as they provide mutual exclusion.
    
- They are used to deal with the critical-section problem for multiple processes.
    
- Processes share a semaphore **mutex**, initialized to **1**.
    

### 2. Counting Semaphore

- The value of a counting semaphore can range over an unrestricted domain.
    
- Counting semaphores are used to control access to a resource consisting of a finite number of instances.
    
- The semaphore is initialized to the number of available resources.
    
- Each process that wishes to use a resource performs a **wait()** operation.
    
- When a process releases a resource, it performs a **signal()** operation.
    
- When the semaphore count becomes **0**, all resources are in use, and any further process must wait until the count becomes greater than 0.
    

---

## Implementation of Semaphore

### Busy-Waiting Implementation

The main disadvantage of the basic semaphore definition is **busy waiting**.

- While a process is in its critical section, another process trying to enter must loop continuously in the entry code.
    
- This continual looping is a problem in multiprogramming systems.
    
- Busy waiting wastes CPU cycles that could be used by other processes.
    
- Such a semaphore is called a **spinlock** because the process “spins” while waiting for the lock.
    

---

## Semaphore Implementation with No Busy Waiting

To overcome busy waiting, the definitions of wait() and signal() are modified.

When a process executes **wait()** and finds that the semaphore value is not positive:

- The process blocks itself instead of busy waiting.
    
- The **block()** operation places the process in a waiting queue associated with the semaphore.
    
- The process state changes to the waiting state.
    
- Control is transferred to the CPU scheduler.
    

When another process executes **signal()**:

- A **wakeup()** operation restarts one waiting process.
    
- The awakened process is moved from the waiting state to the ready state and placed in the ready queue.
    

	### Semaphore Structure

```c
typedef struct {
    int value;
    struct process *list;
} semaphore;
```

Each semaphore contains:

- An integer value.
    
- A list of waiting processes.
    

### Modified wait() Operation

```c
wait(semaphore *S) {
   S->value--;
   if (S->value < 0) {
      add this process to S->list;
      block();
   }
}
```

### Modified signal() Operation

```c
signal(semaphore *S) {
   S->value++;
   if (S->value <= 0) {
      remove a process P from S->list;
      wakeup(P);
   }
}
```

### Additional Notes

- The **block()** operation suspends the process that invokes it.
    
- The **wakeup(P)** operation resumes the execution of a blocked process **P**.
    
- These operations are provided by the operating system as basic system calls.
    
- In this implementation, semaphore values may become negative.
    
- If a semaphore value is negative, its magnitude represents the number of processes waiting on that semaphore.
    



---

# 2. Illustrate the Application of Semaphore to Solve Bounded-Buffer and Readers-Writers Problem

**(Strictly from PPT – 12 Marks Answer)**

## 1. Bounded-Buffer Problem

### Definition

Bounded Buffer Problem (Producer–Consumer Problem) is one of the classic problems of synchronization.

- There is a buffer of **N slots**, each capable of storing one unit of data.
    
- Two processes operate on the buffer:
    
    - **Producer** – inserts data into an empty slot.
        
    - **Consumer** – removes data from a filled slot.
        
- The producer must not insert data when the buffer is full.
    
- The consumer must not remove data when the buffer is empty.
    
- Producer and consumer should not insert and remove data simultaneously.
    

---

### Semaphores Used

We make use of three semaphores:

- **Semaphore mutex = 1**
    
- **Semaphore full = 0**
    
- **Semaphore empty = N**
    

---

### Producer Process

```c
do {
      ...
   /* produce an item in next_produced */
      ...

   wait(empty);
   wait(mutex);

      ...
   /* add next_produced to the buffer */
      ...

   signal(mutex);
   signal(full);

} while (true);
```

---

### Consumer Process

```c
do {
   wait(full);
   wait(mutex);

      ...
   /* remove an item from buffer to next_consumed */
      ...

   signal(mutex);
   signal(empty);

      ...
   /* consume the item */
      ...

} while (true);
```

---

### Working

- **empty** keeps track of empty buffer slots.
    
- **full** keeps track of filled buffer slots.
    
- **mutex** ensures mutual exclusion while accessing the buffer.
    
- Producer waits if buffer is full.
    
- Consumer waits if buffer is empty.
    
- Simultaneous access to the buffer is prevented by mutex.
    

---

## 2. Readers-Writers Problem

### Definition

A database is shared among several concurrent processes.

- **Readers** only read the database.
    
- **Writers** read and write the database.
    
- Multiple readers can read simultaneously without any problem.
    
- If a writer and another process (reader or writer) access the database simultaneously, inconsistencies may occur.
    
- Therefore, writers must have exclusive access to the shared database.
    

---

### Semaphores Used

Solution uses:

- **Semaphore mutex = 1**
    
- **Semaphore wrt = 1**
    
- **Integer readcount = 0**
    

---

### Writer Process

```c
do {
   wait(wrt);

      ...
   /* writing is performed */
      ...

   signal(wrt);

} while (true);
```

---

### Reader Process

```c
do {
   wait(mutex);
   read_count++;

   if (read_count == 1)
      wait(rw_mutex);

   signal(mutex);

      ...
   /* reading is performed */
      ...

   wait(mutex);
   read_count--;

   if (read_count == 0)
      signal(rw_mutex);

   signal(mutex);

} while (true);
```

---

### Working

- **readcount** keeps track of the number of readers currently reading.
    
- The first reader locks the database using **rw_mutex**.
    
- Additional readers can read concurrently.
    
- Writers must obtain **wrt (rw_mutex)** before writing.
    
- When the last reader leaves, it releases **rw_mutex**, allowing a writer to enter.
    
- Thus:
    
    - Multiple readers can read simultaneously.
        
    - Only one writer can access the database at a time.
        
    - Readers and writers are properly synchronized.
## Conclusion

Semaphores provide synchronization for classical process coordination problems.

- In the **Bounded-Buffer Problem**, semaphores **mutex, full, and empty** coordinate producer and consumer operations.
    
- In the **Readers-Writers Problem**, semaphores **mutex and wrt (rw_mutex)** ensure that multiple readers can access the database concurrently while writers obtain exclusive access.

---


# 4. Illustrate the Application of Semaphore to Solve Bounded-Buffer and Dining Philosophers Problem (12 Marks)

First part done in the previous question.

## Dining-Philosophers Problem

### Problem Description

- Philosophers spend their lives alternating between **thinking** and **eating**.
    
- They do not interact with their neighbors.
    
- Occasionally, each philosopher tries to pick up **two chopsticks (one at a time)** to eat from a bowl.
    
- A philosopher needs **both chopsticks** to eat and releases both after eating.
    

---

### Shared Data

- Bowl of rice (data set)
    
- **Semaphore chopstick[5]** initialized to **1**.
    

---

### Dining-Philosophers Algorithm

The structure of Philosopher **i**:

```c
do {

    wait(chopstick[i]);
    wait(chopstick[(i + 1) % 5]);

           // eat

    signal(chopstick[i]);
    signal(chopstick[(i + 1) % 5]);

           // think

} while (TRUE);
```

---

### Problem with the Algorithm

The above algorithm may lead to **deadlock**.

---

## Deadlock Handling

The PPT suggests the following solutions:

### 1. Allow at most 4 philosophers to sit simultaneously at the table.

### 2. Allow a philosopher to pick up the forks only if both are available.

- Picking up must be done in a critical section.
    

### 3. Use an Asymmetric Solution

- An **odd-numbered philosopher** picks up the **left chopstick first** and then the **right chopstick**.
    
- An **even-numbered philosopher** picks up the **right chopstick first** and then the **left chopstick**.
    

---

# 5. Illustrate the Application of Monitor to Solve Dining Philosophers Problem

**(Strictly from PPT – 12 Marks Answer)**

## Dining Philosophers Problem

- Five philosophers spend their lives alternating between **thinking** and **eating**.
    
- The philosophers share a circular table with five chairs.
    
- In the center of the table is a bowl of rice and five chopsticks.
    
- A philosopher becomes hungry and tries to pick up the two chopsticks closest to her.
    
- A philosopher may pick up only one chopstick at a time.
    
- When a philosopher has both chopsticks, she eats.
    
- After eating, she puts down both chopsticks and starts thinking again.
    
- The problem represents the need to allocate several resources among several processes in a deadlock-free and starvation-free manner.
    

---

## Monitor Solution to Dining Philosophers

The monitor solution uses:

- An array **state[5]** to represent the state of each philosopher.
    
- A condition variable array **self[5]**.
    
- Three possible states:
    
    - THINKING
        
    - HUNGRY
        
    - EATING
        

---

![[Pasted image 20260610114927.png]]

---
## Working of Monitor Solution

### pickup(i)

- Philosopher **i** becomes **HUNGRY**.
    
- Calls **test(i)**.
    
- If both neighboring philosophers are not eating, philosopher **i** enters the **EATING** state.
    
- Otherwise, philosopher **i** waits on **self[i]**.
    

### putdown(i)

- Philosopher **i** changes state to **THINKING**.
    
- Checks left neighbor using **test((i+4)%5)**.
    
- Checks right neighbor using **test((i+1)%5)**.
    
- If neighbors are hungry and their adjacent philosophers are not eating, they are allowed to eat.
    

### test(i)

- Verifies whether:
    
    - Left neighbor is not eating.
        
    - Philosopher **i** is hungry.
        
    - Right neighbor is not eating.
        
- If all conditions are satisfied:
    
    - State becomes **EATING**.
        
    - **self[i].signal()** wakes up philosopher **i**.
        

---
## Resuming Processes Within a Monitor

If several processes are suspended on a condition variable **x** and an **x.signal()** operation is executed:

- A **First-Come First-Served (FCFS)** ordering can be used.
- The process that has been waiting the longest is resumed first.

The conditional wait construct is:

```
x.wait(c);
```

where **c** is a priority number.
## Monitor Characteristics

- A monitor is a high-level synchronization construct.
- It is an abstract data type whose internal variables can be accessed only by procedures within the monitor.
    
- Only one process can be active within the monitor at a time.
    
- Synchronization is achieved using **condition variables**.
    
- The operations available on condition variables are:
    
    - **x.wait()** – suspends a process.
        
    - **x.signal()** – resumes a waiting process.
        
## Advantages of Monitor Solution

- Provides **mutual exclusion** automatically.
- Eliminates race conditions.
- Synchronizes philosopher activities.
- Helps avoid deadlock through controlled access to shared chopsticks.
- Uses condition variables for efficient process waiting and signaling.

---


# 6. Illustrate Synchronizing Concurrent Processes using Peterson’s Solution

**(Strictly from PPT – 12 Marks Answer)**

## Peterson’s Solution

Peterson’s Solution is a classic software-based solution to the **critical-section problem**.

- It provides a good algorithmic description of solving the critical-section problem.
    
- It illustrates the complexities involved in satisfying:
    
    - Mutual Exclusion
        
    - Progress
        
    - Bounded Waiting
        
- Peterson’s solution is restricted to **two processes** that alternate execution between their critical sections and remainder sections.
    
- The processes are numbered **P0 and P1** (or Pi and Pj where j = 1 − i).
    

---

## Shared Variables

Peterson’s solution requires two shared data items:

```c
int turn;
boolean flag[2];
```

- **turn** indicates whose turn it is to enter the critical section.
    
    - If `turn == i`, then process Pi may enter the critical section.
        
- **flag[i]**
    
    - Indicates whether process Pi is ready to enter its critical section.
        
    - `flag[i] = true` means process Pi wants to enter the critical section.
        

---

## Algorithm for Process Pi

```c
do {
    flag[i] = true;
    turn = j;

    while (flag[j] && turn == j)
        ;

    /* critical section */

    flag[i] = false;

    /* remainder section */

} while (true);
```

## Algorithm for Process Pj

```c
do {
    flag[j] = true;
    turn = i;

    while (flag[i] && turn == i)
        ;

    /* critical section */

    flag[j] = false;

    /* remainder section */

} while (true);
```

---

## Working of Peterson’s Solution

To enter the critical section:

1. Process Pi sets `flag[i] = true`.
    
2. It sets `turn = j`, allowing the other process a chance to enter first.
    
3. It then checks:
    

```c
while(flag[j] && turn == j);
```

4. If the other process wants to enter and it is the other process's turn, Pi waits.
    
5. Otherwise Pi enters the critical section.
    
6. On leaving the critical section, Pi sets:
    

```c
flag[i] = false;
```

allowing the other process to proceed.

---

## Proof of Correctness

A solution to the critical-section problem must satisfy:

1. Mutual Exclusion
    
2. Progress
    
3. Bounded Waiting
    

---

## 1. Mutual Exclusion
## Definition

**At most one process can be inside the Critical Section at any given time.**
Each Pi enters its critical section only if:

```cpp
flag[j] == false
OR
turn == i
```

If both processes were in their critical sections simultaneously:

```c
flag[0] = flag[1] = true
```

However, `turn` can be either **0 or 1**, but not both at the same time.

Therefore only one process can successfully pass the while condition and enter the critical section.

Hence, **Mutual Exclusion is preserved.**

---

## 2. Progress
## Definition

**If no process is inside the Critical Section and some processes want to enter, then one of them must be allowed to enter without unnecessary delay.**
A process Pi can be blocked only when:

```c
flag[j] == true && turn == j
```

If Pj is not interested in entering:

```c
flag[j] == false
```

and Pi immediately enters the critical section.

If both processes want to enter:

- If `turn == i`, Pi enters.
    
- If `turn == j`, Pj enters.
    

Thus one of the processes is always selected and entry is not postponed indefinitely.

Hence, **Progress requirement is satisfied.**

---

## 3. Bounded Waiting
## Definition

**After a process requests entry into the Critical Section, there is a limit on how many times other processes can enter before it gets its turn.**

After Pj exits its critical section:

```c
flag[j] = false;
```

which allows Pi to enter.

If Pj again wants to enter:

```c
flag[j] = true;
turn = i;
```

Therefore Pi gets its chance after at most one entry by Pj.

Hence, **Bounded Waiting requirement is satisfied.**

---

# 7. Illustrate Critical Section Problem (12 Marks)

## Answer

## Critical Section Problem

Consider a system consisting of **n processes**:

[  
{P_0, P_1, P_2, \ldots , P_{n-1}}  
]

- Each process has a segment of code called a **Critical Section**.
    
- In the critical section, a process may:
    
    - Change common variables
        
    - Update tables
        
    - Write files
        
    - Access shared resources
        
- When one process is executing in its critical section, **no other process can be executing in its critical section**.
    
- The **critical-section problem** is to design a protocol that solves this problem.
    

---

## Structure of a Process

Each process consists of the following sections:

```text
do {

    Entry Section

    Critical Section

    Exit Section

    Remainder Section

} while (TRUE);
```

- **Entry Section** – Process requests permission to enter the critical section.
    
- **Critical Section** – Shared data/resources are accessed.
    
- **Exit Section** – Process leaves the critical section.
    
- **Remainder Section** – Remaining code execution.
    

---

## Solution to the Critical-Section Problem

A solution must satisfy the following three requirements:

### 1. Mutual Exclusion

If process **Pi** is executing in its critical section, then no other process can be executing in its critical section simultaneously.

---

### 2. Progress

If no process is executing in its critical section and some processes wish to enter their critical sections, then the selection of the next process to enter the critical section cannot be postponed indefinitely.

---

### 3. Bounded Waiting

A bound must exist on the number of times that other processes are allowed to enter their critical sections after a process has requested entry and before that request is granted.

---

## Assumptions

- Each process executes at a nonzero speed.
    
- No assumption is made concerning the relative speed of the n processes.
    

---

## Critical-Section Handling in Operating Systems

Two approaches are used depending on the kernel type:
### Preemptive Kernel

- Allows preemption of a process while running in kernel mode.
### Non-Preemptive Kernel

Once a process enters kernel mode, the OS does not forcibly interrupt it.
The process keeps running until one of these happens:

1. It **exits kernel mode**.
2. It **blocks** (e.g., waits for I/O).
3. It **voluntarily yields** the CPU.

---

# 8. Explain in Detail the Deadlock Characterization with a Neat Diagram

## Deadlock

A process requests resources; if the resources are not available at that time, the process enters a waiting state. Sometimes a waiting process is never able to change state because the resources it has requested are held by other waiting processes. This situation is called a **Deadlock**.

---

## Deadlock Characterization

A deadlock situation can arise if the following **four conditions hold simultaneously**:

### 1. Mutual Exclusion

At least one resource must be held in a non-sharable mode.

- Only one process can use the resource at a time.
    
- If another process requests the resource, it must wait until the resource is released.
    

---

### 2. Hold and Wait

- A process must be holding at least one resource.
    
- At the same time, it waits to acquire additional resources held by other processes.
    

---

### 3. No Preemption

- Resources cannot be forcibly taken away.
    
- A resource can be released only voluntarily by the process holding it after completion of its task.
    

---

### 4. Circular Wait

A set of waiting processes must exist such that:

```text
P0 waits for resource held by P1
P1 waits for resource held by P2
P2 waits for resource held by P3
...
Pn waits for resource held by P0
```

Thus a circular chain of waiting processes is formed.

---

## Neat Diagram for Circular Wait

```text
P1 ----waits for----> P2
↑                    |
|                    |
|                    ↓
P4 <----waits for---- P3
```

This circular chain causes deadlock because each process is waiting for another process in the cycle.

---

## Resource Allocation Graph (RAG)

Deadlocks can be understood using a **Resource Allocation Graph**.

The graph consists of:

### Process Nodes

```text
P1, P2, P3, .... , Pn
```

Represented by circles.

### Resource Nodes

```text
R1, R2, R3, .... , Rn
```

Represented by squares.

### Request Edge

```text
Pi → Rj
```

Indicates that process Pi is requesting resource Rj.

### Assignment Edge

```text
Rj → Pi
```

Indicates that resource Rj has been allocated to process Pi.

---

## Resource Allocation Graph Diagram

```text
      R1 □ ---------> ○ P1
        ^              |
        |              |
        |              v
      ○ P2 <--------- □ R2
```

Where:

- `P1 → R2` is a Request Edge.
    
- `R1 → P1` is an Assignment Edge.
    
- `P2 → R1` is a Request Edge.
    
- `R2 → P2` is an Assignment Edge.
    

This forms a cycle.

---

## Important Facts about Resource Allocation Graph

### Case 1: No Cycle

```text
No Cycle  ⇒  No Deadlock
```

If a resource-allocation graph contains no cycle, the system is not deadlocked.

---

### Case 2: Cycle + Single Instance Resource

```text
Cycle + One Instance per Resource
          ⇒ Deadlock
```

If every resource type has only one instance and a cycle exists, deadlock definitely exists.

---

### Case 3: Cycle + Multiple Instances Resource

```text
Cycle + Multiple Instances
           ⇒ Possibility of Deadlock
```

A cycle indicates only the possibility of deadlock, not a guarantee.

---

## Example of Deadlock

Consider:

- Process **Pi** holds a DVD drive and requests a printer.
    
- Process **Pj** holds a printer and requests a DVD drive.
    

```text
Pi  ----waiting for----> Printer

Pj  ----waiting for----> DVD Drive
```

Since each process waits for a resource held by the other, deadlock occurs.

---
# 9. Describe Various Methods for Handling Deadlocks

## Methods for Handling Deadlocks

A deadlock occurs when a set of processes are waiting indefinitely for resources held by one another. Operating systems use different methods to handle deadlocks.
### 1. Deadlock Prevention

### 2. Deadlock Avoidance

### 3. Deadlock Detection and Recovery

### 4. Ignore the Problem (Ostrich Approach)

---
## 1. Deadlock Prevention

Deadlock prevention ensures that the system never enters a deadlock state by preventing at least one of the four necessary conditions for deadlock.

### Mutual Exclusion

- Not required for sharable resources such as read-only files.
    
- Must hold for non-sharable resources.
    

### Hold and Wait

- Require a process to request and obtain all resources before execution begins.
    
- Or allow a process to request resources only when it holds no resources.
    

**Disadvantages:**

- Low resource utilization.
    
- Starvation may occur.
    

### No Preemption

- If a process holding resources requests another unavailable resource, all currently held resources are released.
    
- The process waits until it can obtain all required resources again.
    

### Circular Wait

- Impose a total ordering of resource types.
    
- Processes must request resources in increasing order.
    

---

## 2. Deadlock Avoidance

Deadlock avoidance dynamically examines the resource-allocation state to ensure the system never enters an unsafe state.

### Requirements

- Each process must declare the maximum number of resources it may need.
    
- The system uses this information before allocating resources.
    
![[Pasted image 20260610162520.png]] DIAGRAM LEARN , theory from below
### Safe State

A system is in a safe state if there exists a safe sequence:

```text
<P1, P2, ..., Pn>
```

such that every process can complete using available resources and resources released by previously completed processes.

### Important Facts

- Safe State ⇒ No Deadlock
    
- Unsafe State ⇒ Possibility of Deadlock
    

### Algorithms Used

#### a) Resource Allocation Graph Algorithm

- Used when each resource type has a single instance.
    

#### b) Banker's Algorithm

- Used when resource types have multiple instances.
    

---

## 3. Deadlock Detection and Recovery

In this method:

- The system allows deadlocks to occur.
    
- A detection algorithm periodically checks for deadlocks.
    
- After detection, recovery techniques are applied.
    

### Deadlock Detection

![[Pasted image 20260610161721.png]]
Deadlock detection Diagram
![[Pasted image 20260610161909.png]]

Eg1-> If exists a cycle there is deadlock and vice versa 
![[Pasted image 20260610161824.png]]
Eg2 Much easier to remember and to draw
![[Pasted image 20260610161736.png]]

![[Pasted image 20260610162000.png]]

---

## 3. Recovery from Deadlock

Once deadlock is detected, the system can recover by:

#### Process Termination

- Abort all deadlocked processes.
    
- Abort one process at a time until the deadlock cycle is eliminated.
    

#### Resource Preemption

- Temporarily take resources from some processes.
    
- Allocate them to other processes to break the deadlock.
    

---

## 4. Ignore the Problem (Ostrich Approach)

The operating system ignores deadlocks completely.

- Assume deadlocks occur very rarely.
    
- When a deadlock occurs, the system may simply be restarted.
    

This approach is used by many operating systems including UNIX.

---

# Summary Diagram

```text
            Methods for
         Handling Deadlocks
                  │
 ┌────────────────┼────────────────┐
 │                │                │
 ▼                ▼                ▼
Prevention    Avoidance     Detection &
                              Recovery
                  │
                  ▼
          Ignore the Problem
        (Ostrich Approach)
```

---

# Conclusion

The various methods for handling deadlocks are:

1. **Deadlock Prevention** – prevent one of the necessary conditions.
    
2. **Deadlock Avoidance** – allocate resources only if the system remains safe.
    
3. **Deadlock Detection and Recovery** – detect deadlocks and recover by termination or preemption.
    
4. **Ignore the Problem** – assume deadlocks are rare and take no action.
    

---
# 10. Explain Deadlock Prevention Techniques and Their Limitations

## Deadlock Prevention

### Definition

Deadlock prevention ensures that the system never enters a deadlock state by preventing at least one of the four necessary conditions for deadlock.

The four necessary conditions are:

1. Mutual Exclusion
    
2. Hold and Wait
    
3. No Preemption
    
4. Circular Wait
    

Deadlock prevention restrains the way resource requests are made.

---

## 1. Preventing Mutual Exclusion

### Technique

- Mutual exclusion is not required for sharable resources such as read-only files.
    
- Such resources can be shared by several processes simultaneously.
    

### Limitation

- Some resources are inherently non-sharable.
    
- Examples:
    
    - Printers
        
    - I/O devices
        
    - Tape drives
        

For these resources, mutual exclusion must be maintained.

---

## 2. Preventing Hold and Wait

### Technique

Ensure that a process never holds one resource while waiting for another.

This can be achieved by:

1. Requiring a process to request and obtain all resources before execution begins.
    

**OR**

2. Allowing a process to request resources only when it holds no resources.
    

### Limitation

- Low resource utilization.
    
- Many resources remain allocated but unused.
    
- Starvation may occur.
    

---

## 3. Preventing No Preemption

### Technique

If a process holding resources requests another resource that cannot be allocated immediately:

1. All currently held resources are released.
    
2. Released resources are added to the waiting list.
    
3. The process is restarted only when it can obtain:
    
    - Previously held resources
        
    - Newly requested resources
        

### Limitation

- Suitable only for resources whose state can be saved and restored easily.
    
- Not practical for many I/O devices and certain system resources.
    

---

## 4. Preventing Circular Wait

### Technique

- Impose a total ordering on all resource types.
    

Example:

```text
R1 < R2 < R3 < R4
```

- Processes must request resources only in increasing order.
    

Example:

```text
Allowed:
R1 → R2 → R3

Not Allowed:
R3 → R1
```

Since circular chains cannot be formed, deadlock is prevented.

### Limitation

- Resource ordering may be difficult to determine.
    
- Processes may request resources earlier than actually needed.
    
- Can reduce system efficiency.
    

---

## Summary Table

|Deadlock Condition|Prevention Technique|Limitation|
|---|---|---|
|Mutual Exclusion|Make resources sharable whenever possible|Impossible for inherently non-sharable resources|
|Hold and Wait|Request all resources at once or request only when holding none|Low resource utilization, starvation possible|
|No Preemption|Force release of held resources when request cannot be granted|Not suitable for many resource types|
|Circular Wait|Impose resource ordering|Reduced flexibility and efficiency|

---

## Advantages of Deadlock Prevention

### Advantages

- Guarantees that deadlock never occurs.
    
- Simple conceptual approach.
    
- No need for deadlock detection algorithms.
    

---

## Limitations of Deadlock Prevention

### Limitations

- Low resource utilization.
    
- Starvation may occur.
    
- Restricts resource allocation policies.
    
- Can reduce overall system performance.
    

---

## Conclusion

Deadlock prevention avoids deadlocks by ensuring that at least one of the four necessary conditions for deadlock never holds. The techniques include preventing mutual exclusion, hold and wait, no preemption, and circular wait. Although prevention guarantees freedom from deadlocks, it may lead to low resource utilization, starvation, and reduced system efficiency.


---
# 11. Explain Deadlock Avoidance Using Banker’s Algorithm with a Numerical Example

## Deadlock Avoidance

### Definition

The general idea behind **Deadlock Avoidance** is to prevent deadlocks from ever happening by ensuring that the system never enters an unsafe state.

- The system requires additional information about each process.
    
- The scheduler must know the maximum number of resources a process may request.
    
- When a process requests resources, the system checks whether granting the request will leave the system in a **safe state**.
    
- If the resulting state is safe, the request is granted; otherwise, the process must wait.
    

---

## Safe State

### Definition

A state is said to be **safe** if the system can allocate resources to all processes (up to their maximum requirements) without entering a deadlock state.

More formally, a state is safe if there exists a **safe sequence** of processes:

```text
{P0, P1, P2, ..., Pn}
```

such that each process can obtain its remaining resources and complete execution.

### Properties

- All safe states are deadlock-free.
    
- Unsafe states may lead to deadlock.
    

---

## Banker’s Algorithm

### Definition

The **Banker’s Algorithm** is used for deadlock avoidance in systems having **multiple instances of each resource type**.

### Working Principle

When a new process enters the system:

- It must declare the maximum number of instances of each resource type it may need.
    
- This maximum cannot exceed the total resources available in the system.
    

When a process requests resources:

- The system checks whether allocating those resources keeps the system in a safe state.
    
- If safe, resources are allocated.
    
- Otherwise, the process waits.
    

---

## Data Structures Used

### Let

- **n = Number of Processes**
    
- **m = Number of Resource Types**
    

### 1. Available

A vector of length **m** indicating available resources.

If:

```text
Available[j] = k
```

then **k** instances of resource type **Rj** are available.

---

### 2. Max

An **n × m** matrix defining the maximum demand of each process.

If:

```text
Max[i,j] = k
```

then process **Pi** may request at most **k** instances of resource type **Rj**.

---

### 3. Allocation

An **n × m** matrix defining currently allocated resources.

If:

```text
Allocation[i,j] = k
```

then process **Pi** currently holds **k** instances of resource type **Rj**.

---

### 4. Need

An **n × m** matrix indicating remaining resource requirements.

```text
Need[i,j] = Max[i,j] − Allocation[i,j]
```

This represents the additional resources needed by process **Pi** to complete execution.

---

## Safety Algorithm

### Purpose

The Safety Algorithm determines whether the system is in a safe state.

### Step 1

Initialize:

```text
Work = Available
Finish[i] = false
```

for all processes.

### Step 2

Find a process **Pi** such that:

```text
Finish[i] == false
Needi ≤ Work
```

If no such process exists, go to Step 4.

### Step 3

```text
Work = Work + Allocationi
Finish[i] = true
```

Repeat Step 2.

### Step 4

If all processes have:

```text
Finish[i] = true
```

then the system is in a safe state.

---

## Numerical Example

### Assume

Available Resources:

```text
Available = [3]
```

### Process Information

|Process|Max|Allocation|Need|
|---|---|---|---|
|P0|7|5|2|
|P1|5|2|3|
|P2|3|2|1|

### Formula

```text
Need = Max − Allocation
```

---

## Checking Safe Sequence

### Initial State

```text
Work = 3
```

### Step 1: Execute P2

Check:

```text
Need(P2) = 1 ≤ 3
```

P2 can execute.

After completion:

```text
Work = 3 + 2 = 5
```

---

### Step 2: Execute P1

Check:

```text
Need(P1) = 3 ≤ 5
```

P1 can execute.

After completion:

```text
Work = 5 + 2 = 7
```

---

### Step 3: Execute P0

Check:

```text
Need(P0) = 2 ≤ 7
```

P0 can execute.

After completion:

```text
Work = 7 + 5 = 12
```

All processes complete successfully.

---

## Safe Sequence

### Safe Sequence Obtained

```text
<P2, P1, P0>
```

### Result

Therefore, the system is in a **Safe State**.

---

## Resource Request Algorithm

### Purpose

The Resource Request Algorithm determines whether a resource request can be granted immediately.

### Step 1

Check:

```text
Requesti ≤ Needi
```

If not, an error condition is raised.

### Step 2

Check:

```text
Requesti ≤ Available
```

If not, the process must wait.

### Step 3

Pretend to allocate resources:

```text
Available = Available − Requesti
Allocationi = Allocationi + Requesti
Needi = Needi − Requesti
```

### Step 4

Apply the Safety Algorithm.

- If the resulting state is safe, allocate resources.
    
- If unsafe, restore the previous state and make the process wait.
    

---

## Advantages of Banker’s Algorithm

### Advantages

- Avoids deadlock before it occurs.
    
- Keeps the system in a safe state.
    
- Suitable for systems with multiple instances of resources.
    
- Provides controlled resource allocation.
    

---

## Limitations of Banker’s Algorithm

### Limitations

- Requires advance knowledge of maximum resource requirements.
    
- Number of processes and resources should remain fixed.
    
- Computationally expensive for large systems.
    
- Resource requests may be delayed even when resources are available.
    

---


# 15. Explain Resource Allocation Graph Algorithm for Deadlock Detection

## Resource Allocation Graph (RAG)

### Definition

The Resource Allocation Graph is a graphical method used to represent processes and resources in a system and to analyze deadlocks.

A Resource Allocation Graph consists of:

- A set of processes:
    

```text
P = {P1, P2, P3, ... , Pn}
```

- A set of resource types:
    

```text
R = {R1, R2, R3, ... , Rm}
```

- Request edges
    
- Assignment edges
    

---

## Components of Resource Allocation Graph

### 1. Process Node

Represented by a circle.

```text
(P1)
```

Represents a process in the system.

---

### 2. Resource Node

Represented by a square.

```text
[R1]
```

Represents a resource type.

---

### 3. Request Edge

```text
Pi → Rj
```

A directed edge from process **Pi** to resource **Rj** indicates that **Pi** is requesting an instance of resource **Rj**.

---

### 4. Assignment Edge

```text
Rj → Pi
```

A directed edge from resource **Rj** to process **Pi** indicates that an instance of **Rj** has been allocated to **Pi**.

---

## Resource Allocation Graph Scheme

### Claim Edge

```text
Pi → Rj
```

(shown as a dashed line)

- Indicates that process **Pi** may request resource **Rj** in the future.
    
- Resources must be claimed in advance.
    

### Conversion of Edges

#### 1. Claim Edge → Request Edge

- When a process requests a resource.
    

#### 2. Request Edge → Assignment Edge

- When the resource is allocated.
    

#### 3. Assignment Edge → Claim Edge

- When the resource is released.
    

---

## Resource Allocation Graph Algorithm

### Rule

Suppose process **Pi** requests resource **Rj**.

The request can be granted only if converting the request edge into an assignment edge **does not create a cycle** in the Resource Allocation Graph.

```text
Pi → Rj   (Request Edge)

becomes

Rj → Pi   (Assignment Edge)
```

only if no cycle is formed.

### Working

- A process requests a resource.
    
- The system checks whether granting the request creates a cycle.
    
- If no cycle is formed, the resource is allocated.
    
- If a cycle is formed, the request is denied.
    
- Thus, deadlock is avoided.
    

---

## Neat Diagram

### Before Allocation

```text
(P1) ─────► [R1]
```

Request Edge

---

### After Allocation

```text
[R1] ─────► (P1)
```

Assignment Edge

---

## Example

### Given Graph

```text
[R1] ───► (P1)
             │
             ▼
           [R2]

[R2] ───► (P2)
             │
             ▼
           [R1]
```

### Cycle Formed

```text
P1 → R2 → P2 → R1 → P1
```

### Result

If the requested resource is allocated, a cycle is formed.

Therefore:

```text
Allocation Not Allowed
```

because it may lead to deadlock.

---

## Important Facts

### Case 1: No Cycle

```text
No Cycle ⇒ No Deadlock
```

If the graph contains no cycles, deadlock cannot occur.

---

### Case 2: Cycle + Single Resource Instance

```text
Cycle + One Instance per Resource
⇒ Deadlock
```

If every resource type has only one instance and a cycle exists, deadlock definitely exists.

---

### Case 3: Cycle + Multiple Resource Instances

```text
Cycle + Multiple Instances
⇒ Possibility of Deadlock
```

A cycle indicates only the possibility of deadlock.

---

## Advantages

### Advantages

- Simple graphical representation.
    
- Easy visualization of resource allocation.
    
- Helps identify cycles.
    
- Useful for deadlock avoidance when resources have a single instance.
    

---

## Limitations

### Limitations

- Suitable mainly for systems with a single instance of each resource type.
    
- Graph complexity increases with the number of processes and resources.
    
- Cycle detection becomes expensive for large systems.
    
- For multiple resource instances, a cycle indicates only the possibility of deadlock.
    

---

## Conclusion

### Conclusion

The Resource Allocation Graph Algorithm determines whether a resource request can be safely granted. A request is granted only if converting the request edge into an assignment edge does not create a cycle in the graph. If a cycle is formed, the allocation is denied to prevent deadlock. Thus, Resource Allocation Graphs provide an effective method for analyzing and detecting deadlocks in systems with resource allocation constraints.

### PPT Pages

- **Resource Allocation Graph:** Pages **6–11**
    
- **Resource Allocation Graph Scheme:** Pages **20–22**
    
- **Resource Allocation Graph Algorithm:** Page **22**