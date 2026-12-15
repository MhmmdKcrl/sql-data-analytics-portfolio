# Task 07 – Grouping & Aggregation

This task focuses on summarizing employee data in the Oracle HR sample database using grouping and aggregate functions.

## Topics Covered

- **GROUP BY:** Grouping records by one or more columns, such as `MANAGER_ID`, `DEPARTMENT_ID`, and `JOB_ID`.
- **Aggregate functions:** Using `MAX()`, `MIN()`, and `COUNT(*)` to calculate group-level values.
- **Multiple-column grouping:** Creating groups based on combinations of columns, for example department and manager.
- **WHERE:** Filtering source rows before grouping, including excluding NULL department or manager IDs.
- **HAVING:** Filtering groups after aggregation, such as keeping departments with more than five employees or groups whose maximum salary exceeds 5,000.
- **ORDER BY:** Sorting grouped results by an aggregate value, such as maximum salary in descending order.
- **TO_CHAR and EXTRACT:** Grouping employees by the month of their hire date and filtering by year.

## Query Patterns Practiced

### Maximum salary by manager
```sql
SELECT manager_id, MAX(salary)
FROM hr.employees
GROUP BY manager_id;
```

### Maximum salary by manager and job
```sql
SELECT manager_id, job_id, MAX(salary)
FROM hr.employees
GROUP BY manager_id, job_id;
```

### Departments with more than five employees
```sql
SELECT department_id, COUNT(*)
FROM hr.employees
GROUP BY department_id
HAVING COUNT(*) > 5;
```

### Maximum and minimum salary for non-NULL departments
```sql
SELECT department_id, MAX(salary), MIN(salary)
FROM hr.employees
WHERE department_id IS NOT NULL
GROUP BY department_id;
```

### Maximum and minimum salary by department and manager
```sql
SELECT department_id, manager_id, MAX(salary), MIN(salary)
FROM hr.employees
WHERE department_id IS NOT NULL
  AND manager_id IS NOT NULL
GROUP BY department_id, manager_id
HAVING MAX(salary) > 5000;
```

### Maximum salary for manager 100, sorted descending
```sql
SELECT manager_id, MAX(salary)
FROM hr.employees
WHERE manager_id = 100
GROUP BY manager_id
ORDER BY MAX(salary) DESC;
```

## Important Notes

- `WHERE` filters individual rows before groups are formed; `HAVING` filters the groups created by `GROUP BY`.
- Every selected expression that is not aggregated must be included in the `GROUP BY` clause.
- The task statement mentions 2018 for the hire-year exercise, while the standard Oracle HR sample data contains employee hire dates through 2008. The year in the exercise should therefore be checked against the actual dataset; the provided query uses 2008.
- When grouping by a formatted month name with `TO_CHAR(hire_date, 'Month')`, month names may contain padding spaces. Use `FMMonth` if you want to suppress that padding. If chronological month order is required, sort by a numeric month expression rather than the month name.

## Environment

- **SQL dialect:** Oracle SQL
- **Practice platform:** FreeSQL.com
- **Schema:** Oracle HR sample schema
- **Main table:** `HR.EMPLOYEES`
