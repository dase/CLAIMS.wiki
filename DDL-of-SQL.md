###  CLAIMS DDL : CREATE TABLE，CREATE PROJECTION

    1.CREATE TABLE
    (This statement can create new table in CLAIMS)

        1.1 Format
           CREATE TABLE [IF NOT EXISTS] table_name (column_name data_type, ...);

        1.2 Data type 
| Data type     | Explanation   | Fields |
| ------------- |:-------------:| ------:|
| col 3 is      | right-aligned | $1600  |
| col 2 is      | centered      |   $12  |
| zebra stripes | are neat      |    $1  |
| zebra stripes | are neat      |    $1  |
| zebra stripes | are neat      |    $1  |
| zebra stripes | are neat      |    $1  |
| zebra stripes | are neat      |    $1  |
| zebra stripes | are neat      |    $1  |
| zebra stripes | are neat      |    $1  |
                                     

        * Boolean               Yes/No variable           BIT
                                true/false/NULL
        
        * SmallInt              2 bytes signed           SMALLINT  
                                integer

        * Int                   4 bytes signed            INT
                                integer       
 
        * ULong                 8 bytes unsigned          BIGINT 
                                integer                   UNSIGNED

        * Float                 4 bytes floating          FLOAT
                                point numbers 

        * Double                8 bytes floating          DOUBLE
                                point numbers

        * Decimal               16 bytes high precision   DECIMAL
                                real number

        * String                Variable length strings   VARCHAR

        * Date                  4 bytes date from          DATE 
                                “1400-01-01” to
                                “9999-12-31”
 
        * Time                  8 bytes time from          TIME
                                “00:00:00.000000” to
                                “23:59:59.999999”

        * DateTime              A combination of date      DATETIME
                                and time type which 
                                costs 8 bytes to store.
                                From “1400-01-01 00:00:
                                00.000000” to “9999-12-31
                                23:59:59.999999”
        1.3 Example
           `CLAIMS>create table test1(a int, b float, c varchar(4));`
           `CLAIMS>CREATE TABLE IF NOT EXIST test2(a int, b smallint, c datetime);`
       You can use 'show tables;' to check your tables

    2. CREATE PROJECTION
       (This statement can create projection on a table in CLAIMS,After created a table 
        you must execute this statement,otherwise you can not do normal operation on this table.
        you can create one or more projection on a table)
        2.1 Format
             CREATE PROJECTION ON table_name(column_name,…) [NUMBER ＝expr ] PARTITIONED ON column_name;
        2.2 Explanation
             (column_name,…)：Create a projection on which the specified attribute.
             Expr ：Specifies the number of partitions to create, if not specified, the default is 1.
             Column_name：Specifies the projection of the key(only one) and must be included in the (column_name,...).
        2.3 Example
             CREATE PROJECTION ON test1（a, b, c）partitioned on a;
             CREATE PROJECTION ON test1(a, b, c) number  = 3 partitioned on a;