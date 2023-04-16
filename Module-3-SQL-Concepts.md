# Introduction to SQL

SQL stands for Structured Query Language. It is used for storing and managing data in relational database management system (RDMS).
* It is a standard language for Relational Database System. It enables a user to create, read, update and delete relational databases and tables.
* All the RDBMS like MySQL, Informix, Oracle, MS Access and SQL Server use SQL as their standard database language.
* SQL allows users to query the database in a number of ways, using English-like statements.

**Rules:**

SQL follows the following rules:

* Structure query language is not case sensitive. Generally, keywords of SQL are written in uppercase.
* Statements of SQL are dependent on text lines. We can use a single SQL statement on one or multiple text line.
* Using the SQL statements, you can perform most of the actions in a database.
* SQL depends on tuple relational calculus and relational algebra.


**SQL process:**
* When an SQL command is executing for any RDBMS, then the system figure out the best way to carry out the request and the SQL engine determines that how to interpret the task.
* In the process, various components are included. These components can be optimization Engine, Query engine, Query dispatcher, classic, etc.
* All the non-SQL queries are handled by the classic query engine, but SQL query engine won't handle logical files.



## SQL Select Statements

* The SELECT statement is used to select data from a database.
* The data returned is stored in a result table, called the result-set.

**SELECT Syntax**
```sql
 SELECT column1, column2, ...

 FROM table_name;
```
Here, column1, column2, ... are the field names of the table you want to select data from. If you want to select all the fields available in the table, use the following syntax:
```sql
 SELECT * FROM table_name;
```

**SQL SELECT DISTINCT Statement**

* The SELECT DISTINCT statement is used to return only distinct (different) values.
* Inside a table, a column often contains many duplicate values and sometimes you only want to list the different (distinct) 
  values.


**SELECT DISTINCT Syntax**
```sql
  SELECT DISTINCT column1, column2, ...

  FROM table_name;
```


## SQL WHERE Clause

* The WHERE clause is used to filter records.
* It is used to extract only those records that fulfill a specified condition.

 **WHERE Syntax**
```sql
   SELECT column1, column2, ...

   FROM table_name
   
   WHERE condition;
```


## SQL AND, OR, and NOT Operators

 The WHERE clause can be combined with AND, OR, and NOT operators.

 The AND and OR operators are used to filter records based on more than one condition:
   * The AND operator displays a record if all the conditions separated by AND are TRUE.
   * The OR operator displays a record if any of the conditions separated by OR is TRUE.

 The NOT operator displays a record if the condition(s) is NOT TRUE.

 **AND Syntax**
 ```sql
    SELECT column1, column2, ...

    FROM table_name

    WHERE condition1 AND condition2 AND condition3 ...;
```

 **OR Syntax**
 ```sql
    SELECT column1, column2, ...

    FROM table_name

    WHERE condition1 OR condition2 OR condition3 ...;
 ```
 
 **NOT Syntax**
 ```sql
    SELECT column1, column2, ...

    FROM table_name
  
    WHERE NOT condition;
```


 ## SQL ORDER BY Keyword

  * The ORDER BY keyword is used to sort the result-set in ascending or descending order.

  * The ORDER BY keyword sorts the records in ascending order by default. To sort the records in descending order, use the DESC 
    keyword.


   **ORDER BY Syntax**
```sql
      SELECT column1, column2, ...

      FROM table_name

      ORDER BY column1, column2, ... ASC|DESC;
```



## SQL INSERT INTO Statement

   The INSERT INTO statement is used to insert new records in a table.

 **INSERT INTO Syntax**
  It is possible to write the INSERT INTO statement in two ways:
  
  1. Specify both the column names and the values to be inserted:
      
```sql
      INSERT INTO table_name (column1, column2, column3, ...)
     
      VALUES (value1, value2, value3, ...);
```

 2. If you are adding values for all the columns of the table, you do not need to specify the column names in the SQL 
    query. However, make sure the order of the values is in the same order as the columns in the table. Here, the INSERT 
    
    INTO syntax would be as follows:
     
 ```sql
      INSERT INTO table_name

      VALUES (value1, value2, value3, ...);
 ```

## SQL Null Values

A field with a NULL value is a field with no value.

