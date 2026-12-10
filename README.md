# SQL Interview Questions: Answered

Concise answers to common SQL and relational-database interview questions, with small examples. The examples use SQLite syntax unless noted.

## 1. What are the main data types in SQLite? Can other SQL types be used?

SQLite has **four storage classes for values**, plus `NULL`:

| Storage class | Holds |
|---|---|
| `INTEGER` | Whole numbers (stored in 1–8 bytes) |
| `REAL` | Floating-point numbers |
| `TEXT` | Strings |
| `BLOB` | Raw binary data, stored exactly as given |

**Yes, other types can be declared.** SQLite uses *type affinity*, so a column declared as `VARCHAR(50)`, `BOOLEAN`, `DATE` or `DECIMAL(10,2)` is mapped to the closest affinity (TEXT, INTEGER or NUMERIC). This keeps SQL written for other databases mostly compatible. Two consequences:
- `VARCHAR(50)` does **not** enforce a length limit.
- SQLite has no native date or boolean type. Dates are usually stored as ISO-8601 `TEXT` and booleans as `0`/`1`.

Other engines (PostgreSQL, MySQL, SQL Server) enforce declared types strictly.

## 2. How do primary keys and foreign keys relate?

- A **primary key** uniquely identifies each row in a table. It must be unique and not null, and each table has one (it can span several columns).
- A **foreign key** is a column in another table that **references** that primary key. It records which parent row a child row belongs to.

```sql
CREATE TABLE customers (customer_id INTEGER PRIMARY KEY, name TEXT);
CREATE TABLE orders (
    order_id    INTEGER PRIMARY KEY,
    customer_id INTEGER REFERENCES customers(customer_id)  -- foreign key
);
```

Together they let tables be **joined** (`orders.customer_id = customers.customer_id`) and enforce **referential integrity**: an order can't point to a customer that doesn't exist. In SQLite, enforcement needs `PRAGMA foreign_keys = ON;`.

## 3. What types of relationships can entities have?

| Relationship | Meaning | How it's built | Example |
|---|---|---|---|
| **One-to-one** | Each row in A matches at most one row in B | Foreign key with a `UNIQUE` constraint (or a shared primary key) | employee ↔ employee_passport |
| **One-to-many** | One row in A matches many rows in B | Foreign key on the "many" side | customer → orders |
| **Many-to-many** | Rows in A match many rows in B, and vice versa | A **join table** holding both foreign keys (see Q6) | students ↔ courses |

One-to-many is by far the most common relationship in practice.

## 4. What types of JOIN are there?

| Join | Returns |
|---|---|
| `INNER JOIN` | Only rows with a match in **both** tables |
| `LEFT [OUTER] JOIN` | **All** rows from the left table, with matches from the right (or `NULL`) |
| `RIGHT [OUTER] JOIN` | All rows from the right table, with matches from the left (or `NULL`) |
| `FULL [OUTER] JOIN` | All rows from both tables, matched where possible |
| `CROSS JOIN` | Every combination of rows (Cartesian product) |
| Self join | A table joined to itself, e.g. employees to their managers |

```sql
-- Customers with no orders: a LEFT JOIN plus a NULL check
SELECT c.name
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL;
```

SQLite supports `RIGHT` and `FULL OUTER JOIN` from version 3.39. In older versions, swap the table order or `UNION` two left joins.

## 5. How do aggregate functions relate to GROUP BY?

**Aggregate functions** (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) collapse many rows into one value.
- Without `GROUP BY`, they summarise the **whole table** into a single row.
- With `GROUP BY`, they return **one value per group**.

```sql
SELECT customer_id, COUNT(*) AS n_orders, SUM(amount) AS total
FROM orders
GROUP BY customer_id
HAVING SUM(amount) > 1000;   -- filters groups after aggregation
```

Key rules:
- Every selected column must either appear in `GROUP BY` or sit inside an aggregate.
- `WHERE` filters **rows before** grouping. `HAVING` filters **groups after** aggregation.
- Logical order: `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`.

## 6. What role do associative entities (join tables) play in many-to-many joins?

A relational table can't store a list of foreign keys in one column. So a many-to-many relationship is split into **two one-to-many relationships** through an **associative entity**: a table whose rows each pair one record from each side.

```sql
CREATE TABLE enrollments (
    student_id INTEGER REFERENCES students(student_id),
    course_id  INTEGER REFERENCES courses(course_id),
    grade      TEXT,                       -- attributes of the relationship itself
    PRIMARY KEY (student_id, course_id)
);

-- Which courses is each student taking?
SELECT s.name, c.title
FROM students s
JOIN enrollments e ON e.student_id = s.student_id
JOIN courses c     ON c.course_id  = e.course_id;
```

The join table:
- resolves the relationship;
- prevents duplicate pairings (via its composite key);
- gives a place to store facts that belong to the *pairing*, not to either entity, such as the grade, enrolment date or quantity ordered. Querying across the relationship always takes two joins.

---
*Based on the Moringa School / Flatiron School SQL interview-questions quiz; answers written by me.*
