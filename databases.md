see last day for interview qs
-- Your code here!
CREATE DATABASE EXAMPLE;
SHOW DATABASES;
CREATE TABLE EXAMPLE_1(

FIRSTNAME VARCHAR(20),
LASTNAME VARCHAR(20),
ADDRESS VARCHAR(20),
CITY VARCHAR(20),
AGE INT);
DESCRIBE EXAMPLE_1;
INSERT INTO EXAMPLE_1 VALUES(
"MICKEY",
"MOUSE",
"123 FANTASYWAY",
"ANAHESM",
73);
INSERT INTO EXAMPLE_1 VALUES(
"BAT",
"MAN",
"321 CRAVENAVE",
"GOTHAM",
54);


INSERT INTO EXAMPLE_1 VALUES(
"WONDER",
"WOMEN",
"987 TRUTHWAY",
"PARADI",
 39);
INSERT INTO EXAMPLE_1 VALUES(
"DONALD",
"DUCK",
"555 QUACKSTREET",
"MALLARD",
65);

mysql> CREATE TABLE EXAMPLE_4(A INT ,B DECIMAL(4,2),C VARCHAR(10),D DATE);
Query OK, 0 rows affected (5.29 sec)

mysql> INSERT INTO EXAMPLE_4 VALUES(1,25.25,"APPLE","2020-09-03");
Query OK, 1 row affected (0.49 sec)

mysql> INSERT INTO EXAMPLE_4 VALUES(2,25.50,"KIWI","2020-09-04");
Query OK, 1 row affected (0.17 sec)

mysql> INSERT INTO EXAMPLE_4 VALUES(3,25.30,"MANGO","2020-09-05");
Query OK, 1 row affected (0.09 sec)

mysql> INSERT INTO EXAMPLE_4 VALUES(4,25.45,"BANANA","2020-09-06");
Query OK, 1 row affected (0.24 sec)

mysql> SELECT * FROM EXAMPLE_4;
+------+-------+--------+------------+
| A    | B     | C      | D          |
+------+-------+--------+------------+
|    1 | 25.25 | APPLE  | 2020-09-03 |
|    2 | 25.50 | KIWI   | 2020-09-04 |
|    3 | 25.30 | MANGO  | 2020-09-05 |
|    4 | 25.45 | BANANA | 2020-09-06 |
+------+-------+--------+------------+
4 rows in set (0.04 sec)

mysql> show tables;
+-------------------+
| Tables_in_example |
+-------------------+
| example_1         |
| example_2         |
| example_4         |
+-------------------+
3 rows in set (1.17 sec)

mysql> CREATE TABLE EXAMPLE_4(A INT PRIMARY KEY ,B DECIMAL(4,2),C VARCHAR(10),D DATE);
ERROR 1050 (42S01): Table 'example_4' already exists
mysql> DESCRIBE EXAMPLE_4;
+-------+--------------+------+-----+---------+-------+
| Field | Type         | Null | Key | Default | Extra |
+-------+--------------+------+-----+---------+-------+
| A     | int          | YES  |     | NULL    |       |
| B     | decimal(4,2) | YES  |     | NULL    |       |
| C     | varchar(10)  | YES  |     | NULL    |       |
| D     | date         | YES  |     | NULL    |       |
+-------+--------------+------+-----+---------+-------+
4 rows in set (0.44 sec)

mysql> ALTER TABLE EXAMPLE_4 ADD MARKS INT;
Query OK, 0 rows affected (2.58 sec)
Records: 0  Duplicates: 0  Warnings: 0

mysql> DESCRIBE EXAMPLE_4;
+-------+--------------+------+-----+---------+-------+
| Field | Type         | Null | Key | Default | Extra |
+-------+--------------+------+-----+---------+-------+
| A     | int          | YES  |     | NULL    |       |
| B     | decimal(4,2) | YES  |     | NULL    |       |
| C     | varchar(10)  | YES  |     | NULL    |       |
| D     | date         | YES  |     | NULL    |       |
| MARKS | int          | YES  |     | NULL    |       |
+-------+--------------+------+-----+---------+-------+
5 rows in set (0.08 sec)

mysql> ALTER TABLE EXAMPLE_4 DROP B;
Query OK, 0 rows affected (1.89 sec)
Records: 0  Duplicates: 0  Warnings: 0

mysql> DESCRIBE EXAMPLE_4;
+-------+-------------+------+-----+---------+-------+
| Field | Type        | Null | Key | Default | Extra |
+-------+-------------+------+-----+---------+-------+
| A     | int         | YES  |     | NULL    |       |
| C     | varchar(10) | YES  |     | NULL    |       |
| D     | date        | YES  |     | NULL    |       |
| MARKS | int         | YES  |     | NULL    |       |
+-------+-------------+------+-----+---------+-------+
4 rows in set (0.00 sec)

mysql> UPDATE EXAMPLE_4
    -> SET C="ORANGE"
    -> WHERE A=4;
Query OK, 1 row affected (0.12 sec)
Rows matched: 1  Changed: 1  Warnings: 0

