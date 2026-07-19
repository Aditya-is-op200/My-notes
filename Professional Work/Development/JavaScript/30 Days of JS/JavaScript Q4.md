## Spread Operator 

##### The spread operator takes all values inside an array/string/object and spreads them out individually.
##### We can also combine 2 or more arrays using spread operator . 

# Eg 1->

![[Pasted image 20260520213429.png]]
Since Math.max() can't be applied on the numbers array , it gives NAN , so we use spread operator as it seperates them into different elements .

# Eg 2 ->

![[Pasted image 20260520213735.png]]
breaks username into array of characters . 

# Eg 3->
![[Pasted image 20260520214329.png]]
It creates an identical copy.

# Eg 4->
![[Pasted image 20260520214501.png]]
Combined 2 arrays and also added a few more elements of there own . 

# Eg 5 -> 
### MOST IMP->

# Arrays Do NOT Need To Be Identical

They can have:

- different lengths
- different data
- different types

Example:

```
const arr1 = [1,"hello",true];
const arr2 = ["JS",99];

const merged = [...arr1, ...arr2];

console.log(merged);
```

## Output

```
[1,"hello",true,"JS",99]
```

# Eg 6->
![[Pasted image 20260520215102.png]]

### Spread Operator on Objects (`...`)

Used to create a **shallow copy** of an object.

```javascript
const person = {
    name: "Aditya",
    age: 21
};

const copiedPerson = { ...person };
```

### Output

```javascript
console.log(copiedPerson);

// { name: "Aditya", age: 21 }
```

Looks the same, but it's a **different object in memory**.

---

### Difference

❌ Without Spread

```javascript
const person = { name: "Aditya" };
const copy = person;

copy.name = "Rahul";

console.log(person.name);
```

Output:

```javascript
Rahul
```

Both variables point to the **same object**.

---

✅ With Spread

```javascript
const person = { name: "Aditya" };
const copy = { ...person };

copy.name = "Rahul";

console.log(person.name);
console.log(copy.name);
```

Output:

```javascript
Aditya
Rahul
```

Spread creates a **new object**, so changes in the copy don't affect the original.

### Viva Answer

**The spread operator (`...`) copies all properties of an object into a new object. The data remains the same, but the new object has a different memory reference.**
