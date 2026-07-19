## Indexes and Views in SQL — Detailed Explanation

In SQL, **Indexes** and **Views** are database objects that help in **efficient data handling**, but they serve completely different purposes.

---

# 1. INDEXES

An **Index** is a special lookup table or data structure that the database uses to **find rows quickly**.

It works just like the **index of a book**.

Instead of reading every page of the book to find a topic, you directly check the index and jump to the correct page.

Similarly, instead of scanning the entire table row by row, SQL uses the index to directly locate data.

---

## Why Do We Use Indexes?

Without an index:

- SQL performs a **Full Table Scan**
    
- Every row is checked one by one
    
- Slow for large tables
    

With an index:

- SQL quickly jumps to required records
    
- Faster searching and sorting
    

---

## Main Purpose of Indexes

Indexes improve the performance of:

- `SELECT`
    
- `WHERE`
    
- `ORDER BY`
    
- `JOIN`
    

queries.

---

# Example Table

|StudentID|Name|Marks|
|---|---|---|
|1|Aditya|90|
|2|Rahul|75|
|3|Priya|88|

Suppose you run:

```sql
SELECT * FROM Students
WHERE Name = 'Priya';
```

Without an index:

- SQL checks every row.
    

With an index on `Name`:

- SQL directly finds `"Priya"` quickly.
    

---

# Creating an Index

```sql
CREATE INDEX idx_name
ON Students(Name);
```

### Explanation

- `CREATE INDEX` → creates index
    
- `idx_name` → index name
    
- `Students(Name)` → column being indexed
    

---

# Advantages of Indexes

## 1. Faster Searching

Improves query speed dramatically.

---

## 2. Faster Sorting

Useful with:

```sql
ORDER BY
GROUP BY
```

---

## 3. Improves JOIN Performance

Tables can be matched faster.

---

# Disadvantages of Indexes

Indexes are not always good.

---

## 1. Occupies Extra Storage

Indexes are stored physically on disk.

More indexes = more memory usage.

---

## 2. Slows INSERT, UPDATE, DELETE

Whenever data changes:

- table changes
    
- index also must update
    

So write operations become slower.

---

# Example

If you insert:

```sql
INSERT INTO Students
VALUES(4,'Karan',80);
```

The database updates:

- table data
    
- index structure
    

This takes extra time.

---

# Types of Indexes

## 1. Primary Index

Automatically created for Primary Key.

Example:

```sql
PRIMARY KEY(StudentID)
```

---

## 2. Unique Index

Does not allow duplicate values.

```sql
CREATE UNIQUE INDEX idx_email
ON Users(Email);
```

---

## 3. Composite Index

Index on multiple columns.

```sql
CREATE INDEX idx_name_marks
ON Students(Name, Marks);
```

---

# Real-Life Analogy

|Real Life|SQL|
|---|---|
|Book index|Database index|
|Find chapter quickly|Find records quickly|

---

# 2. VIEWS

A **View** is a **virtual table** created from an SQL query.

It does not store actual data permanently.

Instead, it stores only the SQL query definition.

Whenever you access the view:

- SQL executes the stored query
    
- and shows the result like a table
    

---

# Why Use Views?

Views help to:

- simplify complex queries
    
- hide sensitive data
    
- improve security
    
- provide customized data presentation
    

---

# Example Table

## Employees

|EmpID|Name|Salary|Department|
|---|---|---|---|
|1|Ravi|50000|HR|
|2|Anu|70000|IT|

Suppose employees should not see salaries.

We create a view:

```sql
CREATE VIEW EmployeeView AS
SELECT EmpID, Name, Department
FROM Employees;
```

---

# Using the View

```sql
SELECT * FROM EmployeeView;
```

Output:

|EmpID|Name|Department|
|---|---|---|
|1|Ravi|HR|
|2|Anu|IT|

Salary column is hidden.

---

# Advantages of Views

## 1. Simplifies Complex Queries

Instead of writing huge joins repeatedly:

```sql
SELECT ...
FROM A
JOIN B
JOIN C
```

You save it as a view.

---

## 2. Security

Hide confidential columns like:

- salary
    
- password
    
- bank details
    

---

## 3. Data Abstraction

Users see only required information.

---

## 4. Reusability

Same query can be reused multiple times.

---

# Disadvantages of Views

## 1. Slower for Complex Queries

Since view query runs every time.

---

## 2. Limited Update Capability

Some views cannot be updated directly.

Especially if they contain:

- joins
    
- aggregate functions
    
- group by
    

---

# Difference Between Index and View

|Feature|Index|View|
|---|---|---|
|Meaning|Speeds up data retrieval|Virtual table|
|Purpose|Performance optimization|Simplify & secure data|
|Stores Data?|Yes|No (stores query only)|
|Visible to User?|No|Yes|
|Storage Needed?|Yes|Very little|
|Improves Speed?|Yes|Not mainly|
|Used For|Faster searching|Better presentation|

---

# Easy One-Line Definitions

## Index

> An Index is a database object that improves the speed of data retrieval.

## View

> A View is a virtual table based on the result of an SQL query.

---

# Simple Exam Point Difference

## Index

- Used for speed
    
- Physical structure
    
- Works internally
    

## View

- Used for simplicity/security
    
- Virtual table
    
- Visible to users
    

---

# Final Analogy

Imagine a school office.

## Index

Like a register index helping staff quickly find student files.

## View

Like giving teachers a filtered list showing only student names and attendance, hiding fees and personal details.