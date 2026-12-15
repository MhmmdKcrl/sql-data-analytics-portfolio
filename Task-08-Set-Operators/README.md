# Task 08 – Set Operators

This task focuses on combining query results using Oracle SQL set operators and applying conditional logic with `CASE`.

## Topics Covered

- `UNION` – combines result sets and removes duplicate rows.
- `UNION ALL` – combines result sets while retaining duplicate rows.
- `INTERSECT` – returns only rows that appear in both result sets.
- Combining results from multiple tables with compatible columns.
- Using `GROUP BY` with `MIN()` to calculate minimum salaries by job.
- Using `CASE` to calculate a conditional final salary.

## Exercises and Query Patterns

### 1. Minimum salary by job and comparison with JOBS

Calculate the minimum salary for each `job_id` in `HR.EMPLOYEES`, then compare those rows with `job_id` and `min_salary` from `HR.JOBS`.

```sql
SELECT job_id, MIN(salary) AS min_salary
FROM hr.employees
GROUP BY job_id
INTERSECT
SELECT job_id, min_salary
FROM hr.jobs;
```

**Why INTERSECT?** The instruction asks for rows that exist in both result sets. Both selected columns must match for a row to be returned. Matching only `job_id` is not enough.

### 2. Unique job IDs across three tables

Combine the `job_id` values from `HR.EMPLOYEES`, `HR.JOBS`, and `HR.JOB_HISTORY`, returning each distinct value once.

```sql
SELECT job_id FROM hr.employees
UNION
SELECT job_id FROM hr.jobs
UNION
SELECT job_id FROM hr.job_history;
```

**Why UNION?** It removes duplicate rows from the combined result.

### 3. Non-NULL manager and department combinations

Return the non-NULL `manager_id` and `department_id` combinations from both `HR.DEPARTMENTS` and `HR.EMPLOYEES`, retaining every row from both queries.

```sql
SELECT manager_id, department_id
FROM hr.departments
WHERE manager_id IS NOT NULL
  AND department_id IS NOT NULL
UNION ALL
SELECT manager_id, department_id
FROM hr.employees
WHERE manager_id IS NOT NULL
  AND department_id IS NOT NULL;
```

**Why UNION ALL?** The instruction says to include every row from both result sets, including duplicates.

### 4. Conditional final salary and comparison with JOBS

Calculate a final salary for each employee:
- If `commission_pct` is NULL, use the employee's salary.
- If `commission_pct` has a value, calculate `salary - salary * commission_pct`.
- Keep an `ELSE 0` branch as requested.

Then return only rows also found in `HR.JOBS` when comparing `job_id` and `max_salary`.

```sql
SELECT job_id,
       CASE
           WHEN commission_pct IS NULL THEN salary
           WHEN commission_pct IS NOT NULL
               THEN salary - (salary * commission_pct)
           ELSE 0
       END AS "YekunMaas"
FROM hr.employees
INTERSECT
SELECT job_id, max_salary
FROM hr.jobs;
```

**Important:** `INTERSECT` compares the complete selected rows, not just `job_id`. Therefore, both the `job_id` and calculated salary must equal the corresponding `job_id` and `max_salary` values for a row to appear. If the intention were to match records by `job_id` only, a JOIN would be more appropriate.

## Notes

- Set operators require the same number of selected columns in each query, with compatible data types in corresponding positions.
- `UNION` removes duplicates; `UNION ALL` preserves them; `INTERSECT` keeps common rows.
- The `CASE` expression returns a value for each employee before its result is combined with the `HR.JOBS` query.
- The original exercise PDF is included in this folder.

