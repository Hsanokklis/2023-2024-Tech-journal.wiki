## Basic Operations with MySQL 

Here are some basic operations with the MySQL server. [SQL Statement Syntax](https://dev.mysql.com/doc/refman/5.7/en/sql-statements.html) explains in detail the rich syntax and functionality of the SQL statements that are illustrated below.

### Log into your MySQL Server:

* `#> mysql -u root -p`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1137b404-de48-4648-a6c3-b72b8e7e2126)

### Showing existing databases  

Use a [SHOW DATABASES](http://dev.mysql.com/doc/refman/5.7/en/show-databases.html) statement:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d364f360-7eeb-488b-97df-ad22a79af00a)


### Creating a new database. 

 Use a [CREATE DATABASE](http://dev.mysql.com/doc/refman/5.7/en/create-database.html) statement:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6558e02f-94dd-4c17-9b53-09067d8ae37b)


### Creating a table inside a database.  

First, pick the database in which you want to create the table with a [USE](http://dev.mysql.com/doc/refman/5.7/en/use.html) statement:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9a2088fc-4445-40f7-9c4d-ca5322fe0f06)

The [USE](http://dev.mysql.com/doc/refman/5.7/en/use.html) statement tells MySQL to use pets as the default database for subsequent statements. Next, create a table with a [CREATE TABLE](http://dev.mysql.com/doc/refman/5.7/en/create-table.html) statement:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2107b39a-9a7f-4404-b32e-654a16c590af)

Data types you can use in each column are explained in [Data Types](http://dev.mysql.com/doc/refman/5.7/en/data-types.html). [Using Primary Keys](http://dev.mysql.com/doc/refman/5.7/en/optimizing-primary-keys.html) explains the concept of a primary key. What follows a # on each line is a comment, which is ignored by the mysql client; see [Comment Syntax](http://dev.mysql.com/doc/refman/5.7/en/comments.html) for other comment styles.

Check if the table has been created with a [SHOW TABLES](http://dev.mysql.com/doc/refman/5.7/en/show-tables.html) statement:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/32bb80ed-0cd7-4872-844d-91950c55f7e0)

### Use DESCRIBE 

[DESCRIBE](http://dev.mysql.com/doc/refman/5.7/en/explain.html) shows information on all columns of a table:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a771647c-0653-4652-ab9b-eb09e7b39ed7)


### Adding records into a table

Use, for example, an [INSERT...VALUESLinks to an external site.](http://dev.mysql.com/doc/refman/5.7/en/insert.html) statement:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f56d2714-819a-4f5f-b9bb-70b6400fbf17)

See [Literal Values](http://dev.mysql.com/doc/refman/5.7/en/literals.html) for how to write string, date, and other kinds of literals in MySQL.

### Retrieving records from a table.  

Use a [SELECT](http://dev.mysql.com/doc/refman/5.7/en/select.html) statement, and “*” to match all columns:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/76e3281b-aeef-479a-82d4-463628df9b0a)

_To select specific columns and rows by a certain condition using the WHERE clause:_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a9d35c04-7e73-41b6-abe8-52aafc545da6)


Deleting a record from a table 

Use a [DELETE](http://dev.mysql.com/doc/refman/5.7/en/delete.html) statement to delete a record from a table, specifying the criterion for deletion with the WHERE clause:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3e23eb20-3db2-473f-9d97-42b5079dc05f)

_The blue entry was deleted_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/93069fcc-5499-4643-9603-f8da53df8919)

### Adding or deleting a column from a table.  

Use an [ALTER TABLE...ADD](http://dev.mysql.com/doc/refman/5.7/en/alter-table.html) statement to add a column. You can use, for example, an AFTER clause to specify the location of the new column:

````
mysql> ALTER TABLE cats ADD gender CHAR(1) AFTER name;
Query OK, 0 rows affected (0.24 sec)
Records: 0  Duplicates: 0  Warnings: 0
````

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7de62ce8-d851-45d4-86ba-852d1cbc88e6)

* use **DESCRIBE** to check the results

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/14ed5804-46d3-4648-80ca-814b6983fc32)


### [SHOW CREATE TABLE](http://dev.mysql.com/doc/refman/5.7/en/show-create-table.html) 

shows a [CREATE TABLE](http://dev.mysql.com/doc/refman/5.7/en/create-table.html) statement, which provides even more details on the table:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4e15dadb-9b9b-446a-bce0-28710e8f3b7d)

### Alter Table 

Use [ALTER TABLE...DROP](http://dev.mysql.com/doc/refman/5.7/en/alter-table.html) to delete a column:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d9588487-5ee8-4ec1-b9b6-2a8fd5433eef)

* Check to see that it works with **DESCRIBE**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/866be562-d7e9-4acb-92f8-4c35837b0e13)



