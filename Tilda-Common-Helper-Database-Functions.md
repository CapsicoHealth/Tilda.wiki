Tilda provides a number of database-side functions for a variety of purposes, in particular:
- provide helper functions for some common tasks
- provide a layer of common functions to unify some functionality across multiple databases (work in progress as the framework is still heavily based on PostgreSQL).

The features provided are:
- [Multi Like](#Multi-Like)
- [Array In](#Array-In)
- [Type conversion and coalesce combined](#Type-conversion-and-coalesce-combined)
- [Duration helpers](#Duration-helpers)
- [First/Last aggregates](#FirstLast-aggregates)
- [View dependency management](#View-dependency-management)
- [Table row-based comparison](#Table-row-based-comparison)
- [Table/Column management](#Table-Column-management)
- [Keys management](#Keys-management)
- [Database sizing](#Database-sizing)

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

:balloon: **NOTE**: This example is using the syntax of PostgreSQL, which supports Arrays.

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

select Tilda.age('2017-01-10 14:20:10', '2019-01-10 14:20:09'); -- 1.99885844748858
select Tilda.age('2017-01-10 14:20:10', '2019-01-10 14:20:10'); -- 2
select Tilda.age('2017-01-10 14:20:10', '2019-01-10 14:20:11'); -- 2
...
select Tilda.age('2017-01-10 14:20:10', '2019-01-11 14:20:09'); -- 2
select Tilda.age('2017-01-10 14:20:10', '2019-01-11 14:20:10'); -- 2.0027397260274
select Tilda.age('2017-01-10 14:20:10', '2019-01-11 14:20:11'); -- 2.0027397260274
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
:balloon: **NOTE**: Even though the function is named "between", it works with an exclusive range, i.e., x <= age < y.

## Tilda.daysBetween
- Parameters: timestamp with time zone, timestamp with time zone
  - Start and end dates
- Returns: integer
  - The number of days between the 2 dates, without considering the midnight rule. So the days between 2017-01-01 and 2017-01-01 is 1 day.
## Tilda.daysBetween
- Parameters: timestamp with time zone, timestamp with time zone, boolean
  - Start and end date, and whether the midnight rule should be considered or not (true/false)
- Returns: integer
  - The number of days between the 2 dates, based on whether the midnight rule is considered or not.
  - Days between 2017-01-01 and 2017-01-01 with midnight = false is 1 day.
  - Days between 2017-01-01 and 2017-01-01 with midnight = true is 0 day.
## Tilda.monthsBetween
- Parameters: timestamp with time zone, timestamp with time zone
  - Start and end dates
- Return: double precision
  - The number of months (with fraction) between the 2 dates, so the diff between 2017-03-01 and 2017-03-15 is 0.5 months.
## Tilda.quartersBetween
- Parameters: timestamp with time zone, timestamp with time zone
  - Start and end dates
- Return: double precision
  - The number of quarters (with fraction) between the 2 dates, so the diff between 2017-03-01 and 2017-04-01 is 0.3333 quarters.
## Tilda.yearsBetween
- Parameters: timestamp with time zone, timestamp with time zone
  - Start and end dates
- Return: double precision
  - The number of years (with fraction) between the 2 dates.

# First/Last aggregates
An implementation is provided for FIRST/LAST aggregates.
```sql
select FIRST("dateOfBirth") as "eldestDob"
     , LAST("dateOfBirth) "youngestDob"
  from Persons
order by "dateOfBirth" desc
```

# View dependency management
Some databases do not allow some view modifications without dropping the view in question first. In PostgreSQL for example, one can update the where-clause of a view and simply replace the view. But adding, removing or modifying a column is not allowed and requires the view be dropped first. Of course, if that view is used by another view somewhere, then that needs to be dropped too etc...
Essentially, many upgrade scenarios require view or table dependencies to be managed properly. Tilda provides a helper function that returns the list of ALL dependencies for a table of a view, as well as their full DDL.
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

That data can be used to drop dependent views (order by seq asc), and restore the views back (order by seq desc). The restore scripts include the following:
- The "create view" statement, likely as it was originally specified.
- Access control (grant on PostgreSQL)
- View comment
- Columns comments

# Table row-based comparison
Often, after doing some complex migration, changing business logic or data models, you need t0 be able to compare 2 tables and make sure they are identical. For example, you have a complex view that you have changed in non-trivial ways. You would dump the original view into a temp table and then compare with results from the new view.
```sql
select tilda.CompareTables('some_schema.some_table',ARRAY['pk'], ARRAY['col1','col2','col3']
                          ,'some_schema.some_view' ,ARRAY['pk'], ARRAY['cola','colb','colc']
                          );
```
The function returns the count of rows that are different (so 0 means they are the same). The parameters are:
- table1: the full name of the table or view 
- identity1 varchar[]
- columns1 
- table2
- identity2 
- columns2

