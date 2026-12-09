# Joins

Entity data in the real world is often broken down into pieces stored across multiple orthogonal tables using a process known as normalization

### Normalization
* Minimizes duplication of data in a single table
* Allows data in the database to grow independently of each other.
* Complex queries
* Performance issues on large datasets

Tables that share information about a single entity need to have a primary key that identifies that entity uniquely across the database. Primary key can be an auto-incrementing integer, string, hashed value, as long as the keys are unique

Using the **JOIN** clause in a query, we can combine row data acroos two seperate tables using this unique key. 

### INNER JOIN
SELECT column1, column2, .. FROM table1 INNER JOIN table2 WHERE condition(s) ORDER BY column, ... ASC/DESC LIMIT number_limit OFFSET num_offset

### LEFT JOIN, RIGHT JOIN, and FULL JOIN
If the two tables have asymmetric data, we would have to use a LEFT JOIN, RIGHT JOIN or FULL JOIN instead to ensure that the date we need is not left out of the results.
```
SELECT column1, column2, ... FROM table INNER/LEFT/RIGHT/FULL JOIN table2 ON table.id = table2.id WHERE conditions(s) ORDER BY column1, column2, .. ASC/DESC LIMIT num_limit OFFSET num_offset
```
* LEFT JOIN includes the rows from the left table regardless whether a mathcing row is found in right table.
* RIGHT JOIN includes the rows from the right table regardlses whether the a matching row is found in left table.
* FULL JOIN both table rows are included.

### NULL
It's always good to reduce the possibilty of NULL values in databases because they require special attention when constructing queries, constraints and when processing the results.  
Have datatype appropriate default values instead of NULL>

* IS NULL
* IS NOT NULL

```
SELECT column1, column2, ... FROM table_name WHERE coulumn IS/IS NOT NULL AND/OR other_condition(s);
```

### References
[w3schools join](https://www.w3schools.com/sql/sql_join.asp)
