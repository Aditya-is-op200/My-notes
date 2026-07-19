There are several ways to perform **class balancing**. The choice depends on your dataset and model.
### We used oversampling with randomization  .

---

### 1. Only Unigrams (`ngram_range=(1,1)`)

The model uses only single words.

Sentence:

> "I am very tired"

Features:

- I
    
- am
    
- very
    
- tired
    

It **does not** recognize the phrase "very tired."

---

### 2. Only Bigrams (`ngram_range=(2,2)`)

The model uses only two-word combinations.

Sentence:

> "I am very tired"

Features:

- I am
    
- am very
    
- very tired
    

It ignores individual words like "tired."

---

### 3. Unigrams + Bigrams (`ngram_range=(1,2)`) ✅ Most Common

The model uses **both** single words and two-word phrases.

Sentence:

> "I am very tired"

Features:

- I
    
- am
    
- very
    
- tired
    
- I am
    
- am very
    
- very tired
    

This is the most common choice because it captures:

- Individual important words (e.g., **tired**, **happy**)
    
- Important phrases (e.g., **very tired**, **not happy**)
    

---

### In your Final Year Project

Since your project used **TF-IDF + Logistic Regression** for emotion detection, it is common to use:

```python
TfidfVectorizer(ngram_range=(1,2))
```

This means the model considers **both unigrams and bigrams**.

### Summary

|ngram_range|Uses|Example Features|
|---|---|---|
|`(1,1)`|Only Unigrams|tired, happy, sad|
|`(2,2)`|Only Bigrams|very tired, not happy|
|`(1,2)`|**Both Unigrams & Bigrams**|tired, happy, very tired, not happy|

**Exam answer:** If someone says **"using unigrams/bigrams"**, it usually means **both are used together** (`ngram_range=(1,2)`), unless they specifically state **only unigrams** or **only bigrams**.
# Methods of Class Balancing

## 1. Oversampling (Increase Minority Class) ✅ Most Common

The minority class is **duplicated** until it has the same number of samples as the majority class.

### Example

Before:

|Class|Samples|
|---|--:|
|Stress|1000|
|Anxiety|200|
|Depression|300|

After Oversampling:

|Class|Samples|
|---|--:|
|Stress|1000|
|Anxiety|1000|
|Depression|1000|

**Advantages**

- No data is lost.
    
- Good for small datasets.
    

**Disadvantages**

- Duplicated samples can lead to overfitting.
    

---

## 2. Undersampling (Reduce Majority Class)

Instead of increasing the minority class, remove samples from the majority class.

### Example

Before:

|Class|Samples|
|---|--:|
|Stress|1000|
|Anxiety|200|
|Depression|300|

After Undersampling:

|Class|Samples|
|---|--:|
|Stress|200|
|Anxiety|200|
|Depression|200|

**Advantages**

- Faster training.
    
- Balanced dataset.
    

**Disadvantages**

- Important data may be discarded.
    

---

## 3. SMOTE (Synthetic Minority Oversampling Technique)

Instead of copying existing samples, SMOTE **creates new synthetic samples** for the minority class by interpolating between existing minority examples.

### Example

Before:

|Class|Samples|
|---|--:|
|Stress|1000|
|Anxiety|200|

After SMOTE:

|Class|Samples|
|---|--:|
|Stress|1000|
|Anxiety|1000 (new synthetic samples)|

**Advantages**

- Reduces overfitting compared to simple duplication.
    
- Creates more diverse training data.
    

**Disadvantages**

- May generate unrealistic samples if the data is noisy.
    

---

## 4. Class Weighting (No Data Duplication)

Keep the dataset unchanged, but assign **higher importance (weights)** to minority classes during training.

### Example

|Class|Samples|Weight|
|---|--:|--:|
|Stress|1000|1|
|Anxiety|200|5|
|Depression|300|3.3|

Now, mistakes on **Anxiety** are penalized more heavily than mistakes on **Stress**.

**Advantages**

- No duplicate data.
    
- Works well with models like Logistic Regression, SVM, and Decision Trees.
    

**Disadvantages**

- Very severe imbalance may still be challenging.
    

---

# Which Method is Best?

|Method|Idea|Best For|
|---|---|---|
|**Oversampling**|Duplicate minority samples|Small datasets|
|**Undersampling**|Remove majority samples|Very large datasets|
|**SMOTE**|Generate synthetic minority samples|Numerical/tabular data|
|**Class Weighting**|Give higher penalty to minority classes|Logistic Regression, SVM, Neural Networks|

---

# Which One Was Likely Used in Your Final Year Project?

Since your project used **TF-IDF + Logistic Regression** for text emotion detection:

- If you mentioned **"oversampling"**, you most likely **duplicated the minority class samples** (or used a library like `RandomOverSampler`).
    
- Another common approach with **Logistic Regression** is to set **class weights** (e.g., `class_weight="balanced"`), which adjusts the learning without changing the dataset.
    

---

## One-Line Exam Answer

> **Class balancing can be achieved using Oversampling (duplicate minority samples), Undersampling (remove majority samples), SMOTE (generate synthetic minority samples), or Class Weighting (assign higher importance to minority classes during training).**