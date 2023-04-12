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
     
     ```
      INSERT INTO table_name

      VALUES (value1, value2, value3, ...);
     ```

      