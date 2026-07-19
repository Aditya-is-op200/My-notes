# `.hpp` vs `.cpp`

|File|Purpose|
|---|---|
|`.hpp`|Declarations / header|
|`.cpp`|Implementations / logic|

Example:

```cpp
// math.hpp
int add(int a, int b);
```

```cpp
// math.cpp
int add(int a, int b) {
    return a + b;
}
```

---

# Do `.hpp` and `.cpp` always come together?

No.

## Possible Cases

### 1. Both `.hpp` + `.cpp`

Most common.

- `.hpp` → declaration
    
- `.cpp` → implementation
    

---

### 2. Only `.hpp`

Common for templates.

```cpp
template<typename T>
T square(T x) {
    return x * x;
}
```

---

### 3. Only `.cpp`

Small/simple programs.

```cpp
int add(int a, int b) {
    return a + b;
}
```

---

# What is Header Guard?

```cpp
#ifndef MATH_HPP
#define MATH_HPP

// code

#endif
```

Used to prevent multiple inclusion of the same header file.

---

# Meaning of Each Part

|Statement|Meaning|
|---|---|
|`#ifndef`|if not defined|
|`#define`|define symbol|
|`#endif`|end condition|

---

# Why Header Guards are Needed

Without header guards, the same header file can be included multiple times indirectly.

---

## Example Without Header Guard

### `math.hpp`

```cpp
class Math {
};
```

---

### `physics.hpp`

```cpp
#include "math.hpp"
```

---

### `game.hpp`

```cpp
#include "math.hpp"
#include "physics.hpp"
```

---

# What Happens?

When compiler processes `game.hpp`:

## Step 1

```cpp
#include "math.hpp"
```

Compiler sees:

```cpp
class Math {
};
```

---

## Step 2

```cpp
#include "physics.hpp"
```

Inside `physics.hpp`:

```cpp
#include "math.hpp"
```

Compiler again sees:

```cpp
class Math {
};
```

Now same class is included twice.

---

# Result

Compiler error:

```text
redefinition of 'class Math'
```

---

# Solution — Header Guard

```cpp
#ifndef MATH_HPP
#define MATH_HPP

class Math {
};

#endif
```

Now:

- First include → allowed
    
- Second include → skipped
    

No redefinition error.

---

# Why name `MATH_HPP`?

Convention:

```text
FILENAME_EXTENSION
```

Examples:

```cpp
PLAYER_HPP
GAME_HPP
UTILS_HPP
```

---

# Modern Alternative

```cpp
#pragma once
```

Simpler version of header guard.

Prevents multiple inclusion automatically.

Modern C++ projects commonly use this.