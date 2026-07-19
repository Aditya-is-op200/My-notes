![[Pasted image 20260520215311.png]]
# Combined Example of Rest Parameters + Spread Operator

```javascript
function openFridge(...foods){

    console.log("Inside foods array:");
    console.log(foods);

    console.log("\nSpreaded foods:");
    console.log(...foods);

    return foods;
}

const fastFood = ["pizza", "hamburger"];
const snacks = ["hotdog", "sushi"];
const extra = "ramen";

const allFoods = openFridge(...fastFood, ...snacks, extra);

console.log("\nReturned Array:");
console.log(allFoods);
```

---
# Final Output

```text
Inside foods array:
["pizza", "hamburger", "hotdog", "sushi", "ramen"]

Spreaded foods:
pizza hamburger hotdog sushi ramen

Returned Array:
["pizza", "hamburger", "hotdog", "sushi", "ramen"]
```

---

# Main Concepts Used

|Concept|What Happened|
|---|---|
|Spread Operator|Expanded arrays into separate values|
|Rest Parameters|Collected values into one array|
|Function Return|Returned the foods array|

---
# EXAMPLE 2 ->

![[Pasted image 20260520225637.png]]
### OUTPUT -> 80

### EXAMPLE 3->

![[Pasted image 20260520230252.png]]

# Easy Memory Trick

## Spread

```text
ARRAY → INDIVIDUAL VALUES
```

---

## Rest

```text
INDIVIDUAL VALUES → ARRAY
``` 


