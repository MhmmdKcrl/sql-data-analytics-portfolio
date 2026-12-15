# Task 06 – NULL Handling, CASE and DISTINCT

This task focuses on cleaning whitespace-only values, handling NULLs, controlling NULL sort order, applying conditional logic, and removing duplicate values in Oracle SQL.

## Topics Covered
- `TRIM()` – remove leading and trailing spaces from character values
- `NULLIF()` – convert an empty result after trimming into NULL
- `ORDER BY` with `NULLS FIRST` and `NULLS LAST` – control where NULL values appear in sorted results
- `CASE WHEN` – assign categories based on employee ID ranges
- `DISTINCT` – return unique commission percentage values

## Practice
The exercises use the `HR.EMPLOYEES` table to:
- Clean whitespace-only values in `COMMISSION_PCT` and represent them as NULL
- Sort employees by commission percentage in ascending and descending order with explicit NULL placement
- Classify employees into categories based on `EMPLOYEE_ID` using CASE expressions
- Retrieve distinct commission percentage values and sort them from highest to lowest, placing NULL last

## File
- [Task 06 – Questions and Solutions](Task_SQL_6_worked_removed.pdf)

## Note
The first query uses `NULLIF(TRIM(commission_pct), '')` to turn a whitespace-only value into NULL in the query result. It does not permanently update the table. To change stored data, an `UPDATE` statement would be required.
