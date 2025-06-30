Sources: [SQL Tutorial - FreeCodeCamp Youtube](https://www.youtube.com/watch?v=HXV3zeQKqGY), ChatGPT, my own brain.

SQL is a language used to interact wth relational database management systems.

A relational database management system is a application used to create and manage different databases.

*SQL is spelled like "sequel, or S Q L as you pronounce it. Sequel sounds better for me."

For this learning process we are using MySQL as its one of the populair database management system for beginners

We are learning how to write code to create database, and tables, input and retrieve information and then write queries to get information out of a database.

# Table of Contents
- [What is a database?](#what-is-a-database)
- [What can we do with databases?](#what-can-we-do-with-databases)
- [How to create a database on a computer?](#how-to-create-a-database-on-a-computer)
- [Two types of Databases](#two-types-of-databases)
  - [Relational Databases (SQL)](#relational-databases-sql)
  - [Non-Relational Databases (NoSQL)](#non-relational-databases-nosql)
  - [Relational Databases Example](#relational-databases-example)
    - [Basically...](#basically)
  - [Non-Relational Database Example (noSQL / not just SQL)](#non-relational-database-example-nosql-not-just-sql)
    - [Basically...](#basically)
- [Database Queries](#database-queries)
- [Structured Query Language (SQL)](#structured-query-language-sql)
  - [SQL as a hybrid Language](#sql-as-a-hybrid-language)
- [Queries](#queries)
- [Creating tables](#creating-tables)
  - [Data types allowed in tables](#data-types-allowed-in-tables)
- [Create and connect to a Database](#create-and-connect-to-a-database)
- [Create a table in your Database](#create-a-table-in-your-database)
  - [Add a extra column on the fly? No worries:](#add-a-extra-column-on-the-fly-no-worries)
- [Insert Information In Your Database](#insert-information-in-your-database)
- [Constraints](#constraints)
  - [NOT NULL](#not-null)
  - [UNIQUE](#unique)
  - [DEFAULT](#default)
  - [AUTO_INCREMENT](#auto-increment)
  - [DISTINCT](#distinct)
- [Comparing Operators](#comparing-operators)
- [Update & Delete data](#update-delete-data)
- [More complex queries](#more-complex-queries)
- [IMPORTANT!](#important)
- [Union](#union)
- [Joins](#joins)
  - [Inner Join](#inner-join)
  - [Left Join](#left-join)
  - [Right Join](#right-join)
- [Nested Queries](#nested-queries)
- [On Delete](#on-delete)
  - [ON DELETE SET NULL](#on-delete-set-null)
  - [ON DELETE CASCADE](#on-delete-cascade)
    - [Concluded...](#concluded)
- [Triggers](#triggers)
- [Starter Query File](#starter-query-file)
- [Company Example](#company-example)
  - [Create Company Structure](#create-company-structure)
  - [Populate Company Database](#populate-company-database)
  - [Query Company Database](#query-company-database)
- [SQL Queries](#sql-queries)
- [Company Example](#company-example)
  - [Create Company Structure](#create-company-structure)
  - [Populate Company Database](#populate-company-database)
  - [Query Company Database](#query-company-database)
- [Cheatsheet](#cheatsheet)


# What is a database?
What is a database in general, how is it used, why it used and what different database types exist?

Databases are abbreviated as DB, a database is any collection of related information. Something like a phone book, a shopping list, todo list, your 5 best friends, and facebook user base.

For example, this is information you want to store somewhere.

| Shopping List |
| ------------- |
| Milk          |
| Bread         |
| Coffee        |
The best way to store this is on paper, in your mind, or some notes app. But what if you're dealing with this?

| Name         | Phone Number  |
| ------------ | ------------- |
| Raman        | +31 123456789 |
| Raman 2      | +31 123456789 |
| Raman 3      | +31 123456789 |
| + 1000 items | + 100 items   |
You can't put those 1000 items on paper or on your mind. That's going to be tedious. What if you can use a computer to store all of this?
That is what databases are for. To store all this enormous amounts of information to. 

## What can we do with databases?
Why use a computer to store a database? Because computers are actually great for storing databases. Computers are great at keeping track over large amounts of information.

Lets take for example Amazon.com. They store information such as products, reviews, credit cards, user media etc. Trillion of pieces of information needs to be stored and readily available. 

However, a shopping list, only tracks what consumer products that need to be purchased. This has 10 to 20 pieces of information.
Security is not important for a shopping list BUT Amazon stores Credit cards, Social Securtity addresses, phone numbers, and it needs to be secure.

At Amazon the information is stored on a computer. A shopping list is stored on a piece of paper, or memory. A database doesn't have to be in a PC, but it has different environments. For amazon though, storing it on a PC is handy because trillions of information can be neatly stored, duplicatred, backed up. Basically, computers are great at storing databases.

Why use a database for this?
* Computers are great at handling databases.
* Computers can store trillion pieces of information
* The data can be secured
* Retrieving the information is very easy, if you learn the language.

## How to create a database on a computer?
It can be simple as using a .txt file to store information, excel file etc. But, if you're going to use a database with a application and store huge information, alot of people use special software for that.

That would be called a Database Management Systems (DBMS). It is a special software program that helps creating and maintaining a database. You can manage large amounts of information, it handles security well (only authenticated people can access x data), backups, import, export data, interact with other applications and more.

Lets take amazon for example again, Amazon.com interacts with the DBMS to create, read, update and delete information (Handle CRUD functionality.) Amazon tells the DBMS to do it, usually through API requests.

This is where CRUD kicks in. It means Create Read Update Delete.
It represents the four operations we do in a database.

Create information in the database, new entries
Read information in the database
Update existing information
Delete existing information

These are the four core operations we want the DBMS to perform for us. Any good DBMS can do all four of these things.

## Two types of Databases
There are two types of databases. What are the two types you may ask? Relational and non-Relational. See below.
![Pasted image 20250623100958](https://github.com/user-attachments/assets/a9a6bac6-3d7c-4771-becc-213b800c06aa)

### Relational Databases (SQL)
* Organizes data into one or more table
* Each table has columns and rows.
* A unique key identifies each row (UUID)

A SQL database is by far the most populair type of database. Predefined tables are made to store stuff. A relational database is just like a excel sheet.
### Non-Relational Databases (NoSQL)
Any database that's not a relational database.
* Organized data is anything but a traditional table
* Key-value stores
* Documents (JSON, XML)
* Graphs
* Flexible tables*

### Relational Databases Example
![Pasted image 20250623101036](https://github.com/user-attachments/assets/5e2ada36-7b39-405d-829c-e6dd09b57b16)

These are two examples of tables. There is a student table, and a users table. They are relational, their name is linked to a ID, and tells what major they follow.
If you'd ask SQL, "What Major is ID 3 following?"
He'd say, English. Why? Because the ID uniquely indentifies someone.
For example logging in a website, if you'd asked SQL: 
"I just wrote a username, with a password. Does that username exist? Does that password exist and is that password right?" **They are relational because they depend one each other.**
#### Basically...
Relational Database Management System (RDMS) helps users create and maintain a relational database.
	mySQL, Oracle, postgreSQL, mariaDB etc.

RDMS uses SQL to communicate with RDBMS
Structured Query Language (SQL)
* Uses SQL as language
* Used to perform CRUD operations and does other administrative tasks
* Used to define tables and structures.
* SQL code used on one RDBMS is not always portable to others without slight modifications
### Non-Relational Database Example (noSQL / not just SQL)
![Pasted image 20250623101555](https://github.com/user-attachments/assets/09733e3a-cc72-460d-ab49-c666a9120f5c)
An good example of a Non-relational database could be a text editor on your computer. It stores data which isn't related to each other.
JSON is populair, and stores information non relational. They use graphs too, that is non relational, and key values. We aren't focusing on that this doc.
#### Basically...
Non-Relational Database Management Systems (NRDBMS)
helps users create and maintain a non-relational database
	mongoDB, dynamoDB, apache cassandra, firebase, etc..

There is NO language for interacting with NoSQL databases, they don't use SQL. Mostly they implement their own language.

## Database Queries. 
You're going to be doing this mostly. Queries are request to your RDBMS. 
If a structure of a database becomes more complex, it becomes difficult to get the specific info we want. 
Think of a query like a google search. It can work like that. It's not too hard because it uses English keywords, and if you've written code before than you will likely not have a problem adapting to SQL.

# Concluding what a Database is
* Database is a collection of related information
* Computers are great for storing database
* Database Management Systems (DBMS) make it easy to create, maintain and secure a database.
* DBMS allow you to perform C.R.U.D operations or other administrative tasks
* Two types of databases, relational and non-relational 
* Relational databases use SQL and store data in table with rows and columns
* Non-Relational data store data using other data structure
* Queries is a request that you'd make to the DBMS for specific piece of information in your database.

# Database tables and keys
![Pasted image 20250623104215](https://github.com/user-attachments/assets/1289e6fe-adac-4637-90e0-b9afd3af263a)

This is a example of a student table. There are column names, student id, name and their major. You are storing 3 pieces of information about it. All columns and relational databases are going to have these two things: Columns and rows.
A column would define a single attribute (student_id, name or major) Rows would define a individual entry in the table. It would represent a single student. In a single row you store the studentid, name and major, as entry with actual data.
Whenever you create a table, you want a special column called a primary key.

The primary key uniquely defines a entry in the database. The student_is is the primary key. You can use the student id to separate the rows. For example if you got a student with the same name and major, the student is is always unique. 

Surrogate key is a key that has no mapping in the real world. Say for example when you got customers and name them 100. This refers to just probably a UUID or something. However, say you have a house, and the house id was 20 or something. And you would save that in your database? That is what we call a Natural key.

A Natural key is the same, you can just use a SSN (social security number) to uniquely identify someone. This has meaning and purpose in the real world, mapping in the real world.

Foregin keys is a attribute that you can store on a database table that links you to another table. If you have a employee table and have a foreign key, it stores a primary key from another tablel in your own table.
![Pasted image 20250623105701](https://github.com/user-attachments/assets/73871da2-9b66-4e1c-9ea2-605b06e01f33)

See this as example. The Foreign key branch_id links to another table. It connects the employee to the branch to refer to. The branch, has a mgr_id, and that links it back to the employee.

This is my way of explaining it in my style
Employee: Hey Branch, I got a branch_id from your table in my table
Branch: Oh, why so?
Employee: Well, I got employees right? They work at different branches, different locations. But i have to find a way to make the database show that they are related to the branches. So, I have this cool thing called a Foreign Key! 
Branch: That sounds amazing! How are you going to do that?
Employee: Well first ill do a `CREATE TABLE(`-
Branch: Shush, it is too early to tell the user about SQL commands yet.
Employee: yeah, you're right..

![Pasted image 20250623110055](https://github.com/user-attachments/assets/6934bffb-81fa-4ddd-8771-f77eba6105ca)

You can also make your database more relational by including something to link back with in this relational table.

![Pasted image 20250623110236](https://github.com/user-attachments/assets/605ca7d5-cbe5-4316-9db4-3125601af513)

Do you see this table? This table has two attributes. See, because the id is the same, to identify the supplier you can use a second attribute. We call this a composite key. We use this because the branch id doesn't uniquely identify a row, and the supplier name not as well. That is why you need both to uniquely identify them both.
A composite key can also refer two foreign keys. 

![Pasted image 20250623110752](https://github.com/user-attachments/assets/3d654b8f-cc21-4424-bd77-997ca2293b3b)

Look at this example, they both relate to other tables which makes up a primary key

# SQL Knowledge
SQL Is a language used to interact with RDBMS, SQL is similar to a programming language, it isn't but you can provide instructions to a rdbms.
You can use SQL to get the RDBMS to do these things for you:
	Create, retrieve, update & delete data
	Create & manage databases
	Design & create database tables
	Perform administration tasks (security, user management, import/export etc...
## Structured Query Language (SQL)
SQL implementations vary between systems. Not all relational database management systems follow the SQT standard to a T.
The concepts are the same, but implementation may vary. Every RDBMS implements SQL their own way. They are used slightly differently. Certain instructions might not work on one or other

### SQL as a hybrid Language
Did you know that SQL is a hybrid language? It is 4 types of languages in one.
	Data Query Language (DQL)
		used to query the database for information
		get information that is already stored there
	Data Definition Language (DDL)
		used for defining database schemas
	Data control Language (DCL)
		Used for controlling access to the data in the database
		User & permissions management
	Data Manipulation Language (DML)
		Used for inserting, updating, deleting data from the database.

## Queries
A query is a set of instructions given to the RDBMS (written in SQL) that tells the RDBMS what information you want it to retrieve for you.
ps: you can also use a ORM to write queries beforehand and call them with code statements.
	Tons of data in DB
	Often hidden in complex schema
	Goal is to only get the data you need.
```sql
SELECT employee.name, employee.age
FROM employee
WHERE employee.salary > 30000
```
This selects a employee name and age from the employee table who makes more then 30000 dollars. This is a example from a query.

## Creating tables
To create tables, you must understand what data you can put in a SQL table. 
### Data types allowed in tables
You can put those datatypes in it:
```SQL
INT -- Whole Numbers
DECIMAL(M,N) -- Decimal Numbers - Exact Value
VARCHAR(1) -- String of text of length 1
BLOB -- Binary Large Object, Stores large data
DATE -- 'YY-MM-DD'
TIMESTAMP -- 'YY-MM-DD HH:MM:SS'
```
All of these data types are going to be used in any RDBMS in MySQL too. Specific RDBMS will allow you to use different ones,

**INT**
can't have decimal places after it. Just a number

**DECIMAL**
allows decimal numbers. the (M,N) is going to be in it. Amount of digits you want in it. If you'd put DECIMAL(10,4) then its going to store a decimal with 10 digits, and four after the comma.

**VARCHAR**
Variable Char, store a string of text. You can put a number in it. Tells what length you can put in it. VARCHAR(100) is max characters 100

**BLOB**
Binary Large Object. Structure that can store large amounts of binary data.
Used for images or files. 

**DATE**
Specific date or time, YYYY-MM-DD

**TIMESTAMP**
similair to date. Can record when a item got inserted. More accurate, because HH:MM:SS

These aren't all, but the one MYSQL offers.


# Enough information, let's make our Database!
## Create and connect to a Database
First, make a database by putting this in your SQL running server CLI
`CREATE DATABASE booking;`
Now connect to it.

List your database: `SHOW databases;`
Use that booking Database: `USE booking;`
You're now connected inside your database!

## Create a table in your Database
Syntax for creating a table:
```sql
CREATE TABLE booking (
    id INT,
    guests INT,
    rate INT,
    PRIMARY KEY (id) 
);
```
This makes a table called booking in your database.
Verify it by describing your table.
`DESCRIBE booking;`
Done!
##### Add a extra column on the fly? No worries:
```SQL
/* add a extra column called bookingRating */
ALTER TABLE booking ADD bookingRating DECIMAL(3,2);

/* And get rid of it.. */
ALTER TABLE booking DROP COLUMN bookingRating;

```

## Insert Information In Your Database
Syntax for adding information in your booking
```SQL
INSERT INTO booking(id, guests, rate) VALUES(124, 'TEST123', 421);
INSERT INTO booking(id, guests, rate) VALUES(512, 'TESTT', 320);

/* Wait... make it prettier.. */
INSERT INTO booking (
	id, guests, rate
	) VALUES (
	512, 
	'TESTT',
	320
);
/* Looks cleaner..! */
```
Let print out our bookings, shall we?
```SQL
SELECT * FROM booking;
```
This gives..
```
+------------+--------+------+-----------------+-----------+-----------+--------+-----------+---------------+---------------+  
| id | guests | rate | guestName | userId | guestId | rating | paymentId | paymentMethod | paymentStatus |  
+------------+--------+------+-----------------+-----------+-----------+--------+-----------+---------------+---------------+  
| 1 | NULL | NULL | TEST123 | NULL | NULL | NULL | 13123123 | NULL | Not paid |  
| 2 | NULL | NULL | TESTT | NULL | NULL | NULL | 111112222 | NULL | Not paid |  
| 918124151 | 3 | 320 | Mike Tyson | 1234566 | 12341251 | 0.70 | 1155332 | creditcard | Not paid |  
| 1234567890 | 6 | 420 | Micheal Jackson | 144144144 | 122122122 | 0.57 | 11251251 | klarna | Not paid |  
| 1241242124 | 2 | 500 | Raman | 1231234 | 123123 | 0.85 | 11223344 | ideal | Not paid |  
+------------+--------+------+-----------------+-----------+-----------+--------+-----------+---------------+---------------+
```
atleast for me, because my table id different. But this prints out nicely. Not like this bad example.
## Constraints
#### NOT NULL
```SQL
CREATE TABLE booking (
    id INT ,
    guests INT NOT NULL,
    rate INT,
    PRIMARY KEY (id) 
);
```
What is NOT NULL? Not null tells your database that the guests it not allowed to be NULL/EMPTY. If it is, your program won't put your data in the table, and will give a error and prevent you from putting data in this table.

#### UNIQUE
```SQL
CREATE TABLE booking (
    id INT,
    guests INT,
    rate INT,
    paymentId INT UNIQUE,
    PRIMARY KEY (id)
);
```
What does UNIQUE say? UNIQUE has been applied for the paymentId, that means that every data must have a unique paymentId. If you did this for example:
```sql
INSERT INTO booking(id, guestName, paymentId) VALUES(15, 'TEST123', 13123123);
INSERT INTO booking(id, guestName, paymentId) VALUES(16, 'TESTT', 13123123);

```
see how the paymentId is the same?
***|0|40|10:01:45|INSERT INTO booking(id, guestName, paymentId) VALUES(16, 'TESTT', 13123123)|Error Code: 1062. Duplicate entry '13123123' for key 'booking.paymentId'|0.016 sec|***

This error will be given! Handy constraint for unique values!
> [!Note]
> A Primary Key is a constraint that is NOT NULL and UNIQUE by default.

#### DEFAULT
```SQL
CREATE TABLE booking (
    id INT,
    guests INT,
    rate INT,
    paymentId INT,
    paymentStatus VARCHAR(20) DEFAULT 'Not Paid',
    PRIMARY KEY (id) 
);
```
So, what does DEFAULT do? Default defaults a value to something you write down if the data for this table wasn't given.
```SQL
INSERT INTO booking (
	id, guests, rate, guestName, userId, guestId, rating, paymentId, paymentMethod
    ) VALUES (
	918124151,
    3,
    320,
    'Mike Tyson',
    1234566,
    12341251,
	0.70,
    1155332,
    'creditcard'
);
```
Do you see how this booking query doesn't have the paymentStatus? This is all extra info not written down, but this isn't assigned with a paymentStatus. So, SQL will default it to your query, which is for this case "Not Paid".

#### AUTO_INCREMENT
```SQL
CREATE TABLE booking (
    id INT AUTO_INCREMENT,
    guests INT,
    rate INT,
    paymentId INT,
    PRIMARY KEY (id) 
);
```
Do you see that this table has a AUTO_INCREMENT constraint assigned to it?
What it does, if that if a value isn't assigned to a auto_increment table, it will automatically go from given value, and go higher.

That means that those two items which miss a id...
```sql
INSERT INTO booking(guestName, paymentId) VALUES('TEST123', 13123123);
INSERT INTO booking(guestName, paymentId) VALUES('TESTT', 131423123);
```
Will in fact NOT give a error. Instead, it will give the first one ID 1, and the second one ID 2, and so on...
#### DISTINCT
```SQL
SELECT DISTINCT super_id
from employee;
```
Say you have these super id's
```sql
|100|100|100|102|102|102|106|106|
```
And you want to know how much unique super id's there are...
Run that command and you'll get..
```SQL
|100|102|106|
```
sick!
## Comparing Operators.
```cpp
=, // equals
<>, // not equals
>, // greater than
<, // less than
>=, // greater than or equal
<=, // less than or equal
AND, // and
OR, // or
```


## Update & Delete data
You can update data by using this statement: ***UPDATE***
It works like this in practice:
```SQL
/* update data for specific values */
UPDATE booking
SET paymentMethod = 'creditcard'
WHERE paymentMethod = 'klarna'; /* take as example klarna gets discontinued.. */
```
This piece of code updates the booking table to replace all items with a creditcard where for example Klarna was used before.

```SQL
UPDATE booking
SET id = 100, paymentId = 100 /* DO NOT use this if you used AUTO_INCREMENT. If your database crashes, goodluck. */
WHERE id = 1 OR guestName = 'TEST123';
```
You can also combine them to add extra layers by adding a WHERE ... AND/OR..

And if you really, really just want to update everything in a table. Well, do so by doing this:
```SQL
UPDATE booking
SET paymentStatus = 'Still unpaid';
```

DELETE a table by "Dropping" it.
```SQL
DROP TABLE booking
```

You can delete data by using this statement: ***DELETE***
```SQL
DELETE FROM booking
WHERE paymentId = 100 AND guestName = 'TEST123'; /* EXAMPLE: PaymentId 100 was a fraud.*/ 
```

## More complex queries
```SQL
SELECT * FROM booking
WHERE rating >= 0.80 AND paymentStatus = 'Still unpaid'; /* Print the happy customers who didn't pay */
```
You can use other operators to significatly marshmellow your queries.

```SQL
SELECT booking.id, booking.guestName, booking.paymentId, booking.paymentMethod, booking.paymentStatus
FROM booking
ORDER BY booking.id, paymentMethod ASC --DESC
LIMIT 2;
```
You can limit the amount of results you would get, and also be able to order by a value, ascending or descending

Here is a example of a quite complex query.
```SQL
-- Filter bookings with more than 6 guests, give their ID and see if they haven't paid yet. Also only the first one.
-- Filter out Micheal Jackson. (RIP GOAT)
SELECT booking.id, booking.guestName, booking.guests, booking.paymentStatus
FROM booking
WHERE booking.guests >= 6 
	AND booking.paymentStatus = 'Still unpaid' 
    AND booking.guestName <> 'Micheal Jackson' 
    AND booking.paymentMethod IN ('offered_twitter', 'cash')
ORDER BY booking.id
LIMIT 1;
```
What this says, is to find for a user who has more than 6 bookings, who didn't paid, is named micheal jackson, and paid by offering twitter or cash.
## IMPORTANT!
From this part on, the CompanyDatabase examples will be used. They will be linked ***HERE (FIXME).*** If you want to work with this documentation, replicate the schema's by using the following SQL file.
## Union
UNION combines the data from two SELECT statements
Rules: Same number of columns in both statement, similair datatype.
```SQL
SELECT client_name, branch_id
FROM client
UNION
SELECT supplier_name, branch_id
FROM branch_supplier;
```
The only thing what this does, is queries the client_name and branch_id from the client table, and queries the supplier_name and branch_id, and squeezes them in one by saying UNION.
```SQL
| client_name | branch_id |  
+---------------------+-----------+  
| Dunmore Highschool | NULL |  
| Lackawana Country | NULL |  
| FedEx | 3 |  
| John Daly Law, LLC | 3 |  
| Scranton Whitepages | NULL |  
| Times Newspaper | 3 |  
| FedEx | NULL |  
| Hammer Mill | 3 |  
| Patriot Paper | 3 |  
| Stamford Lables | 3 |  
| Uni-ball | 3 |  
+---------------------+-----------+
```
This would be your response.
## Joins
![Pasted image 20250625105357](https://github.com/user-attachments/assets/45707892-3164-45e5-ac6f-5464260613e2)

#### Inner Join
```SQL
-- Find all branches and the names off their managers
SELECT employee.emp_id, employee.first_name, branch.branch_name
FROM employee
JOIN branch
ON employee.emp_id = branch.mgr_id
```
#### Left Join
```SQL
-- Find all branches and the names off their managers
SELECT employee.emp_id, employee.first_name, branch.branch_name
FROM employee
LEFT JOIN branch
ON employee.emp_id = branch.mgr_id
```
#### Right Join
```SQL
SELECT employee.emp_id, employee.first_name, branch.branch_name
FROM employee
RIGHT JOIN branch
ON employee.emp_id = branch.mgr_id
```

## Nested Queries
A nested query is a query where you use multiple select statements
Lets take this with a example. Say you want to the ***Names*** of the employees who sold over **30.000*** to a single client right? How would you do that? 
You can nest queries with each other this way to achieve this.
```SQL
SELECT employee.first_name, employee.last_name
FROM employee
WHERE employee.emp_id IN (
	SELECT works_with.emp_id 
	FROM works_with
	WHERE works_with.total_sales > 30000
);
```
The IN tells it to fist run a query to find a employee id which made more then 30.000 sales, and than you do a query based on the query.
Here is one more example.
```SQL
-- Find all clients who are handled by the branch
-- that Micheal Scott manages
-- Assume you know Micheal's ID
SELECT client.client_name
FROM client
WHERE client.branch_id = (
	SELECT branch.branch_id
	FROM branch
	WHERE branch.mgr_id = 102
    LIMIT 1
);
```

## On Delete
If you were to delete a employee from a table, who has a foreign key defined. In the Database example, if we were to delete employee 102, which is a supervisor (refer to the Branch table which explains that emp_id 102 is a manager), what will happen with the manager id?

![Pasted image 20250625110223](https://github.com/user-attachments/assets/2e7df660-2f1f-418a-852a-dfae75d0abdd)
![Pasted image 20250625110312](https://github.com/user-attachments/assets/4694733c-af59-4898-8f46-08f41b4f9546)

As seen on the picture above, employee 102 is a manager of a branch. His mgr_id referred to the whole table? What would happen? How do you handle this situation?
There are two things you can do to prepare for this situation.
### ON DELETE SET NULL
If you delete one of the employees who is a manager (102), the mgr_id will be null.
![Pasted image 20250625110825](https://github.com/user-attachments/assets/6e8e7989-e70c-40bf-9ab7-fd0dc486a761)

Eventually, branch 2's mgr_id will be null.

![Pasted image 20250625110939](https://github.com/user-attachments/assets/cdab1f27-15ef-447c-9f05-71587958a390)

The employee table will also not reference the super_id anymore.
### ON DELETE CASCADE
```SQL
mysql> select * from branch;  
+-----------+-------------+--------+----------------+  
| branch_id | branch_name | mgr_id | mgr_start_date |  
+-----------+-------------+--------+----------------+  
| 1 | Corporate | 100 | 2006-02-09 |  
| 2 | Scranton | NULL | 1992-04-06 |  
| 3 | Stamford | 106 | 1998-02-13 |  
+-----------+-------------+--------+----------------+  
4 rows in set (0.00 sec)
  
mysql> select * from branch_supplier;  
+-----------+---------------------+------------------+  
| branch_id | supplier_name | supply_type |  
+-----------+---------------------+------------------+  
| 2 | Hammer Mill | Paper |  
| 2 | J.T. Forms & Labels | Custom Forms |  
| 2 | Uni-ball | Writing Utensils |  
| 3 | Hammer Mill | Paper |  
| 3 | Patriot Paper | Paper |  
| 3 | Stamford Lables | Custom Forms |  
| 3 | Uni-ball | Writing Utensils |  
+-----------+---------------------+------------------+  
7 rows in set (0.00 sec)
```
For this example, I'm using the branch and branch supplier table. What if, say, you delete the branch id 2? The branch_supplier uses the branch_id and supplier_name as primary key, remember?
`DELETE FROM branch WHERE branch_id = 2;`
```SQL
mysql> SELECT * from branch;  
+-----------+-------------+--------+----------------+  
| branch_id | branch_name | mgr_id | mgr_start_date |  
+-----------+-------------+--------+----------------+  
| 1 | Corporate | 100 | 2006-02-09 |  
| 3 | Stamford | 106 | 1998-02-13 |  
+-----------+-------------+--------+----------------+  
2 rows in set (0.00 sec)

mysql> SELECT * from branch_supplier;  
+-----------+-----------------+------------------+  
| branch_id | supplier_name | supply_type |  
+-----------+-----------------+------------------+  
| 3 | Hammer Mill | Paper |  
| 3 | Patriot Paper | Paper |  
| 3 | Stamford Lables | Custom Forms |  
| 3 | Uni-ball | Writing Utensils |  
+-----------+-----------------+------------------+  
4 rows in set (0.00 sec)
```
Because **branch_id 2** was deleted, all other entries in the database cross referencing or having a relation (***Having a Foreign Key***) is deleted as well.

#### Concluded...
If you make a table, and enter ON DELETE SET NULL, every other table having a foreign key related to that will be set to **NULL**

If you make a table, and enter ON DELETE CASCADE, every other table having a foreign key related to that, their rows will be **DELETED.**

Its a best practise to set items NULL whenever they are not a PRIMARY KEY as a FOREIGN KEY, because if your table includes a primary_key that will be set to null... that isn't a wise idea.
Its better to use CASCADE, to just delete the entire row, to avoid database conflicts, and item's without a primary key.

Which approach you have to take is something you have to decide while designing your database.

## Triggers
A trigger is a block of SQL code which you can write which will define a certain action that should happen when a certain operation gets performed on the database. 
You can write a trigger when a entry for example is added in a particiulair table in the database. 

> [!IMPORTANT ]
> Before writing your triggers, make sure to write the following.
> `DELIMITER $$` before inserting your command, and `DELIMITER ;` after. This is
> because triggers have references to a semi colon for ending sentences, and 
> if you were to not type it, your trigger would be finished writing while it isn't
> This is also why you have to write your triggers in the CLI.

A trigger is exactly what it sounds like. If for example, you were to perform a action, there will be a automated response. This can be really handed if used well to perform actions, and improve your workflow.
Below will be examples of triggers, but first you need to make a test trigger table to actually let it perform its triggers.
`CREATE TABLE trigger_test (message VARCHAR(100));`

Now lets look at some examples for triggers.
***Scenario: Before a item is inserted into the employee table, let the other table know about this***
```SQL
DELIMITER $$
CREATE
	TRIGGER my_trigger BEFORE INSERT
	ON employee
	FOR EACH ROW BEGIN
		INSERT INTO trigger_test VALUES ('This is a new employee');
	END $$
DELIMITER ;
```
Now every time you would make a employee, it will add a item to your trigger_test saying this is a new employee.

***Scenario: When a user gets inserted in the employee table, send his username in the trigger_test table.***
```SQL
DELIMITER $$
CREATE 
	TRIGGER my_triggerTwo BEFORE INSERT
    ON employee
    FOR EACH ROW BEGIN
		INSERT INTO trigger_test VALUES(NEW.first_name);
	END$$
DELIMITER ;
```
Now that every time when you make a employee, it will add a item to your trigger_test, with the employee's first name.

***Scenario: When a user gets inserted in the employee table, find out if hes either male or female. If none, put other.***
```sql
DELIMITER $$
CREATE
	TRIGGER my_trigger3 BEFORE INSERT -- BEFORE DELETE/AFTER DELETE
	ON employee
	FOR EACH ROW BEGIN
		IF NEW.sex = 'M' THEN
			INSERT INTO trigger_test VALUES('Added a male employee');
		ELSEIF NEW.sex = 'F' THEN
			INSERT INTO trigger_test VALUES('Added a female employee');
		ELSE 
			INSERT INTO trigger_test VALUES('Added other employee');
		END IF;
	END $$
DELIMITER ;
```
Now that every time when you make a employee, it will add a item to your trigger_test based on the employee you add his gender. If he is a male, or she is a female, or it is something else, that will be saved.

Now, since you made those triggers, here is the code for adding a employee!
```SQL
INSERT INTO employee  
VALUES(109, 'Oscar', 'Martinez', '1968-02-19', 'M', 69000, 106, 3);
```
And, after choosing one of the triggers, or multiple, print the table out and see if your triggers worked.
`SELECT * FROM trigger_test`

See the result in working? Now you can drop it, and get rid of them, and continue with the next one.
```SQL
DROP TRIGGER my_trigger;
```

# ERD Diagrams
A entity relationship diagram expresses the logical design of a database in a visual way.
If you made a flowchart, class diagram or sequence diagram before, this is going to be pretty similar.
## The Crows Foot Notation

![Pasted image 20250626103012](https://github.com/user-attachments/assets/5aa9326a-e5fe-4a97-abc1-cd968ca9687d)

 You can use the Crows Foot Notation to make your diagram.
 The best way to learn this is by doing it yourself. I recommend using lucid.app for this. It is really interesting.

![Aurora DSQL ERD Diagram 1](https://github.com/user-attachments/assets/f5c5b1e2-17b8-443b-ab6c-cf4079d784ae)
 
Hereby a example of a ERD Diagram in crow's foot notation.

The crow foot defines the relationship with the booking from the property:
`property >O--- booking`
*The property can have zero, or many bookings.*
This makes sense right? Because a property can have zero bookings, twenty bookings, ten bookings, basically multiple. You only need to define if its one, or many. No specific amount after tw


The other way around, the booking defines the relationship with the property from the booking:
`booking -||--- property`
*The booking can only have one property.*
That makes sense too right? A booking is referred to a property_id, and that can't have multiple.

Hereby more examples:
```JS
/ booking -||--- payment
// The booking can only have one payment only.

/ payment -||---- booking
// There is only one payment for a booking. 
// There can be scenarios when Klarna is used or a late payment, but that is handled well for the scenario.
------

/ property -||---- user
// A property can only be associated with one user.
// Wait, i just had a really good idea, what if we were able to host a property with multiple hosts? Actually, nevermind. That is a terrible ieea.

/ user >O---- property
// A user can have zero, one or multiple properties

```
This way, you can visually describe your diagram, and make other people understand your ER diagram. Good luck! ᕦ(ò_óˇ)ᕤ
# SQL Queries
## Starter Query File
```SQL
/* CONNECT TO A DB */
SHOW databases;
USE test;

/*CREATING A TABLE*/
DROP TABLE booking;

CREATE TABLE booking (
    id INT AUTO_INCREMENT, /* CONSTRAINT */
    guests INT,
    rate INT,
    guestName VARCHAR(25),
    userId INT UNIQUE, /* CONSTRAINT */
    guestId INT UNIQUE, /* CONSTRAINT */
    rating DECIMAL(2,2),
	paymentId INT UNIQUE, /* CONSTRAINT */
    paymentMethod VARCHAR(16),
    paymentStatus VARCHAR(12) DEFAULT 'Not paid',
    PRIMARY KEY (id) /* a primary key is NOT NULL and UNIQUE by default */
);

DESCRIBE booking;

/* ADD COLUMN ON THE FLY */
ALTER TABLE booking ADD test DECIMAL(3,2);

ALTER TABLE booking DROP COLUMN test;

/*INSERT DATA*/
INSERT INTO booking(guestName, paymentId) VALUES('TEST123', 13123123);
INSERT INTO booking(guestName, paymentId) VALUES('TESTT', 111112222);
INSERT INTO booking (
	id, guests, rate, guestName, userId, guestId, rating, paymentId, paymentMethod
    ) VALUES (
	1241242124,
    2,
    500,
    'Raman',
    1231234,
    123123,
	0.85,
    11223344,
    'ideal'
);
INSERT INTO booking (
	id, guests, rate, guestName, userId, guestId, rating, paymentId, paymentMethod
    ) VALUES (
	918124151,
    3,
    320,
    'Mike Tyson',
    1234566,
    12341251,
	0.70,
    1155332,
    'creditcard'
);

INSERT INTO booking (
	id, guests, rate, guestName, userId, guestId, rating, paymentId, paymentMethod
    ) VALUES (
	1234567890,
    6,
    420,
    'Micheal Jackson',
    144144144,
    122122122,
    0.57,
    11251251,
    'klarna'
);
INSERT INTO booking (
	id, guests, rate, guestName, userId, guestId, rating, paymentId, paymentMethod
    ) VALUES (
	12541254,
    6,
    420,
    'Kendrick Lamar',
    11246,
    182636,
    0.90,
    153247616,
    'cash'
);
INSERT INTO booking (
	id, guests, rate, guestName, userId, guestId, rating, paymentId, paymentMethod
    ) VALUES (
	935426,
    2,
	4680,
    'Bill Gates',
    64823,
    1264647,
    0.95,
    3162481,
    'bitcoin'
);
INSERT INTO booking (
	id, guests, rate, guestName, userId, guestId, rating, paymentId, paymentMethod
    ) VALUES (
	15125125,
    12,
	198512,
    'Elon Musk',
    12512634,
    27347234,
    0.20,
    000000000,
    'offered_twitter'
);

/* update data for specific values */
UPDATE booking
SET paymentMethod = 'creditcard'
WHERE paymentMethod = 'klarna'; /* take as example klarna gets discontinued.. */

UPDATE booking
SET id = 100, paymentId = 100 /* DO NOT use this if you used AUTO_INCREMENT. If your database crashes, goodluck. */
WHERE id = 1 OR guestName = 'TEST123';

UPDATE booking
SET paymentStatus = 'Still unpaid';

/* DELETE DATA */

DELETE FROM booking
WHERE paymentId = 100 AND guestName = 'TEST123'; /* EXAMPLE: PaymentId 100 was a fraud.*/ 

/* PRINT DATA */
SELECT * FROM booking;

/* BASIC QUERIES */

SELECT * FROM booking
WHERE rating >= 0.80 AND paymentStatus = 'Still unpaid'; /* Print the happy customers who didn't pay */
	
SELECT booking.id, booking.guestName, booking.paymentId, booking.paymentMethod, booking.paymentStatus
FROM booking
ORDER BY booking.id, paymentMethod ASC
LIMIT 2;

-- Filter bookings with more than 6 guests, give their ID and see if they haven't paid yet. Also only the first one.
-- Filter out Micheal Jackson. (RIP GOAT)
SELECT booking.id, booking.guestName, booking.guests, booking.paymentStatus
FROM booking
WHERE booking.guests >= 6 
	AND booking.paymentStatus = 'Still unpaid' 
    AND booking.guestName <> 'Micheal Jackson' 
    AND booking.paymentMethod IN ('offered_twitter', 'cash')
ORDER BY booking.id
LIMIT 1;

```
## Company Example
First create the company structure, and assign data to it. Then you can run queries as much as you like. You only have to run the structure and populating process once.
### Create Company Structure
```SQL
/* ensure test database is empty before starting */
-- DROP DATABASE companydatabase;
-- CREATE DATABASE companydatabase;
-- USE companydatabase;
CREATE TABLE employee (
emp_id INT PRIMARY KEY,
first_name VARCHAR(40),
last_name VARCHAR(40),
birth_day DATE,
sex VARCHAR(1),
salary INT,
super_id INT,
branch_id INT
);

CREATE TABLE branch (
branch_id INT PRIMARY KEY,
branch_name VARCHAR(40),
mgr_id INT,
mgr_start_date DATE,
FOREIGN KEY(mgr_id) REFERENCES employee(emp_id) ON DELETE SET NULL
);

ALTER TABLE employee
ADD FOREIGN KEY(branch_id)
REFERENCES branch(branch_id)
ON DELETE SET NULL;

ALTER TABLE employee
ADD FOREIGN KEY(super_id)
REFERENCES employee(emp_id)
ON DELETE SET NULL;

CREATE TABLE client (
client_id INT PRIMARY KEY,
client_name VARCHAR(40),
branch_id INT,
FOREIGN KEY(branch_id) REFERENCES branch(branch_id) ON DELETE SET NULL
);

CREATE TABLE works_with (
  emp_id INT,
  client_id INT,
  total_sales INT,
  PRIMARY KEY(emp_id, client_id),
  FOREIGN KEY(emp_id) REFERENCES employee(emp_id) ON DELETE CASCADE,
  FOREIGN KEY(client_id) REFERENCES client(client_id) ON DELETE CASCADE
);

CREATE TABLE branch_supplier (
branch_id INT,
supplier_name VARCHAR(40),
supply_type VARCHAR(40),
PRIMARY KEY(branch_id, supplier_name),
FOREIGN KEY(branch_id) REFERENCES branch(branch_id) ON DELETE CASCADE
);
```

### Populate Company Database
```SQL
USE companydatabase;
-- Corporate
INSERT INTO employee VALUES(100, 'David', 'Wallace', '1967-11-17', 'M', 250000, NULL, NULL);

INSERT INTO branch VALUES(1, 'Corporate', 100, '2006-02-09');

UPDATE employee
SET branch_id = 1
WHERE emp_id = 100;

INSERT INTO employee VALUES(101, 'Jan', 'Levinson', '1961-05-11', 'F', 110000, 100, 1);

-- Scranton
INSERT INTO employee VALUES(102, 'Michael', 'Scott', '1964-03-15', 'M', 75000, 100, NULL);

INSERT INTO branch VALUES(2, 'Scranton', 102, '1992-04-06');

UPDATE employee
SET branch_id = 2
WHERE emp_id = 102;

INSERT INTO employee VALUES(103, 'Angela', 'Martin', '1971-06-25', 'F', 63000, 102, 2);
INSERT INTO employee VALUES(104, 'Kelly', 'Kapoor', '1980-02-05', 'F', 55000, 102, 2);
 
-- Stamford
INSERT INTO employee VALUES(106, 'Josh', 'Porter', '1969-09-05', 'M', 78000, 100, NULL);

INSERT INTO branch VALUES(3, 'Stamford', 106, '1998-02-13');

UPDATE employee
SET branch_id = 3
WHERE emp_id = 106;

INSERT INTO employee VALUES(107, 'Andy', 'Bernard', '1973-07-22', 'M', 65000, 106, 3);
INSERT INTO employee VALUES(108, 'Jim', 'Halpert', '1978-10-01', 'M', 71000, 106, 3);


-- BRANCH SUPPLIER
INSERT INTO branch_supplier VALUES(2, 'Hammer Mill', 'Paper');
INSERT INTO branch_supplier VALUES(2, 'Uni-ball', 'Writing Utensils');
INSERT INTO branch_supplier VALUES(3, 'Patriot Paper', 'Paper');
INSERT INTO branch_supplier VALUES(2, 'J.T. Forms & Labels', 'Custom Forms');
INSERT INTO branch_supplier VALUES(3, 'Uni-ball', 'Writing Utensils');
INSERT INTO branch_supplier VALUES(3, 'Hammer Mill', 'Paper');
INSERT INTO branch_supplier VALUES(3, 'Stamford Lables', 'Custom Forms');

-- CLIENT
INSERT INTO client VALUES(400, 'Dunmore Highschool', 2);
INSERT INTO client VALUES(401, 'Lackawana Country', 2);
INSERT INTO client VALUES(402, 'FedEx', 3);
INSERT INTO client VALUES(403, 'John Daly Law, LLC', 3);
INSERT INTO client VALUES(404, 'Scranton Whitepages', 2);
INSERT INTO client VALUES(405, 'Times Newspaper', 3);
INSERT INTO client VALUES(406, 'FedEx', 2);

-- WORKS_WITH
INSERT INTO works_with VALUES(105, 400, 55000);
INSERT INTO works_with VALUES(102, 401, 267000);
INSERT INTO works_with VALUES(108, 402, 22500);
INSERT INTO works_with VALUES(107, 403, 5000);
INSERT INTO works_with VALUES(108, 403, 12000);
INSERT INTO works_with VALUES(105, 404, 33000);
INSERT INTO works_with VALUES(107, 405, 26000);
INSERT INTO works_with VALUES(102, 406, 15000);
INSERT INTO works_with VALUES(105, 406, 130000);
```
### Query Company Database
```SQL
USE companydatabase;

/* Display All Tables */
SELECT * FROM companydatabase.branch;
SELECT * FROM companydatabase.branch_supplier;
SELECT * FROM companydatabase.client;
SELECT * FROM companydatabase.employee;
SELECT * FROM companydatabase.works_with;
 
 /* Basic SQL queries Tasks */
 
 -- Find all employees
 SELECT * 
 FROM companydatabase.employee;

-- Find all clients
SELECT * FROM companydatabase.client;

-- Find all employees ordered by salary
SELECT * 
FROM employee
ORDER BY salary DESC;

-- Find all employees ordered by sex then name
SELECT * 
FROM employee
ORDER BY sex, first_name, last_name;

-- Find the first 5 employees in the table
SELECT * 
FROM employee
ORDER BY emp_id
LIMIT 5;

-- Find the first and last names of all employees
SELECT first_name AS forename, last_name AS surname /* AS tells sql to name it something else for your result*/
FROM employee;

-- Find out all the different branch id's
SELECT DISTINCT branch_id
from employee;

-- Find the number of employees
SELECT COUNT(emp_id)
from employee;

-- Find the number of female employees born after 1970
SELECT COUNT(emp_id)
FROM employee
WHERE birth_day > '1971-01-01'
AND sex = 'F';

-- Find the average of all employee's salaries
SELECT AVG(salary)
FROM employee
WHERE sex = 'M';

-- Find the sum of all employee's salaries
SELECT SUM(salary)
from employee;

-- Find out how many males and females there are
SELECT COUNT(sex), sex
FROM employee
GROUP BY sex;

-- Find the total sales of each salesman
SELECT SUM(total_sales), emp_id as employeeID
FROM works_with
GROUP BY emp_id;

SELECT SUM(total_sales), client_id 
FROM works_with
GROUP BY client_id;

/* Wildcards */

-- Find any client's who are an LLC 
SELECT *
FROM CLIENT
WHERE client_name LIKE '%LLC';

-- Find any branch suppliers who are in the label business
SELECT *
FROM branch_supplier
WHERE supplier_name LIKE '%Label%';

-- Find any employee born in October
SELECT * 
FROM employee
WHERE birth_day LIKE '____-10%';

-- Find any clients who are schools
SELECT *
FROM client
WHERE client_name LIKE '%school%';

/* UNIONS */
-- Find a list of employee and branch names
SELECT first_name
FROM employee
UNION
SELECT branch_name
FROM branch
UNION
SELECT client_name
FROM client;

-- Find a list of all clients & branch suppliers name
-- Union just combines two tables
SELECT client_name, branch_id
FROM client
UNION
SELECT supplier_name, branch_id
FROM branch_supplier;

-- Find names of all employees who have
-- sold over 30.000 to a single client 
SELECT employee.first_name, employee.last_name
FROM employee
WHERE employee.emp_id IN (
	SELECT works_with.emp_id 
	FROM works_with
	WHERE works_with.total_sales > 30000
);

-- Find all clients who are handled by the branch
-- that Micheal Scott manages
-- Assume you know Micheal's ID
SELECT client.client_name
FROM client
WHERE client.branch_id = (
	SELECT branch.branch_id
	FROM branch
	WHERE branch.mgr_id = 102
    LIMIT 1
);

/* ON DELETE EXAMPLE 
   EXAMPLE IS USING THE branch TABLE, use this code
   remove or bring back the table to experiment with */
DROP TABLE branch;
CREATE TABLE branch (
branch_id INT PRIMARY KEY,
branch_name VARCHAR(40),
mgr_id INT,
mgr_start_date DATE,
FOREIGN KEY(mgr_id) REFERENCES employee(emp_id) ON DELETE CASCADE -- ON DELETE CASCADE/ON DELETE SET NULL
);

DELETE FROM branch
WHERE branch_id = 2;

SELECT * from branch;
SELECT * from branch_supplier;
SELECT * from employee;

-- TRIGGERS example
CREATE TABLE trigger_test (
	message VARCHAR(100)
);

-- Before a item is inserted in the employee table
-- Create a row and add a value with This is a new employee
DELIMITER $$
CREATE
	TRIGGER my_trigger BEFORE INSERT
	ON employee
	FOR EACH ROW BEGIN
		INSERT INTO trigger_test VALUES ('This is a new employee');
	END $$
DELIMITER ;

-- When a user gets inserted in the employee table
-- Input his username in the trigger_test table
DELIMITER $$
CREATE 
	TRIGGER my_triggerTwo BEFORE INSERT
    ON employee
    FOR EACH ROW BEGIN
		INSERT INTO trigger_test VALUES(NEW.first_name);
	END$$
DELIMITER ;

DELIMITER $$
CREATE
	TRIGGER my_trigger3 BEFORE INSERT -- BEFORE DELETE/AFTER DELETE
	ON employee
	FOR EACH ROW BEGIN
		IF NEW.sex = 'M' THEN
			INSERT INTO trigger_test VALUES('Added a male employee');
		ELSEIF NEW.sex = 'F' THEN
			INSERT INTO trigger_test VALUES('Added a female employee');
		ELSE 
			INSERT INTO trigger_test VALUES('Added other employee');
		END IF;
	END $$
DELIMITER ;

DROP TRIGGER my_trigger;
DROP TRIGGER my_triggerTwo;
DROP TRIGGER my_trigger3;
```

# Cheatsheet
![Pasted image 20250625134925](https://github.com/user-attachments/assets/c24d884a-bda7-4f5c-9518-0860acf46258)
![Pasted image 20250625134932](https://github.com/user-attachments/assets/0730b908-1eda-4df0-ac86-037131ffb620)
![Pasted image 20250625134936](https://github.com/user-attachments/assets/e2bf5da1-6216-4648-8aa9-842637a6d96d)

