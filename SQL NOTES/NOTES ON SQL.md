# 🧠 SQL GROUP BY + COUNT — Quick Revision Notes

---

## 🎯 1. CORE IDEA

```text
GROUP BY → creates buckets  
COUNT → counts rows inside each bucket
```

---

## 🔹 2. COUNT TYPES

- `COUNT(*)` → counts all rows (including NULL)
    
- `COUNT(column)` → counts only NON-NULL values
    
- `COUNT(DISTINCT column)` → counts unique non-null values
    

---

## ⚠️ KEY DIFFERENCE

```text
COUNT(*) ≠ COUNT(column) when NULL exists
```

---

## 🔥 3. JOIN + GROUP BY FLOW

```text
JOIN → creates multiple rows  
GROUP BY → groups them  
COUNT → measures how many rows per group
```

---

## 🎯 4. WHICH COLUMN TO COUNT?

```text
Always count what you are measuring  
Example: LeetCode 570 — Managers with at Least 5 Direct Reports
```

- Counting employees → `COUNT(E2.id)` ✅
    
- Counting managers → `COUNT(E1.id)` ❌ (wrong context)
    

---

## 🔥 5. WHERE vs HAVING

- `WHERE` → filters rows BEFORE grouping
    
- `HAVING` → filters groups AFTER grouping
    

```sql
HAVING COUNT(*) > 5
```

## 🧠 Short Notes (Clean & Exam Ready)

### 🔹 Boolean in MySQL

```
action = 'confirmed'
```

- TRUE → 1
- FALSE → 0
- NULL → NULL

---

### 🔹 SUM with NULL

```
SUM(1, 0, NULL) = 1
```

👉 **SUM ignores NULL**  
👉 Counts only 1s → works like count of TRUE

---

### 🔹 Arithmetic with NULL

```
NULL + 4  → NULL  NULL - 2  → NULL  NULL * 10 → NULL  
```

👉 **Any operation with NULL → NULL**

---

## 🔥 Final Memory Line

👉 **SUM ignores NULL, but normal operations with NULL return NULL**


