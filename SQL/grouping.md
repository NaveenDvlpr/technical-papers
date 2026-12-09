# SQL

Structured Query Language, is a language designed to allow both the technical and non-technical users to query, manipulate, and transform data from a relational database. Due to its simplicity SQL databases provide safe and scalable storage for millions of websites and mobile applications.

A relational database is a collection of related(2D) tables. Fixed number of columns and any number of rows.

Learning SQL means to learn how to answer specific questions about this relational data.

Query is just a statement in which we mention what data we are looking for, in which database we have to look, how to transform the retrieved raw data as desired output. 

### SELECT Queries
Column is like class
Row is like an object of that class.
```
SELECT column1, coulmn2, ... FROM table_name; 
SELECT * FROM table_name; 
```

### WHERE
**WHERE** is applied to each row of data by checking specific column values to determine whether it should be included or not.

```
SELECT column1, column2, ... FROM table_name WHERE condition1 AND/OR conditon2 AND/OR condition3;
```

##### Operators
* Numerical operations =, !=, <, >, <=, >=
* BETWEEN AND --> BETWEEN 2 AND 10
* NOT BETWEEN AND
* IN --> col_name IN(2,4,5,6)
* NOT IN --> col_name NOT IN(2,4,5,6)

##### Text-bases operations
* = --> case sensitive exact string comparison
* != or <> --> case sensitive exact string inequality comparison
* LIKE --> case insensitive '='
* NOT LIKE --> case insensitive '!='
* % --> used anywhere in a string to match a sequence of zero or more characters(Only with LIKE and NOT LIKE)
col_name LIKE %AT%;
* _ --> Match a single character(Only with LIKE and NOT LIKE)
col_name LIKE "AN_"
* IN(List of strings)
* NOT IN(List of strings)

### DISTINCT
DISTINCT keyword is used to print only the distinct results from a SELECT query.

```
SELECT DISTINCT column1, column2, .. FROM table_name WHERE condition(s);
```

### ORDER BY
ORDER BY clause helps to print the output from a Select query in an sorted format.

```
SELECT column1, column2, .. FROM table_name WHERE conditions(s) ORDER BY column_name ASC/DESC;
```

### LIMIT and OFFSET
* LIMIT clause is used to LIMIT the number of output rows. Mostly used with ORDER BY clause. Example: to print top 5, or bottom 5.
* OFFSET must be used with LIMIT clause. It specifies from which row to sart with.

```
SELECT column1, column2 FROM table_name WHERE condition(s) ORDER BY column_name ASC/DESC LIMIT number_limit OFFSET num_offset;
```

### Expressions
In addition to querying and referencing raw column data, we can use expressions to write more complex logic on column values in a query. These expressiongs can use mathematical and string functions alogin with basic arithmetic to transform values when the query is executed.

Use AS keyword to give a meaningful name for the output obtained using an expression.

We can use AS for regular columns and even tables as wells.


### Aggregates
Aggregate functions or expressions allow us summarize information about a group of rows of data.

Without a specified grouping, each aggregate function is going to run on the whole set of result rows and return a single value. Use AS for aliasing.

```
SELECT AGG_FUNC(coulumn_or_expression) FROM table_name WHERE constraint_expression;
```

* **COUNT(\*/column)** --> Counts the number of non-NULL values in a specified column.
* **MIN(coulumn)** --> Returns the minimum value of all the rows for the specified column.
* **MAX(coulumn)** --> Returns the maximum value of all the rows for the specified column.
* **SUM(coulumn)** --> Returns the sum of all the rows values for the specified column.

### GROUP BY
In addition to aggregating across all the rows, we can apply aggregate functions to the individual groups of data with within that group.  
Ex: Sum collections of Horror genre from a Movies table.

```
SELECT AGG_FUNC(column or expression) FROM table1 WHERE constraint_expression GROUP BY coulmn;
```
**Having** clause is used to filter the grouped rows. Constraints are written the same as the WHERE clause and are applied to the grouped rows.

```
SELECT group_by_column, AGG_FUNC(column_expression) AS alias, ... FROM table1 WHERE condition(s) GROUP BY column HAVING group_condition;
```
**Complete Select Query**
SELECT DISTINCT column, AGG_FUNC(column_name), ... FROM table1 JOIN table2 ON join condition WHERE conditions GROUP BY column name HAVING group condtion(s) ORDER BY column_name ASC/DESC LIMIT num_limit OFF_SET count_offset;

### Order of Execution
**FROM & JOIN**
The FROM clause, and subsequent JOINs are first executed to determine the total working set of data that is being queried. This includes subqueries in this clause, and can cause temporary tables to be created under the hood containing all the columns and rows of the table being joined.
**WHERE**
Once we have the total working set of data, the first pass WHERE constraints are applied to the individual rows. Rows thet do not fall under the condstraints are discarded. Aliases in the SELECt part of the query are not accessile in most RDBMSs.
**GROUP BY**
The remaining rows after the WHERE constraints are applied are then grouped based on common values in the column specified in the GROUP BY clause. There will be as many rows as there are unique values.
**HAVING**
It executes after GROUP BY. Discards the grouped rows that don't satisy the HAVING constraint.
**SELECT**
Any expresions in the SELECT part of the query are finally computed.
**ORDER BY**
It has access to the aliases in the SELECT query.
**LIMIT/OFFSET**
Rows that fall outside of the range specified by the LIMIT and OFFSET are discarded.

### Reference
[Group By](https://www.youtube.com/watch?v=zgYqUP_PhQo&pp=ygUMc3FsIGdyb3VwIGJ5)
