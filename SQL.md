* ALIASes are important when retrieving tables
* LEFT, RIGHT (and FULL by proxy) JOINs are visual
* You can ORDER BY aggregate functions (i.e. ORDER BY COUNT(*))
* You can LIMIT by adding LIMIT 1 or something to your query
* HAVING is an equivalent of WHERE for aggregate functions (e.g. HAVING COUNT(*) > 1)
* COUNT(DISTINCT attribute) is good for counting unique instances of attributes (rather than all of them being aggregated together in the COUNT)
  * MySQL only