If a field in a table is optional, it is possible to insert a new record or update a record without adding a value to this field. Then, the field will be saved with a NULL value.
      
We will have to use the IS NULL and IS NOT NULL operators instead.

**IS NULL Syntax**
``` sql
SELECT column_names
FROM table_name
WHERE column_name IS NULL;
```

**IS NOT NULL Syntax**
```sql
SELECT column_names
FROM table_name
WHERE column_name IS NOT NULL;
```

## SQL UPDATE Statement

The UPDATE statement is used to modify the existing records in a table.

**UPDATE Syntax**
```sql
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;
```

## SQL DELETE Statement

The DELETE statement is used to delete existing records in a table.

**DELETE Syntax**
```sql
DELETE FROM table_name WHERE condition;
```

**Delete All Records**
```sql
DELETE FROM table_name;
```

## SQL LIMIT Clause

The LIMIT clause is used to specify the number of records to return.

The LIMIT clause is useful on large tables with thousands of records. Returning a large number of records can impact performance.

**Syntax**
```sql
SELECT column_name(s)
FROM table_name
WHERE condition
LIMIT number;
```

## SQL Aggregate function

The **MIN()** function returns the smallest value of the selected column.
**MIN() Syntax**
```sql
SELECT MIN(column_name)
FROM table_name
WHERE condition;
```
The **MAX()** function returns the largest value of the selected column.

**MAX() Syntax**
```sql
SELECT MAX(column_name)
FROM table_name
WHERE condition;
```
  
The **COUNT()** function returns the number of rows that matches a specified criterion.

**COUNT() Syntax**
```sql
SELECT COUNT(column_name)
FROM table_name
WHERE condition;
```

The **AVG()** function returns the average value of a numeric column. 

**AVG() Syntax**
```sql
SELECT AVG(column_name)
FROM table_name
WHERE condition;
```

The **SUM()** function returns the total sum of a numeric column. 

**SUM() Syntax**
```sql
SELECT SUM(column_name)
FROM table_name
WHERE condition;
```

## SQL LIKE operator

The **LIKE** operator is used in a WHERE clause to search for a specified pattern in a column.

There are two wildcards often used in conjunction with the LIKE operator:

*  The percent sign (%) represents zero, one, or multiple characters
*  The underscore sign (_) represents one, single character

The percent sign and the underscore can also be used in combinations!

**LIKE Syntax**
```sql
SELECT column1, column2, ...
FROM table_name
WHERE columnN LIKE pattern;
```

## SQL Wildcards 

A wildcard character is used to substitute one or more characters in a string.

Wildcard characters are used with the LIKE operator. The **LIKE** operator is used in a **WHERE** clause to search for a specified pattern in a column.

**Wildcard Characters in SQL Server**
<html>
<body>
<table class="ws-table-all notranslate">
  <tbody><tr>
    <th>Symbol</th>
    <th>Description</th>
    <th>Example</th>
  </tr>
  <tr>
    <td>%</td>
    <td>Represents zero or more characters</td>
    <td>bl% finds bl, black, blue, and blob</td>
  </tr>
  <tr>
    <td>_</td>
    <td>Represents a single character</td>
    <td>h_t finds hot, hat, and hit</td>
  </tr>
  <tr>
    <td>[]</td>
    <td>Represents any single character within the brackets</td>
    <td>h[oa]t finds hot and hat, but not hit</td>
  </tr>
  <tr>
    <td>^</td>
    <td>Represents any character not in the brackets</td>
    <td>h[^oa]t finds hit, but not hot and hat</td>
  </tr>
  <tr>
    <td>-</td>
    <td>Represents any single character within the specified range</td>
    <td>c[a-b]t finds cat and cbt</td>
  </tr>
  </tbody></table>
</body>
</html>


All the wildcards can also be used in combinations!

Here are some examples showing different **LIKE** operators with '%' and '_' wildcards:

