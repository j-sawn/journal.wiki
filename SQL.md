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