Tilda provides a number of database-side functions for a variety of purposes, in particular:
- provide helper functions for some common tasks
- provide a layer of common functions to unify some functionality across multiple databases (work in progress as the framework is still heavily based on PostgreSQL).

The features provided are:
- [[Multi Like|Tilda Database functions: Multi Like]]
- [[Array In|Tilda Database functions: Array In]]
- [[Type Conversion|Tilda Database functions: Type Conversion]]
- [[Duration helpers |Tilda Database functions: Duration]]
- [[Aggregates|Tilda Database functions: Aggregates]]
- [[Array Converters|Tilda Database functions: Array Converters]]
- [[Schema/DDL Management|Tilda Database functions: Schema/DDL Management]]
- [[Sizing|Tilda Database functions: Sizing]]
- [Helpers](#sizing-helpers)

Additionally, Tilda provides some additional table-based features to support some of its activities:
- Key Management
- Mappings
- Logging

:balloon: **NOTE**: For PostgreSQL, the functions are defined in the files [PostgreSQL.helpers-start.sql](https://github.com/CapsicoHealth/Tilda/blob/master/src/tilda/db/stores/PostgreSQL.helpers-start.sql) and [PostgreSQL.helpers-end.sql](https://github.com/CapsicoHealth/Tilda/blob/master/src/tilda/db/stores/PostgreSQL.helpers-end.sql). You can check the full source there.


# Multi Like
You can write a query like this:
```sql
select * 
  from some_table
 where some_col like 'M1330%'
    or some_col like 'M1340%'
    or some_col like 'M1350%'
```
Or you can use the helper function Tilda.Like and write the query like this:
```sql
select * 
  from some_table
 where Tilda.like(some_col , ARRAY['M1330%','M1340%','M1350%'])
```
There is an overload of the function for Array Values as well if any value in the first array is matched by any value in the second array.
```sql
select Tilda.like(ARRAY['ABC','123'], ARRAY['%B%','%3%'])
```
There is an iLike variant that does case-insensitive matches.
```sql
select Tilda.ilike(ARRAY['ABC','123'], ARRAY['%b%','%3%'])
```

:balloon: **NOTE**: These example is using the syntax of PostgreSQL, which supports Arrays.

# Array In
A simple set of functions to help with the sometimes awkward syntax of PostgreSQL operators. There are 3 functions that allow to test if elements of one array are included in another array.
```sql
select Tilda.In(ARRAY[1,2,3], ARRAY[2,3]);  -- For INTEGER and BIGINT
select Tilda.In(ARRAY['a','b','c'], ARRAY['a','b']);  -- For TEXT

```

# Type conversion and coalesce combined
Often you have data as a string and need to convert into another type. Type conversion in PostgreSQL are easy:
```sql
select '2017-07-14'::DATE;
select '12345'::INTEGER;
```
But what if you need to convert from an unknown data source? Using the ::TYPE syntax will throw an error if the value is not directly convertible. The following query will fail.
```sql
select '2017-14-78'::DATE;
```
We created a series of helper functions to make this simpler for INT, DATE, DOUBLE, FLOAT, BOOL:
```sql
select '2017-14-78'::DATE; -- error
select Tilda.toDate('2017-14-78', '1789-07-14'); -- 1789/07/14

select Tilda.toInt('abc', null); -- null
select Tilda.toInt('abc', 0); -- 0
select Tilda.toInt('123', -1); -- 123
select Tilda.toInt('123.4', -1); -- -1

select Tilda.toDouble('123.4', 0); -- 123.4
select Tilda.toDouble('abc', null); -- null
select Tilda.toDouble('abc', 0); -- 0
select Tilda.toDouble('1e+05', 0); -- 100000
select Tilda.toDouble('1e+999', 0); -- 0

select Tilda.toBool('Y', null); -- true
select Tilda.toBool('no', null); -- false
select Tilda.toBool('123', false); -- false

select Tilda.toBoolInt('Y', null); -- 1
select Tilda.toBoolInt('no', null); -- 0
select Tilda.toBoolInt('123', -1); -- -1
```
:balloon: **NOTE**: For boolean String representations, see [PostgreSQL Boolean Documentation](https://www.postgresql.org/docs/11/datatype-boolean.html).

Finally, all those functions can take up to 3 values and work similarly to coalesce:
```sql
select Tilda.toDate('2017-14-78', null, '2017-12-10', '1789-07-14'); -- 2017/12/10
select Tilda.toDate('2017-14-78', null, 'abba', '1789-07-14'); -- 1789/07/14
```

# Duration helpers
## Tilda.age
This function takes 2 timestamps with time zone parameters for a start and end and returns a double precision number representing the number of years, including fraction. For example, an 18-month old infant will have an age of 1.5y.
```sql
select Tilda.age('2017-01-10', '2019-01-09'); -- 1.99885844748858
select Tilda.age('2017-01-10', '2019-01-10'); -- 2
select Tilda.age('2017-01-10', '2019-01-11'); -- 2.0027397260274

select Tilda.age('2017-01-10 14:20:10', '2019-01-10 14:20:09'); -- 1.99885844
select Tilda.age('2017-01-10 14:20:10', '2019-01-10 14:20:10'); -- 2
select Tilda.age('2017-01-10 14:20:10', '2019-01-10 14:20:11'); -- 2
...
select Tilda.age('2017-01-10 14:20:10', '2019-01-11 14:20:09'); -- 2
select Tilda.age('2017-01-10 14:20:10', '2019-01-11 14:20:10'); -- 2.00273972
select Tilda.age('2017-01-10 14:20:10', '2019-01-11 14:20:11'); -- 2.00273972
```
:balloon: **NOTE**: As demonstrated above, the resolution of date/time comparisons is daily.

:balloon: **NOTE**: The function works with 'timestamp with time zone' types, so beware of timezone issues when dealing with fractional years. Comparing a timestamp in the EST timezone between February 15th and May15th for the same time will give exactly .25 (a quarter) vs what some may expect, i.e., one extra hour due to strong time forward change.
```sql
select Tilda.age('2019-02-15 14:20:10', '2019-05-15 14:20:11'); -- 0.25
```

## Tilda.ageBetween
This function works like age but allows to compare an age to a range. This avoids maybe calculating an age twice. It returns a boolean if the age falls within the range.
```sql
select Tilda.ageBetween('2019-02-15 14:20:10', '2019-05-15 14:20:11', 0, 0.25); -- false
select Tilda.ageBetween('2019-02-15 14:20:10', '2019-05-15 14:20:11', 0, 1); -- true
```
:balloon: **NOTE**: Even though the function is named "between", it works with an exclusive range, i.e., x <= age < y, and not like the SQL 'BETWEEN' semantics which works with an inclusive range.

## Tilda.daysBetween
This function returns as an integer the number of days between 2 timestamps with time zone. It has a variant to allow for specifying whether the midnight rule should be applied or not (as a third boolean parameter), which is useful in industries such as HealthCare for example.
```sql
-- midnight rule is off by default
select Tilda.daysBetween('2019-03-09 14:20:10', '2019-03-10 14:20:11'); -- 2

-- midnight rule: must cross midnight to count as a day
select Tilda.daysBetween('2019-03-09 14:20:10', '2019-03-10 14:20:11', true); -- 1
select Tilda.daysBetween('2019-03-09 14:20:10', '2019-03-10 14:20:11', false); -- 2

-- midnight rule: fine with Daylight Savings time change
select Tilda.daysBetween('2019-03-09 14:20:10', '2019-03-10 08:20:11', true); -- 1
select Tilda.daysBetween('2019-03-09 14:20:10', '2019-03-10 08:20:11', false); -- 2

-- midnight rule: A span of 23h 59mn and 59s, if it doesn't cross midnight, counts as
-- zero days whereas a span of 1s counts at 1 day if it does cross midnight.
select Tilda.daysBetween('2019-05-01 00:00:00', '2019-05-01 23:59:59', true); -- 0
select Tilda.daysBetween('2019-05-01 23:59:59', '2019-05-02 00:00:00', true); -- 1
```
:balloon: **NOTE**: Note that the function returns the number of days in terms of calendar days, not 24h periods.

:balloon: **NOTE**: Note that the midnight rule states that midnight must be crossed in order to count for a day. So the difference between 2019-05-01 00:00:00 and 2019-05-01 23:59:59 is 0 days, where as the difference between 2019-05-01 23:59:59 and 2019-05-02 00:00:00 will be 1 day.

## Tilda.monthsBetween
Returns the number of months (with fraction) between the 2 timestamp with time zone.
```sql
-- 1 day resolution
select Tilda.monthsBetween('2019-05-01 00:00:00', '2019-05-01 23:59:59'); -- 0
select Tilda.monthsBetween('2019-05-01 00:00:00', '2019-05-02 00:00:00'); -- 0.033333333
select Tilda.monthsBetween('2019-05-01 00:00:00', '2019-05-02 23:59:59'); -- 0.033333333
select Tilda.monthsBetween('2019-05-01 00:00:00', '2019-05-03 00:00:00'); -- 0.066666666

-- 1 day = 24h period (i.e., not tied to the midnight rule)
select Tilda.monthsBetween('2019-05-01 23:59:59', '2019-05-02 00:00:00'); -- 0

-- some more examples
select Tilda.monthsBetween('2019-05-01 14:30:00', '2019-05-10 14:30:00'); -- 0.3
select Tilda.monthsBetween('2019-05-01 14:30:00', '2019-05-20 14:30:00'); -- 0.63333333
select Tilda.monthsBetween('2019-05-01 14:30:00', '2019-05-30 14:30:00'); -- 0.96666666
select Tilda.monthsBetween('2019-05-01 14:30:00', '2019-06-01 14:30:00'); -- 1
```

## Tilda.quartersBetween
Returns the number of quarters (with fraction) between the 2 timestamp with time zone.
```sql
-- 1 day resolution
select Tilda.quartersBetween('2019-05-01 00:00:00', '2019-05-01 23:59:59'); -- 0
select Tilda.quartersBetween('2019-05-01 00:00:00', '2019-05-02 00:00:00'); -- 0.01098901
select Tilda.quartersBetween('2019-05-01 00:00:00', '2019-05-02 23:59:59'); -- 0.01098901
select Tilda.quartersBetween('2019-05-01 00:00:00', '2019-05-03 00:00:00'); -- 0.02197802

-- 1 day = 24h period (i.e., not tied to the midnight rule)
select Tilda.quartersBetween('2019-05-01 23:59:59', '2019-05-02 00:00:00'); -- 0

-- some more examples
select Tilda.quartersBetween('2019-05-01 14:30:00', '2019-05-30 14:30:00'); -- 0.31868131
select Tilda.quartersBetween('2019-05-01 14:30:00', '2019-06-30 14:30:00'); -- 0.65201465
select Tilda.quartersBetween('2019-05-01 14:30:00', '2019-07-30 14:30:00'); -- 0.98534798
select Tilda.quartersBetween('2019-05-01 14:30:00', '2019-08-01 14:30:00'); -- 1
select Tilda.quartersBetween('2019-05-01 14:30:00', '2019-08-30 14:30:00'); -- 1.31868131
```

## Tilda.yearsBetween
Returns the number of years (with fraction) between the 2 timestamp with time zone.
```sql
-- 1 day resolution
select Tilda.yearsBetween('2019-05-01 00:00:00', '2019-05-01 23:59:59'); -- 0
select Tilda.yearsBetween('2019-05-01 00:00:00', '2019-05-02 00:00:00'); -- 0.0027397260
select Tilda.yearsBetween('2019-05-01 00:00:00', '2019-05-02 23:59:59'); -- 0.0027397260
select Tilda.yearsBetween('2019-05-01 00:00:00', '2019-05-03 00:00:00'); -- 0.0054794520

-- 1 day = 24h period (i.e., not tied to the midnight rule)
select Tilda.yearsBetween('2019-05-01 23:59:59', '2019-05-02 00:00:00'); -- 0

-- some more examples
select Tilda.yearsBetween('2019-01-01 14:30:00', '2019-04-01 14:30:00'); -- 0.25
select Tilda.yearsBetween('2019-01-01 14:30:00', '2019-07-01 14:30:00'); -- 0.5
select Tilda.yearsBetween('2019-01-01 14:30:00', '2019-10-01 14:30:00'); -- 0.75
select Tilda.yearsBetween('2019-01-01 14:30:00', '2019-12-31 14:30:00'); -- 0.99885844
select Tilda.yearsBetween('2019-01-01 14:30:00', '2020-01-01 14:30:00'); -- 1

-- Tilda.yearsBetween is the same as Tilda.age
select Tilda.yearsBetween('2017-01-10 14:20:10', '2019-01-10 14:20:09'); -- 1.9988584
select Tilda.age         ('2017-01-10 14:20:10', '2019-01-10 14:20:09'); -- 1.9988584
select Tilda.yearsBetween('2017-01-10 14:20:10', '2019-01-10 14:20:10'); -- 2
select Tilda.age         ('2017-01-10 14:20:10', '2019-01-10 14:20:10'); -- 2
select Tilda.yearsBetween('2017-01-10 14:20:10', '2019-01-10 14:20:11'); -- 2
select Tilda.age         ('2017-01-10 14:20:10', '2019-01-10 14:20:11'); -- 2
select Tilda.yearsBetween('2017-01-10 14:20:10', '2019-01-11 14:20:09'); -- 2
select Tilda.age         ('2017-01-10 14:20:10', '2019-01-11 14:20:09'); -- 2
select Tilda.yearsBetween('2017-01-10 14:20:10', '2019-01-11 14:20:10'); -- 2.002739
select Tilda.age         ('2017-01-10 14:20:10', '2019-01-11 14:20:10'); -- 2.002739
select Tilda.yearsBetween('2017-01-10 14:20:10', '2019-01-11 14:20:11'); -- 2.002739
select Tilda.age         ('2017-01-10 14:20:10', '2019-01-11 14:20:11'); -- 2.002739
```

:balloon: **NOTE**: Note that this function is the same as Tilda.age in every way except for its name.

# Aggregates
## First/Last
An implementation is provided for FIRST/LAST aggregates.
```sql
select company
     , FIRST("dateOfBirth") as "eldestDob"
     , LAST("dateOfBirth) "youngestDob"
  from Employee
group by company
order by "dateOfBirth" desc
```

## Array Concatenation
Postgres support powerful Array capabilities, and the ability to aggregate values into an array. However, if those values are arrays themselves, you get an array of arrays. This aggregate allows you to flatten arrays.
```sql
select colA
     , array_cat_agg(arrayColB) as "flatColBArray"
  from TableA
group by colA
```

# Array Converters
Postgres support powerful Array capabilities, but many external tools (such as open source ETL solutions Pentaho Kettle or Talend) don't. For this to work, we need automatic conversions from arrays to strings and vice-versa. This happend transparently.
```sql
-- need better examples here!
TILDA.strToArray(text);
CAST (text AS text[]) WITH FUNCTION TILDA.strToArray(text) as Implicit;

TILDA.strToArray(varchar)
CAST (varchar AS text[]) WITH FUNCTION TILDA.strToArray(varchar) as Implicit

TILDA.StrNativeArrayToArray(text) returns text[]
```

# Schema/DDL Management
Many dynamic Schema/DDL operations require accessing the catalog (either standard or the proprietary Postgres version). It's certainly not hard to do, but still requires some knowledge to figure out the exact queries and in some cases, can become quite complex. For example, many such DDL operations would require dynamic SQL, and as such, guarding against injection attacks is critical. 

## Table/Column Tests
We have 2 simple functions to test if a table or column exists. This can be used to prepare a piece of DDL-related logic and return decent errors to the developer, or for SQL-injection guarding.
```sql
select TILDA.existsTable('TILDA', 'Key'); -- true
select TILDA.existsColumn('TILDA', 'Key', 'refnum'); -- true
```

:balloon: **NOTE**: The functions assume that schema/table/column names are case-insensitive.

## View dependency management
Some databases do not allow some view modifications without dropping the view in question first. In PostgreSQL for example, one can update the where-clause of a view, or column expressions as long as the resulting type is not changed, and simply replace the view. But adding, removing or modifying a column's type is not allowed and requires the view be dropped first. Of course, if that view is used by another view somewhere, then that needs to be dropped too etc...
Essentially, many upgrade scenarios require view or table dependencies to be managed properly. Tilda provides a helper function that returns the list of ALL dependencies for a table of a view, as well as their full DDL so that dependencies can be dropped and then re-created.
```sql
select * from Tilda.getDependenciesDDLs('some_schema','some_table');
```
This function returns the following columns:
- srcSchemaName: the source schema name, i.e., the first parameter.
- srcTVName: the source table/view name, i.e., the second paramter.
- seq: a sequence number for the dependencies
- depSchemaName: the dependency schema name.
- depViewName: the dependency table/view name.
- restoreScript: the DDL script to restore the view.
- created: the timestamp this record was created
- lastUpdated: the timestamp this record was created
- deleted: the timestamp this record was created

:balloon: **NOTE**: The life-cycle timestamps "created", "lastUpdated" and "deleted" are used to conform to Tilda's general pattern of life-cycle management and can be ignored if not needed. The field "deleted" will always be null, and "created" and "lastUpdated" will always be set to the current timestamp.

That data can be used to drop dependent views (order by seq asc), and restore the views back (order by seq desc). The restore scripts include the following:
- The "create view" statement, likely as it was originally specified.
- Access control (grant on PostgreSQL)
- View comment
- Columns comments

## Column Management
Again, in order to support flexible migration scenarios, it's often useful to be able to rename columns, or migrate some contents from one column to another. One could think that the standard ALTER TABLE ... ALTER COLUMN facilities would be enough, but we need more flexibility and better error handling. We have 2 functions:

* **tilda.renameColumnIfExists**: Renames a column and properly handles cases where the table doesn't exist, source column doesn't exist, or dest column already exists. Furthermore, the function handles a list of possible source names. For example, V2 of a schema renames column a to b, and then V3 renames b to c. This function can then handle a case of renaming either a or b to c. This can be useful when migrating different version levels of a schema. A check will be performed to make sure there is only one valid source column. Return values:
  * 1: the operation was completed successfully and the column was renamed
  * 0: none of the source columns exist and the destination column already exists. We assume it was previously renamed.
  * -1: the table couldn't be found
  * -2: there were multiple matches in the table for the source column list. Only one match is expected.
  * -3: none of the source columns can be found.
  * -4: the destination column already exists.
* **tilda.copyColumnAndDrop**: Copies the contents of srcColumnName to destColumnName and if successful, drops srcColumnName. This is useful when for example some migration has already occurred to create the destination column and a copy/drop is needed vs the previous renameColumnIfExists() function which just renames a column. Return values:
  * 1: the operation was completed successfully and the column was renamed
  * 0: the source column cannot be found and the dest column already exists. We assume a previous operation was already performed successfully.
  * -1: the table couldn't be found
  * -3: source columns can be found.
  * -4: the destination column cannot be found.

```sql
select * from Tilda.renameColumnIfExists('TILDA', 'Key', ARRAY['created1', 'created2'], 'created');
-- (0,"Destination column TILDA.Key.created already exists. Maybe it has been renamed already?")

select * from Tilda.renameColumnIfExists('DUMB_SCHEMA', 'DumbTable', ARRAY['x1', 'x2', 'x3'], 'x4');
-- (-1,"Table DUMB_SCHEMA.DumbTable cannot be found.")

select * from Tilda.renameColumnIfExists('TILDA', 'Key', ARRAY['created', 'lastUpdated'], 'toto');
-- (-2,"Multiple potential source columns TILDA.Key.{created,lastUpdated} exist. There should be only one match.")

select * from Tilda.renameColumnIfExists('TILDA', 'Key', ARRAY['x1', 'x2', 'x3'], 'x4');
-- (-3,"Source column(s) TILDA.Key.{x1,x2,x3} cannot be found.")

select * from Tilda.renameColumnIfExists('TILDA', 'Key', ARRAY['created', 'created2'], 'deleted');
-- (-4,"Destination column TILDA.Key.deleted already exists.")

select * from Tilda.copyColumnAndDrop('TILDA', 'Key', 'created1', 'deleted');
-- (0,"Source column deleted does not exist and destination column deleted exists. Maybe it has been copied and dropped already?")

select * from Tilda.copyColumnAndDrop('DUMB_SCHEMA', 'DumbTable', 'x', 'x2');
-- (-1,"Table DUMB_SCHEMA.DumbTable cannot be found.")

select * from Tilda.copyColumnAndDrop('TILDA', 'Key', 'createdxxx', 'toto');
-- (-3,"Source column(s) TILDA.Key.createdxxx cannot be found.")

select * from Tilda.copyColumnAndDrop('TILDA', 'Key', 'lastUpdated', 'deletedxxx');
-- (-4,"Destination column TILDA.Key.deletedxxx does not exist.")
```

# Table row-based comparison
Often, after doing some complex migration, changing business logic or data models, you need t0 be able to compare 2 tables and make sure they are identical. For example, you have a complex view that you have changed in non-trivial ways. You would dump the original view into a temp table and then compare with results from the new view.

The function returns the count of rows that are different (so 0 means they are the same). The parameters are:
- **table1**: the full name of the first table or view
- **identity1**: an array of the columns to join on for identity from the first table
- **columns1**: the columns to test values from
- **table2**: the full name of the second table or view
- **identity2**: an array of the columns to join on for identity from the second table
- **columns2**: the columns to test values from

Logically, the function creates a json representation of all the columns requested for table1 and table2, and does an outer join on the identities specified. It then returns the count of records where the outer join generates a NULL set of values for the first or second table, or the json text representation of the specified columns and values don't match.

```sql
select tilda.CompareTables('some_schema.some_table',ARRAY['pk'], ARRAY['col1','col2','col3']
                          ,'some_schema.some_view' ,ARRAY['pk'], ARRAY['cola','colb','colc']
                          );
```

# Sizing Helpers
Every project of a certain size needs to do sizing work and data growth projections. Tilda provides a few helper functions to help do that. They use standard Postgres catalog capabilities.

## getSchemaSizes/getTableSizes
There are 2 functions:
* **getSchemaSizes**: returns the sizes of all schemas, sorted by **totalSize** desc, so the largest schemas come first.
* **getTableSizes**: returns the sizes of all tables, sorted by **totalSize** desc, so the largest tables come first.

They both return the same type of information, sorted by **totalSize** descending:
- **totalSize**: a numeric for the total size of the object evaluated.
- **totalSizePretty**: a text for the pg_size_pretty() version of **totalSize**.
- **totalSizeTable**: a numeric for the size of the table data.
- **totalSizeTablePretty**: a text for the pg_size_pretty() version of **totalSizeTable**.
- **totalSizeIndices**: a numeric for the size of the index data.
- **totalSizeIndicesPretty**: a text for the pg_size_pretty() version of **totalSizeIndices**.
- **totalSizeOther**: a numeric for the size of other data (e.g., TOAST).
- **totalSizeOtherPretty**: a text for the pg_size_pretty() version of **totalSizeOther**.
- **runningTotalSize**: a numeric for the running total size (sorted by **totalSize** descending).
- **runningTotalSizePretty**: a text for the pg_size_pretty() version of **runningTotalSize**.
- **runningTotalSizeTables**: a numeric for the running total table data size.
- **runningTotalSizeTablesPretty**: a text for the pg_size_pretty() version of **runningTotalSizeTables**.
- **runningTotalSizeIndices**: a numeric for the running total index data size.
- **runningTotalSizeIndicesPretty**: a text for the pg_size_pretty() version of **runningTotalSizeIndices**.


```sql
select * from Tilda.getSchemaSizes();
```

With some sample results like:

|schemaName|totalSize|totalSizePretty|totalSizeTable|totalSizeTablePretty|totalSizeIndices|totalSizeIndicesPretty|totalSizeOther|totalSizeOtherPretty|runningTotalSize|runningTotalSizePretty|runningTotalSizeTables|runningTotalSizeTablesPretty|runningTotalSizeIndices|runningTotalSizeIndicesPretty|
|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
|cms|23161847808|22 GB|14843625472|14 GB|8315813888|7931 MB|2408448|2352 kB|23161847808|22 GB|14843625472|14 GB|8315813888|7931 MB|
|public|6436872192|6139 MB|5085339648|4850 MB|1350205440|1288 MB|1327104|1296 kB|29598720000|28 GB|19928965120|19 GB|9666019328|9218 MB|
|population|1848131584|1763 MB|1689321472|1611 MB|158195712|151 MB|614400|600 kB|34026201088|32 GB|23004209152|21 GB|11017256960|10 GB|
|codesmaster|523141120|499 MB|339836928|324 MB|182509568|174 MB|794624|776 kB|34549342208|32 GB|23344046080|22 GB|11199766528|10 GB|

```sql
select * from Tilda.getTableSizes();
```

With some sample results like:

|schemaName|tableName|totalSize|totalSizePretty|totalSizeTable|totalSizeTablePretty|totalSizeIndices|totalSizeIndicesPretty|totalSizeOther|totalSizeOtherPretty|runningTotalSize|runningTotalSizePretty|runningTotalSizeTables|runningTotalSizeTablesPretty|runningTotalSizeIndices|runningTotalSizeIndicesPretty|
|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
|cms|claim|13871022080|13 GB|6170230784|5884 MB|7700783104|7344 MB|8192|8192 bytes|13871022080|13 GB|6170230784|5884 MB|7700783104|7344 MB|
|public|toto_3|6346522624|6053 MB|4995129344|4764 MB|1350148096|1288 MB|1245184|1216 kB|20217544704|19 GB|11165360128|10 GB|9050931200|8632 MB|
|cms|claim2|5659443200|5397 MB|5658025984|5396 MB|0|0 bytes|1417216|1384 kB|25876987904|24 GB|16823386112|16 GB|9050931200|8632 MB|
|cms|claim_test|3208855552|3060 MB|2711945216|2586 MB|496214016|473 MB|696320|680 kB|29085843456|27 GB|19535331328|18 GB|9547145216|9105 MB|

## getSizing
Then there is a function that helps you get quarterly-based sizing information for a table assuming there is a "created" timestamp indicating when a row was initially created. This is very useful to predict future growth based on past accumulated data. The function **getSizing** takes the following parameters:
- **schema_name**: a varchar for the schema name of the table to be sized.
- **table_name**: a varchar for the table name to be sized.
- **created_col_name**: a varchar for the name of the column in that tale denoting the date/time a record was created, or some other timestamp denoting the most relevant date for this record (e.e., the date of a doctor's visit vs when the record was physically created in your database).
- **start_date**: a date provided as a starting point for the analysis, i.e., a table may have data since 2010-01-01 but you only want to use data from 2018-01-01 for analysis.

:balloon: **NOTE**: schema_name and table_name can be null to do work on all tables in a database, or all tables in a given schema. However, in that case, all tables must have the same "created_col_name" column, which may not be the case. Tables without that column will be exclued from sizing.

:balloon: **NOTE**: Because this function does a count(*) grouped by the date_trunc('quarter', created_col_name), it may take a while to run on very large tables, and certainly if schema_name or table_name are null, large databases. Experiment before launching the function with null parameters. It is recommended to run **getTableSizes()** or **getSchemaSizes()** first to locate your largest objects. It's often the case that a few tables in a system represent the majority of the data, or are representative of data growth overall (e.g., a patient table in a healthare data warehouse, or a customer table in an eCommerce application) so you can do some projections.

The function returns the following values:
- **schemaName**: a varchar for the schema name of the table sized.
- **tableName**: a varchar for the table sized.
- **q**: a date representing the truncated date for a quarter (e.g., 2019-01-01 for Q1 2910 or 2019-04-01 for Q2).
- **totalCount**: a bigint for the total count of records in that table.
- **qCount**: a bigint for the total count of records for that quarter.
- **totalSize**: a bigint for the total size of that table (including indices and other data payloads such as TOAST).
- **totalSizepretty**: a text for the pg_size_pretty() version of **totalSize**.
- **qSize**: a numeric for the total size for that quarter.
- **qSizepretty**: a text for the pg_size_pretty() version of **qSize**.
- **qPercent**: a numeric for the percentage of that quarter Vs. total.

```sql
select *
  from Tilda.getSizing('cms','claim','start', '2007-01-01') 
 order by "schemaName", "tableName", "q"
```

with the following sample results:

|schemaName|tableName|q|totalCount|qCount|totalSize|totalSizepretty|qSize|qSizepretty|qPercent|
|----|----|----|----|----|----|----|----|----|----|
|cms|claim|2008-01-01|17653422|1132704|13871022080|13 GB|890012270.37|849 MB|6.42|
|cms|claim|2008-04-01|17653422|1693812|13871022080|13 GB|1330897978.38|1269 MB|9.59|
|cms|claim|2008-07-01|17653422|1784685|13871022080|13 GB|1402300644.08|1337 MB|10.11|
|cms|claim|2008-10-01|17653422|1810449|13871022080|13 GB|1422544481.95|1357 MB|10.26|
|cms|claim|2009-01-01|17653422|1768470|13871022080|13 GB|1389559849.52|1325 MB|10.02|
|cms|claim|2009-04-01|17653422|1776337|13871022080|13 GB|1395741276.03|1331 MB|10.06|
|cms|claim|2009-07-01|17653422|1757398|13871022080|13 GB|1380860122.27|1317 MB|9.95|
|cms|claim|2009-10-01|17653422|1690954|13871022080|13 GB|1328652329.86|1267 MB|9.58|
|cms|claim|2010-01-01|17653422|1517785|13871022080|13 GB|1192586301.27|1137 MB|8.60|
|cms|claim|2010-04-01|17653422|1271057|13871022080|13 GB|998721931.19|952 MB|7.20|
|cms|claim|2010-07-01|17653422|914575|13871022080|13 GB|718619314.65|685 MB|5.18|
|cms|claim|2010-10-01|17653422|535196|13871022080|13 GB|420525580.43|401 MB|3.03|

# Key Management
There are a few helper functions to help manage the primary key process in Tilda.