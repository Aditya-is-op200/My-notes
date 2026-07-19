```
Category A (Must Study First)

Q3, Q4, Q5, Q6, Q12, Q13, Q14

Category B (Study Next)

Q1, Q2, Q7, Q8, Q9, Q11

Category C (Study Last)

Q10


```
---
### Extra Important Questions
**E1. Virtual Machine (VM)**

- Define Virtual Machine.
- Explain mechanism/working with neat diagram.
- Benefits of VM.
**Asked 5 times** → This is actually one of the most repeated questions.

**E2. Multiprocessor Systems**
- Advantages of multiprocessor systems.
- Types of multiprocessing.
- Features of different multiprocessing systems.
**Asked 3 times**
---
# 1. What is operating system? Explain multiprogramming and time-sharing system.

An **Operating System (OS)** is a system software that acts as an **interface between the computer hardware and the user**. It manages hardware resources and provides services for computer programs.
**Operating System Goals:**

- Execute user programs and make solving user problems easier.
- Make the computer system convenient to use.
- Use the computer hardware in an efficient manner.
### Main Functions of an Operating System

1. **Process Management**
    - Handles creation, scheduling, and termination of processes.
2. **Memory Management**
    - Allocates and deallocates memory space to programs.
3. **File System Management**
    - Organizes and manages files and directories on storage devices.
4. **Device Management**
    - Controls input/output devices like keyboard, printer, disk, etc.
5. **Security and Protection**
    - Protects system resources and user data from unauthorized access.
6. **User Interface**
    - Provides interface such as **CLI or GUI** for user interaction.

Thus, the operating system **coordinates between hardware and application programs to ensure efficient system operation.**

## 2. Multiprogramming System

### Definition

**Multiprogramming** is a technique where **multiple programs are kept in memory at the same time**, and the CPU switches between them to increase utilization.

- Multiprogramming (Batch system) needed for efficiency.
- Single user cannot keep CPU and I/O devices busy at all times.
- Multiprogramming organizes jobs (code and data) so CPU always has one to execute.
- A subset of total jobs in system is kept in memory.
- One job selected and run via job scheduling.
- When it has to wait (for I/O for example), OS switches to another job.
### Example

If Job A is waiting for disk input, the OS switches to **Job B or Job C**, keeping the CPU busy.

## 3. Time-Sharing System

### Definition

A **Time-Sharing System** is an extension of multiprogramming in which the **CPU switches between processes very rapidly**, allowing multiple users to interact with the computer simultaneously.

- Timesharing (multitasking) is logical extension in which CPU switches jobs so frequently that users can interact with each job while it is running, creating interactive computing.
- Response time should be less than 1 second.
- Each user has at least one program executing in memory (process).
- If several jobs are ready to run at the same time, CPU scheduling is used.
- If processes do not fit in memory, swapping moves them in and out to run.
- Virtual memory allows execution of processes not completely in memory.
- Cpu switching happens after small time quantums
### Example

Many users connected to a server can **edit files, run programs, or execute commands simultaneously.**

| Feature       | Multiprogramming         | Time-Sharing                  |
| ------------- | ------------------------ | ----------------------------- |
| Purpose       | Increase CPU utilization | Provide interactive computing |
| Users         | Usually single user      | Multiple users                |
| CPU Switching | When job waits for I/O   | After small time quantum      |
| Interaction   | Non-interactive          | Interactive                   |

---

# 2.   Explain dual mode operation in operating system with a neat block diagram.

## 1. Dual Mode Operation

### Definition

**Dual mode operation** is a protection mechanism used by operating systems to ensure that **user programs do not directly access critical system resources**.

The system operates in **two modes**:

1. **User Mode**
2. **Kernel Mode (Supervisor Mode)**

A special **mode bit** in the CPU hardware indicates the current mode of operation.

- **Mode bit = 0 → Kernel Mode**
- **Mode bit = 1 → User Mode**

Increasingly CPUs support **multi-mode operations**.
Example:

- Virtual Machine Manager (VMM) mode for guest virtual machines.
---

## 2. User Mode

User mode is the **restricted mode** in which **application programs execute**.

### Characteristics

- Limited access to system resources
- Cannot execute privileged instructions
- Cannot directly access hardware
- Requests services through **system calls**

