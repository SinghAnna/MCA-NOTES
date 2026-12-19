# 📘 MCA IAT – DBMS Study Guide
### Relational Model · Relational Algebra · Joins · Relational Calculus · Case Study

> **Subject:** Database Management Systems (DBMS)
> **Program:** MCA – Internal Assessment Test (IAT)
> **Use:** Exam-oriented answers + concept clarity + SQL practice
> **Tip:** Every answer below follows the *Definition → Explanation → Example → Diagram/Table → Conclusion* structure that scores well in descriptive exams.

---

## 📑 Table of Contents

1. [Relational Model](#1-the-relational-model)
2. [Relational Algebra – Basic Operations](#2-relational-algebra)
3. [Extended Relational Algebra Operations](#3-extended-relational-algebra-operations)
4. [Join Operations](#4-join-operations)
5. [Tuple Relational Calculus vs Domain Relational Calculus](#5-relational-calculus-trc-vs-drc)
6. [Case Study – Student Database Management System](#6-case-study--student-database-management-system)
7. [Quick Revision Cheat Sheet](#7-quick-revision-cheat-sheet)
8. [Probable Viva / Short Questions](#8-probable-viva--short-questions)
9. [Common Mistakes to Avoid](#9-common-mistakes-to-avoid-in-exam)

---

# 1. The Relational Model

## 1.1 Definition

The **Relational Model** is a data model proposed by **Dr. E. F. Codd (IBM, 1970)** in which data is organised into **two-dimensional tables called relations**. Each table consists of **rows (tuples)** and **columns (attributes)**. Relationships between tables are established using **common attribute values (keys)**, not physical pointers.

It is the theoretical foundation of modern RDBMS such as **MySQL, PostgreSQL, Oracle, SQL Server, SQLite**.

## 1.2 Key Terminology

| Formal Term | Informal (SQL) Term | Meaning |
|---|---|---|
| **Relation** | Table | A named set of tuples with the same attributes |
| **Tuple** | Row / Record | A single entry (one instance) in a relation |
| **Attribute** | Column / Field | A named property describing the relation |
| **Domain** | Data type + allowed values | The set of permissible values for an attribute |
| **Degree** | Number of columns | Count of attributes in a relation |
| **Cardinality** | Number of rows | Count of tuples in a relation |
| **Relation Schema** | Table structure | `R(A1, A2, …, An)` – name + attributes + domains |
| **Relation Instance** | Table data at a time | Set of tuples in the relation at a given moment |

## 1.3 Simple Example

**Relation (Table): `STUDENT`**

| Student_ID | Student_Name | Department | Semester | Marks |
|:--:|:--|:--|:--:|:--:|
| 101 | Arun | MCA | 1 | 78 |
| 102 | Bhavna | MCA | 1 | 85 |
| 103 | Charan | MBA | 2 | 69 |

| Term | Identified in the example |
|---|---|
| **Relation** | `STUDENT` (the entire table) |
| **Tuple** | `(101, Arun, MCA, 1, 78)` – one row |
| **Attribute** | `Student_ID`, `Student_Name`, `Department`, `Semester`, `Marks` |
| **Domain** | `Semester` → integers 1–4; `Department` → {MCA, MBA, BCA…}; `Marks` → integers 0–100; `Student_ID` → positive integers |
| **Degree** | 5 |
| **Cardinality** | 3 |

**Schema notation:** `STUDENT(Student_ID, Student_Name, Department, Semester, Marks)`

## 1.4 Properties of a Relation

1. Each relation has a **unique name**.
2. Each cell holds a **single (atomic) value** – no multivalued/composite attributes (1NF).
3. Each attribute has a **unique name** within the relation.
4. All values in an attribute come from the **same domain**.
5. **Order of tuples** and **order of attributes** is insignificant.
6. **No duplicate tuples** (a relation is a *set*).

## 1.5 Keys in the Relational Model

| Key | Description | Example |
|---|---|---|
| **Super Key** | Any set of attributes that uniquely identifies a tuple | `{Student_ID}`, `{Student_ID, Student_Name}` |
| **Candidate Key** | Minimal super key | `{Student_ID}`, `{Email}` |
| **Primary Key** | Candidate key chosen to identify tuples; cannot be `NULL` | `Student_ID` |
| **Alternate Key** | Candidate keys not chosen as primary | `Email` |
| **Foreign Key** | Attribute referring to the primary key of another relation | `Dept_ID` in `STUDENT` → `DEPARTMENT` |
| **Composite Key** | Primary key made of 2+ attributes | `(Student_ID, Course_ID)` in `ENROLLMENT` |

## 1.6 Integrity Constraints

| Constraint | Rule |
|---|---|
| **Domain Constraint** | Value must belong to the attribute's domain |
| **Entity Integrity** | Primary key can never be `NULL` and must be unique |
| **Referential Integrity** | A foreign key value must match an existing primary key value in the referenced table (or be `NULL`) |
| **Key Constraint** | No two tuples may have the same key value |

## 1.7 Advantages of the Relational Model

- Simple, tabular, and easy to understand
- Strong mathematical foundation (set theory + predicate logic)
- Data independence (physical and logical)
- Supports powerful, declarative query language (SQL)
- Integrity constraints ensure consistency
- Easy to normalise to remove redundancy

---

# 2. Relational Algebra

## 2.1 Definition

**Relational Algebra** is a **procedural query language** that consists of a set of operations that take **one or two relations as input and produce a new relation as output**. It specifies **how** to retrieve the data (step-by-step). It forms the **theoretical basis of SQL** and query optimisation.

> **Closure property:** The output of every operation is itself a relation, so operations can be nested/chained.

## 2.2 Basic (Fundamental) Operations

| # | Operation | Symbol | Type | Purpose |
|:--:|---|:--:|---|---|
| 1 | **Selection** | σ (sigma) | Unary | Selects **rows** satisfying a condition |
| 2 | **Projection** | π (pi) | Unary | Selects **columns** |
| 3 | **Union** | ∪ | Binary | Tuples in R **or** S (or both) |
| 4 | **Set Difference** | − | Binary | Tuples in R **but not** in S |
| 5 | **Cartesian Product** | × | Binary | All combinations of tuples of R and S |
| 6 | **Rename** | ρ (rho) | Unary | Renames a relation or attributes |

> The six above are the *fundamental* operations. Others (intersection, join, division) are **derived**.

### Sample data used for examples

**STUDENT**

| Student_ID | Student_Name | Department | Semester | Marks |
|:--:|:--|:--|:--:|:--:|
| 101 | Arun | MCA | 1 | 78 |
| 102 | Bhavna | MCA | 1 | 85 |
| 103 | Charan | MBA | 2 | 69 |
| 104 | Divya | MCA | 2 | 91 |
| 105 | Esha | BCA | 3 | 55 |

---

### 2.2.1 Selection (σ)

- **Syntax:** `σ <condition> (R)`
- Filters **tuples (rows)**; schema stays same.
- Conditions use `=, ≠, <, >, ≤, ≥` combined with `∧ (AND)`, `∨ (OR)`, `¬ (NOT)`.

**Query:** Students of MCA with marks > 80

```
σ Department='MCA' ∧ Marks>80 (STUDENT)
```

| Student_ID | Student_Name | Department | Semester | Marks |
|:--:|:--|:--|:--:|:--:|
| 102 | Bhavna | MCA | 1 | 85 |
| 104 | Divya | MCA | 2 | 91 |

**SQL equivalent:** `SELECT * FROM STUDENT WHERE Department='MCA' AND Marks>80;`

---

### 2.2.2 Projection (π)

- **Syntax:** `π A1, A2 (R)`
- Picks **attributes (columns)**; **removes duplicate tuples** automatically.

**Query:** Names and departments of all students

```
π Student_Name, Department (STUDENT)
```

| Student_Name | Department |
|:--|:--|
| Arun | MCA |
| Bhavna | MCA |
| Charan | MBA |
| Divya | MCA |
| Esha | BCA |

**Duplicate-removal example:** `π Department (STUDENT)` → `{MCA, MBA, BCA}` (3 rows, not 5).

**SQL equivalent:** `SELECT DISTINCT Department FROM STUDENT;`

**Combining σ and π:** Names of MCA students

```
π Student_Name ( σ Department='MCA' (STUDENT) )
```
Result: `Arun, Bhavna, Divya`

---

### 2.2.3 Union (∪)

- **Syntax:** `R ∪ S`
- Returns tuples in R, S, or both; **duplicates removed**.
- **Union-compatible requirement:** same number of attributes and **matching domains**.

**Example:** `MCA_STUDENTS ∪ HIGH_SCORERS`

| MCA_STUDENTS (Name) | HIGH_SCORERS (Name) |
|---|---|
| Arun | Bhavna |
| Bhavna | Divya |
| Divya | Esha |

`MCA_STUDENTS ∪ HIGH_SCORERS` → `{Arun, Bhavna, Divya, Esha}`

**SQL:** `SELECT Name FROM A UNION SELECT Name FROM B;`

---

### 2.2.4 Set Difference (−)

- **Syntax:** `R − S`
- Tuples present in **R but not in S**. Must be union-compatible. **Not commutative:** `R − S ≠ S − R`.

**Example:** `MCA_STUDENTS − HIGH_SCORERS` → `{Arun}`

**SQL:** `SELECT Name FROM A EXCEPT SELECT Name FROM B;` (`MINUS` in Oracle)

---

### 2.2.5 Cartesian Product (×)

- **Syntax:** `R × S`
- Pairs **every tuple of R with every tuple of S**.
- If R has `n` tuples & `a` attributes, S has `m` tuples & `b` attributes → result has **`n × m` tuples** and **`a + b` attributes**.

**Example:**

| STUDENT (ID) | COURSE (CID) |
|:--:|:--:|
| 101 | DBMS |
| 102 | OS |

`STUDENT × COURSE` →

| ID | CID |
|:--:|:--:|
| 101 | DBMS |
| 101 | OS |
| 102 | DBMS |
| 102 | OS |

**SQL:** `SELECT * FROM STUDENT CROSS JOIN COURSE;`

---

### 2.2.6 Rename (ρ)

- **Syntax:** `ρ NewName (R)` or `ρ NewName(A1', A2') (R)`
- Renames relation/attributes; essential for **self joins** and for naming intermediate results.

```
ρ S1 (STUDENT)
```

**SQL:** `SELECT * FROM STUDENT AS S1;`

---

### 2.3 Derived Operation – Set Intersection (∩)

`R ∩ S = R − (R − S)` → tuples common to both R and S.

---

# 3. Extended Relational Algebra Operations

## 3.1 Definition

**Extended relational algebra** adds operations beyond the six fundamental ones to increase expressive power so queries involving **aggregation, arithmetic, null handling, and "for all" conditions** can be written.

| # | Operation | Symbol |
|:--:|---|:--:|
| 1 | Generalised Projection | π (with expressions) |
| 2 | Aggregate Functions | 𝒢 (script G) |
| 3 | Outer Joins | ⟕ ⟖ ⟗ |
| 4 | Division | ÷ |
| 5 | Assignment | ← |
| 6 | Set Intersection | ∩ |
| 7 | Natural Join | ⋈ |

> Write any **five** in the exam. Recommended five: **Generalised Projection, Aggregate, Outer Join, Division, Assignment** (or Intersection).

---

### 3.1.1 Generalised Projection

Allows **arithmetic expressions/functions** in the projection list.

```
π Student_Name, Marks + 5 AS Grace_Marks (STUDENT)
```

| Student_Name | Grace_Marks |
|:--|:--:|
| Arun | 83 |
| Bhavna | 90 |
| Charan | 74 |
| Divya | 96 |
| Esha | 60 |

**SQL:** `SELECT Student_Name, Marks + 5 AS Grace_Marks FROM STUDENT;`

---

### 3.1.2 Aggregate Operations (𝒢)

- **Syntax:** `G1,G2 𝒢 F1(A1), F2(A2) (R)` — grouping attributes on the left, aggregate functions on the right.
- Functions: `SUM, AVG, MIN, MAX, COUNT`.

**(a) Without grouping – average marks of all students**

```
𝒢 avg(Marks) (STUDENT)      →   75.6
```

**(b) With grouping – average marks per department**

```
Department 𝒢 avg(Marks), count(Student_ID) (STUDENT)
```

| Department | avg(Marks) | count(Student_ID) |
|:--|:--:|:--:|
| MCA | 84.67 | 3 |
| MBA | 69.00 | 1 |
| BCA | 55.00 | 1 |

**SQL:** `SELECT Department, AVG(Marks), COUNT(Student_ID) FROM STUDENT GROUP BY Department;`

---

### 3.1.3 Outer Join (⟕, ⟖, ⟗)

Retains **unmatched tuples** by padding the missing side with `NULL`. (Detailed with tables in [Section 4](#44-outer-joins)).

| Type | Symbol | Keeps unmatched from |
|---|:--:|---|
| Left Outer | ⟕ | Left relation |
| Right Outer | ⟖ | Right relation |
| Full Outer | ⟗ | Both relations |

---

### 3.1.4 Division (÷)

Used for **"for all"** queries: *"Find X that is related to **all** Y."*

- `R(A, B) ÷ S(B)` → all values of `A` in R that are paired with **every** value of `B` in S.

**TAKES**

| Student | Course |
|:--|:--|
| S1 | DBMS |
| S1 | OS |
| S1 | CN |
| S2 | DBMS |
| S2 | OS |
| S3 | DBMS |

**REQUIRED**

| Course |
|:--|
| DBMS |
| OS |

`TAKES ÷ REQUIRED` →

| Student |
|:--|
| S1 |
| S2 |

(S3 is dropped – hasn't taken OS.)
**Query meaning:** *Students who have taken all required courses.*

**Formula:** `R ÷ S = π A (R) − π A ( (π A (R) × S) − R )`

---

### 3.1.5 Assignment Operation (←)

Assigns the result of an expression to a **temporary relation variable**, helpful for breaking complex queries into steps.

```
MCA_Toppers ← σ Department='MCA' ∧ Marks>80 (STUDENT)
Result      ← π Student_Name (MCA_Toppers)
```
Result: `Bhavna, Divya`

---

### 3.1.6 Set Intersection (∩)

Tuples present in **both** R and S.

`MCA_STUDENTS ∩ HIGH_SCORERS` → `{Bhavna, Divya}`

**SQL:** `SELECT Name FROM A INTERSECT SELECT Name FROM B;`

---

# 4. Join Operations

## 4.1 Concept

A **JOIN** combines tuples from **two (or more) relations** based on a **related attribute (join condition)**. It is equivalent to a **Cartesian Product followed by a Selection**:

```
R ⋈θ S  =  σθ (R × S)
```

Joins reconstruct information that normalisation has split across tables.

## 4.2 Sample Tables for All Join Examples

**EMPLOYEE**

| E_ID | E_Name | Dept_ID |
|:--:|:--|:--:|
| 1 | Asha | 10 |
| 2 | Ravi | 20 |
| 3 | Meena | 30 |
| 4 | Kiran | NULL |

**DEPARTMENT**

| Dept_ID | Dept_Name |
|:--:|:--|
| 10 | HR |
| 20 | IT |
| 40 | Finance |

## 4.3 Classification of Joins

```
JOINS
├── Inner Join
│     ├── Theta (θ) Join
│     ├── Equi Join
│     └── Natural Join
├── Outer Join
│     ├── Left Outer Join
│     ├── Right Outer Join
│     └── Full Outer Join
├── Cross Join (Cartesian Product)
└── Self Join
```

### 4.3.1 Theta (θ) Join

Join with **any comparison operator** (`<, >, ≤, ≥, ≠, =`).

```
EMPLOYEE ⋈ EMPLOYEE.Dept_ID < DEPARTMENT.Dept_ID  DEPARTMENT
```
```sql
SELECT * FROM EMPLOYEE E JOIN DEPARTMENT D ON E.Dept_ID < D.Dept_ID;
```

### 4.3.2 Equi Join

Theta join where the condition uses **only equality (=)**. Both join columns appear in the output (duplicate column).

```
EMPLOYEE ⋈ EMPLOYEE.Dept_ID = DEPARTMENT.Dept_ID  DEPARTMENT
```

| E_ID | E_Name | Dept_ID | Dept_ID | Dept_Name |
|:--:|:--|:--:|:--:|:--|
| 1 | Asha | 10 | 10 | HR |
| 2 | Ravi | 20 | 20 | IT |

```sql
SELECT * FROM EMPLOYEE E JOIN DEPARTMENT D ON E.Dept_ID = D.Dept_ID;
```

### 4.3.3 Natural Join (⋈)

Equi join on **all common attribute names**, and the **duplicate column is removed**.

```
EMPLOYEE ⋈ DEPARTMENT
```

| E_ID | E_Name | Dept_ID | Dept_Name |
|:--:|:--|:--:|:--|
| 1 | Asha | 10 | HR |
| 2 | Ravi | 20 | IT |

```sql
SELECT * FROM EMPLOYEE NATURAL JOIN DEPARTMENT;
```

### 4.3.4 Outer Joins

Inner joins **lose** non-matching tuples (Meena, Kiran, Finance). Outer joins preserve them.

**(a) Left Outer Join (⟕)** – all tuples of the left relation + matching right tuples (else `NULL`)

| E_ID | E_Name | Dept_ID | Dept_Name |
|:--:|:--|:--:|:--|
| 1 | Asha | 10 | HR |
| 2 | Ravi | 20 | IT |
| 3 | Meena | 30 | NULL |
| 4 | Kiran | NULL | NULL |

```sql
SELECT * FROM EMPLOYEE E LEFT JOIN DEPARTMENT D ON E.Dept_ID = D.Dept_ID;
```

**(b) Right Outer Join (⟖)** – all tuples of the right relation + matching left tuples

| E_ID | E_Name | Dept_ID | Dept_Name |
|:--:|:--|:--:|:--|
| 1 | Asha | 10 | HR |
| 2 | Ravi | 20 | IT |
| NULL | NULL | 40 | Finance |

```sql
SELECT * FROM EMPLOYEE E RIGHT JOIN DEPARTMENT D ON E.Dept_ID = D.Dept_ID;
```

**(c) Full Outer Join (⟗)** – all tuples from both (union of left and right outer)

| E_ID | E_Name | Dept_ID | Dept_Name |
|:--:|:--|:--:|:--|
| 1 | Asha | 10 | HR |
| 2 | Ravi | 20 | IT |
| 3 | Meena | 30 | NULL |
| 4 | Kiran | NULL | NULL |
| NULL | NULL | 40 | Finance |

```sql
SELECT * FROM EMPLOYEE E FULL OUTER JOIN DEPARTMENT D ON E.Dept_ID = D.Dept_ID;
-- MySQL: emulate with LEFT JOIN ... UNION ... RIGHT JOIN
```

### 4.3.5 Cross Join

Cartesian product – `4 × 3 = 12` rows.

```sql
SELECT * FROM EMPLOYEE CROSS JOIN DEPARTMENT;
```

### 4.3.6 Self Join

A table joined **with itself** using aliases (rename ρ).

**EMP(E_ID, Name, Manager_ID)**

| E_ID | Name | Manager_ID |
|:--:|:--|:--:|
| 1 | Asha | NULL |
| 2 | Ravi | 1 |
| 3 | Meena | 1 |

```sql
SELECT E.Name AS Employee, M.Name AS Manager
FROM EMP E JOIN EMP M ON E.Manager_ID = M.E_ID;
```
Result: `Ravi → Asha`, `Meena → Asha`

## 4.4 Summary Table

| Join | Condition | Unmatched rows | Duplicate column |
|---|---|:--:|:--:|
| Theta | Any operator | ❌ Dropped | Yes |
| Equi | `=` only | ❌ Dropped | Yes |
| Natural | `=` on common attrs | ❌ Dropped | No |
| Left Outer | `=` | ✅ Left kept | – |
| Right Outer | `=` | ✅ Right kept | – |
| Full Outer | `=` | ✅ Both kept | – |
| Cross | none | n/a | – |
| Self | any | depends | – |

---

# 5. Relational Calculus (TRC vs DRC)

## 5.1 Overview

**Relational Calculus** is a **non-procedural (declarative)** query language based on **first-order predicate logic**. It specifies **what** to retrieve, not **how**. It has two forms: **TRC** and **DRC**.

> **Codd's Theorem:** Relational Algebra and *safe* Relational Calculus have **equal expressive power**.

## 5.2 Tuple Relational Calculus (TRC)

- Variables represent **entire tuples** (rows).
- **General form:** `{ t | P(t) }` → set of all tuples `t` for which predicate `P` is true.
- Uses quantifiers: **∃** (there exists), **∀** (for all) and connectives **∧, ∨, ¬, ⇒**.
- `t.A` or `t[A]` denotes attribute `A` of tuple `t`.

**Example 1:** All MCA students

```
{ t | t ∈ STUDENT ∧ t.Department = 'MCA' }
```

**Example 2:** Names of students with marks > 80

```
{ t.Student_Name | t ∈ STUDENT ∧ t.Marks > 80 }
```

**Example 3 (with quantifier):** Departments having at least one student with marks > 90

```
{ t.Department | t ∈ STUDENT ∧ ∃ s ∈ STUDENT (s.Department = t.Department ∧ s.Marks > 90) }
```

## 5.3 Domain Relational Calculus (DRC)

- Variables represent **individual attribute values (domain values)**, not tuples.
- **General form:** `{ <x1, x2, …, xn> | P(x1, x2, …, xn) }`
- Tuple membership is written as `<i, n, d, s, m> ∈ STUDENT`.

**Example 1:** All MCA students

```
{ <i, n, d, s, m> | <i, n, d, s, m> ∈ STUDENT ∧ d = 'MCA' }
```

**Example 2:** Names of students with marks > 80

```
{ <n> | ∃ i, d, s, m ( <i, n, d, s, m> ∈ STUDENT ∧ m > 80 ) }
```

**Example 3:** Student names and marks for semester 2

```
{ <n, m> | ∃ i, d ( <i, n, d, 2, m> ∈ STUDENT ) }
```

## 5.4 Difference between TRC and DRC

| Basis | **Tuple Relational Calculus (TRC)** | **Domain Relational Calculus (DRC)** |
|---|---|---|
| Variable ranges over | **Entire tuples** (rows) | **Individual attribute values** (domains) |
| Notation | `{ t \| P(t) }` | `{ <x1,…,xn> \| P(x1,…,xn) }` |
| Attribute access | `t.Attribute` | Separate variable per attribute |
| Verbosity | Compact | Longer (needs a variable per attribute) |
| Closeness to | **SQL** | **QBE (Query-By-Example)** |
| Example (MCA names) | `{t.Name \| t∈STUDENT ∧ t.Dept='MCA'}` | `{<n> \| ∃i,d,s,m(<i,n,d,s,m>∈STUDENT ∧ d='MCA')}` |
| Quantifier usage | On tuple variables | On domain variables |
| Ease of use | Easier for beginners | Harder (more variables) |

## 5.5 Safe Expressions

An expression is **safe** if it produces a **finite** result. Example of **unsafe**: `{ t | ¬(t ∈ STUDENT) }` → infinite tuples not in STUDENT. Only safe expressions are allowed in practice.

## 5.6 Relational Algebra vs Relational Calculus

| Aspect | Relational Algebra | Relational Calculus |
|---|---|---|
| Nature | **Procedural** (how) | **Declarative** (what) |
| Basis | Set theory | Predicate logic |
| Order of operations | Specified | Not specified |
| Power | Equivalent (for safe expressions) | Equivalent |

---

# 6. Case Study – Student Database Management System

## 6.1 Scenario

A college maintains a student database. The table:

```
STUDENT (Student_ID, Student_Name, Department, Semester, Marks)
```

### Sample Data (for demonstration)

| Student_ID | Student_Name | Department | Semester | Marks |
|:--:|:--|:--|:--:|:--:|
| 101 | Arun | MCA | 1 | 78 |
| 102 | Bhavna | MCA | 1 | 85 |
| 103 | Charan | MBA | 2 | 69 |
| 104 | Divya | MCA | 2 | 91 |
| 105 | Esha | BCA | 3 | 55 |

---

## Q1. Identify the Primary Key, Relation Name, Attributes and Tuples

| Component | Identification | Explanation |
|---|---|---|
| **Relation name** | `STUDENT` | Name of the table |
| **Primary Key** | `Student_ID` | Uniquely identifies every student; cannot be NULL or duplicate (Student_Name/Department/Marks can repeat, so they can't be keys) |
| **Attributes** | `Student_ID`, `Student_Name`, `Department`, `Semester`, `Marks` | Columns of the table → **Degree = 5** |
| **Tuples** | One row per student, e.g. `(101, Arun, MCA, 1, 78)` | With the sample data → **Cardinality = 5** |

**All tuples in the sample:**
```
(101, Arun,   MCA, 1, 78)
(102, Bhavna, MCA, 1, 85)
(103, Charan, MBA, 2, 69)
(104, Divya,  MCA, 2, 91)
(105, Esha,   BCA, 3, 55)
```

**Why `Student_ID` is the primary key:**
- ✅ Unique for every student
- ✅ Never NULL (entity integrity)
- ✅ Minimal – a single attribute is sufficient
- ✅ Stable – does not change over time

---

## Q2. SQL command to display all records from STUDENT

```sql
SELECT * FROM STUDENT;
```

- `SELECT` → retrieves data
- `*` → all columns
- `FROM STUDENT` → source table

**Output:** all 5 rows shown above.

**Relational algebra equivalent:** `STUDENT`

---

## Q3. SQL command to display names of MCA students

```sql
SELECT Student_Name
FROM STUDENT
WHERE Department = 'MCA';
```

**Output:**

| Student_Name |
|:--|
| Arun |
| Bhavna |
| Divya |

- `WHERE` filters rows (selection σ); the select-list picks columns (projection π).
- **Relational algebra equivalent:** `π Student_Name ( σ Department='MCA' (STUDENT) )`
- **TRC:** `{ t.Student_Name | t ∈ STUDENT ∧ t.Department = 'MCA' }`

---

## 6.2 Production-Style DDL + DML (Ready to Run)

```sql
-- Create database
CREATE DATABASE IF NOT EXISTS college_db;
USE college_db;

-- Create table with constraints
CREATE TABLE STUDENT (
    Student_ID    INT           PRIMARY KEY,
    Student_Name  VARCHAR(50)   NOT NULL,
    Department    VARCHAR(20)   NOT NULL,
    Semester      TINYINT       NOT NULL CHECK (Semester BETWEEN 1 AND 8),
    Marks         DECIMAL(5,2)  CHECK (Marks BETWEEN 0 AND 100)
);

-- Insert sample data
INSERT INTO STUDENT (Student_ID, Student_Name, Department, Semester, Marks) VALUES
(101, 'Arun',   'MCA', 1, 78),
(102, 'Bhavna', 'MCA', 1, 85),
(103, 'Charan', 'MBA', 2, 69),
(104, 'Divya',  'MCA', 2, 91),
(105, 'Esha',   'BCA', 3, 55);

-- Q2
SELECT * FROM STUDENT;

-- Q3
SELECT Student_Name FROM STUDENT WHERE Department = 'MCA';
```

## 6.3 Bonus Queries (Likely Follow-ups)

```sql
-- Students with marks above 80
SELECT * FROM STUDENT WHERE Marks > 80;

-- Highest marks
SELECT MAX(Marks) FROM STUDENT;

-- Student(s) with highest marks
SELECT * FROM STUDENT WHERE Marks = (SELECT MAX(Marks) FROM STUDENT);

-- Department-wise average marks
SELECT Department, AVG(Marks) AS Avg_Marks FROM STUDENT GROUP BY Department;

-- Count of students per department
SELECT Department, COUNT(*) AS Total FROM STUDENT GROUP BY Department;

-- Sorted by marks (descending)
SELECT * FROM STUDENT ORDER BY Marks DESC;

-- Names starting with 'A'
SELECT * FROM STUDENT WHERE Student_Name LIKE 'A%';

-- MCA students in semester 1 or 2
SELECT * FROM STUDENT WHERE Department='MCA' AND Semester IN (1,2);

-- Update marks
UPDATE STUDENT SET Marks = 80 WHERE Student_ID = 101;

-- Delete a record
DELETE FROM STUDENT WHERE Student_ID = 105;

-- Add a new column
ALTER TABLE STUDENT ADD Email VARCHAR(100) UNIQUE;
```

---

# 7. Quick Revision Cheat Sheet

## Symbols

| Operation | Symbol | SQL Equivalent |
|---|:--:|---|
| Selection | σ | `WHERE` |
| Projection | π | `SELECT col` / `DISTINCT` |
| Union | ∪ | `UNION` |
| Difference | − | `EXCEPT` / `MINUS` |
| Cartesian Product | × | `CROSS JOIN` |
| Rename | ρ | `AS` |
| Intersection | ∩ | `INTERSECT` |
| Natural Join | ⋈ | `NATURAL JOIN` |
| Left / Right / Full Outer | ⟕ ⟖ ⟗ | `LEFT / RIGHT / FULL JOIN` |
| Division | ÷ | `NOT EXISTS` double-nesting |
| Aggregate | 𝒢 | `GROUP BY` + `SUM/AVG/...` |
| Assignment | ← | `CREATE VIEW` / temp table |

## One-Line Definitions

- **Relation** → table | **Tuple** → row | **Attribute** → column | **Domain** → allowed values
- **Degree** → #columns | **Cardinality** → #rows
- **Primary Key** → unique + not null identifier
- **Foreign Key** → references PK of another table
- **Relational Algebra** → procedural, operators on relations
- **TRC** → tuple variables | **DRC** → domain variables

## Union-Compatibility (for ∪, −, ∩)
Same number of attributes **and** corresponding domains match.

## Result Size Rules
- `σ`: ≤ n tuples
- `π`: ≤ n tuples (duplicates removed)
- `R × S`: n × m tuples
- `R ∪ S`: ≤ n + m
- `R ∩ S`: ≤ min(n, m)

## Answer Writing Strategy (for marks)
1. **Definition** (1–2 lines)
2. **Symbol / Syntax**
3. **Table example** (input + output)
4. **SQL equivalent** (bonus marks)
5. **Conclusion / Use-case**

---

# 8. Probable Viva / Short Questions

1. Who proposed the relational model and when? → **E. F. Codd, 1970**
2. Difference between degree and cardinality? → Columns vs rows.
3. Can a primary key have NULL? → **No** (entity integrity).
4. Difference between super key and candidate key? → Candidate key is a *minimal* super key.
5. Why is σ unary and × binary? → σ takes one relation; × takes two.
6. Does projection remove duplicates? → **Yes** in relational algebra (set semantics); SQL needs `DISTINCT`.
7. What is the difference between equi join and natural join? → Natural join removes the duplicate column and joins on all common attributes automatically.
8. Why do we need outer joins? → To avoid losing unmatched tuples.
9. Which operation is used for "for all" queries? → **Division (÷)**.
10. What is a safe expression? → One giving a finite result.
11. Is relational calculus procedural? → **No**, declarative.
12. TRC is closer to which language? → **SQL**; DRC → **QBE**.
13. What is referential integrity? → FK must match an existing PK or be NULL.
14. Why is set difference not commutative? → `R − S ≠ S − R`.
15. What is closure property? → Output of every operator is a relation.

---

# 9. Common Mistakes to Avoid in Exam

| ❌ Mistake | ✅ Correct |
|---|---|
| Confusing σ (rows) with π (columns) | σ = **S**election = **S**ubset of rows; π = **P**rojection = **P**ick columns |
| Using ∪ on non-union-compatible tables | Check attribute count and domains |
| Forgetting `DISTINCT` in SQL for π | π removes duplicates; SQL doesn't by default |
| Writing `=` NULL in SQL | Use `IS NULL` / `IS NOT NULL` |
| Using `"MCA"` double quotes in SQL | Use single quotes `'MCA'` for strings |
| Saying a relation allows duplicate tuples | A relation is a **set** → no duplicates |
| Mixing up TRC/DRC variable types | TRC = tuple variable `t`; DRC = domain variables `x, y, z` |
| Missing semicolon at the end of SQL | Always end with `;` |

---

## 📚 Recommended References

- *Database System Concepts* – Silberschatz, Korth, Sudarshan
- *Fundamentals of Database Systems* – Elmasri & Navathe
- *Database Management Systems* – Raghu Ramakrishnan
- E. F. Codd, *"A Relational Model of Data for Large Shared Data Banks"* (1970)

---

> ⭐ **If this helped, star the repo and share with your classmates. All the best for your IAT!**