mysql> SELECT * FROM EXAMPLE_4;
+------+--------+------------+-------+
| A    | C      | D          | MARKS |
+------+--------+------------+-------+
|    1 | APPLE  | 2020-09-03 |  NULL |
|    2 | KIWI   | 2020-09-04 |  NULL |
|    3 | MANGO  | 2020-09-05 |  NULL |
|    4 | ORANGE | 2020-09-06 |  NULL |
+------+--------+------------+-------+
and or > < between ALTER TABLE EXAMPLE_4 ADD MARKS INT;

mysql> SELECT CITY FROM EXAMPLE_1
    -> ORDER BY FIRSTNAME;
+---------+
| CITY    |
+---------+
| GOTHAM  |
| GOTHAM  |
| GOTHAM  |
| GOTHAM  |
| GOTHAM  |
| GOTHAM  |
| GOTHAM  |
| MALLARD |
| MALLARD |
| MALLARD |
| ANAHESM |
| ANAHESM |
| ANAHESM |
| ANAHESM |
| ANAHESM |
| ANAHESM |
| ANAHESM |
| PARADI  |
| PARADI  |
| PARADI  |
+---------+
20 rows in set (2.75 sec)

mysql> SELECT CITY , FIRSTNAME FROM EXAMPLE_1
    -> ORDER BY FIRSTNAME;
+---------+-----------+
| CITY    | FIRSTNAME |
+---------+-----------+
| GOTHAM  | BAT       |
| GOTHAM  | BAT       |
| GOTHAM  | BAT       |
| GOTHAM  | BAT       |
| GOTHAM  | BAT       |
| GOTHAM  | BAT       |
| GOTHAM  | BAT       |
| MALLARD | DONALD    |
| MALLARD | DONALD    |
| MALLARD | DONALD    |
| ANAHESM | MICKEY    |
| ANAHESM | MICKEY    |
| ANAHESM | MICKEY    |
| ANAHESM | MICKEY    |
| ANAHESM | MICKEY    |
| ANAHESM | MICKEY    |
| ANAHESM | MICKEY    |
| PARADI  | WONDER    |
| PARADI  | WONDER    |
| PARADI  | WONDER    |
+---------+-----------+
20 rows in set (0.00 sec)
USE ALTER TO CHANGE SCHEMA BUT TO CHANGE DATA USE UPDATE
IF PRIMARY KEY IN TABLE ONE MATHES WITH COLUM IN TABLE 2 THEN THAT COLUM IS CALLED FOREIGN KEY OF TABLE 2 WRT TO TABLE 1
CARDINALITY DINES MAX NO.OF RELATIONS AN ENTITY  CAN HAVE


order by and group by
alias
select e.fstname,s.fstname from employee as e join employee as s on e,superid=s.empid
nested queries in non corelated
select fsnamre from employe where salary=(slect min(salary) from emloyee);
nested runs first
****having clause is used with groupby**
**not use whwere with groupby **






ER DIAGRAM HAS ENTITY,RELATION ,ATTRIBUTE ENITY IS ANY NOUN ,ATTRIBUTE IS QULAITIES WHICH SAY ABT ENTITY
IN ER DIAGRAM RELATION BY **DIAMOND** AND ENTITY IN **RECTANGLE BOX**
**ENTITY** IS ACTUAL DATA,WHERS AS **ENTITYTYPE** IS SCHEMA OF DATA I.E HEADINGS....
PARTICIPATION IS PROPERTY OF RELATION NOT ENTITY (TOTAL,PARTIAL)


JOIN,LEFT JOIN,RIGHT JOIN  
LIMIT 7....









cr(scrap)=er=nr=database

CLOSURE OF ENTITY IS SET WAT ALL ENTITIES CANBE FOUND AFTER KMOWING IT.

candidate key is** minimal **number of attribute,  how to find candiadate key is to look at every attribute and see closure of ech one and see if it can find all attruibutes fromit....

decomposition of data: 3rows(original abc ) to 5 rows (afterab,ac) is lossy decomposition not to be done as we are forming extra rows which may confuse us....
lossless:wen u combine u dont have extrarows

wen ever ur breaking common attribute between tables should be a **candidate key in one of the  resulting   tables then lossless** will come.

1nf== atomicity(every value to be simple single value) have each thing in seperate column ex name as first name and last name sep not as f,l in single column i.e in compositte attribute
2nd nf==1nf and shouldnot be partial dependancy(we have abc table with ab as candidate key and part of ab ie b find c then it is partial dependency)
prime attribute is part of candidate key

any prime attribute of candatekey on ls of fd then it is not 2nf

3nf==2nf and no transitive dependancy(if a is candidatekey and a find b and in return b can find c **__i.e not prime finding non prime__**)

bcnf==best one with 0%redundancy hase to be in 3nf+ nontirvial fd(no trivil means x fd a then x should be a super key )



salary highest===========================
select salary from employee e
where 2=(select count(disticnt salary) from employee p where e.salary<=p.salary)





coreleted queries neste
select productName,buyPrice from products o
    -> where buyPrice>(select avg(buyPrice) from products where productLine=o.productLine)
    -> order by buyPrice desc; will run outer and inner loop eqch time and execute...