<html>
<body>
<table class="ws-table-all notranslate">
  <tbody><tr>
    <th>LIKE Operator</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>WHERE CustomerName LIKE 'a%'</td>
    <td>Finds any values that starts with "a"</td>
  </tr>
  <tr>
    <td>WHERE CustomerName LIKE '%a'</td>
    <td>Finds any values that ends with "a"</td>
  </tr>
  <tr>
    <td>WHERE CustomerName LIKE '%or%'</td>
    <td>Finds any values that have "or" in any position</td>
  </tr>
  <tr>
    <td>WHERE CustomerName LIKE '_r%'</td>
    <td>Finds any values that have "r" in the second position</td>
  </tr>
  <tr>
    <td>WHERE CustomerName LIKE 'a__%'</td>
    <td>Finds any values that starts with "a" and are at least 3 characters in length</td>
  </tr>
  <tr>
    <td>WHERE ContactName LIKE 'a%o'</td>
    <td>Finds any values that starts with "a" and ends with "o"</td>
  </tr>
</tbody></table>
</body>
</html>

## SQL IN Operator

The **IN** operator allows you to specify multiple values in a WHERE clause.

The **IN** operator is a shorthand for multiple OR conditions.

**IN Syntax**
```sql
SELECT column_name(s)
FROM table_name
WHERE column_name IN (value1, value2, ...);
```
or:
```sql
SELECT column_name(s)
FROM table_name
WHERE column_name IN (SELECT STATEMENT);
```

## SQL BETWEEN Operator

The **BETWEEN** operator selects values within a given range. The values can be numbers, text, or dates.

The **BETWEEN** operator is inclusive: begin and end values are included. 

**BETWEEN Syntax**

```sql
SELECT column_name(s)
FROM table_name
WHERE column_name BETWEEN value1 AND value2;
```

## SQL Alias

SQL aliases are used to give a table, or a column in a table, a temporary name.

Aliases are often used to make column names more readable.

An alias only exists for the duration of that query.

An alias is created with the AS keyword.

**Alias Column Syntax**
```sql
SELECT column_name AS alias_name
FROM table_name;
```

**Alias Table Syntax**

```sql
SELECT column_name(s)
FROM table_name AS alias_name;
```

## SQL JOINS

A **JOIN** clause is used to combine rows from two or more tables, based on a related column between them.

Let's look at a selection from the "Orders" table:

<table class="ws-table-all notranslate">
  <tbody><tr>
    <th style="width:15%">OrderID</th>
    <th>CustomerID</th>
    <th>OrderDate</th>
  </tr>
  <tr>
    <td>10308</td>
    <td>2</td>
    <td>1996-09-18</td>
  </tr>
  <tr>
    <td>10309</td>
    <td>37</td>
    <td>1996-09-19</td>
  </tr>
  <tr>
    <td>10310</td>
    <td>77</td>
    <td>1996-09-20</td>
  </tr>
</tbody></table>

Then, look at a selection from the "Customers" table:

<table class="ws-table-all notranslate">
  <tbody><tr>
    <th style="width:15%">CustomerID</th>
    <th>CustomerName</th>
    <th>ContactName</th>
    <th>Country</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Alfreds Futterkiste</td>
    <td>Maria Anders</td>
    <td>Germany</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Ana Trujillo Emparedados y helados</td>
    <td>Ana Trujillo</td>
    <td>Mexico</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Antonio Moreno Taquería</td>
    <td>Antonio Moreno</td>
    <td>Mexico</td>
  </tr>
</tbody></table>


Then, we can create the following SQL statement (that contains an **INNER JOIN**), that selects records that have matching values in both tables:
```sql
SELECT Orders.OrderID, Customers.CustomerName, Orders.OrderDate
FROM Orders
INNER JOIN Customers ON Orders.CustomerID=Customers.CustomerID;
```

**Output**

<table class="ws-table-all notranslate">
  <tbody><tr>
    <th style="width:15%">OrderID</th>
    <th style="width:70%">CustomerName</th>
    <th style="width:15%">OrderDate</th>
  </tr>
  <tr>
    <td>10308</td>
    <td>Ana Trujillo Emparedados y helados</td>
    <td>9/18/1996</td>
  </tr>
  <tr>
    <td>10365</td>
    <td>Antonio Moreno Taquería</td>
    <td>11/27/1996</td>
  </tr>
  <tr>
    <td>10383</td>
    <td>Around the Horn</td>
    <td>12/16/1996</td>
  </tr>
  <tr>
    <td>10355</td>
    <td>Around the Horn</td>
    <td>11/15/1996</td>
  </tr>
  <tr>
    <td>10278</td>
    <td>Berglunds snabbköp</td>
    <td>8/12/1996</td>
  </tr>
