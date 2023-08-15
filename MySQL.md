SQL : Structured Query Language   -> ANSI / SQL : defines SQL standard
- language of relational database

MySQL: database management system software
- example : oracle, MS-Access, Postgre, ect

Data-types in MySQL
-> numeric (tiny int -1 byte, small int -2 byte, medium int -3 byte, int -4 byte, big int -8 byte, float -.23 digits, double -.24 to 53 digits, decimal, bits)
For example: tiny int -> 1 byte= 8 bits
                         range: -2^(n-1) to 2^(n-1)-1 
                                -2^(8-1) to 2^(8-1)-1
                                -2^7 to 2^7-1
                                -128 to 127
Decimal is fixed length
For example: col decimal(P,D) //P: precision (no. of significant digits) 1-65, D: decimal scale (no. of digits after decimal) 0-30 

->string (char, varchar, tiny-text -255 chars, text-64KB, medium-text -16MB, long-text -4GB, binary, var-binary, tiny-BLOB, BLOB (binary large oblect), medium-BLOB, lONG-BLOB, ENUM, SET) 

char (fixed length, non-binary)-> max 255 character, leading spaces are not removed(paded) in SQL
varchar (variable length, non-binary)-> max 255 character, 
        - stores values as 1-byte or 2-byte length prefix + actual data
        - if a column requires <255 bytes, prefix is 1 byte
        - if a column requires >255 bytes, prefix is 2 bytes

-> Date and time (date, time, datetime, timestamp, year)

   datetime -> YYYY-MM-DD HH-MM-SS  (1000-01-01 00-00-00 to 9999-12-31 23-59-59)
   timestamp ->YYYY-MM-DD HH-MM-SS  (1970-01-01 00-00-00 to 2023-01-19 03-14-05)

-> Spatial (to store geomatrical, geographical values, points, polygon, etc) 

FOREIGN KEY constraints:
 foreign key (column_name)
 reference parent table (column_name)
 [ON DELETE reference_option]
 [ON UPDATE reference_option)

REFERENCE OPTIONS
 restrict (by-default)
 no action
 cascade
 set default
 set null
  
CLAUSE: (select / where)
 where                     //specify a condition for filtering records before groupping 
 having                    //specify a condition for filtering records after groupping
 select distict
 order by
 group by
 and, or, in
 between
 like 
 limit


Aggrigate functions (GROUP BY clause)
 MIN, MAX, SUM, AVG, COUNT;

JOINS (outer join is not available in MySQL)
 inner join (common data bw two tables)
 left join (all data of left table and common data of right table)         //even the left records with no common values in rigth will be displayed
 right join (all data of right table and common data from the left table)  //even the right records with no common values in the left will be displayed
 cross join (cartesian product)                                            //combinations of left table records with all the records of right table
 self join (in same table)                    //displays multiple values of a col in relation to some other col -> INNER JOIN of same table
 
OPERATORS
 =, >, <
 Exist (if the result of the sub-query exists in the left query only then display)
 Not Exist 


QUERIES

- Database

To show all existing databases
 show databases;

To show the database which we are using
 select database();

To create a database
 create database database_name;
 create database [IF NOT EXIST] database_name;   //warning, not error  QEURY: show warnings;
 create database [IF NOT EXIST] database_name [CHARACTER SET charset_name] [COLLATE collation_name] [ENCRYPTION encryption_name];
                                                                                                                   //collation: set of rules

To show the complete description of the mentioned database-> defaults+
 show create database database_name;             //defaults of MySQL: encoding->utf8mb4 ( 4-bit) , encryption->No


To show all the available character sets
 show character set;        //encoding-> how many bits will be utilised

To change the encoding of string using variable
 set @str= convert("hello" using encoding_name);     //example: ucf2       utf-8: 1 bit for normal chars, 3 bits for special chars     @ is for variables

To display the length and character length of the variable 
 select LENGTH(@str), CHAR_LENGTH(@str);

To select a database to use
 use database_name;

To delete a database
 drop database database_name;
 drop database [IF EXIST] database_name;

- Table

To display all the tables present in the current database
 show tables;

To create a table 
 create table [IF NOT EXIST] table_name (col_name defination, col_name defination, table_constraints) ENGINE= storage_engine;  
 //by default engine= InnoDB
 //col_name - data_type [NOT NULL] [DEFAULT VAL] [AUTO INCREMENT]
 //col_constraints - primary key , foriegn key
 //storage_engine - myISAM 256 TB, InnoDB 64 TB supports ACID and transactions, MERGE, MEMORY, CSV

 create table [IF NOT EXIST] books(
              book_id INT AUTO_INCREMENT PRIMARY KEY,
              title VARCHAR(255) NOT NULL,
              publish_date DATE,
              quantity TINYINT NOT NULL,
              summary TEXT,
              created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRETN_TIMESTAMP) ENGINR= InnoDB; 

 create table [IF NOT EXIST] authors(
              author_id INT AUTO_INCREMENT PRIMARY KEY,
              author_name VARCHAR(255) NOT NULL,
              author_country VARCHAR(255));

 create table [IF NOT EXIST] books_desc(
              book_id INT,
              author_id INT,
              price INT,
              FOREIGN KEY (book_id) REFERENCES books (book_id) ON UPDATE RESTRICT ON DELETE CASCADE,
              FOREIGN KEY (author_id) REFERENCES authors (author_id) ON UPDATE RESTRICT ON DELETE CASCADE);