### Examples

Programs like:

- Web browsers
- Text editors
- Compilers
- Games

run in **user mode**.

---

## 3. Kernel Mode

Kernel mode is the **privileged mode** in which the **operating system executes**.

### Characteristics

- Full access to hardware resources
- Can execute **privileged instructions**
- Can access memory, CPU, and I/O devices directly
- Responsible for system management

### Examples of kernel activities

- Process scheduling
- Memory management
- Device management
- Interrupt handling

![[Pasted image 20260608230937.png]]
### Transition from User Mode to Kernel Mode (using a Timer)

The OS uses a **timer** to prevent any process from running forever or hogging CPU resources.

Here's how it works:

**1. Timer is set** — Before a process starts running, the OS sets a timer to interrupt the CPU after a fixed time period (this is a privileged instruction, only the OS can do it).

**2. Counter decrements** — The hardware clock keeps ticking and decrements (reduces) a counter value continuously.

**3. Interrupt is generated** — When the counter hits **zero**, the hardware automatically generates an **interrupt**.

**4. Control goes to OS (Kernel Mode)** — The interrupt forces the CPU to switch to Kernel Mode, and the OS takes over.

**5. OS decides what to do** — It either gives another process CPU time (scheduling) or terminates a program that exceeded its time limit.

### Advantages of Dual Mode Operation(Extra , can write in 12 marks)

1. **System Protection**
    - Prevents user programs from damaging the system.
2. **Security**
    - Protects critical OS functions.
3. **Controlled Hardware Access**
    - Hardware can only be accessed through OS.
4. **System Stability**
    - Faulty programs cannot crash the entire system.

---

# 3.   What are system calls? Briefly Explain its types.

### 1. System Calls
#### Definition

**System calls** provide the **interface between a running program (user program) and the operating system**. System calls allow **user-level processes to request services from the kernel**.

- Typically written in a high-level language (C or C++).
- Mostly accessed by programs via a high-level **Application Programming Interface (API)** rather than direct system call use.
- Three most common APIs are:
    - Win32 API for Windows
    - POSIX API for POSIX-based systems (UNIX, Linux, Mac OS X)
    - Java API for the Java Virtual Machine (JVM)

## Types of System Calls

### 1. Process Control
Process control system calls are used to manage processes.
Functions include:
- Create process
- Terminate process 
- Load
- Execute
-  ==Get process attributes
- ==Set process attributes==
-  Wait for process completion
- Allocate memory for processes
## 2. File Management

These system calls are used for **handling files stored in the system**.
Functions include:
- Create file
- Delete file
- Open file
- Close file
- ==Read==
- ==Write==
- Reposition
- ==Get file attributes
- ==Set file attributes==
### 3. Device Management

Device management system calls are used to control I/O devices.
Functions include:
- Request device
- Release device
- =Read=
- ==Write==
- Reposition
- ==Get device attributes==
- ==Set device attributes==

### 4. Information Maintenance

Information maintenance system calls are used to obtain and modify system information.
Functions include:

- ==Get time or date==
- ==Set time or date==
- ==Get system data==
- ==Set system data==
- Get process attributes
- Set process attributes
- Get file attributes
- Set file attributes
- Get device attributes
- Set device attributes

### 5. Communications

**(Slide 17)**

Communication system calls are used for exchanging information between processes.

Functions include:

- ==Create communication connection==
- ==Delete communication connection==
- ==Send messages==
- ==Receive messages==
- Shared-memory model create and gain access to memory regions
- ==Transfer status information==
- Attach remote devices
- Detach remote devices

### 6. Protection

**(Slide 18)**

Protection system calls are used to control access to resources.

Functions include:

- ==Control access to resources==
- ==Get permissions==
- ==Set permissions==
- Allow user access
- Deny user access

---

# 4.   Analyze modular kernel approach with layered approach with a neat sketch.

## 1. Layered Approach

### Definition

The **layered approach** divides the operating system into **several layers**, where each layer performs a specific function.  
Each layer **uses services of the layer below it and provides services to the layer above it**.

The **lowest layer interacts with hardware**, while the **highest layer interacts with user programs**.

---

### Structure of Layered Approach