</tbody></table>


## Different types of SQL Joins

* **(INNER) JOIN:** Returns records that have matching values in both tables

* **LEFT (OUTER) JOIN:** Returns all records from the left table, and the matched records from the right table

* **RIGHT (OUTER) JOIN:** Returns all records from the right table, and the matched records from the left table

* **FULL (OUTER) JOIN:** Returns all records when there is a match in either left or right table

![image](https://user-images.githubusercontent.com/98448110/232315763-d564e9e9-8b05-4fee-8faf-92ec16ca3102.png)


![image](https://user-images.githubusercontent.com/98448110/232315782-10182d5e-bd5d-4e50-aa59-f6af5f2cc88c.png)


![image](https://user-images.githubusercontent.com/98448110/232315791-67c02602-f6c8-4e6e-8390-b2bd564eb8c8.png)

![image](https://user-images.githubusercontent.com/98448110/232315800-42edba3e-e2d3-47e6-b05b-942e04a22aff.png)


## SQL UNION Operators

The UNION operator is used to combine the result-set of two or more SELECT statements.

* Every SELECT statement within UNION must have the same number of columns

* The columns must also have similar data types

* The columns in every SELECT statement must also be in the same order

**UNION Syntax**
```sql
SELECT column_name(s) FROM table1
UNION
SELECT column_name(s) FROM table2;
```

**UNION ALL Syntax**

The UNION operator selects only distinct values by default. To allow duplicate values, use UNION ALL:

```sql
SELECT column_name(s) FROM table1
UNION ALL
SELECT column_name(s) FROM table2;
```

## SQL GROUP BY Statement

The **GROUP BY** statement groups rows that have the same values into summary rows, like "find the number of customers in each country".

The GROUP BY statement is often used with aggregate functions (COUNT(), MAX(), MIN(), SUM(), AVG()) to group the result-set by one or more columns.

**GROUP BY Syntax**
```sql
SELECT column_name(s)
FROM table_name
WHERE condition
GROUP BY column_name(s)
ORDER BY column_name(s);
```

## SQL HAVING Clause

The **HAVING** clause was added to SQL because the WHERE keyword cannot be used with aggregate functions.

**HAVING Syntax**
```sql
SELECT column_name(s)
FROM table_name
WHERE condition
GROUP BY column_name(s)
HAVING condition
ORDER BY column_name(s);
```

## SQL EXISTS Operator

The **EXISTS** operator is used to test for the existence of any record in a subquery.

The **EXISTS** operator returns TRUE if the subquery returns one or more records.

**EXISTS Syntax**
```sql
SELECT column_name(s)
FROM table_name
WHERE EXISTS
(SELECT column_name FROM table_name WHERE condition);
```

## SQL ANY and ALL Operators

The **ANY** and **ALL** operators allow you to perform a comparison between a single column value and a range of other values.

### The SQL ANY Operator
**The ANY operator:**

* returns a boolean value as a result
* returns TRUE if ANY of the subquery values meet the condition
 
ANY means that the condition will be true if the operation is true for any of the values in the range.

**ANY Syntax**
```sql
SELECT column_name(s)
FROM table_name
WHERE column_name operator ANY
  (SELECT column_name
  FROM table_name
  WHERE condition);
```

### The SQL ALL Operator
The ALL operator:

* returns a boolean value as a result
* returns TRUE if ALL of the subquery values meet the condition
* is used with SELECT, WHERE and HAVING statements

ALL means that the condition will be true only if the operation is true for all values in the range. 

**ALL Syntax With SELECT**
```sql
SELECT ALL column_name(s)
FROM table_name
WHERE condition;
```

## SQL Stored Procedures 

A stored procedure is a prepared SQL code that you can save, so the code can be reused over and over again.

So if you have an SQL query that you write over and over again, save it as a stored procedure, and then just call it to execute it.

You can also pass parameters to a stored procedure, so that the stored procedure can act based on the parameter value(s) that is passed.

**Stored Procedure Syntax**
```sql
CREATE PROCEDURE procedure_name
AS
sql_statement
GO;
```

**Execute a Stored Procedure**
```sql
EXEC procedure_name;
```