To display the structure of the table
 describe table_name;

To insert values into the created table
 INSERT into table_name (col1,col2,...) VALUES(v1,v2,...) , (v11,v12,...), .... ;

ALTER TABLE
To add a new column in an existing table
 ALTER TABLE table_name ADD new_col_name col_defination [FIRST | AFTER col_name);      //by default added in the end of table
 ALTER TABLE table_name ADD new_col_name col_defination [FIRST | AFTER col_name), ADD new_col_name col_def [FIRST | AFTER col_name];

To modify a colum in an existing table
 ALTER TABLE table_name MODIFY col_name col_def [FIRST | AFTER col_name];
 ALTER TABLE table_name MODIFY col_name col_def [FIRST | AFTER col_name], col_name col_def [FIRST | AFTER col_name];

To rename a column in an existing table
 ALTER TABLE tablae_name CHANGE COLUMN pre_name new_name col_def;

To update a record in table
 UPDATE [LOW PRIORITY] [IGNORE] table_name column_name= expr;
 UPDATE students name= "Bharat" where id= 15072023;  

ORDER-BY clause (displaying records in ascending order of particular col)
 SELECT book_name, author_name, price from books ORDER BY price;

ORDER BY clause (displaying records in descending order of a particular col)
 SELECT book_name, auther_name, price from books ORDER BY price DESC; 

SELECT DISTINCE clause (unique records)
 SELECT DISTINCT pub_language from books;

AND clause
 SELECT * from auther WHERE coumtru= "Finland" OR country= "Norway";

OR clause
 SELECT * from auther WHERE country= "India" AND state= "Karnataka";

In clause
 SELECT * from author WHERE country IN ("Norway", "Finland");

BETWEEN
 SELECT book_name, author, num_pages, language, price from books WHERE price BETWEEN 100 AND 350;

LIMIT clause (first n rows)
To display first n records
 SELECT * from books LIMIT 5;

To display n records from (m)th row
 SELECT * from books LIMIT 5,5;

To display the 5 most expensive books
 SELECT * from books ORDER BY price DESC LIMIT 5;     //top 5
 SELECT * from books ORDER BY price DESC LIMIT 0;     //1st highest
 SELECT * from books ORDER BY price DESC LIMIT 1,1;   //2nd highest
  
  
GROUP BY clause
To COUNT the no. of records of a distinct col_vals
 SELECT country, COUNT(*) count from authors GROUP BY country;
 SELECT pub-language, COUNT(*) count from books GROUP BY pub_language;

To find apply INNER JOIN bw two tables
 SELECT t1.auther_id, t1.book_name, t2.auther_name from books t1 INNER JOIN authers t2 ON t1.aurther_id = t2.auther_id;

To find the LEFT JOIN be two tables
 SELECT t1.auther_id, t1.book_name, t2.susther_name from books t1 LEFT JOIN authors t2 ON t1.author_is = t2.auther_id;
 //will also display the books of authers without any recors in right table

To find the RIGHT JOIN bw two tables
 SELECT t1.author_id, t1.book_name, t2.author_name from books t1 RIGHT JOIN authors t2 ON t1.auther_id = t2.auther_id;
 //will also display the authors with no books as records in ledt table

To find the CROSS JOIN be two tables
  SELECT t1.author_id, t1.book_name, t2.author_name from books t1 CROSS JOIN authors t2;

To find the self join (relation of values of a single col with respect to some other col
 SELECT t1.country, t1.auther_name, t2.auther_name from authers t1 INNER JOIN authers t2 ON t1.country = t2.country;   //equate the relating col
 SELECT t1.country, t1.auther_name, t2.auther_name from authers t1 INNER JOIN authers t2 ON t1.country = t2.country AND t1.country > t2.country; 
 //eliminating the repeating record relations (due to left-right position switch in first case) 


NESTED QUERY
To display the book with max price
 SELECT book_name, price from books WHERE price = (SELECT MAX(price) from books);

To display all the books with price more than avg price
 SELECT book_name, price from books WHERE price = (SELECT AVG(price) from books);

To display all the books in french having price greater than avg price
 SELECT book_name, pub_language, price frim books WHERE pub_language = french AND price > (SELECT AVG(price) from books); 

- Home work
WINDOW FUNCTIONS
IF-ELSE