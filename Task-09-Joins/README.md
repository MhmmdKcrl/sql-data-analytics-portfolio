# Task 09 – SQL Joins

This task focuses on combining related tables from the Oracle HR sample schema and understanding how different JOIN types affect the result set.

## Topics Covered

- **INNER JOIN** – returns rows with matching values in both tables.
- **LEFT JOIN** – returns every row from the left table and matching rows from the right table; unmatched right-side columns are returned as `NULL`.
- **FULL OUTER JOIN** – returns matching rows and unmatched rows from both tables.
- **Anti JOIN pattern** – uses an outer join with an `IS NULL` filter to find rows without a match.
- **NATURAL JOIN** – automatically joins tables using all columns that have the same name in both tables.
- **USING clause** – specifies the common column name without writing an `ON` condition.
- **CROSS JOIN** – produces the Cartesian product of two tables.
- **JOIN vs. Set Operators** – compares horizontal table combination with vertical result-set combination.

## Important Query Notes

### 1. INNER JOIN: JOBS and JOB_HISTORY

The task asks for `job_id`, `employee_id`, `start_date`, and `end_date`. Selecting `job.*` returns every column from `JOBS`, not only the requested `job_id`. A focused version is:

```sql
SELECT job.job_id,
       jhs.employee_id,
       jhs.start_date,
       jhs.end_date
FROM hr.jobs job
INNER JOIN hr.job_history jhs
    ON job.job_id = jhs.job_id;
```

### 2. LEFT JOIN: preserve all JOBS rows

When all rows from `HR.JOBS` must remain in the result, do not filter out unmatched rows with `WHERE jhs.job_id IS NOT NULL`. That condition removes the NULL-extended rows and makes the result behave like an INNER JOIN.

```sql
SELECT job.job_id,
       jhs.employee_id,
       jhs.start_date,
       jhs.end_date
FROM hr.jobs job
LEFT JOIN hr.job_history jhs
    ON job.job_id = jhs.job_id;
```

### 3. Anti JOIN pattern

To find departments with no matching employees, a LEFT JOIN followed by an `IS NULL` check on the right table is a common anti-join pattern:

```sql
SELECT dep.*
FROM hr.departments dep
LEFT JOIN hr.employees emp
    ON dep.department_id = emp.department_id
WHERE emp.department_id IS NULL;
```

For unmatched rows from both tables, a FULL OUTER JOIN can be filtered for rows where either side has no match:

```sql
SELECT *
FROM hr.departments dep
FULL OUTER JOIN hr.employees emp
    ON dep.department_id = emp.department_id
WHERE dep.department_id IS NULL
   OR emp.department_id IS NULL;
```

### 4. NATURAL JOIN and USING

- `NATURAL JOIN` automatically uses every identically named column in both tables as a join key. In this exercise, `HR.JOB_HISTORY` and `HR.DEPARTMENTS` share `DEPARTMENT_ID`.
- A NATURAL JOIN does not accept an additional `ON` or `USING` clause.
- `USING (department_id)` explicitly names the common column and displays that join column once in the result.
- `USING` works with INNER, LEFT, RIGHT, and FULL OUTER JOIN syntax in Oracle.

### 5. CROSS JOIN

A CROSS JOIN combines every row from the first table with every row from the second table. If the first table has *m* rows and the second has *n* rows, the result contains *m × n* rows. It does not require a matching key and does not have any special NULL-handling behavior.

## JOINs vs. Set Operators

| JOIN | Set Operators |
|---|---|
| Combines columns from tables horizontally. | Combines rows from SELECT results vertically. |
| Uses join conditions or matching column names. | Requires compatible SELECT lists. |
| Can increase the number of columns in the result. | Keeps the number of result columns equal to the SELECT list. |

## Set Operator Rules Reviewed

1. Each SELECT must return the same number of columns.
2. Corresponding columns must be in the same order.
3. Corresponding expressions must have compatible data types.
4. The result column names are taken from the first SELECT.
5. `UNION`, `INTERSECT`, and `MINUS` return distinct rows; `UNION ALL` retains duplicates.
6. Do not rely on an implicit sort order. Use `ORDER BY` when a specific order is required.
7. A single `ORDER BY` belongs at the end of the compound query, not after each SELECT.

## Learning Notes

- An outer join followed by a filter on the nullable side can change which rows survive. Check whether the task requires preserving unmatched rows before adding a WHERE condition.
- `NATURAL JOIN` can be fragile because adding another same-named column to either table changes the implicit join condition. Explicit `ON` or `USING` clauses are usually easier to maintain.
- The exercise refers to `HR.JOB_HISTORY` (without an underscore after `JOB`).

## Files

- [Task 09 PDF – JOINs](Task_SQL_JOIN_09.pdf)

---
*Practice queries written in Oracle SQL using the HR sample schema on FreeSQL.com.*
