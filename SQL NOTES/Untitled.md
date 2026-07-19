logical → integer → numeric → character
Conversion always goes **LEFT → RIGHT**

as.numeric("10") -> 10
as.character(10) -> "10"
## ✅ Example 4 (Important for exams)

```
c(TRUE, 1, "hi")
```

👉 Output:

```
[1] "1" "1" "hi"
```

### 💥 Step-by-step:

- TRUE → 1
- 1 stays 1
- Then everything → character

dataframe eg = data.frame(a = 1:3, b = c("x","y","z")) , creates 2 cols a and b and stores in vertical order

# 🚀 Powerful Example (IMPORTANT)

```
l <- list(  
  num = c(1,2,3),
  mat = matrix(1:4, 2),  
  df = data.frame(x=1:2 , y=c("a","b")),  
  text = "hi"
  )
```
	 

👉 Output:

- vector ✔
- matrix ✔
- dataframe ✔
- character ✔

👉 All inside ONE variable