![https://miro.medium.com/1%2AdGC4LbUB7I00LHgpYlyhVA.png](https://miro.medium.com/1%2AdGC4LbUB7I00LHgpYlyhVA.png)

Typical layers include:

1. **Hardware (Layer 0)**
    - CPU, memory, and devices.
2. **Low-Level Kernel**
    - Handles CPU scheduling and basic hardware interaction.
3. **Memory Management Layer**
    - Manages memory allocation and virtual memory.
4. **I/O System Layer**
    - Handles device drivers and input/output operations.
5. **File System Layer**
    - Manages files and directories.
6. **User Interface Layer**
    - Provides command interpreter or graphical interface.

---

### Advantages of Layered Approach

1. **Modularity**
    - Each layer performs a specific function.
2. **Easy Debugging**
    - Errors can be traced to a particular layer.
3. **Simpler System Design**
    - Clear structure and organization.
4. **Better Maintenance**
    - Modifications can be made without affecting other layers.

---

### Disadvantages

1. **Difficult Layer Design**
    - Properly defining layers is complex.
2. **Performance Overhead**
    - Requests must pass through multiple layers.

---

## 2. Modular Kernel Approach

### Definition

In the **modular kernel approach**, the operating system kernel is built as a **collection of independent

modules** that can be **dynamically loaded or removed during runtime**.

These modules communicate with the **core kernel through well-defined interfaces**.

---

### Structure of Modular Kernel
![[Pasted image 20260609004031.png]]

![[Pasted image 20260609004503.png]]


Typical modules include:

- File system module
- Device driver module
- Network module
- Memory management module
- Security module

Example: **Linux operating system uses modular kernel architecture.**

---

### Advantages of Modular Kernel

1. **Flexibility**
    - Modules can be added or removed easily.
2. **Better Performance**
    - Direct communication with kernel reduces overhead.
3. **Extensibility**
    - New features can be added without modifying kernel core.
4. **Simplified Maintenance**
    - Individual modules can be updated independently.

---

### Disadvantages

1. **Complex Design**
    - Requires well-defined module interfaces.
2. **Dependency Issues**
    - Some modules may depend on others.


### Comparison Between Layered Approach and Modular Kernel Approach{Extra if asked}

| Layered Approach                                   | Modular Kernel Approach                            |
| -------------------------------------------------- | -------------------------------------------------- |
| OS divided into layers.                            | OS divided into modules.                           |
| Each layer uses services of lower layers only.     | Modules communicate through known interfaces.      |
| Layer 0 is hardware and Layer N is user interface. | Core components are separate and loadable.         |
| More rigid structure.                              | More flexible structure.                           |
| Built layer by layer.                              | Modules can be loaded as needed within the kernel. |


---

# 5. List and explain the services provided by OS for the user and efficient operation of system.

![[Pasted image 20260609004612.png]]

## Operating System Services

Operating systems provide an environment for execution of programs and services to programs and users.

The services provided by an operating system are classified into:

1. **Services Helpful to the User**
    
2. **Services for Efficient Operation of the System**
    

---

## I. Services Helpful to the User

### 1. User Interface (UI)

Almost all operating systems have a user interface (UI).

It varies between:

- Command-Line Interface (CLI)
    
- Graphics User Interface (GUI)
    
- Batch Interface
    

---

### 2. Program Execution

The system must be able to:

- Load a program into memory.
    
- Run that program.
    
- End execution normally.
    
- End execution abnormally when an error occurs.
    

---

### 3. I/O Operations

A running program may require I/O operations.

These operations may involve:

- A file
    
- An I/O device
    

The operating system provides the necessary I/O services.

---

### 4. File-System Manipulation

Programs need to:

- Read files and directories
    
- Write files and directories
    
- Create files and directories
    
- Delete files and directories
    
- Search files
    
- List file information
    
- Manage permissions
    

The operating system provides these file-system services.

---

### 5. Communications

Processes may exchange information:

- On the same computer
    
- Between computers over a network
    

Communication may be through:

- Shared memory
    
- Message passing (packets moved by the OS)
    

---

### 6. Error Detection

The operating system must constantly be aware of possible errors.

Errors may occur in:

- CPU hardware
    
- Memory hardware
    
- I/O devices
    
- User programs
    

For each type of error, the OS takes appropriate action to ensure correct and consistent computing.

Debugging facilities enhance the user's and programmer's ability to efficiently use the system.

---

## II. Services for Efficient Operation of the System

### 1. Resource Allocation

When multiple users or multiple jobs are running concurrently, resources must be allocated to each of them.

Resources include:

- CPU cycles
    
- Main memory
    
- File storage
    
- I/O devices
    

---

### 2. Accounting

Accounting keeps track of:

- Which users use resources
    
- How much resources are used
    
- What kinds of computer resources are used
    

---

### 3. Protection and Security

#### Protection

Protection involves ensuring that all access to system resources is controlled.

#### Security

Security protects the system from outsiders.

It requires:

- User authentication
    
- Defense against invalid access attempts to external I/O devices
    

Concurrent processes should not interfere with each other.

Owners of information should be able to control the use of their information.

---

# 6.  Investigate the sequence of system calls for writing a simple program to read the data from one file and copy them to another file.

## Sequence of System Calls

The PPT gives the **system call sequence to copy the contents of one file to another file**.

The sequence is as follows:

```text
Acquire input file name (write prompt → accept input)
        ↓
Acquire output file name (write prompt → accept input)
        ↓
Open input file ( if doesn't exist, **abort**)
        ↓
Create output file (if doesn't exist, **abort**)
        ↓
Read from input file
        ↓
Write to output file
        ↓
Repeat read/write until EOF
        ↓
Close output file
        ↓
Close input file
        ↓
Write completion message
        ↓
Terminate normally
```

![[Pasted image 20260609020606.png]]
---

## Explanation of the Sequence

### 1. Acquire Input File Name

The program first obtains the name of the source file from which data is to be copied.

### 2. Acquire Output File Name

The program obtains the name of the destination file where data is to be copied.

### 3. Open Input File

The source file is opened for reading.

### 4. Create Output File

A new destination file is created to store the copied data.

### 5. Read from Input File

Data is read from the source file.

### 6. Write to Output File

The data read from the source file is written into the destination file.

### 7. Repeat Until End of File (EOF)

The read and write operations continue repeatedly until the end of the input file is reached.

### 8. Close Output File

After copying is completed, the output file is closed.

### 9. Close Input File

The input file is then closed.

### 10. Write Completion Message

A completion message is displayed indicating successful copying of the file.

### 11. Terminate Normally

The program terminates normally.

---
## Conclusion

To copy data from one file to another, the program acquires the input and output file names, opens the input file, creates the output file, repeatedly performs read and write operations until EOF is reached, closes both files, displays a completion message, and terminates normally. This sequence is illustrated in the **"Example of System Calls"** slide.

---

# 7. Explain in detail what operating systems do. Discuss their major responsibilities.

## What is an Operating System?

An **Operating System (OS)** is a program that acts as an **intermediary between the user and computer hardware**. It provides an environment in which users can execute programs conveniently and efficiently.

The primary goal of an operating system is to:

- Execute user programs.
- Make the computer system convenient to use.
- Utilize hardware resources efficiently.
## Operating System Definition

The operating system acts as:

### 1. Resource Allocator

- Manages all resources.
- Decides between conflicting requests for efficient and fair resource use.

### 2. Control Program

- Controls execution of programs.
- Prevents errors and improper use of the computer.
---
## Operating System Responsibilities (Combined)

---
### The 5 Responsibilities — Memory Trick

**"I Protect Pretty Mean Students in MNCs"**

| Letter | Responsibility           |
| ------ | ------------------------ |
| **P**  | Process Management       |
| **M**  | Memory Management        |
| **S**  | Storage Management       |
| **I**  | I/O Subsystem Management |
| **P**  | Protection and Security  |
| M      | Mass-Storage Management  |
| N      | Networking               |
| C      | Command Interpreter      |

---
## 1. Process Management

A process is a program in execution and is a unit of work within the system.

A process needs resources to accomplish its task:

- CPU
- Memory
- I/O
- Files
- Initialization data

The operating system is responsible for:

- Creating and deleting user and system processes
- Suspending and resuming processes
- Providing mechanisms for process synchronization
- Providing mechanisms for process communication
- Providing mechanisms for deadlock handling

---

## 2. Memory Management

To execute a program:

- All or part of the instructions must be in memory
- All or part of the data needed by the program must be in memory

Memory management determines what is in memory and when.

Activities:

- Keeping track of which parts of memory are currently being used and by whom
- Deciding which processes (or parts thereof) and data to move into and out of memory
- Allocating and deallocating memory space as needed
- Managing virtual memory

---

## 3. Storage / File System Management

The OS provides a uniform, logical view of information storage. It abstracts physical properties into a logical storage unit called a **file**.

Activities:

- Creating and deleting files and directories
- Providing primitives to manipulate files and directories
- Mapping files onto secondary storage
- Backing up files onto stable (non-volatile) storage media
- File access control

---

## 4. Mass-Storage Management

The OS manages secondary storage devices such as hard disks and SSDs.

Functions include:

- Free-space management
- Storage allocation
- Disk scheduling

---

## 5. I/O Subsystem Management

One purpose of the OS is to hide the peculiarities of hardware devices from the user.

The I/O subsystem is responsible for:

- Memory management of I/O including buffering
- Caching
- Spooling
- General device-driver interface
- Drivers for specific hardware devices

---

## 6. Protection and Security

### Protection

Protection is any mechanism for controlling access of processes or users to resources defined by the OS.

### Security

Security is the defense of the system against internal and external attacks.

Examples include:

- Denial-of-service attacks
- Worms
- Viruses
- Identity theft
- Theft of service

The operating system:

- Distinguishes among users
- Associates user IDs with files and processes
- Uses group IDs to manage groups of users
- Controls access rights
- Supports privilege escalation when necessary

---

## 7. Networking

In networked systems, the OS:

- Enables communication between computers
- Supports resource sharing
- Provides network services

---

## 8. Command Interpreter System

The command interpreter receives user commands and executes them.

Examples:

- Command Prompt in Windows
- Shell in Linux

---

## Conclusion

An operating system acts as a **resource allocator** and **control program**. Its major responsibilities include **process management, memory management, storage management, mass-storage management, I/O subsystem management, protection and security, networking, and command interpretation**. These responsibilities ensure efficient, fair, and secure operation of the computer system.

---


# 8. Explain the two view-points of OS.

An Operating System can be viewed from **two different perspectives**:

1. **User View**
2. **System View**

## User View of an Operating System

In the user view, the operating system is designed based on what kind of system the user is using. Different users have different needs.
### 1. General Users (Any System)
- Users want **convenience, ease of use, and good performance**
- They **do not care** about resource utilization — that is the OS's job
### 2. Shared Systems (Mainframes / Minicomputers)
- Many users share the same computer
- Example: Mainframes, Minicomputers
- The OS must **keep all users happy** by managing resources fairly
### 3. Dedicated Systems (Workstations)
- User has **dedicated resources** of their own
- But also **frequently uses shared resources** from servers
- Example: Office workstations connected to a server
### 4. Handheld / Mobile Computers
- These are **resource poor** (limited CPU, memory, battery)
- OS is **optimized for usability and battery life**
- Example: Smartphones, tablets
### 5. Embedded Systems
- Have **little or no user interface**
- User barely interacts with them directly
- Example: Computers inside **cars, washing machines, microwaves**
## 2. System View of Operating System

In the **system view**, the operating system is considered a **resource allocator and control program**.

### Resource Allocator

The OS manages and allocates resources such as:

- CPU
- Memory
- Storage
- Input/Output devices

Since resources are limited, the OS decides:

- Who gets resources
- How much is allocated
- When resources are released

---

### Control Program

The OS controls the execution of programs and operations of I/O devices.

Responsibilities include:

- Preventing errors
- Preventing improper use of resources
- Supervising program execution
- Maintaining system security

---

## Comparison of the Two Views {Extra if the answer req is longer}

| User View                                                 | System View                                                  |
| --------------------------------------------------------- | ------------------------------------------------------------ |
| ==Focuses== on convenience, ease of use, and performance. | Focuses on efficient management of system resources.         |
| Users do not care about ==resource utilization==.         | OS allocates resources efficiently and fairly.               |
| Provides a convenient environment for users.              | Acts as a resource allocator and control program.            |
| Concerned with usability and response.                    | Concerned with control and management of hardware resources. |

---

# 9.  Explain Computer system Operation with a neat diagram.

