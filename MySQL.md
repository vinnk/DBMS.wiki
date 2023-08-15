SQL : Structured Query Language   -> ANSI / SQL : defines SQL standard
- language of relational database

MySQL: database management system software
- example : oracle, MS-Access, Postgre, ect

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

To create a table 
 create table [IF NOT EXIST] table_name (col_name defination, col_name defination, table_constraints) ENGINE= storage_engine;  
 //by default engine= InnoDB
 //col_name - data_type [NOT NULL] [DEFAULT VAL] [AUTO INCREMENT]
 //col_constraints - primary key , foriegn key
 //storage_engine - myISAM 256 TB, InnoDB 64 TB supports ACID and transactions, MERGE, MEMORY, CSV