In SQL, Indexes and Views are tools used to optimize how you retrieve and organize data. [[1](https://www.youtube.com/watch?v=RqmL90SkZsc), [2](https://www.youtube.com/watch?v=nEAAtj8jbBI#:~:text=Views%20are%20an%20important%20part%20of%20SQL,database%20and%20find%20the%20information%20you%20need.), [3](https://www.studysmarter.co.uk/explanations/computer-science/databases/creating-sql-views/#:~:text=Views%20enable%20better%20data%20organization%2C%20security%2C%20and,a%20key%20skill%20for%20any%20database%20professional.), [4](https://favtutor.com/blogs/index-sql#:~:text=Conclusion%20In%20SQL%2C%20indexing%20serves%20as%20a,enhances%20data%20accessibility%20and%20accelerates%20query%20performance.)]

  

Indexes

  

An Index is a hidden data structure that speeds up the retrieval of records from a table. Think of it like an index at the back of a textbook: instead of reading every page to find a topic, you look it up in the index to find the exact page number immediately.

- Purpose: To make queries and clauses run faster by avoiding a full table scan.
- Trade-off: While they speed up reading data, they can slow down , , and operations because the index must also be updated whenever data changes.
- Example:
- _Learn more about SQL Indexes on W3Schools._ [[1](https://www.youtube.com/watch?v=RqmL90SkZsc), [5](https://www.w3schools.com/sql/sql_create_index.asp), [6](https://www.geeksforgeeks.org/sql/sql-indexes/), [8](https://stackoverflow.com/questions/24197856/what-is-difference-between-index-and-view-in-mysql#:~:text=**Indexes**:%20*%20**Definition**%20A%20pointer%20to%20data,security%20*%20Provides%20a%20specific%20data%20perspective), [9](https://risingwave.com/blog/learn-sql-mysql-basics/#:~:text=Creating%20and%20using%20indexes%20Indexes%20improve%20query,students%20table:%20CREATE%20INDEX%20idx_last_name%20ON%20students\(last_name\);)]

Views

  

A View is a "virtual table" based on the result of an SQL query. It doesn't store the data itself but acts as a saved window into your real tables.

- Purpose: To simplify complex queries, hide sensitive columns, and present data in a specific format without changing the underlying table.
- Benefit: You can query a view exactly like a normal table.
- Example:
- _Check out SQL Views on GeeksforGeeks for more details._ [[8](https://stackoverflow.com/questions/24197856/what-is-difference-between-index-and-view-in-mysql#:~:text=**Indexes**:%20*%20**Definition**%20A%20pointer%20to%20data,security%20*%20Provides%20a%20specific%20data%20perspective), [11](https://www.geeksforgeeks.org/sql/sql-views/), [12](https://www.scribd.com/document/447427346/lab13-view-indexes-docx), [13](https://www.scribd.com/document/909925545/EXP5-DBMS-Views-and-Indexes), [14](https://www.geeksforgeeks.org/videos/sql-concepts-and-queries/#:~:text=Data%20Analysis:%20Use%20SQL%20queries%20to%20analyze,out%20the%20full%20article%20on%20GeeksforGeeks:%20https://www.geeksforgeeks.org/sql%2Dconcepts%2Dand%2Dqueries/.)]

Comparison at a Glance

|Feature [[5](https://www.w3schools.com/sql/sql_create_index.asp), [6](https://www.geeksforgeeks.org/sql/sql-indexes/), [8](https://stackoverflow.com/questions/24197856/what-is-difference-between-index-and-view-in-mysql#:~:text=**Indexes**:%20*%20**Definition**%20A%20pointer%20to%20data,security%20*%20Provides%20a%20specific%20data%20perspective), [10](https://www.slideshare.net/slideshow/view-index-in-sql/250095297), [11](https://www.geeksforgeeks.org/sql/sql-views/), [12](https://www.scribd.com/document/447427346/lab13-view-indexes-docx), [15](https://blogs.rajinformatica.com/indexes-and-views-in-oracle/)]|Index|View|
|---|---|---|
|What it is|A physical structure to speed up searches.|A virtual table representing a query.|
|Storage|Occupies disk space.|Does not occupy storage space (it's just a definition).|
|Visible to Users?|No, it works behind the scenes.|Yes, it appears as a table to the user.|
|Main Benefit|Performance (Speed).|Simplicity and Security.|

  
  

_AI responses may include mistakes._

[1] [https://www.youtube.com/watch?v=RqmL90SkZsc](https://www.youtube.com/watch?v=RqmL90SkZsc)

[2] [https://www.youtube.com/watch?v=nEAAtj8jbBI](https://www.youtube.com/watch?v=nEAAtj8jbBI#:~:text=Views%20are%20an%20important%20part%20of%20SQL,database%20and%20find%20the%20information%20you%20need.)

[3] [https://www.studysmarter.co.uk/explanations/computer-science/databases/creating-sql-views/](https://www.studysmarter.co.uk/explanations/computer-science/databases/creating-sql-views/#:~:text=Views%20enable%20better%20data%20organization%2C%20security%2C%20and,a%20key%20skill%20for%20any%20database%20professional.)

[4] [https://favtutor.com/blogs/index-sql](https://favtutor.com/blogs/index-sql#:~:text=Conclusion%20In%20SQL%2C%20indexing%20serves%20as%20a,enhances%20data%20accessibility%20and%20accelerates%20query%20performance.)

[5] [https://www.w3schools.com/sql/sql_create_index.asp](https://www.w3schools.com/sql/sql_create_index.asp)

[6] [https://www.geeksforgeeks.org/sql/sql-indexes/](https://www.geeksforgeeks.org/sql/sql-indexes/)

[7] [https://www.reddit.com/r/SQL/comments/kv52ea/how_does_sql_indexes_work_what_do_they_do/](https://www.reddit.com/r/SQL/comments/kv52ea/how_does_sql_indexes_work_what_do_they_do/)

[8] [https://stackoverflow.com/questions/24197856/what-is-difference-between-index-and-view-in-mysql](https://stackoverflow.com/questions/24197856/what-is-difference-between-index-and-view-in-mysql#:~:text=**Indexes**:%20*%20**Definition**%20A%20pointer%20to%20data,security%20*%20Provides%20a%20specific%20data%20perspective)

[9] [https://risingwave.com/blog/learn-sql-mysql-basics/](https://risingwave.com/blog/learn-sql-mysql-basics/#:~:text=Creating%20and%20using%20indexes%20Indexes%20improve%20query,students%20table:%20CREATE%20INDEX%20idx_last_name%20ON%20students\(last_name\);)

[10] [https://www.slideshare.net/slideshow/view-index-in-sql/250095297](https://www.slideshare.net/slideshow/view-index-in-sql/250095297)

[11] [https://www.geeksforgeeks.org/sql/sql-views/](https://www.geeksforgeeks.org/sql/sql-views/)

[12] [https://www.scribd.com/document/447427346/lab13-view-indexes-docx](https://www.scribd.com/document/447427346/lab13-view-indexes-docx)

[13] [https://www.scribd.com/document/909925545/EXP5-DBMS-Views-and-Indexes](https://www.scribd.com/document/909925545/EXP5-DBMS-Views-and-Indexes)

[14] [https://www.geeksforgeeks.org/videos/sql-concepts-and-queries/](https://www.geeksforgeeks.org/videos/sql-concepts-and-queries/#:~:text=Data%20Analysis:%20Use%20SQL%20queries%20to%20analyze,out%20the%20full%20article%20on%20GeeksforGeeks:%20https://www.geeksforgeeks.org/sql%2Dconcepts%2Dand%2Dqueries/.)

[15] [https://blogs.rajinformatica.com/indexes-and-views-in-oracle/](https://blogs.rajinformatica.com/indexes-and-views-in-oracle/)