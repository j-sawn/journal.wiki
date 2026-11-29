## OBSERVATIONS AND DOTPOINTS

* Aliases are important when retrieving tables
* You can ORDER BY aggregate functions (i.e. ORDER BY COUNT(*))
* You can LIMIT by adding LIMIT 1 or something to your query
* HAVING is an equivalent of WHERE for aggregate functions (e.g. HAVING COUNT(*) > 1)
* MySQL only: COUNT(DISTINCT attribute) is good for counting unique instances of attributes (rather than all of them being aggregated together in the COUNT)
* DATETIME FORMATTING
  * POSTGRESQL only: TO_CHAR(your_date_column, 'YYYY-MM')
  * SQLITE only: STRFTIME('%Y-%m', your_date_column)
  * MySQL only: DATE_FORMAT(attribute, '%Y-%m') to change the formatting of SQL entries
* COALESCE(attribute, 0) AS new_attribute to convert NULLs to a different value (in this case: 0)
  * COALESCE(NULLIF(col, ''), 'Fallback') for custom values
* JOINS
  * LEFT
  * RIGHT
  * FULL OUTER
  * CROSS (1-1 pairings for each attribute from both tables)
  * HINT: You can use "WHERE key IS NULL" to select data from a table that does not appear in any other table
* IF-ELSE
  * "CASE 
    * WHEN (condition) THEN action_to_do
  * END" (usually for labelling)
  * ^ By order of appearance
* ORDER BY LENGTH: LENGTH(b.title)
* CONTAINS STRING: WHERE attribute LIKE "%value%" (where % = WILDCAARD)

## CODE SNIPPETS AS A REFERENCE:

CROSS JOIN USAGE:
```sql
SELECT s.student_id, s.student_name, sub.subject_name, COUNT(e.subject_name) AS attended_exams
FROM Students
AS s
CROSS JOIN 
    Subjects
AS sub
LEFT JOIN
    Examinations
AS e
ON s.student_id = e.student_id AND sub.subject_name = e.subject_name
GROUP BY s.student_id, s.student_name, sub.subject_name
ORDER BY s.student_id, sub.subject_name
```

COMBINING TWO QUERIES:
```
(# User
SELECT a.name AS results
FROM
    (SELECT u.name, COUNT(DISTINCT mr.movie_id) AS movies
    FROM MovieRating AS mr
    JOIN Users AS u
    ON mr.user_id = u.user_id
    GROUP BY mr.user_id)
AS a
ORDER BY a.movies DESC, a.name ASC
LIMIT 1)

UNION ALL

(# Movie
SELECT b.title AS results
FROM
    (SELECT m.title, AVG(mr.rating) AS rating
    FROM 
        (SELECT *
        FROM MovieRating
        WHERE created_at LIKE '2020-02%') 
    AS mr
    JOIN Movies AS m
    ON mr.movie_id = m.movie_id
    GROUP BY mr.movie_id)
AS b
ORDER BY b.rating DESC, b.title ASC
LIMIT 1)
```






# TODO:

## Core querying

- [ ] SELECT, FROM, WHERE, ORDER BY, LIMIT
- [ ] Filtering with IN, BETWEEN, LIKE, IS NULL (NULL is never equal to anything, even itself, so use IS NULL, not = NULL)
- [ ] Order of execution: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY. This explains why you can't use a SELECT alias in WHERE.

## Joins

- [ ] INNER, LEFT, RIGHT, FULL OUTER, CROSS
- [ ] Most real-world work is INNER and LEFT.
- [ ] Watch for accidental row multiplication when joining on non-unique keys.

## Aggregation

- [ ] COUNT, SUM, AVG, MIN, MAX with GROUP BY
- [ ] WHERE filters rows before grouping, while HAVING filters groups after.
- [ ] COUNT(*) counts rows, but COUNT(col) skips NULLs.

## Intermediate skills that set people apart

- [ ] Subqueries and CTEs (WITH ... AS), which make complex queries readable
- [ ] Window functions: ROW_NUMBER(), RANK(), LAG()/LEAD(), running totals with SUM() OVER (...)
- [ ] CASE WHEN for conditional logic
- [ ] UNION vs. UNION ALL (the latter is faster and keeps duplicates)
- [ ] EXISTS vs. IN
- [ ] Date and string functions, which vary by database

## Data modification and design

- [ ] INSERT, UPDATE, DELETE. Always double-check your WHERE clause, or run it as a SELECT first.
- [ ] Transactions (BEGIN, COMMIT, ROLLBACK) and ACID properties
- [ ] Primary keys, foreign keys, constraints
- [ ] Normalization basics (1NF through 3NF)

## Performance

- [ ] Indexes: what they speed up and what they cost on writes
- [ ] Reading an execution plan (EXPLAIN)
- [ ] Avoiding SELECT * and functions on indexed columns in WHERE

## Security

- [ ] SQL injection: always use parameterized queries and never concatenate user input into SQL.

## Common interview and real-life gotchas

- [ ] Finding duplicates (GROUP BY ... HAVING COUNT(*) > 1)
- [ ] Nth highest value (window functions or LIMIT/OFFSET)
- [ ] Deleting duplicates while keeping one row
- [ ] NULL behavior in comparisons, joins, and aggregates