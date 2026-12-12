# SQL

SQL is used to define, query, and manipulate data in relational database systems. The examples below use a small illustrative schema; they do not depend on or report any real dataset.

## Sample schema for examples

Assume these tables:

```sql
employees(employee_id, name, department_id, salary)
departments(department_id, department_name)
```

`employees.department_id` may reference `departments.department_id`. Exact types, constraints, and syntax depend on the database engine.

## Filtering and sorting

- **Definition:** `SELECT` retrieves columns; `WHERE` filters rows; `ORDER BY` sorts the result.
- **Simple explanation:** Ask for the columns you need, keep rows that match a condition, and optionally specify their order.
- **Real-world example:** Find employees whose salary is above a chosen threshold and sort them by salary.
- **Important points:** Use explicit column names rather than `SELECT *` in stable application queries. `WHERE` filters rows before grouping. `NULL` requires `IS NULL` or `IS NOT NULL`; ordinary equality comparisons with `NULL` are not true.
- **SQL example:**
  ```sql
  SELECT employee_id, name, salary
  FROM employees
  WHERE salary >= 60000
  ORDER BY salary DESC;
  ```
- **Common interview questions and answers:**
  - **Q: How do `WHERE` and `ORDER BY` differ?** A: `WHERE` filters rows; `ORDER BY` arranges the returned rows.
  - **Q: How do you test for a null value?** A: Use `IS NULL` or `IS NOT NULL`, not `= NULL`.

## Joins

- **Definition:** A join combines rows from tables using a related-column condition.
- **Simple explanation:** Match records from two tables using their shared key.
- **Real-world example:** Show each employee alongside the name of their department.
- **Important points:** An `INNER JOIN` returns matching row pairs. A `LEFT JOIN` keeps every left-side row and fills unmatched right-side columns with `NULL`. Duplicate matching keys can produce multiple result rows.
- **SQL example:**
  ```sql
  SELECT e.employee_id, e.name, d.department_name
  FROM employees AS e
  LEFT JOIN departments AS d
    ON e.department_id = d.department_id;
  ```
- **Common interview questions and answers:**
  - **Q: What is the difference between `INNER JOIN` and `LEFT JOIN`?** A: Inner join keeps matched pairs; left join also keeps all left-table rows, with nulls for missing right-side matches.
  - **Q: Can a join increase the number of rows?** A: Yes. Multiple matches on the join key produce multiple row pairs.

## Aggregation and grouping

- **Definition:** Aggregate functions summarize rows; `GROUP BY` forms groups for those summaries; `HAVING` filters groups.
- **Simple explanation:** Group related rows, calculate a summary for each group, and optionally keep only groups meeting a condition.
- **Real-world example:** Count employees in each department.
- **Important points:** `WHERE` filters input rows before grouping; `HAVING` filters groups after aggregation. Non-aggregated selected expressions generally need to be grouped, subject to engine rules.
- **SQL example:**
  ```sql
  SELECT department_id, COUNT(*) AS employee_count
  FROM employees
  GROUP BY department_id
  HAVING COUNT(*) >= 5;
  ```
- **Common interview questions and answers:**
  - **Q: How do `WHERE` and `HAVING` differ?** A: `WHERE` filters rows before aggregation; `HAVING` filters aggregated groups.
  - **Q: What does `COUNT(*)` count?** A: Rows in the group, including rows where individual columns are null.

## Subqueries

- **Definition:** A subquery is a query nested inside another SQL statement.
- **Simple explanation:** Use the result of one query as input to another.
- **Real-world example:** Find employees whose salary is above the overall average.
- **Important points:** A subquery may return a scalar, a set, or rows depending on its form. `EXISTS` tests whether a subquery returns any rows. Query planners may transform subqueries; performance depends on the query and engine.
- **SQL example:**
  ```sql
  SELECT employee_id, name, salary
  FROM employees
  WHERE salary > (
    SELECT AVG(salary)
    FROM employees
  );
  ```
- **Common interview questions and answers:**
  - **Q: What does `EXISTS` test?** A: Whether its subquery returns at least one row.
  - **Q: Is a join always faster than a subquery?** A: No. Performance depends on the database engine, query plan, indexes, and data.
