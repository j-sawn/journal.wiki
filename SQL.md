* ALIASes are important when retrieving tables
* LEFT, RIGHT (and FULL by proxy) JOINs are visual
* You can ORDER BY aggregate functions (i.e. ORDER BY COUNT(*))
* You can LIMIT by adding LIMIT 1 or something to your query
* HAVING is an equivalent of WHERE for aggregate functions (e.g. HAVING COUNT(*) > 1)
* MySQL only: COUNT(DISTINCT attribute) is good for counting unique instances of attributes (rather than all of them being aggregated together in the COUNT)
* DATETIME FORMATTING
  * POSTGRESQL only: TO_CHAR(your_date_column, 'YYYY-MM')
  * SQLITE only: STRFTIME('%Y-%m', your_date_column)
  * MySQL only: DATE_FORMAT(attribute, '%Y-%m') to change the formatting of SQL entries
* COALESCE(attribute, 0) AS new_attribute to convert NULLs to a different value (in this case: 0)