SQL : Structured Query Language   -> ANSI / SQL : defines SQL standard
- language of relational database

MySQL: database management system software
- example : oracle, MS-Access, Postgre, ect

QUERIES

- Database
show databases;
select database();
create database database_name;
create database [IF NOT EXIST] database_name;   //warning, not error  QEURY: show warnings;
show create database database_name;             //defaults of MySQL: encoding->utf8mb4 ( 4-bit) , encryption->No
create database [IF NOT EXIST] database_name [CHARACTER SET charset_name] [COLLATE collation_name] [ENCRYPTION encryption_name];//collation: set of rules
show character set;        //encoding-> how many bits will be utilised
set @str= convert("hello" using encoding_name);     //example: ucf2       utf-8: 1 bit for normal chars, 3 bits for special chars     @ is for variables
select LENGTH(@str), CHAR_LENGTH(@str);
use database_name;
drop database database_name;
drop database IF EXIST database_name;

TABLE
create table [IF NOT EXIST] table_name (col_name defination, col_name defination, table_constraints) ENGINE= storage_engine;  //by sefault engine= inOdb  
//col_name - data_type [NOT NULL] [DEFAULT VAL] [AUTO INCREMENT]
//col_constraints - primary key , foriegn key
//storage_engine - myISAM 256 TB, InnoDB 64 TB supports ACID and transactions, MERGE, MEMORY, CSV

